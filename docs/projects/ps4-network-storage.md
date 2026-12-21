# Project: PS4 Network Storage and Package Deployment

**Implementation period:** 20–21 December 2026  
**Status:** Deployed; file transfer and installation throughput validated; end-to-end installation and reboot validation pending at the time of this record.  
**Classification:** Public engineering case study. Environment-specific configuration belongs in the restricted handbook.

## Objective

Reuse a 10 TB network storage resource as a central repository for a PlayStation 4 homebrew and authorised package-management workflow. The intended outcome was direct package deployment from the console without requiring the Windows workstation to relay files or additional hardware to be purchased.

The experiment also provided a practical opportunity to investigate application-layer transfer performance, compare protocols and apply least-privilege service configuration.

## Architecture

The existing storage server runs Debian 13 in a Proxmox container and exposes storage through Samba. The Windows workstation continues to manage files through its existing SMB mapping. A separate, deliberately restricted FTP service was added for console-side access using ezRemote Client. The console and storage server use wired Ethernet.

```mermaid
flowchart LR
    PC["Windows workstation"]
    NAS["Proxmox storage container<br/>10 TB repository"]
    PS4["PS4<br/>ezRemote Client"]
    PC <-->|SMB 3.1.1| NAS
    NAS -->|Restricted FTP| PS4
    PC -.->|Optional FTP fallback| PS4
```

The diagram is logical rather than a physical topology. The workstation is not in the data path for direct console downloads. Packages remain on the repository, while installed applications occupy the console's local storage. Native network-backed gameplay was not part of the validated scope.

### Repository organisation

| Directory | Intended role |
| --- | --- |
| Staging | Incoming files and temporary processing |
| Games | Authorised game packages and related files |
| NetworkGames | Reserved for future network-game experiments; not validated |
| SaveBackups | Save backup storage; workflow not validated |
| Homebrew | Homebrew applications and utilities |
| Cheats | Local modification resources |
| SystemBackups | Reserved for system backup records |
| Documentation | Project notes and inventory |

## Implementation and investigation

The initial SMB connection from ezRemote Client successfully browsed the repository and submitted a large package to the console's download manager. The installation progressed, but at an impractically low sustained rate. An accepted installation request was distinguished from a completed installation.

The investigation proceeded through controlled comparisons:

1. Verified adequate free console storage for the package itself, successful SMB authentication and access to the expected file.
2. Measured outgoing container traffic over a ten-second interval: 0.63 MB/s.
3. Measured a 512 MiB sequential read from the workstation's existing SMB mapping: 109.54 MB/s. Both clients negotiated SMB 3.1.1. An initial elevated Windows session could not resolve the mapped repository path; repeating the test in the normal user session corrected this procedural error.
4. Inspected SMB open-file state and compared TCP acknowledgement counters over 15 seconds. Approximately 8.39 MB was acknowledged (0.56 MB/s average), despite a reported short-term TCP delivery-rate sample of about 105 MB/s. This suggested bursty demand rather than a simple fixed Ethernet bandwidth limit.
5. Paused the installation and copied a 128 MiB random-data test file through ezRemote SMB. The transfer took 24 seconds.
6. Transferred a 1 GiB test file through the existing workstation-to-console FTP workflow. The displayed rate was 60.90 MB/s, demonstrating substantially faster writes through an alternative client.
7. Deployed a restricted FTP endpoint on the storage container using vsftpd. Tested the same 1 GiB file with ezRemote over FTP; the reported elapsed time was nine seconds and the destination file size matched the source.
8. Replaced the paused SMB installation with a fresh FTP installation request and sampled outgoing container traffic over 30 seconds. The measured rate was 24.36 MB/s. The console subsequently showed approximately one-quarter installation progress.
9. Configured firewall persistence, ordered service startup after the firewall, reserved the console's DHCP address and removed benchmark files from both devices.

### Measured results

All throughput values use decimal MB/s. Test file sizes are binary MiB/GiB. These are observations from the lab, not vendor specifications.

