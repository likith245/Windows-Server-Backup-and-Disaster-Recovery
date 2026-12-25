# Windows-Server-Backup-and-Disaster-Recovery
Windows Server 2025 backup, Bare Metal Recovery and disaster recovery lab using Windows Server Backup, Active Directory and VMware Workstation.
# Windows Server Backup and Bare Metal Disaster Recovery

## Project Overview

This project demonstrates the implementation of Windows Server backup and disaster recovery in a virtualised enterprise lab environment using Windows Server 2025 and VMware Workstation.

The project focuses on full server backup, file-level recovery, Bare Metal Recovery (BMR), scheduled backups and troubleshooting recovery-related storage issues.

A Windows Server 2025 Domain Controller (DC01) was used to simulate an operating system disk failure and recover the server using a previously created system image.

## Project Objectives

- Configure Windows Server Backup.
- Implement dedicated backup storage.
- Perform full server backups.
- Practise file-level recovery.
- Simulate operating system disk failure.
- Perform Bare Metal Recovery.
- Troubleshoot backup and recovery errors.
- Validate server functionality after recovery.
- Configure and manage scheduled backups.

## Technologies Used

| Technology | Purpose |
|---|---|
| Windows Server 2025 | Server operating system |
| VMware Workstation | Virtualisation platform |
| Windows Server Backup | Backup and recovery |
| Active Directory Domain Services | Identity and authentication |
| DNS Server | Domain name resolution |
| Windows Recovery Environment | System image recovery |
| DiskPart | Storage diagnostics |
| NTFS | Backup storage file system |

## Lab Architecture

![Lab Architecture](architecture/lab-architecture.png)
## Lab Architecture

```mermaid
flowchart TD
    subgraph VMware["VMware Workstation"]
        DC["DC01 - Windows Server 2025<br/>Active Directory & DNS"]
        OS["Primary OS Disk<br/>Windows Server"]
        BK["100 GB Backup Disk<br/>NTFS - WindowsImageBackup"]
        WSB["Windows Server Backup"]
        ISO["Windows Server 2025 ISO<br/>Windows Recovery Environment"]
        RD["Replacement OS Disk"]

        DC --> OS
        DC --> WSB
        WSB -->|Full Server Backup| BK
        ISO -->|System Image Recovery| RD
        BK -->|Bare Metal Recovery| RD
    end
```

## Lab Environment

| Component | Configuration |
|---|---|
| Server Name | DC01 |
| Operating System | Windows Server 2025 |
| Hypervisor | VMware Workstation |
| Server Roles | AD DS and DNS |
| Backup Disk | 100 GB |
| File System | NTFS |
| Backup Software | Windows Server Backup |
| Recovery Media | Windows Server 2025 ISO |

## Project Implementation

### 1. Backup Storage Configuration

- Added a dedicated virtual hard disk.
- Initialised the disk using Disk Management.
- Configured an NTFS backup volume.
- Verified backup storage availability.

### 2. Windows Server Backup Installation

- Installed Windows Server Backup using Server Manager.
- Configured the backup infrastructure.
- Selected the dedicated backup volume.

### 3. Full Server Backup

- Configured a full server backup using Backup Once.
- Backed up the operating system, Active Directory, DNS and critical system components.
- Verified successful backup completion.
- Confirmed the availability of the WindowsImageBackup directory.

### 4. File-Level Recovery

- Simulated accidental file deletion.
- Used the Windows Server Backup recovery wizard.
- Restored selected files from the backup.

### 5. Simulated Operating System Failure

- Shut down the domain controller.
- Disconnected the original operating system disk.
- Preserved the existing backup disk.
- Configured a replacement virtual hard disk.
- Booted using Windows Server 2025 installation media.

### 6. Bare Metal Recovery

- Accessed Windows Recovery Environment.
- Selected System Image Recovery.
- Located the previously created DC01 backup.
- Configured the destination disk.
- Restored the server operating system and backed-up system components.

### 7. Troubleshooting and Incident Resolution

During the recovery process, the following error was encountered:

**Error Code: 0x80042414**

Windows could not identify a suitable destination disk for system image recovery.

#### Troubleshooting Steps

- Accessed Command Prompt through Windows Recovery Environment.
- Used DiskPart to inspect available disks.
- Verified disk availability and online status.
- Confirmed the presence of the WindowsImageBackup directory.
- Identified issues with the recovery destination disk configuration.
- Corrected the replacement disk configuration.
- Retried System Image Recovery.

#### Diagnostic Commands

```cmd
diskpart
list disk
list volume
exit
dir C:\WindowsImageBackup
```

#### Resolution

The recovery destination disk configuration was corrected, allowing Windows System Image Recovery to complete successfully.

The domain controller subsequently booted to the Windows login screen without requiring manual operating system installation.

### 8. Post-Recovery Validation

The following components are included in the post-recovery validation checklist:

- Windows Server startup
- Administrator authentication
- Server hostname and network configuration
- Active Directory users and groups
- Organisational units
- DNS zones and records
- Group Policy Objects
- SYSVOL and NETLOGON shares
- Critical Windows services
- Event Viewer logs
- Domain client authentication

### 9. Scheduled Backup Management

- Configured scheduled full server backups.
- Selected backup frequency and destination.
- Managed the backup schedule using the graphical interface.
- Disabled scheduled backups after completing the lab.

## Disaster Recovery Concepts

| Concept | Description |
|---|---|
| Full Server Backup | Backup of server volumes and critical system components |
| Bare Metal Recovery | Restoration of a system onto a replacement disk without manual OS installation |
| System State | Critical system components, including Active Directory on a domain controller |
| RPO | Maximum acceptable data loss measured in time |
| RTO | Target time for restoring a service |
| VSS | Volume Shadow Copy Service |
| WinRE | Windows Recovery Environment |



## Skills Demonstrated

- Windows Server Administration
- Backup and Disaster Recovery
- Bare Metal Recovery
- Active Directory Infrastructure
- Storage Configuration
- Disk Management
- Windows Recovery Environment
- Incident Troubleshooting
- Backup Scheduling
- Technical Documentation

## Key Learnings

- Importance of maintaining reliable system backups.
- Differences between file-level recovery and Bare Metal Recovery.
- Recovery destination disk requirements.
- Troubleshooting storage-related recovery failures.
- Importance of post-recovery validation.
- Importance of independent and protected backup storage.

## Future Enhancements

- Active Directory System State Backup and Recovery.
- Authoritative and non-authoritative AD recovery.
- Veeam Backup and Replication.
- Immutable backup repositories.
- Implementation of the 3-2-1 backup strategy.
- Recovery Time Objective and Recovery Point Objective testing.

## Conclusion

This project demonstrates practical experience in Windows Server backup administration, disaster recovery and infrastructure troubleshooting.

The successful restoration of a Windows Server 2025 domain controller following a simulated operating system disk failure highlights the importance of backup planning, recovery procedures and system validation in enterprise environments.

## Author

Likith Umesh

- [LinkedIn](https://www.linkedin.com/in/likithu)
- [GitHub](https://github.com/likith245)

## Disclaimer

This project was conducted in an isolated virtual lab environment for educational and professional development purposes.
