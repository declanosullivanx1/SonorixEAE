# SonorixEae

Deterministic Acoustic Telemetry, High-Fidelity Signal Conditioning, and Storage-Optimized Ingestion Engine.

## 1. Title, Metadata & Executive Summary

### 1.1 Metadata Ledger

| Field | Value |
| :--- | :--- |
| **Project Name** | SonorixEae |
| **Version** | `0.4.0-dev.1` |
| **Identifier (UUID v7)** | `019ae04c-7b1a-7110-8902-3f4a5b6c7d8e` |
| **Timestamp** | `2026-12-04T21:54:00Z` |
| **Status** | In Development (Active Phase 2 Hardening / Sprint 04) |

### 1.2 Executive Summary

* **System Architecture:** SonorixEae (Sonorix Enterprise Acoustic Engine) is a deterministic, cross-platform acoustic acquisition and signal-conditioning platform implemented in C++17 with strict zero-allocation hot paths, lock-free Single-Producer Single-Consumer (SPSC) circular buffering, and unbuffered POSIX Direct I/O (`O_DIRECT`).
* **Core Problem Solved:** Eliminates silent sample dropouts, buffer overruns, and clock drift on edge devices, single-board computers, and desktop diagnostic stations caused by OS filesystem page-cache writeback bursts, dynamic memory allocator locks, and thread contention.
* **Target Users & Operators:** Embedded firmware and IoT engineers deploying remote listening stations, acoustic metrologists executing multi-channel sensor array synchronization, and SRE/infrastructure operators requiring verifiable, tamper-evident acoustic telemetry.
* **Primary Differentiators:** True hard real-time determinism with mathematical verification ($\Delta t_{\text{frame}} \equiv 0$ over 72-hour continuous capture), microsecond-accurate Broadcast Wave Format (BWF EBU Tech 3285) timecode serialization, automated 64-bit RF64 container promotion, hardware-vectorized SIMD DSP (AVX2 and ARM Neon), and autonomous eBPF dirty page writeback pacing.
* **Current Development Scope:** Phase 2 MVP Hardened Baseline complete; currently executing Phase 2 Expansion (Sprint 04), covering ARM Neon SIMD vectorization, multi-gigabyte RF64 boundary validation, and CPU-aware lossless compression auto-scaling.

---

## 2. Problem Space, Overview & System Architecture

### 2.1 Problem Statement & Gap Analysis

```text
CONVENTIONAL STREAMING ARCHITECTURE (FAILURE-PRONE)
+-----------------------------------------------------------------------+
| Audio Hardware Callback (ALSA / WASAPI / CoreAudio)                   |
+-----------------------------------+-----------------------------------+
                                    | Thread Lock / Mutex Contention
                                    v
+-----------------------------------------------------------------------+
| User-Space Heap Queue (Dynamic malloc / std::vector / GC Pause)       |
+-----------------------------------+-----------------------------------+
                                    | Blocking fwrite() / write()
                                    v
+-----------------------------------------------------------------------+
| OS Page Cache (Dirty Pages Accumulate -> vm.dirty_background_ratio)   |
+-----------------------------------+-----------------------------------+
                                    | Flush Burst: Disk Blocks for 100ms - 800ms
                                    v
                       [ BUFFER OVERFLOW: FRAME DROPS ]
                       [ SILENT TELEMETRY CORRUPTION  ]

SONORIX-EAE DETERMINISTIC HARDWARE-ALIGNED ARCHITECTURE
+-----------------------------------------------------------------------+
| Real-Time Hardware Callback (SCHED_FIFO / Priority 95)                |
+-----------------------------------+-----------------------------------+
                                    | Zero Allocation / Atomic Push
                                    v
+-----------------------------------------------------------------------+
| SPSC Lock-Free Circular Ring Buffer (64-Byte Cache-Line Aligned)      |
+-----------------------------------+-----------------------------------+
                                    | Atomic Pop / Zero Contention
                                    v
+-----------------------------------------------------------------------+
| In-Line SIMD Signal Conditioning (AVX2 / ARM Neon Direct Form II IIR) |
+-----------------------------------+-----------------------------------+
                                    | eBPF Autonomous Submission Pacing
                                    v
+-----------------------------------------------------------------------+
| Persistence Engine: Unbuffered POSIX Direct I/O (O_DIRECT, 4Kn)       |
+-----------------------------------+-----------------------------------+
                                    | Bypasses Page Cache Directly to Flash
                                    v
                       [ ZERO DROPOUTS: Delta t = 0 ]
                       [ STEADY-STATE MEMORY <= 50MB]
```

1. **Kernel I/O Contention & Buffer Overruns:** Standard recording utilities (e.g., custom Python wrappers around PortAudio, FFmpeg CLI piping) write audio samples to user space and flush through the operating system's page cache via standard `write()` system calls. When the kernel reaches `vm.dirty_background_ratio`, dirty page writeback threads stall user-space write calls for 100 ms to 850 ms. Under sustained 96 kHz / 32-bit float ingestion, local circular queues overflow, dropping samples without raising errors to user-space monitoring agents.
2. **Clock Drift & Spatial Phase Invalidation:** Commodity acoustic loggers rely on OS wall-clock timestamps (`CLOCK_REALTIME`). Drift rates of 1 ms to 15 ms per day across unsynchronized field loggers invalidate Time Difference of Arrival (TDOA) calculations, spatial beamforming arrays, and phase-aligned acoustic event localization.
3. **Storage Exhaustion vs. Fidelity Trade-Off:** Continuous uncompressed 96 kHz / 32-bit float multi-channel capture consumes approximately 1.38 GB per hour per channel. Field deployments either exhaust flash storage rapidly or compromise scientific fidelity by utilizing destructive perceptual compression algorithms that distort high-frequency transients and phase relationships.
4. **Browser Sandbox Instabilities:** Web applications recording raw audio rely on deprecated `ScriptProcessorNode` or post audio chunks as Blobs across web worker boundaries. Garbage collection pauses in V8/WebKit engine main threads introduce buffer dropouts and browser tab memory crashes.

### 2.2 System Overview

SonorixEae implements a strict decoupled pipeline separating hardware acquisition from persistence and signal processing. Audio enters via a low-latency driver callback into an atomic Single-Producer Single-Consumer (SPSC) circular ring buffer. A dedicated worker thread consumes blocks from the ring buffer, applies hardware-accelerated SIMD digital filtering, extracts real-time spectral-flux triggers, packs metadata into Broadcast Wave Format (`bext`) chunks, and issues aligned block writes straight to disk via unbuffered Direct I/O.

When running in browser environments, SonorixEae executes an optimized WebAssembly core via `AudioWorkletNode`, exchanging frames over `SharedArrayBuffer` with atomic primitives and committing chunks directly to the Origin Private File System (OPFS) via synchronous access handles.

### 2.3 Architecture & Component Topology

