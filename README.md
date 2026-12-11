# DeepGuard

**A C++17 system monitoring service for Windows and Linux.** DeepGuard samples platform-specific system metrics, disk usage, and a configured-in-code TCP endpoint, then reports threshold alerts to the console, an encrypted log file, and native notifications.

![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C)
![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-blue)

---

## Performance Highlights and Benchmarks

The first table preserves figures reported in the previous README. They have no recorded build or measurement conditions and are not independently verified.

| Metric | Previously reported value |
|---|---:|
| Linux binary size | ~48 KB |
| Windows binary size | ~52 KB |
| Idle memory usage | <5 MB |
| CPU usage while monitoring | <0.1% |
| Log write speed | ~10,000 entries/sec |

### Latest Linux single-pass results

These are new measurements from this repository's current implementation. Each is a single run, not an average or a performance guarantee.

| Metric | Linux result |
|---|---:|
| Executable size | 88,264 bytes |
| Process resident memory | 6,904 kB |
| Process CPU during 60-second monitor sample | 0.0297% (0.017811 CPU seconds / 60.000 wall seconds) |
| Alert log throughput | 96,995 entries/sec (10,000 entries in 0.103098 seconds) |
| Alert log output | 970,000 bytes for 10,000 entries |

The measurements were taken on Linux 7.3.8-1-default x86_64 with 12 logical CPUs and 15 GiB RAM, using g++ 16.2.1 and OpenSSL 3.5.3. The executable was built without explicit optimization or debug flags. The CPU and memory sample used a one-second monitoring interval, high thresholds, and a temporary TCP listener on `127.0.0.1:3306`; no alerts were recorded. The Windows figures above remain previously reported and were not measured in this run.

### Benchmark methodology

#### Linux CPU and memory procedure

Build the executable from the repository root:

```bash
g++ -Iinclude -Wall -std=c++17 -pthread \
  src/main.cpp src/Monitor.cpp src/Config.cpp \
  -lcrypto -o deepguard
stat -c '%s bytes' ./deepguard
```

Set `MONITOR_KEY` and start the executable in one terminal. Enter a high workload threshold, a RAM threshold of `100`, a writable log path, and a one-second interval. Ensure the checked filesystem is below 90% use and a TCP listener accepts connections at `127.0.0.1:3306`; otherwise alert handling can affect the CPU measurement. A TCP listener only satisfies the reachability check; it does not represent a healthy database.

In a second terminal, wait two seconds after monitoring begins, then measure process CPU from the first nanosecond counter in `/proc/<pid>/schedstat` for 60 seconds. Read `VmRSS` and `VmHWM` from `/proc/<pid>/status` at the end of the sample:

```bash
pid=$(pgrep -n -x deepguard)
start_ns=$(awk '{print $1}' "/proc/$pid/schedstat")
sleep 60
end_ns=$(awk '{print $1}' "/proc/$pid/schedstat")
awk -v start="$start_ns" -v end="$end_ns" \
  'BEGIN { printf "CPU: %.4f%%\n", (end - start) / 60000000000 * 100 }'
grep -E '^(VmRSS|VmHWM):' "/proc/$pid/status"
```

The CPU percentage is scheduled CPU time divided by wall time. It can exceed 100% for a multithreaded process. Linux `VmRSS` and `VmHWM` values are reported in kB by procfs.

#### Windows CPU and memory procedure

Use a Windows build with a C++17 compiler and OpenSSL development files. The repository's CMake configuration does not link OpenSSL, so the following MinGW command requires OpenSSL headers and libraries to be available to the compiler:

```powershell
g++ -Iinclude -Wall -std=c++17 -pthread `
  src/main.cpp src/Monitor.cpp src/Config.cpp `
  -lcrypto -lws2_32 -o deepguard.exe
(Get-Item .\deepguard.exe).Length
```

Start DeepGuard in one terminal with a one-second interval, a high workload threshold, and a RAM threshold of `100`. Ensure the C: drive is below 90% use and `127.0.0.1:3306` accepts TCP connections. In a second PowerShell terminal, identify the process and sample it for 60 seconds:

```powershell
$processId = (Get-Process -Name deepguard | Select-Object -First 1).Id
$before = Get-Process -Id $processId
$timer = [System.Diagnostics.Stopwatch]::StartNew()
Start-Sleep -Seconds 60
$timer.Stop()
$after = Get-Process -Id $processId
$cpuPercent = 100 * ($after.CPU - $before.CPU) / $timer.Elapsed.TotalSeconds
[pscustomobject]@{
    CpuPercent = [math]::Round($cpuPercent, 4)
    WorkingSetBytes = $after.WorkingSet64
    PeakWorkingSetBytes = $after.PeakWorkingSet64
}
```

This uses process CPU time divided by elapsed wall time and reports the working set at the end of the interval. Windows CPU and memory results were not collected for this README update.

#### Log throughput procedure

The log measurement uses a temporary harness that calls the public `Monitor::log_alert()` method 10,000 times and times the loop with `std::chrono::steady_clock`. Use a new, empty log file for each run. The measurement includes encryption, file opening, and append writes; it does not force each record to durable storage.

Save this harness as `benchmark.cpp` in the repository root:

```cpp
#include "Monitor.h"
#include <chrono>
#include <iostream>
#include <string>

int main() {
    constexpr int entries = 10000;
    const auto run_id = std::chrono::steady_clock::now().time_since_epoch().count();
    const std::string log_path = "benchmark-" + std::to_string(run_id) + ".log";
    Monitor monitor(1.0f, 1.0f, log_path, "benchmark-only-key");
    const auto start = std::chrono::steady_clock::now();
    for (int i = 0; i < entries; ++i) {
        monitor.log_alert("DeepGuard benchmark entry " + std::to_string(i));
    }
    const auto stop = std::chrono::steady_clock::now();
    const double seconds = std::chrono::duration<double>(stop - start).count();
    std::cout << "entries=" << entries << " seconds=" << seconds
              << " entries_per_second=" << entries / seconds << '\n';
}
```

Compile and run on Linux:

```bash
g++ -Iinclude -std=c++17 -pthread benchmark.cpp src/Monitor.cpp \
  -lcrypto -o logbench
./logbench
```

Compile and run on Windows with MinGW and OpenSSL available:

```powershell
g++ -Iinclude -std=c++17 -pthread benchmark.cpp src/Monitor.cpp `
  -lcrypto -lws2_32 -o logbench.exe
