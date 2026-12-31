# Domain 2.2: Users, Groups & File Permissions (CompTIA Linux+ XK0-006)

## 1. Account & Group Configuration Files

| File Path | Purpose & Format |
| :--- | :--- |
| `/etc/passwd` | World-readable user account info (`username:x:UID:GID:GECOS:home_dir:shell`). |
| `/etc/shadow` | Root-only hashed passwords and password aging policies (`username:$6$hash:lastchg:min:max:warn:inactive:expire`). |
| `/etc/group` | Group definitions and secondary group members (`group_name:x:GID:user1,user2`). |
| `/etc/gshadow` | Secure group passwords and group administrators. |
| `/etc/skel/` | Skeleton directory copied into a new user's `/home/<user>` when `useradd -m` runs (contains `.bashrc`, `.profile`). |
| `/etc/login.defs` | System-wide defaults for UID/GID ranges (`UID_MIN 1000`), password expiration, and default `UMASK`. |
| `/etc/sudoers` & `/etc/sudoers.d/` | Controls which users/groups can run commands as root via `sudo` (**always edit with `visudo`**). |

- **Account Types by UID:**

  - `UID 0`: `root` (superuser).

  - `UID 1–999`: System/service accounts (`www-data`, `sshd`, `nobody`)—usually use `/sbin/nologin` or `/bin/false` as their shell.

  - `UID 1000+`: Standard human user accounts.

---

## 2. User & Group Management Commands

| Command | Purpose / What It Does |
| :--- | :--- |
| `useradd -m -s /bin/bash -G wheel jalisa` | Creates user `jalisa`, creates home directory (`-m`), sets shell (`-s`), and adds to secondary group (`-G`). |
| `usermod -aG docker jalisa` | **Appends** (`-aG`) user `jalisa` to a secondary group without removing existing group memberships. |
| `usermod -L jalisa` / `usermod -U jalisa` | Locks (`-L`, prepends `!` in `/etc/shadow`) or unlocks (`-U`) a user's password. |
| `userdel -r jalisa` | Deletes the user account **and** removes their `/home/jalisa` directory and mail spool (`-r`). |
| `groupadd devs` / `groupdel devs` | Creates or deletes a group. |
| `passwd jalisa` | Sets or changes a user's password. |
| `chage -l jalisa` | Displays password aging and expiration details (`-M 90` sets max days; `-E` sets account expiry). |
| `id jalisa` | Shows a user's UID, primary GID, and all secondary groups. |
| `su - jalisa` | Switches to `jalisa` with a full login shell and environment (`-` loads their profile and `HOME`). |
| `sudo -l` | Lists the exact `sudo` commands the current user is permitted to run. |

---

## 3. Standard Permissions (`chmod`, `chown`, `umask`)

- **Permission Values:** Read (`r` = `4`), Write (`w` = `2`), Execute (`x` = `1`).

- **Permission Scopes:** User/Owner (`u`), Group (`g`), Others (`o`), All (`a`).

- **Common Octal Modes:**

  - `755` (`rwxr-xr-x`): Standard for directories and executable scripts.

  - `644` (`rw-r--r--`): Standard for regular configuration and text files.

  - `600` (`rw-------`): Required for SSH private keys (`~/.ssh/id_ed25519`) and sensitive secrets.

- **Ownership Commands:**

  - `chown jalisa:devs file.txt` — Changes owner to `jalisa` and group to `devs` (`-R` applies recursively).

  - `chgrp devs file.txt` — Changes only the group ownership.

- **Default Permissions (`umask`):**

  - Subtract `umask` from `666` for new files and `777` for new directories.

  - Standard user `umask 0022` -> new files get `644` (`rw-r--r--`), new directories get `755` (`rwxr-xr-x`).

---

## 4. Special Permissions (SUID, SGID, Sticky Bit)

| Special Bit | Octal | Symbolic | Effect on Files vs. Directories |
| :--- | :--- | :--- | :--- |
| **SUID** (Set User ID) | `4000` | `u+s` (`rws`) | **Files:** Runs with the privileges of the **file owner** (e.g., `/usr/bin/passwd` runs as `root`). **Directories:** No effect. |
| **SGID** (Set Group ID) | `2000` | `g+s` (`rws`) | **Files:** Runs with the privileges of the **file's group**. **Directories:** Any new file/folder created inside inherits the **parent directory's group** (essential for shared team folders). |
| **Sticky Bit** | `1000` | `+t` (`rwt`) | **Files:** Ignored on modern Linux. **Directories:** Users can create files, but **can only delete/rename files they own** (e.g., `/tmp` has mode `1777`). |

- *Note on Capital `S` or `T` (`rwS`, `rwT`):* Indicates the special bit is set, **but** the underlying execute (`x`) bit is missing.

---

## 5. Access Control Lists (ACLs) & File Attributes

When standard `u/g/o` permissions aren't granular enough (e.g., giving two specific users different permissions on the same file), use POSIX ACLs:

- `getfacl file.txt` — Displays the current standard permissions and extended ACL entries (`+` appears at the end of `ls -l` permissions).

- `setfacl -m u:alex:rw file.txt` — Grants user `alex` read/write access (`-m` = modify).

- `setfacl -m g:devs:rx /shared` — Grants group `devs` read/execute access.

- `setfacl -m d:g:devs:rwx /shared` — Sets a **default ACL** (`d:`) so all future files created in `/shared` inherit those permissions.

- `setfacl -x u:alex file.txt` — Removes `alex`'s specific ACL entry (`-b` removes all extended ACLs).

- **Immutable File Attribute (`chattr` / `lsattr`):**

  - `chattr +i important.conf` — Makes a file **immutable** so not even `root` can modify, rename, or delete it until `chattr -i` is run.

---

## 6. Exam Tips & Troubleshooting Gotchas

- **Never Forget `-a` with `usermod -G`:** Running `usermod -G docker jalisa` (without `-a`) **overwrites** all of `jalisa`'s existing secondary groups (such as `wheel`/`sudo`), locking her out of admin access. Always use `usermod -aG`.

- **Group Changes Not Taking Effect:** After adding a logged-in user to a new group, they must log out and back in (or run `newgrp <group>`) for the new group membership to apply to their active session.

- **Directory Execute (`x`) Bit:** A user cannot `cd` into a directory or access files inside it unless they have the **execute (`x`)** bit on that directory—even if they have read (`r`) permission.

- **Safe `sudoers` Editing:** Always edit `/etc/sudoers` using `visudo`, which checks for syntax errors before saving so you don't break `sudo` system-wide.