The system enforces a Hexagonal Architecture (Ports and Adapters), isolating the acoustic domain logic from platform-specific APIs and drivers:

```text
+-------------------------------------------------------------------------------+
|                                INBOUND ADAPTERS                               |
|  [Headless CLI Runner]  [Desktop Qt6 Console]  [Systemd Daemon]  [Web PWA]    |
+---------------------------------------+---------------------------------------+
                                        | Invokes
                                        v
+-------------------------------------------------------------------------------+
|                                 INBOUND PORTS                                 |
|         - IEngineControlPort                  - ISchedulerConfigPort          |
+---------------------------------------+---------------------------------------+
                                        |
                                        v
+-------------------------------------------------------------------------------+
|                              SONORIX CORE DOMAIN                              |
|                                                                               |
|  +---------------------------+  +--------------------------+  +-------------+ |
|  | Lock-Free SPSC Buffer     |  | SIMD In-Line DSP Engine  |  | State       | |
|  | - 64-Byte Cache Padding   |  | - Direct Form II IIR     |  | Machine     | |
|  | - Atomic Acquire/Release  |  | - AVX2 & ARM Neon Cores  |  | Manager     | |
|  | - Power-of-Two Indexing   |  | - MXCSR FTZ/DAZ Controls |  | (6 States)  | |
|  +---------------------------+  +--------------------------+  +-------------+ |
|                                                                               |
|  +---------------------------+  +--------------------------+                  |
|  | Multi-Codec Serialization |  | Coverage Optimization    |                  |
|  | - BWF bext Header Builder |  | - MINLP Dynamic Solver   |                  |
|  | - RF64 >4GB Auto-Promote  |  | - Spectral Flux Detector |                  |
|  | - CPU-Aware libFLAC Scaler|  | - Ephemeris Duty Cycle   |                  |
|  +---------------------------+  +--------------------------+                  |
+---------------------------------------+---------------------------------------+
                                        |
                                        v
+-------------------------------------------------------------------------------+
|                                OUTBOUND PORTS                                 |
|  - IAudioHardwarePort       - IStorageSinkPort        - ITelemetrySinkPort    |
+---------------------------------------+---------------------------------------+
                                        | Implemented By
                                        v
+-------------------------------------------------------------------------------+
|                               OUTBOUND ADAPTERS                               |
| [PortAudio / ALSA / WASAPI] [POSIX O_DIRECT / OPFS] [Prometheus / OpenTelemet]|
+-------------------------------------------------------------------------------+
```

* **Core Subsystems & Responsibilities:**
  * **Audio Ingestion HAL:** Manages non-blocking driver streaming callbacks across native (ALSA, PortAudio, WASAPI, CoreAudio) and web (Web Audio API `AudioWorklet`) boundaries.
  * **SPSC Concurrency Engine:** Provides a lock-free circular ring buffer utilizing C++17 `std::atomic<size_t>` memory-order semantics with 64-byte alignment to prevent false sharing across CPU cores.
  * **In-Line DSP Engine:** Implements high-pass DC-offset removal filters and peak limiters vectorized with 256-bit Intel AVX2 and 128-bit ARM Neon intrinsics, incorporating hardware Flush-to-Zero (FTZ) and Denormals-are-Zero (DAZ) protections.
  * **Container & Codec Serialization:** Generates Broadcast Wave Format (BWF) containers embedding EBU Tech 3285 `bext` chunks, automated RF64 64-bit chunk headers when file sizes exceed 4 GB, and CPU-aware lossless libFLAC compression.
  * **Autonomous Persistence Subsystem:** Bypasses OS buffer caches using unbuffered Direct I/O (`O_DIRECT`), dynamically resolving storage sector geometry via `ioctl(BLKSSZGET)` to maintain strict 4096-byte memory alignment, paced by an autonomous eBPF kernel daemon.
  * **Acoustic Optimization & Scheduling:** Solves a mixed-integer non-linear programming (MINLP) formulation balancing flash storage, battery power, and sampling fidelity using solar ephemeris and spectral-flux acoustic onset triggers.

### 2.4 Data, State & Control Flow

```text
TRANSDUCER INGESTION & DISK WRITE SYNCHRONOUS HOT-PATH
[Microphone Capsule]
       │
       ▼ Analog Signal
[ADC Hardware & Audio Driver]
       │
       ▼ Interleaved 32-bit Float PCM
[Audio Ingest Callback] ──(SCHED_FIFO, Priority 95, Zero Heap Alloc)
       │
       ▼ SPSC Push (Atomic Release Pointer)
[Lock-Free Circular Ring Buffer (1024-Sample Slots, 64-Byte Padded)]
       │
       ▼ SPSC Pop (Atomic Acquire Pointer)
[Worker Execution Thread]
       │
       ├──> [SIMD High-Pass Filter: Direct Form II Transposed (5 Hz Cutoff)]
       │
       ├──> [Spectral Flux Transient Extractor (512-pt FFT Window)]
       │
       ├──> [Lookahead Brickwall Peak Limiter (64-Sample Delay)]
       │
       ▼ Conditioned PCM Samples
[Container Serializer]
       │
       ├──> RIFF/WAV Container Builder (Injects BWF bext Microsecond Timecode)
       │
       ├──> Dynamic RF64 Prompter (Overwrites JUNK -> ds64 Table if > 4 GB)
       │
       ▼ 4096-Byte Page-Aligned Buffer
[Block Persistence Engine]
       │
       ├──> eBPF Submission Throttle (Monitors NVMe Queue Depth)
       │
       ▼ posix_memalign() Buffer -> write() with O_DIRECT Flag
[Physical NVMe / eMMC Flash Storage Media]
```

* **Control State Transitions:** System control operates strictly via a deterministic Finite State Machine ($M = (S, \Sigma, \delta, s_0, F)$):
  * `IDLE`: Subsystems unallocated; waiting for initialization command.
  * `INITIALIZING`: Pre-allocating page-locked ring-buffer memory; checking device sector geometry via `ioctl(BLKSSZGET)`.
  * `BUFFERING`: Real-time audio stream callback active; writing into SPSC ring buffer; consumer thread running in sleep-monitor loop.
  * `RECORDING`: Consumer thread draining ring buffer, executing SIMD filtering, serializing BWF containers, and issuing Direct I/O block writes.
  * `FLUSHING`: Recording stopped; consumer finalizing container headers, writing `ds64` sizes, calculating SHA-256 Merkle block hashes, and calling `fsync()`.
  * `ERROR`: Device disconnect, buffer overrun, or disk full (`ENOSPC`) detected; engaging backpressure shedder and hardware recovery loops.

### 2.5 In-Development Constraints & Assumptions