.\logbench.exe
```

Run each measurement on an otherwise idle machine, record the OS, compiler, OpenSSL version, build flags, and endpoint setup, and repeat before making comparative claims. The current snapshot is one pass per measurement. The Windows procedure is documented but has not been executed or validated on Windows.

---

## Engineering Highlights

- C++17 implementation split between configuration, entry-point, and monitoring modules.
- Windows and Linux use different system APIs and expose different primary workload metrics.
- Threshold alerts are written as AES-256-CBC ciphertext encoded in hexadecimal.
- A mutex serializes access to the alert log.
- Alerts can be sent through Windows MessageBox or Linux `notify-send`.
- The repository includes CMake and Docker build definitions; both currently omit required OpenSSL build integration.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| C++17 | Monitoring service implementation |
| CMake | Build configuration and thread dependency |
| POSIX/Linux APIs | Linux load and memory files, disk statistics, and sockets |
| Windows APIs | Memory status, disk statistics, sockets, and MessageBox |
| OpenSSL Crypto | SHA-256, random IV generation, and AES-256-CBC |
| Docker / Alpine Linux | Container build definition; currently missing OpenSSL build dependencies |
| `notify-send` | Linux desktop notifications when installed |

---

## Table of Contents

- [DeepGuard](#deepguard)
- [Performance Highlights and Benchmarks](#performance-highlights-and-benchmarks)
  - [Latest Linux single-pass results](#latest-linux-single-pass-results)
  - [Benchmark methodology](#benchmark-methodology)
    - [Linux CPU and memory procedure](#linux-cpu-and-memory-procedure)
    - [Windows CPU and memory procedure](#windows-cpu-and-memory-procedure)
    - [Log throughput procedure](#log-throughput-procedure)
- [Engineering Highlights](#engineering-highlights)
- [Technology Stack](#technology-stack)
- [1. Overview](#1-overview)
- [2. Features](#2-features)
- [3. Architecture](#3-architecture)
- [4. Monitoring Flow](#4-monitoring-flow)
- [5. Project Structure](#5-project-structure)
- [6. Modules](#6-modules)
- [7. Configuration](#7-configuration)
- [8. Monitoring Capabilities](#8-monitoring-capabilities)
  - [System workload metrics](#system-workload-metrics)
  - [Memory usage](#memory-usage)
  - [Disk usage](#disk-usage)
  - [Database endpoint reachability](#database-endpoint-reachability)
- [9. Security and Logging](#9-security-and-logging)
- [10. Notifications](#10-notifications)
- [11. Testing](#11-testing)
- [12. Running Locally](#12-running-locally)
  - [Linux](#linux)
  - [Windows](#windows)
  - [Docker](#docker)
- [13. Engineering Decisions](#13-engineering-decisions)
- [14. Troubleshooting](#14-troubleshooting)
- [15. Future Improvements](#15-future-improvements)
- [16. License](#16-license)

---

<details>
<summary>1. Overview</summary>

## 1. Overview

DeepGuard is an interactive monitoring process. At startup it reads `MONITOR_KEY`, asks for metric thresholds, a log filename, and a polling interval, displays a one-time snapshot, and then repeats its checks at that interval.

The implementation targets Windows and Linux. Their workload readings are not equivalent: Windows reports physical memory use through `GlobalMemoryStatusEx()`, while Linux reads the one-minute CPU load average from `/proc/loadavg`. Linux also calculates RAM use from `/proc/meminfo`.

The service checks the `C:\` drive on Windows or `/` on Linux and attempts a TCP connection to `127.0.0.1:3306`. It has no database protocol, credentials, web interface, service manager, or remote endpoint configuration.

</details>

---

<details>
<summary>2. Features</summary>

## 2. Features

- Interactive thresholds, log path, and sampling interval.
- Windows physical-memory and disk-space readings.
- Linux CPU load average, RAM-use estimate, and disk-space readings.
- TCP reachability check for a hard-coded local database endpoint.
- Alert output to the console and an append-only encrypted log.
- Platform-native notifications for Windows and Linux desktop environments.
- Mutex-protected log writes.
- CMake and Docker build definitions, with OpenSSL integration gaps described below.

</details>

---

<details>
<summary>3. Architecture</summary>

## 3. Architecture

```mermaid
flowchart TD
    User[User] --> Main[main.cpp]
    Main --> Config[Read MONITOR_KEY]
    Main --> Inputs[Interactive thresholds and log settings]
    Inputs --> Monitor[Monitor]

    subgraph Monitor cycle
        Monitor --> System[Platform system metrics]
        Monitor --> Disk[Platform disk API]
        Monitor --> Database[TCP connect to 127.0.0.1:3306]
        System --> Evaluate[Compare with thresholds]
        Disk --> Evaluate
        Database --> Evaluate
    end

    Evaluate --> Console[Console status or alert]
    Evaluate --> Log[AES-256-CBC log writer]
    Evaluate --> Notification[Platform notification]
    Log --> File[Append-only log file]
    Notification --> Native[MessageBox or notify-send]
