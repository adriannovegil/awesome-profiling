# Awesome Profiling [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Performance profiling is the practice of measuring where software spends time and resources, from CPU and memory to I/O and GPU work. This list collects profilers, tracing tools, formats, benchmarks and learning resources for analyzing performance across systems, languages and runtimes.

## Contents

- [1. System & OS Profiling](#1-system--os-profiling)
- [2. Continuous Profiling](#2-continuous-profiling)
- [3. Standards & Specifications](#3-standards--specifications)
- [4. eBPF & Tracing](#4-ebpf--tracing)
- [5. Visualization & Flame Graphs](#5-visualization--flame-graphs)
- [6. Language & Runtime Profilers](#6-language--runtime-profilers)
- [7. GPU & Accelerator Profiling](#7-gpu--accelerator-profiling)
- [8. Database Profiling](#8-database-profiling)
- [9. Security](#9-security)
- [10. Benchmarks & Load Testing](#10-benchmarks--load-testing)
- [11. Examples, Tutorials & Sandboxes](#11-examples-tutorials--sandboxes)
- [12. Documentation](#12-documentation)
- [13. License](#13-license)
- [14. Contributing](#14-contributing)

## 1. System & OS Profiling

Tools and utilities for inspecting system resource usage and performance.

- [Bytehound](https://github.com/koute/bytehound) - A memory profiler for Linux.
- [Hotspot](https://github.com/KDAB/hotspot) - Linux perf GUI for performance analysis.
- [LIKWID](https://github.com/RRZE-HPC/likwid) - Toolsuite of command line applications and a library for performance oriented programmer.
- [Process Hacker](https://github.com/processhacker/processhacker) - A free, powerful, multi-purpose tool that helps you monitor system resources, debug software and detect malware.
- [cpuUsage](https://github.com/d99kris/cpuusage) - Instrumentation CPU profiler for Linux and macOS applications.
- [ctop](https://github.com/bcicen/ctop) - Top-like interface for container metrics.
- [htop](https://support.cloudways.com/system-monitoring-using-htop-command/) - Command line utility that allows you to interactively monitor your system's vital resources or server's processes in real time.
- [top](https://www.booleanworld.com/guide-linux-top-command/) - Allows users to monitor processes and system resource usage on Linux. It is one of the most useful tools in a sysadmin's toolbox, and it comes pre-installed on every distribution.
- [perf](https://perfwiki.github.io/) - Linux kernel performance analysis tool with hardware counters, tracepoints, and sampling.
- [Perfetto](https://perfetto.dev/) - System-wide tracing and profiling toolkit from Google for Android, Chrome, and general system analysis.

## 2. Continuous Profiling

Platforms and agents for collecting and querying profiles continuously in production.

- [Parca](https://github.com/parca-dev/parca) - Continuous profiling for analysis of CPU, memory usage over time, and down to the line number. Saving infrastructure cost, improving performance, and increasing reliability.
- [Polar Signals](https://www.polarsignals.com/) - Continuous profiler that collects, stores and makes profiles available to be queried over time.
- [Pyroscope](https://github.com/grafana/pyroscope) - Open source continuous profiling platform.
- [conprof](https://github.com/conprof/conprof) - Collects, stores and makes profiles available to be queried over time.

## 3. Standards & Specifications

Specifications, formats and conventions for portable profiling data and interchange.

- [pprof profile.proto](https://github.com/google/pprof/blob/main/proto/profile.proto) - Protocol buffer format for pprof profiles.
- [Java Flight Recorder (JFR)](https://openjdk.org/jeps/328) - JEP 328: Java Flight Recorder event recording and profiling framework.
- [perf_event_open](https://man7.org/linux/man-pages/man2/perf_event_open.2.html) - Linux syscall interface for performance monitoring.
- [Perfetto trace format](https://perfetto.dev/docs/) - Perfetto tracing and profiling documentation and file formats.
- [FlameGraph folded stacks](https://github.com/brendangregg/FlameGraph) - Folded-stack text format and scripts for flame graph generation.

## 4. eBPF & Tracing

eBPF-based tracers, agents and auto-instrumentation for observing runtime behavior.

- [bpftrace](https://github.com/bpftrace/bpftrace) - High-level tracing language for Linux eBPF with dynamic kernel and user-space tracing.
- [bcc (BPF Compiler Collection)](https://github.com/iovisor/bcc) - Toolkit for creating eBPF-based tracing programs with dozens of ready-to-use tools.
- [Pixie](https://github.com/pixie-io/pixie) - eBPF-based Kubernetes observability capturing requests, metrics, and traces without manual instrumentation (CNCF sandbox).
- [Odigos](https://odigos.io/) - Zero-code OpenTelemetry auto-instrumentation for Kubernetes generating distributed traces across Java, Python, .NET, Node.js, and Go.
- [OpenTelemetry eBPF Instrumentation](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation) - eBPF-based zero-code auto-instrumentation generating RED metrics and distributed traces, donated to OpenTelemetry by Grafana Labs (formerly Beyla).

## 5. Visualization & Flame Graphs

Viewers and tools for exploring profiles and flame graphs.

- [Diago](https://github.com/remeh/diago) - Visualization tool for profiles and heap snapshots generated with `pprof`.
- [Flame Graph](https://www.brendangregg.com/flamegraphs.html) - Visualization of profiled software, allowing the most frequent code-paths to be identified quickly and accurately.
- [FlameScope](https://github.com/Netflix/flamescope) - Visualization tool for exploring different time ranges as flame graphs.
- [gprof2dot](https://github.com/jrfonseca/gprof2dot) - Python script to convert the output from many profilers into a [dot graph](http://www.graphviz.org/doc/info/lang.html).
- [speedscope](https://github.com/jlfwong/speedscope) - Web-based interactive flamegraph viewer for CPU profiles.

## 6. Language & Runtime Profilers

Profilers and diagnostic tools for applications, organized by language and runtime.

### Native / C / C++

- [Valgrind](https://valgrind.org/) - Instrumentation framework for memory debugging, leak detection and profiling with Callgrind.
- [heaptrack](https://github.com/KDE/heaptrack) - Heap profiler for Linux applications.
- [gperftools](https://github.com/gperftools/gperftools) - Collection of performance tools including TCMalloc and CPU/heap profilers.

### Rust

- [samply](https://github.com/mstange/samply) - Sampling profiler and Firefox Profiler backend for native code.
- [cargo-flamegraph](https://github.com/flamegraph-rs/flamegraph) - Easy flame graph generation for Rust and other compiled programs.
- [puffin](https://github.com/EmbarkStudios/puffin) - In-process profiling library for Rust applications.

### Go

- [SlowJam](https://github.com/google/slowjam) - Two-part tool for analyzing function latency within Go programs.
- [echo-pprof](https://github.com/sevennt/echo-pprof) - A wrapper for golang web framework echo to use `net/http/pprof` easily.
- [fgprof](https://github.com/felixge/fgprof) - The Full Go Profiler.
- [pprof](https://github.com/google/pprof) - Profile visualization and analysis tool for the profile.proto format, standard across the Go ecosystem.

### Java / JVM

- [Arthas](https://github.com/alibaba/arthas) - Java Diagnostic tool open sourced by Alibaba.
- [Arthas MVEL](https://github.com/XhinLiang/arthas-mvel) - Arthas-MVEL use MVEL as first-class command parser and support all of the features of Arthas.
- [Bistoury](https://github.com/qunarcorp/bistoury) - Qunar's Java application production problem diagnosis tool, providing a one-stop problem diagnosis solution.
- [BitDive](https://bitdive.io) - Runtime profiler for Java/Kotlin with distributed tracing, method-level latency measurement, and service maps.
- [Java-debug-tool](https://github.com/pandening/Java-debug-tool) - Dynamic debugging tool. it provides some debugging commands to debug your code in runtime.
- [async-profiler](https://github.com/async-profiler/async-profiler) - Low-overhead JVM sampling profiler capturing CPU, allocation, and lock contention profiles.
- [JDK Mission Control](https://github.com/openjdk/jmc) - Production-time JVM profiling and diagnostics suite for visualizing JDK Flight Recorder data.

### .NET

- [dotnet-trace](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-trace) - Cross-platform CLI for collecting .NET traces and profiles.
- [dotnet-counters](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-counters) - Performance monitoring tool for observing .NET counters.
- [PerfView](https://github.com/microsoft/perfview) - Performance analysis tool for ETW events and .NET traces.

### Python

- [Scalene](https://github.com/plasma-umass/scalene) - A high-performance CPU, GPU and memory profiler for Python.
- [py-spy](https://github.com/benfred/py-spy) - Sampling profiler for Python that attaches to running processes without code changes or restarts.
- [memray](https://github.com/bloomberg/memray) - Memory profiler for Python that tracks allocations in native extensions and Python code.
- [pyinstrument](https://github.com/joerick/pyinstrument) - Statistical call-stack profiler for Python.
- [Austin](https://github.com/P403n1x87/austin) - Frame stack sampler for CPython with flame graph output.

### JavaScript & Node.js

- [JS-Profiler](https://github.com/haensl/js-profiler) - JavaScript profiling tool and library of profiling modules and benchmarks.
- [apiprofiler](https://github.com/jul6art/apiprofiler) - Per-request profiler for Node.js (Express, Fastify, NestJS, Hono) that records each request's SQL queries, outgoing HTTP calls and timeline through OpenTelemetry instrumentations, without wrapping database clients; flags N+1 queries and keeps profiles on the developer's machine.
- [flamebearer](https://github.com/mapbox/flamebearer) - Flame graph tool for Node and V8.
- [0x](https://github.com/davidmarkclements/0x) - Flame graph profiler for Node.js.
- [clinic](https://github.com/clinicjs/node-clinic) - Suite of tools for diagnosing Node.js performance issues.

### Ruby

- [rbspy](https://github.com/rbspy/rbspy) - Sampling profiler for Ruby processes.
- [stackprof](https://github.com/tmm1/stackprof) - Sampling call-stack profiler for Ruby.

### PHP

- [XHProf](https://github.com/longxinH/xhprof) - Hierarchical profiler for PHP.
- [Xdebug](https://xdebug.org/) - PHP extension with a built-in profiler and debugger.
- [Blackfire](https://www.blackfire.io/) - Commercial PHP performance profiling and monitoring platform.

## 7. GPU & Accelerator Profiling

Profiling tools for GPU workloads and accelerator applications.

- [Nsight Systems](https://developer.nvidia.com/nsight-systems) - System-wide performance analysis tool for NVIDIA GPUs and heterogeneous applications.
- [Nsight Compute](https://developer.nvidia.com/nsight-compute) - Kernel-level profiler for NVIDIA CUDA applications.

## 8. Database Profiling

Tools for profiling and analyzing database performance, queries and configuration.

- [Insecticide](https://github.com/city-mobil/insecticide) - Tool suite for Redis configuration profiling.
- [soda-sql](https://github.com/sodadata/soda-sql) - Data testing, monitoring, and profiling for SQL-accessible data.
- [pt-query-digest](https://docs.percona.com/percona-toolkit/pt-query-digest.html) - Tool for analyzing MySQL query logs and slow query logs.
- [pgBadger](https://github.com/darold/pgbadger) - PostgreSQL log analyzer producing detailed performance reports.
- [pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html) - PostgreSQL extension for tracking SQL statement execution statistics.

## 9. Security

Tools and resources for security-focused profiling and runtime analysis.


## 10. Benchmarks & Load Testing

Benchmarking and load-generation tools for measuring system and application performance.

- [fio](https://github.com/axboe/fio) - Reference I/O benchmarking tool with configurable workloads and multiple engines (libaio, io_uring).
- [iperf3](https://github.com/esnet/iperf) - Network bandwidth measurement tool for TCP/UDP throughput testing.
- [Phoronix Test Suite](https://github.com/phoronix-test-suite/phoronix-test-suite) - Comprehensive benchmarking platform with 500+ test profiles and result comparison.
- [sysbench](https://github.com/akopytov/sysbench) - Scriptable multi-threaded benchmark tool for OLTP, CPU, memory, and I/O tests.
- [hyperfine](https://github.com/sharkdp/hyperfine) - Command-line benchmarking tool with statistical analysis.
- [wrk](https://github.com/wg/wrk) - Modern HTTP benchmarking tool.
- [JMH](https://github.com/openjdk/jmh) - Java harness for building, running and analyzing benchmarks.
- [BenchmarkDotNet](https://github.com/dotnet/BenchmarkDotNet) - Benchmarking framework for .NET.

## 11. Examples, Tutorials & Sandboxes

Examples, tutorials and sandbox environments for practicing profiling.

- [JDK Mission Control tutorial](https://github.com/thegreystone/jmc-tutorial) - Tutorial for using JDK Mission Control and JFR for profiling.

## 12. Documentation

Books, papers, articles and talks for learning about profiling and performance analysis.

### Books

- [Systems Performance, 2nd Edition](https://www.brendangregg.com/systems-performance-2nd-edition-book.html) - Brendan Gregg's guide to systems performance analysis and tuning.
- [BPF Performance Tools](https://www.brendangregg.com/bpf-performance-tools-book.html) - Brendan Gregg's guide to BPF-based performance analysis and tracing.

### Papers

- [Google-Wide Profiling: A Continuous Profiling Infrastructure for Data Centers](https://research.google/pubs/google-wide-profiling-a-continuous-profiling-infrastructure-for-data-centers/) - Paper on continuous profiling infrastructure across Google data centers.

### Articles

- [The Flame Graph](https://queue.acm.org/detail.cfm?id=2927301) - ACM Queue article by Brendan Gregg on visualizing profiler output as flame graphs.
- [Why 120 Hz Scrolling Still Stuttered (and Text Blurred) When Building a Mac-to-Mac Remote Desktop](https://dev.to/pin_pong/why-120-hz-scrolling-still-stuttered-and-text-blurred-when-building-a-mac-to-mac-remote-desktop-ig6) - Profiling macOS AppKit scroll-event timestamps against handler arrival latency (with MIT Swift package [ScrollCadence](https://github.com/coderpan/ScrollCadence)).

### Talks & Videos

## 13. License

This work is released under the CC0 1.0 Universal license.

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0)

## 14. Contributing

Contributions welcome! Read the [contribution guidelines](contributing.md) first.

Thank you!