* **Root / Elevated Privileges on Linux:** Unbuffered Direct I/O (`O_DIRECT`) and eBPF kernel submission throttling require `CAP_SYS_RAWIO`, `CAP_BPF`, and `CAP_PERFMON` privileges or explicit disk group membership (`dialout`/`disk`).
* **Storage Alignment Constraints:** Physical storage blocks must be aligned to sector boundaries (512 bytes on legacy drives, 4096 bytes on native 4Kn NVMe). Misaligned write lengths fail immediately with `-EINVAL`.
* **libopus Dynamic Switching Limitations:** Continuous dynamic mode-switching between SILK and CELT is currently in technical spike evaluation (`S04-SPIKE-001`); production builds currently record uncompressed WAV, BWF, and libFLAC.
* **Web Environment Security Headers:** Browser execution of the WebAssembly SIMD core over `SharedArrayBuffer` strictly requires cross-origin isolation headers served by the host web server (`Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp`).
* **Multi-Node Array Sync Horizon:** Multi-device distributed beamforming synchronization over peer-to-peer mesh networks is an architectural roadmap item (Phase 3/4) and is not implemented in current v0.4.0-dev builds.

---

## 3. Benefits, Drawbacks & Architectural Trade-Offs

### 3.1 Core Benefits

* **Deterministic Zero-Dropout Ingestion:** Lock-free, single-producer single-consumer circular buffering completely isolates real-time audio driver callbacks from OS disk storage latencies, guaranteeing $\Delta t_{\text{frame}} \equiv 0$ drops over 72-hour continuous capture.
* **Bounded Operational Footprint:** Guarantees an absolute resident set size ceiling of $\text{RSS} \le 50.0\text{ MB}$ by statically pre-allocating page-locked double buffers and eliminating heap allocations during continuous recording.
* **Microsecond-Accurate Metrology Timecodes:** Native Broadcast Wave Format (`bext`) containerization stamps audio chunks with absolute sample counts and microsecond hardware RTC/PTP timecodes directly into binary headers for multi-station spatial alignment.
* **Hardware-Vectorized Throughput:** Direct Form II Transposed IIR filters vectorized via 256-bit Intel AVX2 and 128-bit ARM Neon intrinsics maintain signal-to-noise ratios ($\text{SNR} \ge 98.0\text{ dB}$) with frame processing times under $0.09\text{ ms}$.
* **Hardware Subnormal Protection:** Explicit processor control register management (`_MM_SET_FLUSH_ZERO_MODE` and Denormals-are-Zero) eliminates CPU microcode trap latency spikes when processing prolonged digital silence.

### 3.2 Drawbacks & Limitations

* **Rigid Buffer Sizing:** Pre-allocating fixed memory structures prevents runtime resizing. If sustained disk write stall times exceed the configured ring-buffer capacity (e.g., $> 2.5\text{ seconds}$), buffer overruns occur.
* **Incompatibility with Standard Virtual Buffering:** Because persistence utilizes unbuffered Direct I/O (`O_DIRECT`), files cannot be opened concurrently by applications expecting standard OS buffered file semantics until the container chunk is finalized and closed.
* **Single-Core ARM CPU Contention:** Running libFLAC Level 5 compression at 96 kHz on single-core embedded ARM processors (e.g., Broadcom BCM2711) pushes CPU saturation to $> 80\%$, requiring fallback to Level 3 compression profiles.
* **Complex Multi-Platform Toolchain:** Cross-compiling for AVX2, ARM Neon, and WebAssembly SIMD requires explicit compilation matrices and containerized build environments (`buildx`).

### 3.3 Explicit Trade-Off Matrix

| Design Choice | Architectural Gain | Incurred Sacrifice | Pain Threshold / Failure Point |
| :--- | :--- | :--- | :--- |
| **SPSC Lock-Free Ring Buffer vs. Mutex Queue** | Zero thread lock contention; hard real-time execution predictability in driver callbacks. | Single-producer, single-consumer topology only; cannot safely support multi-threaded concurrent ingest writers without external muxing. | Fails if multiple hardware transducer threads attempt to write to the same buffer without channel multiplexing. |
| **POSIX Direct I/O (`O_DIRECT`) vs. OS Page Cache** | Bypasses kernel page-cache writeback bursts; completely eliminates buffer latency spikes. | All memory buffers and file write offsets must strictly conform to physical sector boundaries (4096 bytes). | Fails with `-EINVAL` if non-sector-aligned byte lengths or unaligned memory addresses are submitted to `write()`. |
| **Static Pre-Allocation vs. Dynamic Heap Allocation** | Guaranteed memory ceiling ($\text{RSS} \le 50\text{ MB}$); zero memory fragmentation or OS OOM killer terminations. | Inflexible buffer depths; cannot dynamically expand buffer capacity during catastrophic storage hardware degradation. | Fails if edge flash write latency degrades permanently beyond physical buffer duration ($> 2.5\text{ s}$). |
| **Embedded Binary BWF Headers vs. Sidecar JSON Files** | Self-contained, immutable metadata container; backward-compatible with metrology DAW software. | Requires binary file restructuring or table rewriting (`JUNK` to `ds64`) when file boundaries exceed 4 GB. | File container corruption if power is interrupted before header chunk sizes are patched during closure. |
| **SIMD Hardware Intrinsics vs. Portable Pure-C Math** | 8x reduction in DSP cycle overhead; sub-millisecond frame processing at 192 kHz sample rates. | High codebase complexity; architecture-specific vector implementations required (AVX2, Neon, WASM-SIMD). | Build failures or runtime crashes if executed on legacy microprocessors lacking vector extension support. |

---

## 4. UI Blueprints, Screen Layouts & Component Specifications

### 4.1 Screen Inventory

1. **Desktop GUI Station View (Qt6):** Primary visual operational surface for multi-channel live inspection, 60 FPS OpenGL waterfall spectrogram rendering, and audio hardware channel configuration.
2. **Terminal / TUI Monitor (`sonorix monitor`):** Interactive ncurses-based curses console displaying channel VU levels, buffer occupancy high-watermarks, write latency histograms, and eBPF pacing states.
3. **Headless CLI Heartbeat:** Single-line stdout JSON pulse logging operational telemetry every 10 seconds for remote serial terminal diagnostics.
4. **Web Edge Client (PWA):** Browser sandbox interface providing zero-install audio acquisition, WebAssembly DSP controls, and OPFS file management.

### 4.2 Visual & Spatial Blueprints

#### Desktop GUI Station View (Qt6 / OpenGL)

