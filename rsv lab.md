# AZ-104 Monitoring and Backup Lab

This project documents a hands-on Azure lab focused on backup, restore, monitoring foundations, and troubleshooting during a Recovery Services Vault workflow. It was built as practical AZ-104 preparation, with emphasis on understanding not only the happy path but also the operational issues that appeared during execution.

## Lab objective

The goal of this lab was to build a small Azure environment, protect a virtual machine with Azure Backup, validate the creation of recovery points, restore the VM, and troubleshoot real issues that appeared during backup and post-restore access.

## Architecture used

The lab used the following components:

- One Azure resource group for the whole exercise.
- One Log Analytics workspace in the same resource group.
- One virtual network and subnet.
- One virtual machine used as the protected workload.
- One Recovery Services vault used to store backup data and recovery points.

Keeping the resources together made cleanup easier and reduced the chance of missing dependencies during the lab.

## What was practiced

This lab covered several core AZ-104 areas at the same time:

- Resource organization.
- Virtual network and subnet deployment.
- VM deployment.
- Recovery Services vault creation.
- Azure VM backup enablement.
- Backup policy basics.
- Backup job monitoring.
- Restore testing.
- Post-restore network troubleshooting.

## Main implementation flow

### 1. Create the lab foundation

A dedicated resource group was created first, followed by a Log Analytics workspace. The workspace was placed in the same resource group for simplicity and easier management.

### 2. Deploy the workload

A virtual network and subnet were created, then a VM was deployed into that subnet. A small VM size was enough for the lab because the main objective was management and recovery practice rather than performance testing.

### 3. Verify access to the original VM

An SSH connection was tested against the original VM immediately after deployment to confirm that the machine was reachable and correctly configured before backup was enabled. This established a clean baseline so later restore-access issues could be compared against a known working state.

### 4. Create the Recovery Services vault

A Recovery Services vault was created in the same region as the VM. This was important because backup configuration depends on the vault being correctly placed before protection is enabled.

### 5. Enable backup for the VM

Backup was configured from inside the Recovery Services vault by selecting the Azure Virtual Machine workload type and attaching the VM to a backup policy.

### 6. Verify backup and recovery points

After backup was enabled, the job status and backup items were reviewed until a recovery point became available.

### 7. Start a restore test

A restore operation was launched to validate that the backup was not only present but actually usable.

### 8. Verify access to the restored VM

An SSH connection was tested against the newly restored VM to confirm that the restored workload was operational, reachable, and usable beyond the portal status alone. This step turned the restore from a visible resource into a validated recovery result.

### 9. Clean up the lab

After the restore and connectivity checks were complete, the entire resource group was deleted to avoid unnecessary ongoing cost. This final cleanup step is an important part of responsible Azure lab work, especially when creating compute, storage, and backup-related resources.

## Problems encountered and how they were solved

### Problem 1: Backup failed because another backup was already running

#### What happened

A manual backup was triggered while another backup job was still in progress, which caused the job to fail.

#### Symptoms

The backup job showed a failure state, but the root cause was not an infrastructure issue. It was an operational conflict caused by overlapping backup attempts.

#### Resolution

The running backup job was left alone until completion, and no additional backup was triggered during the active job.

#### Thought process behind the solution

The first concern was whether the failure meant agent, extension, or vault misconfiguration. After checking the actual context, the failure pattern matched a simpler explanation: the platform was already processing a backup for the same VM. That shifted the reasoning away from deep troubleshooting and toward job-state awareness. The lesson was that not every failed job is a technical fault; sometimes it is caused by operator timing.

#### AZ-104 takeaway

Always check job state before starting troubleshooting. A failed action can still reflect a healthy service if the action conflicted with an operation already in progress.

### Problem 2: Restored VM was not reachable and access assumptions were misleading

#### What happened

After restore, the new VM was created successfully, but remote access failed. At first, the issue looked like it might be related to credentials, SSH keys, or a broken restore.

#### Initial suspicion

The first suspicion was that the restore itself had failed, or that the restored VM no longer trusted the same access method as the original machine.

#### Actual root cause

The subnet used by the restored VM was not associated with the expected Network Security Group, so the required access rules were not being applied. The access method was not the real problem; the network path was.

#### Resolution

The subnet/NSG relationship was corrected, and connectivity started working.

#### Thought process behind the solution

The logic used here was to separate the problem into layers instead of changing multiple things at once.

First, the VM existed and the restore had completed, which suggested that compute and disk recovery were successful. That made it less likely that the restore itself was broken.

Second, the troubleshooting focus moved to access. At that stage, there was uncertainty about whether the same SSH key should still work on the restored VM. The useful distinction was that a private key on the client side and trust on the server side are separate concerns. A restored VM may still preserve the same authorized key and user configuration, but that only matters if the network path to the VM is open.

Third, the symptom changed the direction of analysis. A timeout points more strongly to a network issue than to an authentication failure. That shifted the investigation away from credentials and toward connectivity: subnet placement, NSG association, and effective security rules.

The final clue was that the restored VM was healthy enough to exist, but unreachable until the subnet received the correct NSG association. Once that was corrected, access worked without needing to treat the key as the primary problem.

#### AZ-104 takeaway

When a restored VM is unreachable, do not jump straight to credentials. Validate the problem in layers:

- Restore completion.
- VM running state.
- Network path.
- NSG association.
- Effective rules.
- Only then authentication and guest access.

## Key lessons learned

### Backup lessons

- Creating a vault does not automatically protect VMs.
- VM protection must be explicitly enabled.
- Backup job failures are not always platform faults.
- One failed action can still be caused by correct platform behavior if another job is already running.

### Restore lessons

- A successful restore must be validated operationally, not just visually in the portal.
- Recovery points are only part of the story; actual restore usability matters.
- A restored VM may require separate access troubleshooting even when the restore itself succeeds.

### Networking lessons

- Network Security Group placement matters at both subnet and NIC level.
- A restored VM can be healthy but unreachable.
- Timeout symptoms usually point to network path issues before credential issues.

### Troubleshooting lessons

- Separate the problem into layers: platform, backup, compute, network, authentication.
- Check the simplest operational explanation before assuming a deeper technical failure.
- Use symptoms to narrow the fault domain before making changes.

## Final result

The lab ended successfully with:

- A protected VM.
- A completed backup.
- A valid recovery point.
- A restore operation started and validated far enough to confirm practical recoverability.
- A restored VM made accessible after resolving the NSG/subnet issue.

## Why this project is useful for AZ-104

This lab is useful because it goes beyond a clean tutorial flow. It includes the real admin work that AZ-104 expects: understanding service scope, enabling protection properly, interpreting backup behavior, validating recovery, and troubleshooting network access after restore.

## Suggested repo placement

This document fits well in one of these locations:

- `projects/az104-monitoring-backup-lab.md`
- `labs/azure-backup-restore-lab.md`
- `README.md` section under an AZ-104 projects folder

## Short summary for the repo README

Built a hands-on Azure backup and restore lab using a VM, Log Analytics workspace, virtual network, and Recovery Services vault. Practiced backup enablement, recovery point validation, restore testing, and troubleshooting of overlapping backup jobs and post-restore NSG/subnet connectivity issues.