| Path / operation | Observed rate (MB/s) | Evidence |
| --- | ---: | --- |
| Workstation SMB sequential read | 109.54 | Timed 512 MiB read |
| Workstation-mediated FTP copy to console | 60.90 | Transfer-client displayed rate, 1 GiB file |
| ezRemote SMB ordinary copy | 5.59 | 128 MiB in 24 seconds |
| ezRemote FTP ordinary copy | ~119.30 | 1 GiB in nine reported seconds; destination size verified |
| ezRemote SMB direct installation | 0.56 | TCP acknowledged-byte delta over 15 seconds |
| ezRemote FTP direct installation | 24.36 | Container TX-byte delta over 30 seconds |

The direct installation throughput increased by approximately **43.5 times**. For a package of roughly 87.4 GiB, the measured rates imply about 46.5 hours over the original SMB path versus about 64 minutes over FTP, if sustained. These are transfer-equivalent estimates, not measured completion times.

The very high FTP copy figure is approximate because the application reported whole seconds and the transfer was short. File size matching establishes length, not cryptographic integrity. The container-wide traffic counter also includes unrelated outgoing traffic, so the 30-second installation result is an indicative rather than isolated per-flow measurement.

## Engineering interpretation

The workstation SMB result and the console FTP copy result demonstrate that the storage platform and wired network are capable of materially higher throughput than the initial direct SMB installation. The ordinary SMB copy was also slower than the alternative FTP copy.

This provides strong evidence of a client/protocol-path bottleneck in this workload. It does not establish the exact root cause within ezRemote, Samba, encryption or the console package installer. The protocol change was a validated mitigation for the observed throughput issue, rather than a definitive diagnosis of a software defect.

Direct installation remained slower than ordinary copying. Package installation and file transfer are distinct operations and should be benchmarked separately.

## Security and operational design

The alternative service was designed as a narrow-purpose internal endpoint, not a general-purpose file server.

- Kept the existing Samba service and repository ownership unchanged.
- Used a dedicated, non-administrative account with no interactive shell and a service-specific authentication profile.
- Configured read-only access and filesystem confinement to the console repository.
- Applied source-restricted firewall rules covering the control and passive data connections; validated the persistent configuration.
- Configured automatic service startup with a dependency on successful firewall startup.
- Reserved the console's network address to support the access policy.
- Retained the original service and firewall configuration backups.
- Avoided internet exposure and additional hardware purchases.

FTP does not provide transport encryption in this deployment. Source-address restrictions and directory confinement limit reachability and file operations but do not supply confidentiality or cryptographic peer authentication. This is a deliberate local-network trade-off, not a recommendation to expose FTP to untrusted networks. Credentials, addresses, access-policy specifics and complete configuration files are excluded from the public record.

The full operational procedure should be retained separately in accordance with the [Documentation Approach](../11-documentation-approach.md).

## Validation register

| Item | State |
| --- | --- |
| Existing SMB mapping and repository access | Validated |
| Direct console FTP authentication and directory browsing | Validated |
| Ordinary FTP file transfer and destination length | Validated |
| Improved direct installation throughput | Observed and measured |
| Read-only account and directory confinement | Configured; negative access tests not recorded |
| Source restrictions and persistent firewall syntax | Configured; live rules inspected |
| Automatic service enablement and firewall ordering | Verified in systemd |
| DHCP reservation | Configured |
| Temporary benchmark file removal | Confirmed |
| Full package installation and application launch | Pending |
| Reboot and automatic service recovery | Pending |
| Negative access tests from unauthorised clients | Pending |
| Cryptographic file-integrity comparison | Not performed |
| Save backup, restore and network gameplay workflows | Not validated |

## Follow-up

- Verify successful completion of an authorised package installation.
- Test recovery after a planned container reboot when no transfers are active.
- Test denied access and write operations from appropriate clients.
- Preserve the restricted operational runbook and configuration backups.
- Evaluate whether an encrypted alternative can deliver comparable performance.
- Resolve the unrelated Debian locale warnings during a separate maintenance window.

## Outcome

The project demonstrated a practical improvement to local package distribution using existing virtualisation, storage and networking resources. The key lesson was to measure each layer of the data path independently, distinguish file copying from application installation and introduce a narrowly scoped alternative service rather than change a healthy shared infrastructure indiscriminately.