```text
+---------------------------------------------------------------------------------------------------+
| SONORIX ENTERPRISE ACOUSTIC ENGINE                                                 [● REC] [v0.4] |
+---------------------------------------------------------------------------------------------------+
| DEVICES: [ ALSA: Calibrated Studio Array (8 Ch / 96 kHz)          ▼ ] [ CONFIG ] [ EXPORT ] [?]   |
+-----------------------------------------------------------------+---------------------------------+
| REAL-TIME STFT WATERFALL SPECTROGRAM (60 FPS Hardware Render)   | METROLOGY & STORAGE MONITOR     |
| 20kHz ┌───────────────────────────────────────────────────────┐ |                                 |
|       │▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒│ | BUFFER SATURATION:            |
|       │░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│ | [██████░░░░░░░░░░░░░░░] 21.4%  |
| 10kHz │                                                       │ |                                 |
|       │       ▲ Acoustic Transient Event Detected (14.2 kHz)  │ | DIRECT I/O WRITE LATENCY:       |
|       │░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│ | Current: 1.12 ms  p95: 1.14 ms |
|  0kHz └───────────────────────────────────────────────────────┘ | Min:     0.84 ms  Max: 2.18 ms |
|       00:00:10           00:00:20           00:00:30 (Time)   |                                 |
+-----------------------------------------------------------------+ PTP CLOCK SYNCHRONIZATION:      |
| CHANNEL METROLOGY & TRUE PEAK VU METERS                         | Status: LOCKED (Grandmaster)    |
| Ch 1: [████████████████████████████████░░░░░░░░] -6.2 dBFS      | Hardware Offset: -84 ns         |
| Ch 2: [████████████████████████████░░░░░░░░░░░░] -12.4 dBFS     | Jitter:          ±12 ns         |
| Ch 3: [████████████████████████████████████░░░░] -1.1 dBFS      |                                 |
| Ch 4: [██████████████████████░░░░░░░░░░░░░░░░░░] -18.0 dBFS     | CONTAINER & ARCHIVAL STORAGE:   |
| Ch 5: [████████████████████████████████░░░░░░░░] -6.4 dBFS      | Format: BWF (RF64 Auto-Promote) |
| Ch 6: [████████████████████████████░░░░░░░░░░░░] -12.1 dBFS     | Active Chunk: sonorix_0042.wav  |
| Ch 7: [████████████████████████████████████░░░░] -1.2 dBFS      | Written: 3.82 GB / 4.00 GB      |
| Ch 8: [██████████████████████░░░░░░░░░░░░░░░░░░] -18.2 dBFS     | Est. Flash Free: 182.4 GB (54h) |
+-----------------------------------------------------------------+---------------------------------+
| ENGINE: RECORDING │ DC-BLOCK: 5Hz (ACTIVE) │ LIMITER: -0.1dBFS │ DIRECT-IO: 4Kn │ MEM: 38.8 MB RSS|
+---------------------------------------------------------------------------------------------------+
```

#### Terminal TUI Interface (`sonorix monitor`)

```text
┌─ SonorixEae Terminal Monitor v0.4.0 ──────────────────────────────────────────────┐
│ Capture Stream: /dev/snd/pcmC0D0c [ALSA] │ Rate: 96000 Hz │ Channels: 2 │ S32_LE   │
├──────────────────────────────────────────────────────────────────────────────────┤
│ VU LEVEL METERS                                                                  │
│ Left  [####################################----------------] -7.4 dBFS [PEAK]   │
│ Right [##############################----------------------] -12.1 dBFS [PEAK]   │
├──────────────────────────────────────────────────────────────────────────────────┤
│ BUFFER & SUBMISSION HEALTH                                                       │
│ SPSC Ring Buffer Occupancy: [======------------------------------]  18.2%        │
│ NVMe Queue Depth (eBPF):    [===---------------------------------]  3 / 32       │
│ Direct I/O Write Latency:   Current: 1.08ms | p95: 1.14ms | p99: 1.42ms          │
│ Ingestion Frame Drop Count: 0  (Delta t: 0.000000s)                              │
├──────────────────────────────────────────────────────────────────────────────────┤
│ ACTIVE CONTAINER & TIME REFERENCE                                                │
│ Target Path:  /mnt/nvme0n1/data/sonorix_session_001.wav                           │
│ Format:       BWF (EBU Tech 3285 bext active)                                    │
│ TimeReference: 184920491029 samples since midnight (PTP Lock: <100ns)            │
│ Memory:       38.8 MB RSS (Flat) │ CPU: 12.4% (Single Core)                      │
└─ [Q] Quit │ [S] Stop Recording │ [F] Flush Chunk │ [C] Calibrate ────────────────┘
```

#### Web SPA / PWA Console View

```text
+-----------------------------------------------------------------------------------+
|  SONORIX WEB-PWA (WASM-SIMD)                                [ STATUS: CONNECTED ] |
+-----------------------------------------------------------------------------------+
|  INPUT: [ Built-In Array (Microphone) ▼ ]  [ LATENCY: 2.84ms ]  [ OPFS: ACTIVE ]  |
+-----------------------------------------------------------------------------------+
|  SIGNAL MONITOR                                                                   |
|  [|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||] -3.1dB |
|                                                                                   |
|  AudioWorklet Pipeline: SharedArrayBuffer (Atomics Lock-Free Ingest Active)       |
|  WASM DSP Core:         SIMD-128 Direct Form II Filter Enabled                    |
|  Storage Adapter:       FileSystemSyncAccessHandle Direct OPFS Flush              |
+-----------------------------------------------------------------------------------+
|  STORAGE CHUNKS (Origin Private File System)                                      |
|  - chunk_20261204_210000.raw (142.1 MB) [VERIFIED SHA-256] [DOWNLOAD] [DELETE]    |
|  - chunk_20261204_211500.raw (142.1 MB) [VERIFIED SHA-256] [DOWNLOAD] [DELETE]    |
|  - chunk_20261204_213000.raw (IN PROGRESS...)              [FLUSH TO DISK]        |
+-----------------------------------------------------------------------------------+
|  Telemetry Jitter: 1.18ms │ Dropouts: 0 │ Sandbox Storage Free: 48.2 GB           |
+-----------------------------------------------------------------------------------+
```

### 4.3 Component & Interaction Specs

* **Real-Time STFT Waterfall Spectrogram Pane:**
  * **Input & Render Rate:** Ingests conditioned 32-bit floating point audio blocks; executes 1024-point Fast Fourier Transform (FFT) utilizing SIMD acceleration; renders via OpenGL/Skia shader context at 60 FPS.
  * **Controls:** Vertical mouse-drag adjusts dynamic range floor ($-120\text{ dBFS}$ to $0\text{ dBFS}$); horizontal mouse-wheel controls time-span compression ($5\text{ s}$ to $60\text{ s}$ window).
* **Multi-Channel True Peak VU Meter Strip:**
  * **Kinetics & Ballistics:** Follows IEC 60268-10 Type I specifications; integration time $5\text{ ms}$, decay rate $20\text{ dB}$ per $1.5\text{ seconds}$.
  * **Overload Alerting:** Individual channel true-peak overload flags turn amber at $-1.0\text{ dBFS}$ and latch red upon detecting $0\text{ dBFS}$ clipping.
* **Storage Forecaster & Write Pacing Gauge:**
  * **Visual Metric:** Renders SPSC circular buffer occupancy as an inverted gauge. Color shifts from green ($< 25\%$) to amber ($25\%\text{--}60\%$) to red ($> 60\%$).
  * **Telemetry Feedback:** Displays live eBPF NVMe queue depth and p95 POSIX Direct I/O write latencies updated every $500\text{ ms}$.

