# How to Give Grafana Alloy Read Access to Application Logs That Rotate Under Another User

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Grafana Alloy, Linux, File Permissions, Log Rotation

Description: Give Alloy scoped access to Linux application logs and preserve that access when logrotate or the application creates replacement files.

A log collector that works until midnight often has a file-creation problem. Someone granted Alloy access to yesterday's inode, then rotation created a different file with different permissions. Restarting Alloy may expose the problem sooner, but it does not fix the replacement file.

This guide covers Linux installations using a dedicated service account. Windows uses service identities and NTFS ACLs; Linux `setfacl`, systemd, and logrotate commands do not apply there.

## Identify the account and the inaccessible path

Start with the actual service definition, including overrides:

```bash
systemctl show alloy -p User -p Group -p SupplementaryGroups -p MainPID
systemctl cat alloy
namei -l /var/log/myapp/app.log
getfacl -p /var/log/myapp /var/log/myapp/app.log
sudo -u alloy test -r /var/log/myapp/app.log
```

Substitute the service account reported by systemd. The `test` command prints nothing; exit status zero means the account can read the file in that command's environment. It does not reproduce the service's mount namespace or SELinux domain.

Directories require search permission to traverse. A glob also requires access to enumerate the directory. A readable `app.log` under an inaccessible parent is still unreachable. Check every parent shown by `namei`, especially when logs live below an application's private home directory.

Grafana's [Linux permissions guide](https://grafana.com/docs/alloy/latest/access_permissions/linux/) recommends ACLs for application logs owned by other users. This lets the application retain ownership while Alloy receives narrowly scoped read access.

## Set access for existing and future files

After confirming that this directory contains the logs Alloy should read, grant directory traversal and file reads separately:

```bash
sudo find /var/log/myapp -type d -exec setfacl -m u:alloy:rx {} +
sudo find /var/log/myapp -type f -exec setfacl -m u:alloy:r-- {} +
sudo find /var/log/myapp -type d -exec setfacl -d -m u:alloy:rx {} +
```

The first two commands affect existing objects. The third sets default ACLs on existing directories for subsequently created children. Newly created subdirectories can inherit defaults. These commands do not follow symlinks by default; inspect any symlink destination separately.

Default ACLs are not an unconditional permission override. The [Linux ACL specification](https://man7.org/linux/man-pages/man5/acl.5.html) explains that the creation mode restricts inherited permissions. If a writer explicitly creates a file with mode `0600`, an inherited named-user ACL may have no effective read permission because the ACL mask is empty. `getfacl` exposes the effective permissions. A later `chmod` can also change the mask.

Do not add a broad mask adjustment without reviewing other named entries: widening the mask can activate their permissions too. Correct the creating application's mode or the rotation policy, then inspect the result.

## Fix the process that creates the replacement

Determine whether logrotate creates the new file, the application reopens and creates it, or the application rotates files internally. For a service named `myapp` with an existing `myapp` user and group, a rename-and-create policy could contain:

```text
/var/log/myapp/app.log {
    daily
    rotate 7
    missingok
    notifempty
    create 0640 myapp myapp
}
```

This is the file-creation portion of a policy. Add the application's documented reopen action when required; a generic reload signal is not supported by every application. With a suitable default ACL, mode `0640` leaves room for named-user read access while preserving application ownership.

The [logrotate manual](https://man7.org/linux/man-pages/man8/logrotate.8.html) distinguishes `create` from `copytruncate`. With `copytruncate`, the original file remains and `create` has no effect. Copy-and-truncate also has a potential loss window; do not switch rotation methods merely to hide an ownership problem.

Review the policy without rotating production files:

```bash
sudo logrotate --debug /etc/logrotate.d/myapp
```

Then exercise an actual rotation in staging. Check both the renamed file and its replacement with `getfacl`, append an identifiable application event, and confirm Alloy reads it. A file moved into the directory from elsewhere does not acquire its destination's default ACL merely by being renamed.

## Confirm discovery and service visibility

A minimal Alloy file source can use built-in discovery:

```alloy
loki.source.file "application" {
  targets = [{ __path__ = "/var/log/myapp/*.log", job = "myapp" }]
  file_match {
    enabled = true
  }
  forward_to = [loki.echo.check.receiver]
}

loki.echo "check" {}
```

Use echo only for a controlled diagnostic because it prints log contents. The [file-source reference](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.source.file/) explains discovery and stored positions. Avoid deleting positions to repair permissions; doing so can replay old files. Keep the production component identity and storage path stable.

If the account-level test succeeds but the service still fails, inspect `ProtectHome`, `InaccessiblePaths`, private temporary directories, and bind mounts. [systemd's execution documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html) describes these filesystem views. A read-only mount permits reads; `ReadWritePaths` is not a substitute for an ACL. Also inspect SELinux or AppArmor denial logs on systems that use them.

The acceptance test is a successful read after replacement, followed by a successful service restart using the same storage. That proves access survives the events that originally broke collection.
