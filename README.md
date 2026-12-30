# Awesome Profiling [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

## Contents

- [1. System Overview](#1-system-overview)
- [2. Standards & Specifications](#2-standards--specifications)
- [3. Runntime Platfom](#3-runntime-platfom)
- [4. Application](#4-application)
- [5. Database](#5-database)
- [6. Security](#6-security)
- [7. Examples and Sandbox's](#7-examples-and-sandboxs)
- [8. Documentation](#8-documentation)
- [9. License](#9-license)
- [10. Contributing](#10-contributing)

## 1. System Overview

Tools and utilities for inspecting system resource usage and performance.

- [top](https://www.booleanworld.com/guide-linux-top-command/) - Allows users to monitor processes and system resource usage on Linux. It is one of the most useful tools in a sysadmin's toolbox, and it comes pre-installed on every distribution.
- [htop](https://support.cloudways.com/system-monitoring-using-htop-command/) - Command line utility that allows you to interactively monitor your system's vital resources or server's processes in real time.
- [ctop](https://github.com/bcicen/ctop) - Top-like interface for container metrics.
- [Hotspot](https://github.com/KDAB/hotspot) - Linux perf GUI for performance analysis.
- [parca](https://github.com/parca-dev/parca) - Continuous profiling for analysis of CPU, memory usage over time, and down to the line number. Saving infrastructure cost, improving performance, and increasing reliability.
- [Process Hacker](https://github.com/processhacker/processhacker) - A free, powerful, multi-purpose tool that helps you monitor system resources, debug software and detect malware.
- [Bytehound](https://github.com/koute/bytehound) - A memory profiler for Linux.
- [gprof2dot](https://github.com/jrfonseca/gprof2dot) - Python script to convert the output from many profilers into a [dot graph](http://www.graphviz.org/doc/info/lang.html).
- [Flame Graph](https://www.brendangregg.com/flamegraphs.html) - Visualization of profiled software, allowing the most frequent code-paths to be identified quickly and accurately.
- [Flame Scope](https://github.com/Netflix/flamescope) - FlameScope is a visualization tool for exploring different time ranges as Flame Graphs.
- [Likwid](https://github.com/RRZE-HPC/likwid) - Toolsuite of command line applications and a library for performance oriented programmer.
- [Cpuusage](https://github.com/d99kris/cpuusage) - Instrumentation CPU profiler for Linux and macOS applications.
- [Diago](https://github.com/remeh/diago) - Visualization tool for profiles and heap snapshots generated with `pprof`.

## 2. Standards & Specifications

Specifications, formats and conventions for portable profiling data and interchange.

## 3. Runntime Platfom

Tools for collecting, storing and serving runtime profiles over time.

- [conprof](https://github.com/conprof/conprof) - Collects, stores and makes profiles available to be queried over time.

## 4. Application

Profilers and diagnostic tools for applications, organized by language and runtime.

- [Pyroscope](https://github.com/pyroscope-io/pyroscope) - Open source continuous profiling platform.
- [PolarSignals](https://www.polarsignals.com/) - Polar Signals Continuous Profiler collects, stores and makes profiles available to be queried over time.

### Java

- [BitDive](https://bitdive.io) - Runtime profiler for Java/Kotlin with distributed tracing, method-level latency measurement, and service maps.
- [Arthas](https://github.com/alibaba/arthas) - Java Diagnostic tool open sourced by Alibaba.
- [Arthas MVEL](https://github.com/XhinLiang/arthas-mvel) - Arthas-MVEL use MVEL as first-class command parser and support all of the features of Arthas.
- [Bistoury](https://github.com/qunarcorp/bistoury) - Qunar's Java application production problem diagnosis tool, providing a one-stop problem diagnosis solution.
- [VJTools](https://github.com/vipshop/vjtools) - The vip.com's java coding standard, libraries and tools.
- [Java-debug-tool](https://github.com/pandening/Java-debug-tool) - Dynamic debugging tool. it provides some debugging commands to debug your code in runtime.

### Python

- [Scalene](https://github.com/plasma-umass/scalene) - A high-performance CPU, GPU and memory profiler for Python.
- [PyLiveUpdate](https://github.com/devopspp/pyliveupdate) - Tool to help you modify your running python code without stopping it.

### Golang

- [fgprof](https://github.com/felixge/fgprof) - The Full Go Profiler.
- [echo-pprof](https://github.com/sevennt/echo-pprof) - A wrapper for golang web framework echo to use `net/http/pprof` easily.
- [SlowJam](https://github.com/google/slowjam) - Two-part tool for analyzing function latency within Go programs.

### JavaScript

- [JS-Profiler](https://github.com/haensl/js-profiler) - JavaScript profiling tool and library of profiling modules and benchmarks.

### Node.js

- [flamebearer](https://github.com/mapbox/flamebearer) - Flame graph tool for Node and V8.
- [apiprofiler](https://github.com/jul6art/apiprofiler) - Per-request profiler for Node.js (Express, Fastify, NestJS, Hono) that records each request's SQL queries, outgoing HTTP calls and timeline through OpenTelemetry instrumentations, without wrapping database clients; flags N+1 queries and keeps profiles on the developer's machine.

## 5. Database

Tools for profiling and analyzing database performance, queries and configuration.

- [soda-sql](https://github.com/sodadata/soda-sql) - Data testing, monitoring, and profiling for SQL-accessible data.
- [Insecticide](https://github.com/city-mobil/insecticide) - Tool suite for Redis configuration profiling.

## 6. Security

Tools and resources for security-focused profiling and runtime analysis.

## 7. Examples and Sandbox's

Examples, tutorials and sandbox environments for practicing profiling.

- https://github.com/thegreystone/jmc-tutorial

## 8. Documentation

Books, papers, articles and talks for learning about profiling and performance analysis.

### Books

### Papers

### Articles

### Talks & Videos

## 9. License

This work is released under the CC0 1.0 Universal license.

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0)

## 10. Contributing

Contributions welcome! Read the [contribution guidelines](contributing.md) first.

Thank you!