### 4.4 State Matrix

| Component / Screen | Empty State | Loading / Streaming State | Populated State | Error State | Degraded State |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **STFT Waterfall Spectrogram** | Black grid canvas with text: `"No active audio stream detected"`. | Dynamic color waterfall scrolling at 60 FPS across selected frequency span. | Real-time spectral density display with labeled acoustic transient markers. | Freeze frame rendered with red diagonal hatch and error overlay text. | Downsamples FFT resolution to 512 points; limits refresh rate to 30 FPS. |
| **True Peak VU Meters** | Grayed-out bars with level markers positioned at $-\infty\text{ dBFS}$. | Real-time dual-color LED bar animations tracking audio callback amplitude. | Calibrated peak meters bouncing with active peak hold indicators. | Meters drop to $-\infty$; red outline displays: `"Input Stream Interrupted"`. | Retains RMS amplitude bars; disables peak-hold calculation to preserve CPU. |
| **Storage & Buffer Telemetry** | Gauges read 0%; static display: `"Storage uninitialized"`. | Live telemetry streaming; buffer occupancy fluctuating between 5% and 25%. | Full storage accounting active; live countdown of remaining recording hours. | Gauge turns solid red; alert modal: `"Storage I/O Blocked / Disk Full"`. | SPSC buffer occupancy $> 50\%$; triggers emergency fallback cache to RAM disk. |
| **PTP Clock Status Indicator** | Amber icon displaying: `"PTP Grandmaster Searching..."`. | Flashing green text displaying: `"PTP Phase Calibration Active"`. | Solid green indicator: `"LOCKED (Offset: <100ns, Jitter: ±15ns)"`. | Solid red indicator: `"PTP Sync Lost: Falling back to Local RTC"`. | Yellow indicator: Clock lock maintained, but drift variance exceeds $\pm 500\text{ ns}$. |

---

## 5. End-to-End User Journey Flows

### 5.1 Persona & Entry-Point Mapping

```text
+-------------------------------------------------------------------------------+
|                       PERSONA & ENTRY-POINT MAPPING                           |
+-------------------+----------------------------+------------------------------+
| User Persona      | Entry Point / Surface      | Core Operational Objective   |
+-------------------+----------------------------+------------------------------+
| Embedded Engineer | Linux Systemd / CLI TUI    | Unattended 72h field logging |
| Metrologist       | Desktop Qt6 GUI Station    | Multi-channel BWF recording  |
| Web Operator      | Browser PWA (WASM/OPFS)    | Zero-install local capture   |
+-------------------+----------------------------+------------------------------+
```

### 5.2 Step-by-Step Journey Sequences

#### Journey 1: Embedded Engineer – Unattended 72-Hour Edge Capture

```text
[Step 1: System Boot] ──> Systemd launches sonorix-daemon.service
                              │
                              ▼
[Step 2: Init & Verification] ──> Checks NVMe sector size (ioctl BLKSSZGET)
                              │   Asserts 4Kn physical alignment
                              │   Pre-allocates 50 MB page-locked SPSC buffer
                              │
                              ▼
[Step 3: Driver Ingestion] ──> Attaches PortAudio/ALSA callback (SCHED_FIFO, Priority 95)
                              │   PTP clock lock acquired (< 120 ns drift)
                              │
                              ▼
[Step 4: Continuous Run]   ──> Streams 96 kHz / 32-bit float audio
                              │   Direct Form II DC filter removes drift
                              │   Direct I/O writes bypass OS page cache
                              │   eBPF paces writeback under flash stalls
                              │
                              ▼
[Step 5: Chunk Rotation]   ──> Rotates chunks at 4 GB boundaries
                              │   Overwrites JUNK padding with ds64 RF64 header
                              │   Appends SHA-256 Merkle root to audit log
                              │
                              ▼
[Step 6: Completion]       ──> Systemd signals SIGTERM -> Graceful buffer flush -> Exit
```

1. **Trigger / Invocation:** System boot on a Raspberry Pi CM4 or industrial gateway triggers `systemd` to launch `sonorix-daemon --config /etc/sonorix/station_01.yaml`.
2. **Subsystem Initializations:** Daemon pre-allocates page-locked ring-buffer memory, verifies storage sector geometry via `ioctl(BLKSSZGET)`, asserts PTP IEEE 1588v2 synchronization lock, and opens the output file descriptor with `O_DIRECT | O_CREAT | O_WRONLY`.
3. **Capture Execution:** Audio driver callback streams 96 kHz / 32-bit float audio blocks into the SPSC circular buffer. Consumer thread processes AVX2/Neon SIMD filtering and writes unbuffered 4096-byte aligned blocks straight to NVMe/eMMC flash.
4. **Boundary Transition:** When file size approaches 4 GB, the container serializer automatically promotes the RIFF header to an RF64 container by replacing the pre-allocated `JUNK` chunk with the `ds64` table.
5. **Session Finalization:** Upon receiving `SIGTERM`, the engine transitions to `FLUSHING`, drains residual frames from the SPSC buffer, seals the BWF `bext` timecode chunk, generates the SHA-256 Merkle tree block hash, and safely exits.

#### Journey 2: Metrologist – Calibrated High-Fidelity Array Recording

1. **Station Launch:** Operator opens the SonorixEae Desktop GUI on an acoustic metrology diagnostic workstation.
2. **Device Discovery & Calibration:** System discovers an 8-channel studio input interface. Operator runs input calibration: the engine streams a $1\text{ kHz}$ reference tone, computes SNR and THD+N metrics, and confirms passband flatness within $\pm 0.02\text{ dB}$.
3. **Session Configuration:** Operator selects BWF uncompressed output, inputs trial metadata, and enables ITU-R BS.1770-4 loudness compliance logging.
4. **Recording Activation:** Operator clicks `Record`. The OpenGL STFT waterfall spectrogram activates at 60 FPS; VU meters track channel true-peak levels; write latency telemetry displays steady-state direct writes of $1.12\text{ ms}$.
5. **Event Flagging:** Operator clicks `Marker` during an anomalous acoustic event; the engine immediately writes an embedded SMPTE UMID marker into the container metadata stream without interrupting active audio persistence.
6. **Export & Handoff:** Operator clicks `Stop`. The engine finalizes chunks, validates SHA-256 block ledger integrity, and presents files for metrology workstation import.

#### Journey 3: Field Operator – Zero-Dependency Edge Web Audio Logging

