# Azure VM Metrics & Availability Assessment

Collects CPU, memory, network, disk, IOPS, and (optionally) availability metrics for every VM
across all enabled subscriptions in an Azure tenant, and writes flat CSVs.

The script is **cross-platform** PowerShell — same command on Windows, macOS, and Linux.
Required Az modules are auto-installed in the user scope on first run.

## Prerequisite (one time)

Install **PowerShell 7+** if it isn't already on the machine. The script enforces this and
will stop with a clear message on Windows PowerShell 5.1.

- **Windows** — `winget install Microsoft.PowerShell` (or download the MSI from
  <https://github.com/PowerShell/PowerShell/releases>)
- **macOS** — `brew install --cask powershell`
- **Linux** — see <https://learn.microsoft.com/powershell/scripting/install/installing-powershell-on-linux>

Verify with `pwsh --version` (should report 7.x or newer).

## Run it

```powershell
pwsh -File ./metrics_availability_assessment.ps1
```

On first run the script installs `Az.Accounts`, `Az.Compute`, and `Az.Monitor` to your user
profile. This downloads roughly 600 MB and can take several minutes — that's normal.

> **Stricter change-control environments:** the auto-install runs `Install-Module` from the
> PowerShell Gallery and briefly sets PSGallery as a trusted repository for the current user.
> If your organisation restricts software installation or external package sources, review
> the modules and install them separately ahead of time under an approved process, then run
> with `-SkipModuleCheck` so the script performs no installation:
> ```powershell
> Install-Module Az.Accounts, Az.Compute, Az.Monitor -Scope CurrentUser
> pwsh -File ./metrics_availability_assessment.ps1 -SkipModuleCheck
> ```

Common variants:

```powershell
pwsh -File ./metrics_availability_assessment.ps1 -DaysBack 14 -IncludeAvailability
pwsh -File ./metrics_availability_assessment.ps1 -TenantId <tenant-guid>
pwsh -File ./metrics_availability_assessment.ps1 -SubscriptionIds <sub-guid-1>,<sub-guid-2>
pwsh -File ./metrics_availability_assessment.ps1 -UseDeviceAuthentication   # SSH / headless
pwsh -File ./metrics_availability_assessment.ps1 -VMNames vm-prd-01,vm-prd-02
pwsh -File ./metrics_availability_assessment.ps1 -OutputPath ~/assessments
```

## Parameters

| Parameter | Default | Description |
|---|---|---|
| `-DaysBack` | `90` | Look-back window in days (1–90). The default catches month- and quarter-end peaks. Azure Monitor keeps platform metrics for 93 days and returns at most 31 days per query, so longer windows are fetched in 30-day chunks; a shorter window runs faster (30 days takes about a third of the time). |
| `-ThrottleLimit` | `8` | Number of VMs whose metrics are fetched at the same time (1–32). Use `1` to fetch one VM at a time if Azure Monitor throttles the run. |
| `-OutputPath` | current dir | Where the CSVs and run log are written. Created if it doesn't exist. |
| `-IncludeAvailability` | off | Also collect VM availability data. |
| `-TenantId` | current context | Restrict to a specific tenant. |
| `-SubscriptionIds` | all | Comma-separated subscription IDs to include. Use it to split a large tenant into several shorter runs. |
| `-VMNames` | all | Comma-separated VM names to include. |
| `-ResumeFrom` | none | Path to an earlier run's `VM_Metrics_….partial.csv` (or `.csv`). Complete rows are kept and those VMs are skipped; see [Output](#output). |
| `-UseDeviceAuthentication` | off | Device-code login for headless / SSH sessions. |
| `-SkipModuleCheck` | off | Skip auto-install of Az modules (faster on warm machines, or if a corporate policy blocks `Install-Module`). |

## Output

Three timestamped files are written to `-OutputPath`:

- `VM_Metrics_yyyyMMdd_HHmmss.csv` — one row per VM with sizing, CPU, memory, network, disk, IOPS.
- `VM_Availability_yyyyMMdd_HHmmss.csv` — only with `-IncludeAvailability`.
- `VM_Assessment_yyyyMMdd_HHmmss.log` — full transcript of the run. Send this if you need help diagnosing a failure. **Review and sanitise this before sharing** — see the note below.

While the run is in progress, rows are also appended to `VM_Metrics_yyyyMMdd_HHmmss.partial.csv`
(and `VM_Availability_…partial.csv`) as each batch of 25 VMs finishes. A complete run deletes them
once the final files are written. If a run stops part-way (laptop asleep, VPN dropped, window
closed), the `.partial.csv` holds every VM collected so far: send it with the log. A run that ends
with **Export INCOMPLETE** (the sign-in lapsed, or a subscription failed part-way) also keeps them.

To pick up where a run stopped, run again with `-ResumeFrom <path to the VM_Metrics_….partial.csv>`.
VMs with a complete row in that file are not fetched again and their rows are carried into the new
output; VMs whose row has `MetricGaps`, and VMs not in the file, are fetched. The same works with a
finished `VM_Metrics_….csv`, to fetch only the VMs that had gaps. Carried rows keep their own
`CollectionStartDate` / `CollectionEndDate`, so one file can then hold rows from two collection
windows. Resume only from a file written by the same version of the script: a file from v2.5 or
earlier has no `P95MemoryUsedGiB` column and is refused.

> **Transcript may contain sensitive details.** The `.log` is a verbatim transcript of the
> console session, so beyond the data in the CSVs it can capture the signed-in account
> identity (UPN / email), tenant and subscription IDs and names, every in-scope resource
> group and VM name, the output path (which may include a local username), and raw Azure
> error messages — which sometimes include role-assignment details, principal IDs, or
> resource paths. None of it is workload or guest data, but treat the file as internal.
> Open it, review the contents, and redact anything your organisation considers sensitive
> before sending it on.

## Data collected

The script reads Azure Resource Manager metadata and Azure Monitor metrics only. It does **not**
read into guest operating systems, application data, file contents, or any customer workload data.
Every field below is written to the CSVs in plain text.

**`VM_Metrics_*.csv`**

| Field | Description |
|---|---|
| `SubscriptionName` | Display name of the subscription |
| `SubscriptionId` | Subscription GUID |
| `ResourceGroup` | Resource group the VM belongs to |
| `VMName` | VM resource name |
| `Location` | Azure region |
| `VMSize` | VM SKU (e.g. `Standard_D4s_v5`) |
| `PowerState` | Running / deallocated / stopped / unknown |
| `OSType` | Windows or Linux (from the OS disk profile) |
| `MaxCPUPercent`, `AvgCPUPercent` | Peak and average CPU utilisation over the window |
| `TotalCPUCores` | vCPU count for the SKU |
| `MaxMemoryUsedGiB`, `AvgMemoryUsedGiB` | Peak and average memory used (requires Azure Monitor Agent) |
| `TotalAllocatedMemoryGiB` | Memory allocated to the SKU |
| `MaxNetworkBandwidthMbps` | Peak combined in + out network throughput, averaged over 5 minutes |
| `MaxDiskBandwidthPercent` | Peak OS disk bandwidth consumed as a percentage of the cap (capped at 100) |
| `MaxIOPSPercent` | Peak OS disk IOPS consumed as a percentage of the cap (capped at 100) |
| `CollectionPeriodDays`, `CollectionStartDate`, `CollectionEndDate` | The look-back window used for the run |
| `P95CPUPercent` | 95th percentile of 5-minute CPU averages; less sensitive to one-off spikes than the peak |
| `P95MemoryUsedGiB` | 95th percentile of memory used, from the 5-minute `Available Memory Bytes` averages; never above `MaxMemoryUsedGiB` (requires Azure Monitor Agent) |
| `MetricDays` | Days actually covered by CPU data; lower than `CollectionPeriodDays` for VMs created or stopped during the window |
| `MaxNetworkOutMbps` | Peak outbound throughput, averaged over 5 minutes (Azure network limits per size apply to outbound) |
| `MaxDiskIOPS`, `MaxDiskMBps` | Peak read + write IOPS and MB/s across all disks, averaged over 5 minutes |
| `MaxVMUncachedIOPSPercent`, `MaxVMUncachedMBpsPercent` | Peak use of the VM size's uncached disk IOPS and throughput caps |
| `MaxDataDiskIOPSPercent`, `MaxDataDiskMBpsPercent` | Peak data disk IOPS and bandwidth consumed as a percentage of the disk caps |
| `Zone`, `AvailabilitySet`, `ScaleSet` | Availability zone, availability set and Flexible scale set the VM belongs to |
| `AksNodePool` | AKS node pool the VM belongs to, if it is an AKS node (see below) |
| `HyperVGeneration`, `SecurityType`, `DiskControllerType` | VM generation (from the OS disk), Trusted Launch / confidential, SCSI or NVMe |
| `TempDiskGiB` | Temp (resource) disk size of the current SKU; 0 means none |
| `DataDiskCount`, `DiskSkus` | Number of data disks and the storage SKUs in use |
| `ProvisionedDiskIOPS`, `ProvisionedDiskMBps` | Sum of the provisioned performance of the VM's managed disks |
| `NicCount` | Number of network interfaces |
| `LicenseType` | Azure Hybrid Benefit licence type, if set |
| `ImagePublisher`, `ImageOffer`, `ImageSku` | Marketplace image the VM was created from (e.g. SQL Server images) |
| `MaxTempDiskIOPS`, `MaxTempDiskMBps` | Peak read + write IOPS and MB/s on the temp disk, averaged over 5 minutes; empty when the size has none. Shows whether a move to a size without a temp disk is safe (a Windows pagefile on `D:` shows up here) |
| `EphemeralOsDisk` | Placement of an ephemeral OS disk (`CacheDisk`, `ResourceDisk` or `NvmeDisk`); empty for a managed OS disk. Changing the size of such a VM wipes and reprovisions its OS disk |
| `PrivateIPAllocation`, `PublicIPAllocation` | `Static` or `Dynamic` (both, `;`-separated, when the NICs differ); public is empty when the VM has no public IP. A dynamic public IP changes when the VM is stopped, a dynamic private IP when its NIC is replaced |
| `ProximityPlacementGroup`, `DedicatedHost` | Proximity placement group, and dedicated host group/host; the new size must fit the same hardware |
| `Priority` | `Spot` for Spot VMs; empty for regular VMs |
| `CapacityReservationGroup` | Capacity reservation group the VM uses; a reservation for the old size keeps billing after a move |
| `MarketplacePlan` | `publisher/product` of a third-party marketplace image; such software is often billed per vCPU and certified for specific sizes |
| `IPForwarding` | `True` when a NIC forwards IP traffic, typical of firewalls and other network virtual appliances |
| `AcceleratedNetworking` | `True` when a NIC uses accelerated networking; not every size supports it, or with as many NICs |
| `LoadBalanced` | `True` when a NIC is in a load balancer or Application Gateway backend pool, so the VM is likely one of a set |
| `SharedDisk` | `True` when a disk is attached to several VMs, typical of failover clusters |
| `SqlServer`, `SqlAvailabilityGroup` | SQL Server edition and Always On availability group, for VMs registered with the SQL IaaS extension |
| `ManagedResourceGroup` | Service that owns the VM's resource group (e.g. `Microsoft.Databricks/workspaces/...`); its deny assignment can block a resize |
| `AllowedSizesPolicy` | `Yes` when the built-in "Allowed virtual machine size SKUs" policy applies; the allowed sizes are printed as a warning. Custom policies are not detected |
| `MetricGaps` | Empty when every metric request succeeded. Otherwise the metrics whose data is incomplete because Azure Monitor kept throttling or failing after retries, as `<metric>:<failed chunks>/<chunks>` separated by `;` (e.g. `Percentage CPU:1/3`), or `All metrics:<n>/<chunks>`. `All metrics:fetch failed` means no metrics could be fetched for the VM at all (e.g. its access token was rejected twice). Each chunk is up to 30 days. The VM's values come from the data that did arrive, so a peak may be understated |

Numbers are always written with a `.` decimal separator, whatever the machine's locale.

VMs in **Uniform** scale sets, which includes AKS node pools backed by scale sets (the default),
are not returned by the VM API and are not in the CSV. The script prints a warning listing those scale sets.

AKS nodes that are standalone VMs, from node pools of type `VirtualMachines` and from Node Auto
Provisioning (Karpenter), **are** in the CSV, with the pool name in `AksNodePool`. Don't resize
these VMs one by one: AKS manages them and replaces nodes often, so they may have only hours of
data (`MetricDays`). Right-size them by changing the node pool's VM size or the Node Auto
Provisioning SKU requirements instead.

**`VM_Availability_*.csv`** (only with `-IncludeAvailability`)

| Field | Description |
|---|---|
| `SubscriptionName`, `SubscriptionId`, `ResourceGroup`, `VMName`, `Location`, `PowerState` | Same identifiers as above |
| `AvailabilityPercent` | Availability over the window |
| `UptimeCalculationMethod` | Which source produced the figure (VM Availability metric, Activity Log estimate, or none) |
| `CollectionPeriodDays`, `CollectionStartDate`, `CollectionEndDate` | The look-back window used for the run |

## Permissions

The signed-in account needs, at minimum:

- **Reader** on each in-scope subscription
- `Microsoft.Insights/metrics/read`
- `Microsoft.Compute/virtualMachines/read` (and `instanceView/read` for accurate power state)
- `Microsoft.Compute/disks/read`, `Microsoft.Compute/virtualMachineScaleSets/read` and
  `Microsoft.Compute/skus/read` for the disk, scale set and temp disk columns, and
  `Microsoft.Network/networkInterfaces/read` and `Microsoft.Network/publicIPAddresses/read` for
  the network columns, `Microsoft.SqlVirtualMachine/sqlVirtualMachines/read`,
  `Microsoft.Resources/subscriptions/resourceGroups/read` and
  `Microsoft.Authorization/policyAssignments/read` for the SQL, managed resource group and policy
  columns. All are part of **Reader**; without them those columns stay empty and the run continues.

If a subscription is missing access the script logs a warning and continues with the next one
rather than aborting.

## Resilience built in

- **PowerShell 7 enforced** with `#Requires -Version 7.0`. PowerShell 7.4 or later is recommended: only from 7.4 can a metrics download that stalls part-way (VPN drop, laptop asleep) be timed out and retried. On 7.0–7.3 the script warns at start-up, and such a stall hangs the run.
- **Az modules auto-installed** on first run; a clear remediation hint is shown if install is blocked.
- **Fast metric collection** — all of a VM's metrics come from a few Azure Monitor REST requests per 30-day chunk, for 8 VMs at a time (`-ThrottleLimit`). A tenant of 69 VMs takes about 8 minutes for 90 days.
- **Throttling-aware metric calls** make up to 6 attempts on HTTP 429, server errors, timeouts (2 minutes per request) and cut-off replies, waiting as long as Azure's `Retry-After` asks, at most 5 minutes per wait. Each VM may spend at most 10 minutes waiting in total; after that, or once one of its requests has failed every attempt, its remaining requests get a single attempt, and are not sent at all while a `Retry-After` wait Azure asked for is still running, so a struggling Azure Monitor can't hold the run for hours and isn't sent requests it has already said it will reject. A request that still fails leaves only that 30-day chunk empty for those metrics, the run continues, and the VM's `MetricGaps` column says so. A metric is dropped only when Azure says the VM doesn't publish it; any other rejected request is recorded as a gap.
- **Fresh access tokens** — a new token is taken for every batch of 25 VMs, and a VM whose token expired or was revoked mid-batch is retried once with a new one. If no new token can be had (the sign-in lapsed), the run stops, keeps what it has and says so.
- **Flat memory use** — each VM's 5-minute series are reduced to the row's values as soon as the VM is done, so memory doesn't grow with the size of the tenant.
- **Partial results saved as it goes** — see `.partial.csv` under [Output](#output).
- **Repeatable peaks** — the window starts on a 5-minute boundary, so peaks match the Azure portal and don't depend on when the script runs.
- **Graceful per-subscription failures** — a tenant-wide run keeps going if one subscription denies access.
- **`Get-AzVM -Status` fallback** — if `instanceView/read` is missing, the script falls back to `Get-AzVM` and marks PowerState as `Unknown`.
- **Sign-in failures abort early** with a hint to retry with `-UseDeviceAuthentication`.
- **Run log** captured to a `.log` file alongside the CSVs.

## Q&A

**Is anything sent outside my tenant?**
No. The script runs locally, calls Azure Resource Manager with your credentials, and writes CSVs to disk. Nothing leaves the machine.

**What credentials does it use?**
Whatever you sign in with at the `Connect-AzAccount` prompt — interactive browser by default, device code with `-UseDeviceAuthentication`. No service principal or secret is required.

**Will it change anything in my Azure environment?**
No. All calls are read-only: Az cmdlets such as `Get-AzSubscription`, `Get-AzVM` and `Get-AzActivityLog`, and `GET` requests to the Azure Resource Manager and Azure Monitor REST APIs. The only writes are to your local output folder.

**How long will it take?**
Roughly 7 seconds per VM for the default 90 days, plus the one-time module install on first run: a 200-VM tenant takes about 25 minutes, 1,000 VMs about 2 hours, longer if Azure Monitor throttles. `-DaysBack 30` takes about a third of that.

**Can I run it against just one subscription?**
Yes, pass its ID; several IDs, comma-separated, split a large tenant into shorter runs:
```powershell
pwsh -File ./metrics_availability_assessment.ps1 -SubscriptionIds <sub-guid>
```

**Why does `MaxMemoryUsedGiB` say nothing for some VMs?**
That column, like `AvgMemoryUsedGiB` and `P95MemoryUsedGiB`, relies on the `Available Memory Bytes` guest metric, which only emits when the **Azure Monitor Agent** (or legacy diagnostics extension) is installed on the VM. CPU, network, and host-disk metrics don't need an agent.

**What changes in Cloud Performance Lab with `P95MemoryUsedGiB` (v2.6)?**
An upload that carries the column lets the Batch Optimizer size memory on P95 against a target utilisation (70% by default) instead of on the peak. Memory is rarely spiky, so P95 is close to the peak and the 70% target adds about 43%: expect lower savings on memory-bound VMs than with a v2.5 file. The memory target, or sizing memory on the peak, can be set per batch.

**Why is `AvailabilityPercent` blank?**
The preview `VmAvailabilityMetric` isn't published in every region or for every VM SKU. The script falls back to an Activity Log estimate; if that also returns nothing, the column stays empty.

**Can I run it more often than once?**
Yes — every run writes new timestamped files, so previous output is never overwritten.

**It says "PowerShell 7.0 or later is required". Now what?**
You're in Windows PowerShell 5.1 (the blue console). Install pwsh 7 once (`winget install Microsoft.PowerShell`) and launch with `pwsh -File ...` from any terminal.

**`Install-Module` is blocked by my company. What can I do?**
Have an admin install the modules once, or install them under your user profile from a network you control:
```powershell
Install-Module Az.Accounts, Az.Compute, Az.Monitor -Scope CurrentUser
```
Then run with `-SkipModuleCheck` so the script doesn't re-attempt installation.

**One subscription is throwing errors and the rest look fine.**
That's expected behaviour — per-subscription failures are logged and skipped. Check the `VM_Assessment_*.log` file for the specific message (usually a missing role assignment).

**How do I share results with Crayon?**
Send the two CSVs and the matching `.log` file from `-OutputPath`. The log is a full transcript so we can reproduce any issue without needing live access. Review and sanitise the `.log` first (see [Output](#output)) — it can contain account, tenant, and subscription identifiers.

## Troubleshooting

- **`This script requires PowerShell 7.0 or later`** — you launched it in Windows PowerShell 5.1. Install pwsh 7+ (see prerequisite above) and run with `pwsh -File ...`.
- **No browser available** — run with `-UseDeviceAuthentication` and follow the device-code URL printed in the console.
- **`Install-Module` denied** (corporate policy) — install once manually under an account that can, then run with `-SkipModuleCheck`:
  ```powershell
  Install-Module Az.Accounts, Az.Compute, Az.Monitor -Scope CurrentUser
  ```
- **Empty memory / disk metrics for some VMs** — Azure requires the Azure Monitor agent for guest-level memory and disk metrics. Host-level CPU and network always populate.
- **Upload size warning** — Cloud Performance Lab accepts files up to 5 MB and 10,000 rows. For larger tenants, run the script per group of subscriptions with `-SubscriptionIds` and upload the files together.
- **Script feels stuck on first run** — it's downloading the Az modules (~600 MB). Subsequent runs are fast.
- **`… is not digitally signed` or `running scripts is disabled`** — Windows marks files downloaded from GitHub as coming from the internet, and the execution policy blocks them. Unblock the file once (`Unblock-File ./metrics_availability_assessment.ps1`), or run it with `pwsh -ExecutionPolicy Bypass -File ./metrics_availability_assessment.ps1` if your policy allows that.
- **`… running in ConstrainedLanguage mode`** — an AppLocker or WDAC policy restricts PowerShell on this machine, and the script can't run under it. Run it from a machine or account the policy doesn't apply to, e.g. an admin workstation or a VM in the tenant.
- **`Failed to load Az.Accounts` (or Az.Compute / Az.Monitor)** — usually an older Az version is already loaded or installed side by side. Close every PowerShell window, run `Update-Module Az.Accounts, Az.Compute, Az.Monitor -Scope CurrentUser` in a new `pwsh`, and run the script again.
- **Sign-in fails or finds no subscriptions** — Conditional Access can block device-code sign-in or sign-ins from unmanaged machines. Sign in from a compliant machine with a browser, or pass `-TenantId` if the account is a guest in several tenants.
- **Run stops printing progress part-way through a batch, on PowerShell 7.0–7.3** — a metrics download stalled and those versions cannot time it out. Stop the run (the `.partial.csv` has every finished batch), update to PowerShell 7.4 or later and run again.
- **`MetricGaps` filled in for many VMs** — Azure Monitor kept throttling. Re-run later, or with `-ThrottleLimit 1`, optionally per subscription with `-SubscriptionIds`.

## License

Copyright 2026 SoftwareOne AG

This software and associated documentation files (the "Software") is licensed under the Apache License, Version 2.0 (the "License"). You are permitted to use the Software in accordance with the terms of the License. Please see the License for the specific language governing permissions and limitations under the License.

You can obtain a copy of the License at <http://www.apache.org/licenses/LICENSE-2.0>.

THE SOFTWARE DISTRIBUTED UNDER THE LICENSE IS PROVIDED ON AN "AS IS" BASIS, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
