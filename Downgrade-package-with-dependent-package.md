# How to downgrade a Synology DSM package that has dependent packages

## Initial Situation
- Package SAN Manager (aka `ScsiTarget`) version `1.0.09-0305` from DSM 7.2
- Package SAN Manager (aka `ScsiTarget`) version `1.0.10-0314` from DSM 7.2.1
- The DSM downgrade caused `SAN Manager` to fail to start due to not being compatible with DSM 7.2.
- Uninstalling `SAN Manager` via SSH fails due to dependant packages Snapshot Replication and Virtual Machine Manager (even though I've uninstalled Snapshot Replication and Virtual Machine Manager via SSH).
- Unable to do manual package install of `ScsiTarget` version `1.0.09-0305` because newer version is installed.

## Problem
Synology DSM is not capable of downgrading individual packages and you can not uninstall a package (to install the older version), when there are packages installed that depend on the package to be downgraded.
Uninstalling the depending packages is often not an option or the last way to go.

## Prepare
- **Do a full system and data backup - just in case**
- Enable SSH server on the Synology via [Control Center -> Terminal & SNMP].
- Download the older package version here: https://archive.synology.com/download/Package
- Disable automatic updates entirely or for the package that you want to downgrade.

## How to downgrade
1. Log into your Synology via SSH as an administrative user.
2. Go to package directory  
Navigate to `/var/packages/` and find the directory of your package, that has a dependency on the package to downgrade, in my case: `ScsiTarget` in `/var/packages/ScsiTarget`
3. Backup the `INFO` file
4. Open the INFO file with vim and find the dependency-line, in my case:  
`install_dep_packages="PythonModule"` 

Change:
`version="1.0.10-0314"`

To and save:
`version="1.0.09-0305"`

Open Package Center and click Repair for SAN Manager.
Package Center will download and install SAN Manager 1.0.09-0305


remove the line and save the file.
5. Repeat step 4 for all packages, that depend on your package to downgrade.
6. Open the Package Center in your web browser and uninstall the package to downgrade, in my case `Python Modules`  
7. Install the old version of your package via Package Center or via SSH `synopkg install <package-file>.spk`
8. Replace the modified `INFO` file with your backup, or insert the removed line yourself.
9. Start the failed package via Package Center.