1. **Browser Navigation:** Field technician navigates to the Sonorix PWA URL on an air-gapped laptop or tablet running Chromium or Safari.
2. **Permission & Worker Setup:** User grants microphone permission. The application initializes an `AudioWorkletNode`, verifies cross-origin isolation (`COOP`/`COEP`), and compiles the WebAssembly SIMD DSP core.
3. **Sandboxed Acquisition:** Samples are passed from the audio worklet thread to the WebAssembly worker via a lock-free `SharedArrayBuffer` using `Atomics`.
4. **Synchronous OPFS Persistence:** The dedicated Web Worker requests a `FileSystemSyncAccessHandle`, writing raw audio blocks synchronously directly into the Origin Private File System, completely bypassing main-thread UI operations.
5. **Local Extraction:** Technician clicks `Download Chunks`. The system packages stored OPFS binary streams into standalone BWF `.wav` files and saves them to the host downloads directory.

### 5.3 Critical Recovery & Exception Flows

* **Hardware Audio Disconnection:** If the physical USB/PCIe audio transducer drops offline, the hardware thread flags an `EV_HARDWARE_DISCONNECT` event. The FSM transitions to `ERROR`, safely commits all completed chunks to disk with closed RF64 headers, and enters an exponential backoff reconnect loop ($t_{\text{backoff}} = 2^n \times 100\text{ ms}$) without crashing the user-space daemon.
* **Storage Latency Surge / Disk Full (`ENOSPC`):** If physical flash write latency spikes beyond $100\text{ ms}$, the autonomous eBPF pacing daemon throttles submissions, while the SPSC buffer absorbs up to $2.5\text{ seconds}$ of audio. If the filesystem throws an out-of-space error (`ENOSPC`), the engine immediately halts active ingestion, commits the current valid container header, flushes remaining frames to a local RAM disk emergency cache (`/dev/shm`), and broadcasts an alert over Prometheus.
* **WebKit Dedicated Worker IDB Deadlock Mitigation:** If browser user-agent sniffing identifies WebKit Safari and dedicated worker storage lock acquisition hangs for $> 50\text{ ms}$, the engine automatically routes chunk metadata over `postMessage` batching to the main window thread for asynchronous commitment via `requestIdleCallback()`, preventing browser tab lockups.

---

## 6. Exhaustive Real-Life Use Cases & Scenarios

### 6.1 Categorized Scenario Catalog

```text
+-------------------------------------------------------------------------------+
|                        CATEGORIZED SCENARIO MATRIX                            |
+------------------------------------+------------------------------------------+
| Category                           | Core Technical Challenge                 |
+------------------------------------+------------------------------------------+
| 1. Remote Bioacoustic Monitoring   | Unattended 90-day solar run, flash power |
| 2. Industrial Metrology & Turbines | Continuous 192 kHz high-frequency logging|
| 3. Marine Hydrophone Synchronization| Sub-microsecond PTP array phase-locking |
| 4. In-Browser Regulatory Auditing  | Zero-install sandboxed OPFS capture      |
| 5. High-Stress Boundary Faults     | 4Kn unaligned direct I/O write recovery  |
+------------------------------------+------------------------------------------+
```

### 6.2 High-Granularity Scenario Entries

#### Scenario 01: Autonomous 90-Day Remote Environmental Monitoring

```text
[Field Sensor Appliance: CM4 + Solar + eMMC]
                      │
   Astronomical Solar │ Evaluates solar declination: delta = -23.44 * cos(...)
   Zenith Evaluator   │ Detects Civil Twilight (theta_z = 96 deg)
                      ▼
             [ENGINE WAKES UP]
                      │
   Acoustic Sensing   │ Audio ingest stream opens at 48 kHz / 24-bit PCM
   & Flash Storage    │ Direct Form II filter strips low-frequency wind noise
                      │ POSIX Direct I/O writes blocks straight to eMMC flash
                      ▼
             [EPHEMERIS TIMEOUT]
                      │
   Low-Power Sleep    │ Audio container sealed with BWF bext timecodes
   State Transition   │ SPSC buffers flushed -> fsync() -> Hardware deep sleep
```

* **Context & Persona:** Field biologist deploying autonomous acoustic recorders in a remote sub-arctic research reserve on solar/battery single-board computers (CM4).
* **Preconditions & Inputs:** Sonorix daemon running with astronomical ephemeris scheduling enabled; geographic coordinates set to Latitude $+68.35^{\circ}$, Longitude $-133.72^{\circ}$; storage budget capped at $64\text{ GB}$.
* **Execution Flow:**
  1. Daemon sleeps in a low-power state during nocturnal hours.
  2. Astronomical engine calculates solar zenith angle $\theta_z$; upon reaching Civil Dawn ($\theta_z = 96^{\circ}$), it signals state transition `BUFFERING` $\to$ `RECORDING`.
  3. Continuous 48 kHz / 24-bit capture begins; Direct Form II high-pass filter eliminates low-frequency wind turbulence rumble ($< 5\text{ Hz}$).
  4. Audio persists via POSIX Direct I/O into 15-minute chunked files tagged with GPS coordinates and BWF timecodes.
  5. Upon reaching Civil Dusk, the scheduler finalizes the active file, runs SHA-256 Merkle block hashing, and commands hardware sleep.
* **Edge Cases & Failure Recovery:** Extreme ambient cold causes eMMC write speeds to drop by $70\%$. The eBPF writeback pacing daemon detects increased submission latency, pacing writes while the SPSC ring buffer absorbs latency surges up to 18% capacity.

#### Scenario 02: Industrial Predictive Maintenance on High-Speed Turbines

* **Context & Persona:** Reliability engineer monitoring acoustic cavitation and bearing wear in a high-pressure natural gas compressor turbine station.
* **Preconditions & Inputs:** 4-channel calibrated ultrasonic acoustic emission sensors mounted to bearing housings; Sonorix headless CLI running on industrial Linux PC; sample rate set to 192 kHz / 32-bit float; spectral flux trigger threshold enabled.
* **Execution Flow:**
  1. Engine runs in continuous `BUFFERING` mode, keeping a sliding 10-second window in the SPSC ring buffer while analyzing spectral flux ($SF_k$) via sliding 512-pt FFT.
  2. High-frequency transient spikes occur due to micro-fissure bearing fractures ($14.8\text{ kHz}$ to $42.0\text{ kHz}$).
  3. Spectral flux exceeds dynamic threshold $\gamma_{\text{threshold}}$; FSM fires `EV_TRIGGER` $\to$ `RECORDING`.
  4. Engine prepends the 10-second pre-trigger audio buffer and persists the burst to NVMe storage via POSIX Direct I/O.
  5. Session captures continuous vibration data until spectral flux returns to baseline for 30 consecutive seconds.
* **Edge Cases & Failure Recovery:** Heavy electromagnetic interference (EMI) from turbine variable frequency drives (VFD) causes driver frame jitter. SIMD lookahead brickwall limiters prevent ADC clipping, while the lock-free ring buffer absorbs variable driver callback intervals without dropped frames.

#### Scenario 03: Marine Hydrophone Array Spatial Triangulation

