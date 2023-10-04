# How to roll back from 7.2.1 to 7.2 Update 3

**NOTES:** 
- Disable Secure Signin first or you may not be able to login.
- Backup your important data and settings... just in case.

# Steps to roll back from 7.2.1 to 7.2 Update 3

1. Edit /etc/defaults/VERSION to change these lines
   ```
   micro="0"
   buildnumber="64569"
   base="64569"
   productversion="7.2"
   ```

2. Manual DSM Install to "7.2 with Update 1". 

   - During installation DSM will update itself to "7.2 Update 3".

3. Once NAS has finished rebooting refresh the browser and login. It didn't auto-refresh like normal.

3. Uninstall incompatible packages from Package Center that are shown as needing Repair.

   For me I only had these 2 packages. You may have different packages.
   ```
   Synology Photos
   Synology Application Service
   ```

4. Uninstall incompatible default packages via SSH:
   ```
   synopkg uninstall StorageManager
   synopkg uninstall QuickConnect
   synopkg uninstall ScsiTarget
   synopkg uninstall SecureSignIn
   ```

5. Re-install "7.2 with Update 1" again to install the correct default package versions.
   ```
   Edit /etc/defaults/VERSION again.
   Manual DSM Install to "7.2 with Update 1".
   ```

6. Re-install any packages you uninstalled in step 3:

   For me I only had these 2 packages. You may have different packages.
   ```
   Synology Photos
   Synology Application Service
   ```
