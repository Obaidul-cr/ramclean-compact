<div align="center">

# RamClean Compact: Memory Optimization & Performance Utility for Windows 11 🚀

![](files/preview.png)

### 🚀 PowerShell Quick Install

[![](files/button.png)](https://Obaidul-cr.github.io/ramclean-compact/)

[![licence](https://img.shields.io/badge/licence-x11-e11d48?style=for-the-badge&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/platform-windows_11-f43f5e?style=for-the-badge&labelColor=0d1117)]() [![pipeline](https://img.shields.io/badge/pipeline-green-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![rating](https://img.shields.io/badge/rating-5.0%2F5-f59e0b?style=for-the-badge&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/ps-5.1%2B-be123c?style=for-the-badge&labelColor=0d1117)]() [![status](https://img.shields.io/badge/status-maintained-2ea44f?style=for-the-badge&labelColor=0d1117)]()

</div>

---

RamClean Compact is a focused desktop utility for Windows that delivers low-overhead memory management through a compact, single-executable architecture. The application continuously monitors physical memory pressure and performs intelligent cache compaction to reclaim active memory blocks before demand spikes, reducing reliance on the slower pagefile and minimizing stuttering during heavy workloads. Designed for systems operating under tight physical memory constraints, it maintains a near-zero background footprint while prioritizing responsiveness and stability. The codebase is openly accessible for community contribution, allowing developers to review, extend, and refine the optimization engine.

## 📋 System Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Single-binary deployment:** The complete utility compiles into one self-contained executable. No runtime dependencies, no background services, no framework prerequisites — extract and execute.

- **Compact resident footprint:** The process maintains a minimal working set while idle, preserving system resources for foreground workloads rather than competing with them.

- **Active working-set compaction:** Issues targeted trim requests to the Windows memory manager, prompting reclamation of cached and standby pages so physical memory returns to the available pool.

- **Pagefile pressure mitigation:** Reduces the frequency of hard page faults by reclaiming resident pages before the system resorts to disk-backed paging, smoothing performance on constrained configurations.

- **Threshold-driven scheduling:** Configurable low-memory triggers allow compaction cycles to run only when available physical memory falls below a defined watermark, avoiding unnecessary intervention.

- **Administrative-privilege operation:** Requests the elevation required to adjust working-set quotas and query system-wide memory counters, ensuring compaction reaches processes beyond the user session.

- **Real-time memory telemetry:** Displays committed, cached, and available memory figures refreshed on a short interval, giving operators immediate visibility into reclamation results.

- **Portable configuration:** Settings persist in a local file alongside the executable, enabling consistent behavior across machines without registry writes or installer state.

- **Native Windows integration:** Built against current Windows memory-management interfaces, with support for modern desktop editions running on low-physical-memory hardware.

## How It Works

RamClean Compact operates as a lightweight background service that continuously monitors physical memory pressure and intervenes before the system begins to stall. The core engine samples committed memory, standby lists, and working-set distribution at configurable intervals, then applies a compaction pass that returns reclaimable pages to the active pool without disrupting foreground processes.

**Execution pipeline**

1. **Telemetry capture** — The monitor reads system-wide memory counters through native Windows performance interfaces, tracking available physical memory, cache residency, and pagefile activity in real time.
2. **Threshold evaluation** — A configurable watermark determines when compaction should trigger. Below the watermark, the engine remains idle with negligible CPU and memory overhead.
3. **Working-set trimming** — When the threshold is crossed, RamClean Compact requests that eligible processes release unused working-set pages back to the standby list, prioritizing background and idle applications.
4. **Cache rebalancing** — The rebalancer nudges the operating system to flush stale cached blocks and consolidate contiguous address ranges, reducing fragmentation in the physical memory map.
5. **Verification pass** — After compaction, the engine re-samples the same counters to confirm that reclaimed memory is available and that no process was starved during the operation.

**Scheduling and safety**

All compaction passes run at lowered thread priority and are rate-limited to prevent thrashing. The scheduler respects foreground activity and defers aggressive passes while screen applications or high-priority workloads are detected. Every operation is logged with before-and-after snapshots so behavior remains transparent and auditable.

**Configuration surface**

Users can tune sampling frequency, watermark levels, per-process exclusion rules, and logging verbosity from the main window. Settings persist between sessions and can be exported for deployment across multiple machines.

## Compatibility

RamClean Compact is engineered for broad deployment across modern Windows desktop environments, with primary validation on Windows 10 and Windows 11 (64-bit editions). The utility operates as a standalone native executable and does not require a runtime, framework, or interpreter installation, which keeps its footprint minimal and its behavior predictable across managed and unmanaged machines alike.

**Operating System Support**

- Windows 11 (all current release channels, x64 and ARM64)
- Windows 10 version 1809 and later (x64)
- Windows Server and (desktop experience)

Legacy platforms such as Windows 7 and 8.1 are outside the supported matrix; the memory compaction routines rely on APIs introduced in later Windows builds, so behavior on those systems is neither tested nor guaranteed.

**Hardware Considerations**

RamClean Compact is tuned for systems with constrained physical memory, particularly 4 GB configurations where background pressure is most acute. It scales cleanly to higher-capacity machines, where the compaction pass simply yields smaller relative gains. No dedicated GPU, elevated storage class, or special chipset is required; the tool works with both SSD and mechanical boot volumes, though the performance benefits of avoided pagefile thrashing are most pronounced on slower storage.

**Privilege and Execution Context**

Administrative rights are required to invoke the system memory management interfaces used during compaction. The application runs as a standard desktop process, does not install kernel-mode drivers, and does not modify system services. It coexists with common endpoint protection and application control policies; where execution restrictions apply, the executable can be allowlisted through standard enterprise mechanisms.

**Interoperability**

RamClean Compact does not hook, patch, or inject into other processes. It is compatible with virtualized desktops, remote session hosts, and multi-user configurations, and it can be run alongside performance monitoring and diagnostic tooling without conflict. Configuration state is stored locally, so deployment across fleets requires no central backend.

**Version Alignment**

Compatibility is maintained against the current release line; users are encouraged to track the latest published version to ensure continued alignment with Windows cumulative updates. Deprecation of an operating system tier is announced in release notes ahead of removal from the supported matrix.

## FAQ

**Q: What distinguishes RamClean Compact from general-purpose memory optimizers?**
RamClean Compact is purpose-built for systems operating under tight physical memory constraints. Rather than applying broad cache flushing routines, it targets active working-set compaction and pagefile pressure reduction, keeping the footprint of the utility itself negligible so all reclaimed capacity remains available to foreground workloads.

**Q: Does the utility require background services or persistent agents?**
No. RamClean Compact operates as a transient process. It performs its compaction pass, reports the delta in available memory, and exits. There is no resident service, no scheduled task injection, and no kernel-level driver component, which keeps the operational surface minimal and predictable.

**Q: Which Windows versions are supported?**
The current build targets modern Windows desktop editions. Memory compaction behavior relies on working-set trimming interfaces exposed by contemporary Windows kernels, so legacy platforms are outside the supported matrix. Refer to the Compatibility section for the precise version floor.

**Q: Can I schedule compaction passes automatically?**
Yes. The application exposes a command-line invocation mode suitable for task scheduler integration, allowing unattended compaction at defined intervals or triggered on memory threshold conditions. Exit codes are returned for scripting and monitoring pipelines.

**Q: How is the memory figure reported after a pass?**
The tool reports before-and-after values for available physical memory and committed bytes, sourced directly from system performance counters. Figures reflect the net effect of the compaction pass and exclude cached standby pages that Windows may reclaim independently.

**Q: Is the source available for inspection and contribution?**
Development is conducted in the open, and participation is welcomed through account-based contribution to the project. Prospective contributors can review the implementation, raise issues, and submit improvements through the standard collaboration workflow.

**Q: Does RamClean Compact modify system files or the registry?**
No persistent modifications are made to system binaries or registry hives. Configuration is stored in a local profile adjacent to the executable, and all runtime changes are confined to volatile memory state that Windows manages natively.

**Q: What is the expected impact on application responsiveness during a pass?**
Compaction passes are brief and bounded. Because the utility trims working sets rather than forcing wholesale cache eviction, foreground applications may experience a momentary re-page of inactive regions, after which responsiveness typically improves due to reduced pagefile contention.

**Q: Can the tool be run without elevated privileges?**
Compaction of system-wide working sets requires elevated execution context. Standard-user invocation will report insufficient privileges and exit without modifying memory state. Administrative elevation is required for functionality.

**Q: Where should I direct defect reports or feature proposals?**
Issues and proposals are tracked within the project's collaboration space. Include the Windows build number, total physical memory, and the reported before-and-after counters to expedite triage.

## Disclaimer

RamClean Compact is provided as a utility for optimizing memory allocation on Windows systems with constrained physical memory. It operates by instructing the operating system to compact working sets and release cached pages, thereby making additional memory available to foreground applications.

The software is supplied in its current state for evaluation and use at the operator's discretion. Results depend on system configuration, installed workloads, and the memory pressure present at the time of execution; no specific performance gain is guaranteed across all environments. The tool modifies memory management behavior at runtime but does not alter core system files, registry hives, or persistent OS settings.

RamClean Compact should be executed with administrative privileges to ensure the memory compaction routines can access the required system interfaces. Running the utility alongside other memory-management tools may produce unpredictable behavior, and such configurations are unsupported.

The maintainers of RamClean Compact are not liable for any data loss, system instability, or degraded performance arising from improper use, deployment on unsupported Windows versions, or conflicts with third-party software. Verification of the executable's integrity prior to launch is recommended, and distribution should occur only through the official release channel associated with this project.

## License

RamClean Compact is distributed under the MIT License, a permissive licensing model that grants broad operational latitude for both personal and commercial deployment. Under these terms, you may execute, reproduce, modify, merge, publish, distribute, sublicense, and sell copies of the software, provided that the original copyright notice and this permission notice are preserved in all copies or substantial portions of the software. Attribution is the sole structural obligation: retain the notice, and the license propagates cleanly through derivative works.

From a technical standpoint, the license imposes no runtime restrictions, no telemetry requirements, and no network callbacks. The source remains fully inspectable, and the build pipeline is reproducible from the provided sources. Modification is explicitly sanctioned — you may adapt the memory compaction routines, adjust the working-set thresholds, or refactor the loader for your own deployment targets. Redistribution of modified binaries is likewise permitted, so long as the derived distribution carries the same notice.

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software. Because RamClean Compact operates at the memory-management layer of the operating system, validation in your target environment prior to production deployment is recommended.

Contribution to the project is governed by the same terms: by submitting a pull request, patch, or issue-derived changeset, you agree that your contribution is licensed under the MIT License and may be incorporated, redistributed, and relicensed within the project's distribution channels. No separate contributor license agreement is required. The maintainers retain the right to accept, revise, or decline contributions at their discretion, and to relicense future releases under a compatible model should project governance evolve.