* **Context & Persona:** Geophysics contractor operating a towed 16-channel marine hydrophone streamer array executing seismic mapping.
* **Preconditions & Inputs:** Multi-channel PCIe audio card receiving hydrophone telemetry; PTP IEEE 1588v2 hardware grandmaster boundary clock connected via fiber switch; continuous recording at 96 kHz / 32-bit float.
* **Execution Flow:**
  1. Sonorix daemon initializes PCIe audio buffers and queries PTP grandmaster clock, asserting offset $< 120\text{ ns}$.
  2. Multi-channel capture begins. The BWF serializer stamps every audio block with absolute sample offsets (`TimeReference`) relative to midnight epoch.
  3. Active chunk file size exceeds $4\text{ GB}$ ($0xFFFFFFFF\text{ bytes}$).
  4. Engine executes automated RF64 promotion: overwrites pre-allocated 40-byte `JUNK` chunk with the 64-bit `ds64` table without shifting sample data pointers.
  5. Session continues uninterrupted for 18 hours across single contiguous multi-gigabyte RF64 files.
* **Edge Cases & Failure Recovery:** PTP network switch experiences transient fiber link failure. The engine detects clock unlock, falls back to the high-stability local oven-controlled crystal oscillator (OCXO), flags a BWF warning marker in the metadata chunk, and re-locks automatically once PTP link recovers.

#### Scenario 04: Sandboxed In-Browser Regulatory Compliance Audio Audit

* **Context & Persona:** Independent financial regulatory auditor recording in-person compliance interviews on an enterprise-managed, locked-down laptop running Chrome OS with no administrative installation privileges.
* **Preconditions & Inputs:** Auditor accesses Sonorix PWA via secure browser portal; internal USB calibrated stereo microphone connected; cross-origin isolation active.
* **Execution Flow:**
  1. User clicks `Start Compliant Session`. Web Audio `AudioWorkletNode` initializes and links to WebAssembly SIMD core.
  2. Samples stream from worklet across `SharedArrayBuffer` using `Atomics` memory coordination.
  3. Dedicated Web Worker writes synchronous 5-minute audio chunks into the Origin Private File System (OPFS) via `FileSystemSyncAccessHandle`.
  4. Real-time SVG VU meters update smoothly on the main thread via decoupled low-priority telemetry polling.
  5. Session concludes; auditor exports certified BWF WAV files containing tamper-evident SHA-256 block signatures.
* **Edge Cases & Failure Recovery:** Laptop lid closes mid-interview. Operating system suspends browser execution. Upon lid open, worklet catches hardware wake event, closes current OPFS file safely, flags a timestamp discontinuity marker, and resumes acquisition.

#### Scenario 05: Flash Hardware Write Stall & Sector Misalignment Recovery

* **Context & Persona:** Edge systems developer verifying resilience against misconfigured storage mounts and failing solid-state drives.
* **Preconditions & Inputs:** Bare-metal Linux host configured with a failing SATA SSD presenting high write latency ($> 800\text{ ms}$); deliberate execution of non-sector-aligned direct writes.
* **Execution Flow:**
  1. Developer attempts to force an unaligned 512-byte write to an unbuffered native 4Kn physical NVMe device.
  2. Sonorix dynamic sector query catches misalignment prior to submission via `ioctl(BLKSSZGET)`, automatically realigning the memory buffer to 4096-byte boundaries.
  3. Storage driver experiences physical bad-block reallocation, freezing disk write calls for $1800\text{ ms}$.
  4. SPSC circular ring buffer occupancy increases from 12% to 74%; zero frames are dropped on the real-time audio thread.
  5. Disk completes block reallocation; consumer thread issues catch-up direct writes at bus speed, draining ring buffer back to 10% saturation.
* **Edge Cases & Failure Recovery:** Storage stalls permanently ($> 3000\text{ ms}$). SPSC ring buffer hits 85% capacity. The engine invokes an emergency storage swap, re-routing active direct writes to a temporary in-memory RAM disk fallback buffer (`/dev/shm`), alert-flagging Prometheus metrics without dropping audio frames.

---

## 7. Roadmap, Milestones & Future Horizons

### 7.1 Phased Release Plan

```text
+-------------------------------------------------------------------------------+
|                      SONORIX-EAE DEVELOPMENT HORIZONS                         |
+-------------------------------------------------------------------------------+
| [PHASE 1: WALKING SKELETON (v0.1.0 - v0.2.0)] ───► COMPLETED                  |
| - Vertical thread isolation & bare-metal SPSC ring buffer proof-of-concept    |
| - Unbuffered POSIX Direct I/O (O_DIRECT) with dynamic 4Kn physical alignment  |
| - Direct Form II Transposed DC-blocking filter (5 Hz cutoff)                  |
+---------------------------------------+---------------------------------------+
                                        |
                                        v
+-------------------------------------------------------------------------------+
| [PHASE 2: EXPANSION & MULTI-EDITION HARDENING (v0.3.0 - v0.4.0)] ◄── ACTIVE   |
| - Broadcast Wave Format (BWF bext) microsecond metadata serialization         |
| - 256-bit AVX2 & 128-bit ARM Neon SIMD filter vectorization with FTZ/DAZ      |
| - Automated 64-bit RF64 container promotion on > 4 GB boundaries              |
| - Shift-left automated 24-hour HIL endurance soak testing pipeline            |
+---------------------------------------+---------------------------------------+
                                        |
                                        v
+-------------------------------------------------------------------------------+
| [PHASE 3: v1.0 PRODUCTION RELEASE (v1.0.0-GA)] ───► PLANNED                   |
| - Full Quad-Edition packaging: Native CLI, PyQt6 GUI, Daemon, WebAssembly PWA |
| - Dynamic libopus VBR SILK/CELT mode-switching integration                    |
| - Mathematical MINLP battery/storage optimization solver engine               |
| - SOC 2 Type II audit trail integration with automated Merkle root export     |
+---------------------------------------+---------------------------------------+
                                        |
                                        v
+-------------------------------------------------------------------------------+
| [PHASE 4+: ENTERPRISE DISTRIBUTED MESH (v2.0 - v3.0)] ───► EXPLORATORY        |
| - Multi-node acoustic beamforming array synchronization over IEEE 1588v2 PTP  |
| - Peer-to-peer telemetry mesh streaming over WireGuard/gRPC tunnels           |
| - On-edge TinyML acoustic event classification and neural trigger engine      |
+-------------------------------------------------------------------------------+
```

### 7.2 Feature & Capability Breakdown

* **Phase 1: Walking Skeleton & Core Determinism (v0.1.0 – v0.2.0) [COMPLETED]**
  * SPSC Lock-Free Circular Ring Buffer with 64-byte CPU cache-line isolation.
  * Direct Form II Transposed DC-blocking filter with analytical SNR $\ge 98\text{ dB}$.
  * POSIX Direct I/O (`O_DIRECT`) unbuffered write pipeline bypassing page-cache contention.
  * Dynamic physical sector geometry query (`ioctl(BLKSSZGET)`) for native 4Kn NVMe drives.
  * WebAssembly SIMD core running inside browser `AudioWorklet` with OPFS synchronous access handle persistence.