```

`main.cpp` handles configuration prompts and the initial snapshot. `Monitor` performs subsequent checks, evaluates alert conditions, and sends output to the console, log, and notification mechanisms.

</details>

---

<details>
<summary>4. Monitoring Flow</summary>

## 4. Monitoring Flow

1. Read `MONITOR_KEY`; stop with an error if it is missing or empty.
2. Prompt for the primary workload threshold, RAM threshold, log filename, and interval.
3. Read and print initial workload, RAM, disk, and TCP endpoint status.
4. Enter an indefinite monitoring loop:
   - Read platform metrics and disk usage.
   - Attempt a TCP connection to `127.0.0.1:3306`.
   - Compare workload and RAM readings to their configured thresholds, disk use to 90%, and endpoint reachability to success.
   - If any condition is abnormal, write one alert record and send a notification; otherwise print a status line.
   - Sleep for the configured interval.

The loop has no explicit graceful-shutdown handler. Stop the process from its terminal with Ctrl+C.

</details>

---

<details>
<summary>5. Project Structure</summary>

## 5. Project Structure

```text
Health-Monitoring-Service/
|-- src/
|   |-- Config.cpp       # Reads MONITOR_KEY
|   |-- main.cpp         # Prompts, initial snapshot, and monitor startup
|   `-- Monitor.cpp      # Metrics, checks, logging, and notifications
|-- include/
|   |-- Config.h         # Configuration declaration
|   `-- Monitor.h        # Monitor interface and shared types
|-- CMakeLists.txt       # C++17 target and thread linkage
|-- Dockerfile           # Alpine multi-stage build definition
|-- .gitignore
`-- README.md
```

There are no test directories, benchmark sources, or standalone license file in the repository.

</details>

---

<details>
<summary>6. Modules</summary>

## 6. Modules

| Module | Responsibility |
|---|---|
| `src/main.cpp` | Reads configuration, prints initial readings, and starts the infinite monitoring cycle |
| `src/Config.cpp` | Retrieves `MONITOR_KEY` from the process environment |
| `src/Monitor.cpp` | Reads metrics, performs disk and TCP checks, evaluates thresholds, writes alerts, and sends notifications |
| `include/Monitor.h` | Declares the `Monitor` interface, `DiskStatus`, and `NotificationLevel` |
| `CMakeLists.txt` | Defines the C++17 executable, includes project headers, and links threads; it does not link OpenSSL |
| `Dockerfile` | Compiles a binary in an Alpine builder image and copies it into an Alpine runtime image; OpenSSL dependencies are not installed or linked |

</details>

---

<details>
<summary>7. Configuration</summary>

## 7. Configuration

### Environment variable

| Variable | Required | Purpose |
|---|---|---|
| `MONITOR_KEY` | Yes | Secret input used to derive the log-encryption key |

Linux:

```bash
export MONITOR_KEY="replace-with-a-secret"
```

Windows PowerShell:

```powershell
$env:MONITOR_KEY = "replace-with-a-secret"
```

### Interactive settings

| Prompt | Accepted input | Interpretation |
|---|---|---|
| Workload threshold | Non-negative number | Windows memory-use percentage; Linux one-minute CPU load average |
| RAM threshold | Number from 0 to 100 | RAM-use percentage on Linux; the Windows RAM reading duplicates its workload reading |
| Log filename | One whitespace-delimited value | Destination file opened relative to the process working directory unless an absolute path is entered |
| Check interval | Positive integer | Seconds between monitoring iterations |

The database address and port, disk path, and disk alert threshold are fixed in the implementation. They cannot be set with environment variables or prompts.

</details>

---

<details>
<summary>8. Monitoring Capabilities</summary>

## 8. Monitoring Capabilities

### System workload metrics

#### Windows

`GlobalMemoryStatusEx()` reports physical memory use as a percentage. The primary threshold is labelled as the workload threshold in the program, but it is a memory threshold on Windows.

#### Linux

DeepGuard reads the first value in `/proc/loadavg`, the one-minute CPU load average. This is a load average, not a CPU utilization percentage; its interpretation depends on system capacity.

### Memory usage

Windows uses the same physical-memory percentage for both the workload and RAM readings. Linux reads `MemTotal`, `MemFree`, `Buffers`, and `Cached` from `/proc/meminfo`, then estimates use as `total - free - buffers - cached`. This is not a `MemAvailable`-based estimate.

### Disk usage

