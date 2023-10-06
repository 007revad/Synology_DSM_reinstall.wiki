## How to roll back from 7.2.1 to 7.2 Update 3 without losing your data

### Important Notes:
- If you use 2FA or Passwordless Sign-In you should temporarily disable them or you may not be able to login.
- Backup your important data and settings... just in case.

### Steps to roll back from 7.2.1 to 7.2 Update 3

1. Edit /etc/defaults/VERSION to change these lines
   ```
   micro="0"
   buildnumber="64569"
   base="64569"
   productversion="7.2"
   ```

2. Do a Manual DSM Update to "7.2 with Update 1". 

   - During installation DSM will update itself to "7.2 Update 3".

3. Once the NAS has finished rebooting refresh the browser and login. It won't auto-refresh like normal.

   You'll notice some things are currently broken because they are 7.2.1 versions:
   - Storage Manager will be broken (because the DSM 7.2.1 Storage Manager package is still installed).
   - Some packages show in Package Manager as needing repair but they cannot be repaired.
   - Some default packages show in Package Manager as incompatible.

4. Uninstall the packages from Package Center that are shown as needing Repair.

   I only had these 2 packages. You may have different packages.

   - Synology Photos
   - Synology Application Service

5. Uninstall incompatible default packages via SSH:
   ```
   synopkg uninstall StorageManager
   synopkg uninstall QuickConnect
   synopkg uninstall ScsiTarget
   synopkg uninstall SecureSignIn
   ```

6. Re-install "7.2 with Update 1" again to install the correct default package versions.

   - Edit /etc/defaults/VERSION again.
   - Do a Manual DSM Update to "7.2 with Update 1" again.

7. Re-install any packages you uninstalled in step 3:

   I only had these 2 packages. You may have different packages.

   - Synology Photos
   - Synology Application Service

