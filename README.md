# WARRANTY CASE — Defective RAM

## Product

- **PC reference:** X78V90
- **Purchase date:** 12 May 2026
- **Price paid:** 3699 DT
- **Configuration:** AMD Ryzen 5 7600X, RTX 5060 Ti 16 GB, 24 GB DDR5-5200, 500 GB NVMe MSI M450, B650M GAMING WIFI6E

## Defective component

- **RAM module:** G.SKILL F5-5200J4040A24G
- **Capacity:** 24 GB DDR5
- **Rated speed:** 5200 MT/s (EXPO Profile 1)
- **SPD detected:** one module installed (single-channel configuration)

## Symptoms

Continuous BSOD crashes since first boot. More than 10 blue screens within 48 hours of unboxing. Crash codes are spread across the kernel memory subsystem, all indicative of memory corruption:

| Bug check | Meaning |
|---|---|
| 0x1A (param 0x411) | MEMORY_MANAGEMENT — page-table corruption |
| 0xBE | ATTEMPTED_WRITE_TO_READONLY_MEMORY |
| 0x50 | PAGE_FAULT_IN_NONPAGED_AREA |
| 0x0A | IRQL_NOT_LESS_OR_EQUAL |
| 0x7E | SYSTEM_THREAD_EXCEPTION_NOT_HANDLED |
| 0x133 | DPC_WATCHDOG_VIOLATION |
| 0x139 | KERNEL_SECURITY_CHECK_FAILURE |
| 0x13A | KERNEL_MODE_HEAP_CORRUPTION |
| 0x153 | KERNEL_LOCK_ENTRY_LEAKED |

Collateral damage observed:
- NTFS file system corruption (damaged MFT record)
- DRIVERS registry hive corruption
- Windows fast-boot failures (STATUS_NO_MEMORY 0xC00000D4)

## Diagnostic steps performed

### Software-side troubleshooting (all failed to resolve)

| Action | Result |
|---|---|
| Disabled EXPO profile, RAM running at JEDEC 4800 MT/s | Crashes persist |
| BIOS update F7 → F8b (latest AGESA) | Crashes persist |
| Removed and re-seated the DIMM | Crashes persist |
| Disabled WiFi card (Realtek 8852CE) | IOMMU faults gone, RAM crashes persist |
| Uninstalled Gigabyte Control Center stack (ENE drivers) | Crashes persist |

### MemTest86 — industry-standard UEFI memory test

Multiple full passes were executed with consistent results:

- **Over 10,000 errors** in Test 13 (Hammer test) per pass
- Errors concentrated in the same physical address range across every run:
  - **Lowest error address: 0x39C681000 (14.41 GB)**
  - **Highest error address: 0x3D5F3E4BC (15.34 GB)**
  - Apparent bad region from MemTest86 logs: **~921 MB**
- **Bits in Error Mask: 00000000000000FF** — exactly 8 bits in error, consistently the same byte lane
- **Stuck-bit pattern**: same physical bits return wrong values across every access
- **Reproducible from cold boot** across multiple test sessions on different days

### Critical empirical finding: the bad region is larger than MemTest86 caught

After running MemTest86 I configured Windows to blacklist the 921 MB observed bad region using the BCD `badmemorylist` mechanism (covering PFNs 0x39C661 to 0x3D5F5E with safety padding). **Crashes continued.**

I then escalated to a hard memory truncation at the first observed bad address:

```
bcdedit /set truncatememory 0x39C661000
```

This caps Windows at 14.41 GB physical (≈ 12.6 GB visible after iGPU framebuffer reservation). **All crashes stopped immediately.**

**Conclusion:** the bad region observed by MemTest86 (921 MB) is only the part it had time to log before its error buffer overflowed at 10,000 entries per pass. The actual defective region extends further into the upper portion of the module — somewhere between 15.34 GB and the 24 GB top. Blacklisting only the visible 921 MB was not enough; only excluding *everything above the lowest observed bad address* produced a stable system. This proves the defect spans a much larger physical portion of the DIMM than the test logs alone can show.

## Technical interpretation

The fault is a classic chip-level silicon failure:

- DDR5 modules contain multiple DRAM chips, each handling a specific byte lane of the data bus
- The constant **bit-error mask `FF` (8 bits)** indicates one specific DRAM chip is failing across its entire row/column array
- That single defective chip is responsible for every error from at least 14.41 GB upward
- The errors persist across:
  - Power cycles (so not a transient state)
  - DIMM re-seat (so not a contact issue)
  - Slot change (so not a motherboard fault)
  - JEDEC vs EXPO timings (so not a configuration / training issue)
  - F7 vs F8b BIOS / AGESA versions (so not a firmware bug)

A loose contact would produce **scattered errors with varying bit positions** across the whole module. A motherboard or CPU memory-controller fault would produce **errors anywhere, on any module**. What is observed is the unmistakable signature of one dead DRAM chip on this specific module.

The defect is **physical and permanent**. The DIMM cannot be repaired.

## Current workaround (so the PC is usable)

While waiting for the warranty claim, Windows is configured with:

```
bcdedit /set truncatememory 0x39C661000
```

This is set via the BCD store and confirmed active. The system reports ~12.6 GB usable RAM and has been stable since the truncation was applied. Disabling this caps brings the crashes back immediately — additional proof that the defect is in the upper portion of the DIMM and not elsewhere.

## Requested resolution

I request a **replacement of the defective RAM module** under the new-product warranty (PC purchased less than 7 days ago).

Preferred resolution, in order:

1. A proper **dual-channel kit** (e.g. 2× 16 GB DDR5-5200), which also gives the dual-channel bandwidth the original advertised configuration did not deliver.
2. Failing that, a **tested 24 GB DDR5-5200 module** verified working at the rated EXPO profile.

## Attached evidence

On the MemTest86 USB stick (`F:\EFI\BOOT\` when mounted in Windows):

| File | What it shows |
|---|---|
| `MemTest86-Report-20260513-203202_134213.html` | First long pass: 9,340 errors, bad region bounds |
| `MemTest86-Report-20260513-215540_282685.html` | Second pass: 10,000 errors, same region, same bit mask |
| `MemTest86-Report-20260513-224610_236721.html` | Third pass: 10,000 errors, same region, same bit mask |
| `MemTest86-20260513-203138_481754.log` | Detailed addresses, first long pass |
| `MemTest86-20260513-215524_936425.log` | Detailed addresses, second pass |
| `MemTest86-20260513-224544_872137.log` | Detailed addresses, third pass |

Each HTML report includes:
- The full system inventory (motherboard, CPU, BIOS version, RAM SPD)
- The **Lowest / Highest Error Address** range
- The **Bits in Error Mask** showing exactly which 8 bits fail
- The last 10 detailed error entries with expected vs actual values
- Test execution summary (which tests passed, which failed)

## Contact

E-mail: haroun@meetjourney.ai