| Platform | API | Path checked |
|---|---|---|
| Windows | `GetDiskFreeSpaceExA()` | `C:\` |
| Linux | `statvfs()` | `/` |

An alert is triggered when reported usage is greater than 90%. The notification severity becomes critical above 95%.

### Database endpoint reachability

The code attempts a TCP connection to `127.0.0.1:3306`, the conventional MySQL port. The check has no protocol handshake or authentication, so a successful TCP connection establishes only that the endpoint accepted a connection; it does not establish database health. PostgreSQL is not configured by this implementation.

</details>

---

<details>
<summary>9. Security and Logging</summary>

## 9. Security and Logging

The current implementation does not use the XOR transform described in older README text. It derives a 256-bit key by applying SHA-256 directly to `MONITOR_KEY`, generates a random 16-byte IV, encrypts the alert with OpenSSL AES-256-CBC, prepends the IV, and writes the result as hexadecimal followed by a newline.

AES-CBC does not authenticate ciphertext. The SHA-256 derivation is not a password-based key derivation function, and the log format does not provide an integrity check. This should not be treated as a security guarantee or as protection for high-sensitivity data.

The file is opened in append/binary mode. A mutex serializes writes through the `Monitor` instance. The implementation does not set restrictive file permissions, rotate logs, or report a failed log-file open to the user. Protect the file and environment variable using operating-system controls appropriate to the deployment.

</details>

---

<details>
<summary>10. Notifications</summary>

## 10. Notifications

| Platform | Mechanism | Requirements and behavior |
|---|---|---|
| Windows | `MessageBoxA()` | Displays an interactive dialog from a detached thread; dismiss it to close the dialog |
| Linux | `notify-send` | Requires `notify-send` and a compatible desktop notification session |

Install the Linux notification command on Debian or Ubuntu with:

```bash
sudo apt-get update
sudo apt-get install libnotify-bin
```

Notifications are attempted for every monitoring cycle with at least one alert condition. A failed or unavailable desktop notification service does not stop monitoring.

</details>

---

<details>
<summary>11. Testing</summary>

## 11. Testing

No automated test suite or benchmark target/source file is included. The methodology and temporary log-throughput harness are documented above, but results are not generated automatically by the project.

A basic manual smoke check is to build the Linux executable using the command in [Running Locally](#12-running-locally), set `MONITOR_KEY`, use a low workload threshold, and verify console output and a writable log path. This is a manual check, not automated test coverage.

</details>

---

<details>
<summary>12. Running Locally</summary>

## 12. Running Locally

### Prerequisites

- C++17 compiler and GNU Make or an equivalent build tool.
- OpenSSL development headers and `libcrypto` for logging encryption.
- For CMake builds, CMake 3.10 or later and a supported threads implementation.
- For Linux desktop notifications, optional `notify-send` and an active desktop notification service.

Clone the repository:

```bash
git clone https://github.com/deepesh-kumar-pandey/Health-Monitoring-Service.git
cd Health-Monitoring-Service
```

### Linux

The following direct compilation command includes the OpenSSL library required by `src/Monitor.cpp`:

```bash
g++ -Iinclude -Wall -std=c++17 -pthread \
  src/main.cpp src/Monitor.cpp src/Config.cpp \
  -lcrypto -o deepguard