* **Phase 2: Multi-Edition Hardening & Expansion (v0.3.0 – v0.4.0) [ACTIVE: SPRINT 04]**
  * BWF `bext` chunk builder serializing EBU Tech 3285 headers with microsecond `TimeReference` stamps.
  * Automated 64-bit RF64 container header promotion (`ds64` table injection) on $> 4\text{ GB}$ boundaries.
  * 256-bit AVX2 and 128-bit ARM Neon SIMD filter vectorization with MXCSR FTZ/DAZ denormal protection.
  * Autonomous eBPF block write submission pacing daemon (`CAP_BPF`, `CAP_PERFMON`).
  * Continuous shift-left 24-hour Hardware-in-the-Loop (HIL) endurance test pipeline.
  * Prometheus OpenMetrics gauge exporter tracking NVMe queue depth and buffer occupancy.
* **Phase 3: Production Release (v1.0.0-GA) [TARGET: Q2 2027]**
  * Full deployment of all four production modalities: Headless CLI, PyQt6 GUI Station, Native Systemd Daemon, and Offline-First Web PWA.
  * Integrated MINLP optimization solver balancing recording duty cycles against local battery and flash budgets.
  * Production libopus variable-bitrate (VBR) perceptual logging engine with dynamic SILK/CELT mode-switching.
  * Automated cryptographic signing (Ed25519) and SHA-256 Merkle root export to immutable Syslog/CloudWatch streams.
* **Phase 4+: Distributed Mesh & Edge Intelligence (v2.0 – v3.0) [HORIZON: 2027–2028]**
  * Sub-$10\,\mu\text{s}$ multi-node phase-aligned array synchronization for beamforming over distributed sensor topologies.
  * Peer-to-peer telemetry mesh synchronization utilizing WireGuard overlays and gRPC binary streaming.
  * On-edge TinyML acoustic transient classification engine running quantized INT8 neural triggers.

### 7.3 Committed vs. Exploratory Backlog

| Work Item ID | Feature / Component Description | Target Milestone | Commitment Status | Technical Prerequisites |
| :--- | :--- | :--- | :--- | :--- |
| `S04-FEAT-003` | Automated BWF RF64 64-Bit Chunk Header Promotion | Phase 2 (v0.4.0) | **Committed** | PR #410 merge; `JUNK` chunk pre-allocation |
| `S04-FEAT-002` | ARM Neon 128-Bit SIMD Vectorization of DC Filter | Phase 2 (v0.4.0) | **Committed** | ARMv8 target toolchain; PR #407 verified |
| `S04-FEAT-001` | eBPF Submission Pacing Autonomous Self-Tuning | Phase 2 (v0.4.0) | **Committed** | Linux 6.1+ kernel; `CAP_BPF` permissions |
| `S04-SPIKE-001`| Variable Bitrate libopus SILK/CELT Mode-Switching | Phase 2 (v0.4.0) | **Committed** | libopus C bindings; PR #401 benchmark |
| `S04-TASK-004` | RF64 Multi-Gigabyte Boundary Synthetic Test Harness | Phase 2 (v0.4.0) | **Committed** | Sparse file allocation support on HIL runner |
| `S05-FEAT-001` | Mathematical MINLP Dynamic Coverage Solver | Phase 3 (v1.0.0) | **Committed** | Core state machine telemetry inputs |
| `S05-FEAT-002` | PyQt6 Real-Time OpenGL STFT Desktop Console | Phase 3 (v1.0.0) | **Committed** | Decoupled thread-safe display ring-buffer |
| `S05-SEC-001`  | Automated Hourly SHA-256 Merkle Root Syslog Export | Phase 3 (v1.0.0) | **Committed** | Merkle block ledger; RFC 5424 syslog client |
| `S06-STR-001`  | Zero-Copy Linux `io_uring` Asynchronous Block Driver | Phase 4 (v2.0.0) | *Exploratory* | Linux kernel 6.6+ `io_uring` setup |
| `S06-STR-002`  | Multi-Node Distributed Array Synchronization (PTP) | Phase 4 (v2.0.0) | *Exploratory* | IEEE 1588v2 hardware network interfaces |
| `S06-STR-003`  | On-Edge TinyML Acoustic Transient Classifier | Phase 4 (v3.0.0) | *Exploratory* | Quantized TFLite-Micro / ONNX-Runtime C++ |

---

## 8. Build, Verification & Quickstart Reference

### 8.1 Toolchain Prerequisites

* **C++ Compiler:** GCC 12+ or Clang 15+ supporting C++17.
* **Build System:** CMake 3.22+ and Ninja.
* **Libraries (Native):** `libasound2-dev` (Linux ALSA), `portaudio19-dev`, `libflac-dev`, `libopus-dev`.
* **Kernel Tracing (Optional):** Linux Kernel 5.15+ with `CONFIG_BPF=y`, `bcc-tools`, `libbpf-dev`.
* **Web Target:** Emscripten SDK 3.1.45+ with 128-bit SIMD enabled.

### 8.2 Building the Native Engine from Source

```bash
# Clone the repository and initialize submodules
git clone https://github.com/sonorix/eae-core.git
cd eae-core
git submodule update --init --recursive

# Configure the build with AVX2 and Direct I/O enabled
mkdir build && cd build
cmake -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DENABLE_SIMD_AVX2=ON \
  -DENABLE_POSIX_DIRECT_IO=ON \
  -DENABLE_PROMETHEUS_EXPORTER=ON ..

# Compile the static library and native CLI runner
ninja

# Execute the complete automated unit and regression test suite
ctest --output-on-failure
```

### 8.3 Executing a Calibrated Acquisition Session

```bash
# Verify physical storage sector alignment (must return 4096 for native 4Kn NVMe)
sudo blockdev --getpbsz /dev/nvme0n1

# Launch continuous calibrated recording with microsecond BWF timecode injection
sonorix record \
  --device "hw:0,0" \
  --rate 96000 \
  --channels 2 \
  --format bwf \
  --direct-io \
  --output /mnt/nvme0n1/telemetry_001.wav \
  --ptp-sync \
  --metrics-port 9102
```

### 8.4 Building the WebAssembly SIMD Core

```bash
# Navigate to web client module
cd src/adapters/web

# Compile C++ DSP core to WebAssembly SIMD using Emscripten
emcc dsp_wasm_bridge.cpp \
  -O3 \
  -msimd128 \
  -s WASM=1 \
  -s EXPORTED_RUNTIME_METHODS='["ccall","cwrap"]' \
  -s ALLOW_MEMORY_GROWTH=1 \
  -s USE_PTHREADS=0 \
  -o ../../../web-dist/sonorix_dsp_simd.js
```

---

*SonorixEae Engineering Specification & System Architecture Ledger*
*Document Reference: `019ae04c-7b1a-7110-8902-3f4a5b6c7d8e` | In-Development Build v0.4.0-dev.1*