export MONITOR_KEY="replace-with-a-secret"
./deepguard
```

This command was compiled successfully in the current Linux environment.

### Windows

The source contains Windows-specific branches and CMake links Winsock (`ws2_32`). A Windows build also requires an OpenSSL development installation. The checked-in CMake configuration does not discover or link OpenSSL, so its build is incomplete as supplied; no Windows build was verified.

### Docker

The repository includes a Dockerfile, but it does not install OpenSSL development files in the builder image or link `libcrypto`. As supplied, it does not provide a verified working container build. The intended command shape is:

```bash
docker build -t deepguard .
docker run --rm -it -e MONITOR_KEY="replace-with-a-secret" deepguard
```

These commands require correcting the Dockerfile's OpenSSL build and runtime dependencies first.

### CMake

The CMake configuration step is:

```bash
cmake -S . -B build
cmake --build build
```

Configuration succeeds, but the build currently fails at link time because `CMakeLists.txt` does not find or link OpenSSL Crypto. The source's OpenSSL calls (including `SHA256`, `RAND_bytes`, and EVP functions) remain unresolved. The direct Linux command above is the verified build path in this environment.

</details>

---

<details>
<summary>13. Engineering Decisions</summary>

## 13. Engineering Decisions

The following describes implementation choices visible in the source and build files; it does not imply that the choices were benchmarked or that their original rationale is known.

| Implementation choice | Trade-off or limitation |
|---|---|
| Platform-specific system APIs | Windows uses `GlobalMemoryStatusEx()` and `GetDiskFreeSpaceExA()`; Linux reads procfs and uses `statvfs()`. This keeps the implementation native but does not provide equivalent workload metrics across operating systems. |
| Different primary workload metrics | Windows uses RAM percentage; Linux uses one-minute CPU load average. These units and meanings differ, so thresholds are not portable between platforms. |
| Separate Linux RAM reading | `/proc/meminfo` is used for RAM percentage, while Windows reuses its memory reading. The Linux estimate uses free, buffers, and cached values rather than `MemAvailable`. |
| Platform-specific disk paths | Monitoring is fixed to `C:\` on Windows and `/` on Linux. Other drives or mount points are not configurable. |
| TCP database check | A socket connect is simpler than a database client, but it verifies endpoint reachability only. Host and port are hard-coded, with no protocol, authentication, or explicit connection timeout. |
| Mutex-protected logging | A `std::lock_guard` protects appends against concurrent writes through the monitor. It does not provide inter-process locking or log rotation. |
| Runtime and environment configuration | `MONITOR_KEY` is read from the process environment; thresholds, filename, and interval are prompted interactively. This avoids embedding the key in source but is not suitable for unattended operation without an input mechanism. |
| Native notifications | MessageBox and `notify-send` avoid a separate notification service dependency, but require a user session and have platform-specific behavior. |
| CMake configuration | CMake sets C++17, locates threads, and links Winsock on Windows. It does not declare the OpenSSL dependency needed by the source, which currently prevents a successful CMake link. |
| Docker configuration | The Dockerfile uses Alpine multi-stage images, but lacks OpenSSL build and runtime dependencies and does not link `libcrypto`; the image build is incomplete as checked in. |

</details>

---

<details>
<summary>14. Troubleshooting</summary>

## 14. Troubleshooting

### `MONITOR_KEY` is missing

Set the environment variable in the same shell that starts DeepGuard:

```bash
export MONITOR_KEY="replace-with-a-secret"
```

In PowerShell:

```powershell
$env:MONITOR_KEY = "replace-with-a-secret"
```

### Undefined references to OpenSSL functions

Install the OpenSSL development package and link `libcrypto`. For a direct Linux build, use the `g++` command in [Running Locally](#12-running-locally). CMake and the Dockerfile do not currently configure this dependency.

### Linux notification does not appear

Check that `notify-send` is installed and that the process has access to a desktop notification session. A headless container generally has no desktop notification service.

### Database is always reported as unreachable

The service checks only `127.0.0.1:3306`. Confirm that a process is listening at that address and port. A reachable TCP port does not verify that MySQL accepts queries or is healthy.

### Log file is absent or not updated

Check that the configured path is writable by the current process. The program does not report log-open or write failures.

</details>

---

<details>
<summary>15. Future Improvements</summary>

## 15. Future Improvements

These are not implemented features:

- Add OpenSSL discovery and `libcrypto` linkage to CMake and Docker builds.
- Add automated tests for metric parsing, thresholds, logging, and notification behavior.
- Make database address, port, disk paths, and thresholds configurable without interactive prompts.
- Add database-protocol checks and bounded connection timeouts.
- Use a password-based key derivation function and authenticated encryption for log records.
- Report logging and notification failures explicitly.
- Add log rotation and permission handling.
- Define comparable metric semantics across supported platforms.
- Add reproducible benchmark programs and methodology before publishing performance claims.

</details>

---

## 16. License

The previous README declared the project to be licensed under the MIT License. No standalone `LICENSE` file is present in this repository, so the intended license should be confirmed and recorded in a license file.
