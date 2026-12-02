# Ubuntu Linux Command Line & Git Exam — Solutions

Worked solutions for the **Ubuntu Linux Command Line & Git Exam** (Sections A–E, 100 marks).
Every practical question has the exact terminal command(s); explanation and troubleshooting
questions have a short written answer. Safe commands (permissions, `find`, `awk`, `tar`, links,
`umask`, all Git workflows) were run in a temporary workspace to confirm the output shown.
Commands that need root, other users or a remote (`chown`, `usermod`, `setfacl`, `git push`) are
documented but were not executed.

| Section | Topic | Questions | Marks |
| :-- | :-- | :-- | :-- |
| [A](#section-a--basic-linux-commands) | Basic Linux commands | Q1–Q10 | 10 |
| [B](#section-b--intermediate-linux-commands) | Intermediate Linux commands | Q11–Q15, Q18–Q20 | 15 |
| [C](#section-c--advanced-linux-commands) | Advanced Linux commands | Q21–Q22, Q25–Q30 | 20 |
| [D](#section-d--linux-permissions-and-ownership) | Permissions and ownership | Q31–Q40 | 25 |
| [E](#section-e--git-and-real-world-troubleshooting) | Git and troubleshooting | Q41–Q50 | 30 |

## Notes about the exam file

- **Missing questions:** Q16, Q17, Q23 and Q24 do not exist in the exam file (numbering jumps
  Q15 → Q18 and Q22 → Q25), so they are not answered here.
- **Q22:** the "expected output" in the source is garbled (the text `Owner: ahmed · Group: robotics ·
  File: launch.sh` from Q31 was pasted into it). The intended output is just:
  `robot1` and `robot3`.
- **Q31:** the permission table is scrambled in the source. The intended reading is:
  `-rwxr-x---`, owner `ahmed`, group `robotics`, file `launch.sh`; the three "Value = ?" boxes are
  the digits for owner (`rwx`), group (`r-x`) and others (`---`).
- **Q45:** the commit-history diagram is missing. Assumed history: a linear chain
  `A ← B ← C ← D` with `HEAD` (and the branch) on `D`.
- **Q47:** the commit-history diagram is missing. Assumed history: `main` and `feature` have
  diverged from a common commit `C` (`main` has one extra commit `M`; `feature` has `F1`, `F2`).
  Diagrams for both scenarios are drawn in the answer.

---

## Section A — Basic Linux commands

### Q1 — Current working directory

```bash
pwd
```

### Q2 — List all files with permissions, sizes and ownership

```bash
ls -la          # add -h for human-readable sizes: ls -lah
```

`-l` long format (permissions, owner, group, size, date), `-a` includes hidden files (dotfiles).

### Q3 — Directory structure with a single command

```bash
mkdir -p robot_ws/{src/{navigation,localization},config,logs}
```

`-p` creates parents as needed; brace expansion builds all branches at once.

### Q4 — Three empty files with one command

```bash
touch main.cpp config.yaml README.md
```

### Q5 — Copy `robot_ws` into `backup`

```bash
mkdir -p backup
cp -r robot_ws backup/        # result: backup/robot_ws/...
# or preserve permissions and timestamps:
cp -a robot_ws backup/
```

`-r` is required to copy directories.

### Q6 — Rename `config.yaml`

```bash
mv config.yaml robot_config.yaml
```

### Q7 — Last 20 lines of `system.log`

```bash
tail -n 20 system.log
```

### Q8 — Absolute path of the Python 3 executable the shell would run

```bash
command -v python3        # e.g. /usr/bin/python3
which python3             # equivalent
readlink -f "$(command -v python3)"   # optional: resolve symlinks to the real file
```

### Q9 — `cd /`, `cd ~`, `cd ..`, `cd -`

| Command | Meaning |
| :-- | :-- |
| `cd /` | Go to the **root** of the filesystem (absolute path `/`). |
| `cd ~` | Go to the current user's **home** directory (`$HOME`, e.g. `/home/ahmed`). Plain `cd` does the same. |
| `cd ..` | Go to the **parent** of the current directory (one level up). |
| `cd -` | Go back to the **previous** directory (`$OLDPWD`) and print it; useful to toggle between two directories. |

### Q10 — Manual and usage information for `chmod`

```bash
man chmod          # full manual page (q to quit)
chmod --help       # short usage summary
info chmod         # GNU info manual (coreutils)
```

---

## Section B — Intermediate Linux commands

### Q11 — All `.cpp` files in the home directory (recursively)

```bash
find ~ -type f -name "*.cpp" 2>/dev/null
```

### Q12 — Recursively search for `ERROR` in `.log` files, ignoring case

```bash
grep -rniw --include="*.log" "ERROR" /path/to/dir
```

`-r` recursive, `-i` ignore case, `-n` show line numbers, `-w` whole word only (drop `-w` to also
match `ERRORS`, `error_code`, …), `--include` restricts the search to `*.log` files.

### Q13 — Count lines containing `WARNING` in `robot.log`

```bash
grep -c "WARNING" robot.log
# equivalent: grep "WARNING" robot.log | wc -l
```

`-c` counts matching **lines** (not occurrences).

### Q14 — `>` versus `>>`

```bash
echo "Robot started" > robot.log     # overwrite
echo "Robot started" >> robot.log    # append
```

- `>` **truncates** `robot.log` (creates it if missing) and writes the text, so the file only
  contains the new text; previous content is lost.
- `>>` **appends** to the end of the file (creates it if missing) and keeps existing content.

### Q15 — Separate files for stdout and stderr

```bash
python3 navigation.py > output.log 2> errors.log
```

`>` redirects file descriptor 1 (stdout), `2>` redirects descriptor 2 (stderr).

### Q18 — Free disk space and size of `robot_ws`

```bash
df -h            # free/used space per filesystem (df -h . for the current partition)
du -sh robot_ws  # total size of the directory, human-readable
```

### Q19 — Compress and extract

```bash
tar -czf robot_backup.tar.gz robot_ws        # create (c), gzip (z), file (f)
tar -xzf robot_backup.tar.gz                 # extract in the current directory
tar -xzf robot_backup.tar.gz -C /target/dir  # extract somewhere else
tar -tzf robot_backup.tar.gz                 # optional: list contents without extracting
```

### Q20 — Shell symbols

| Symbol | Purpose | Example |
| :-- | :-- | :-- |
| `\|` | **Pipe**: sends the stdout of the left command to the stdin of the right command. | `ps aux \| grep python` |
| `&&` | **AND**: run the next command only if the previous one **succeeded** (exit status 0). | `mkdir build && cd build` |
| `\|\|` | **OR**: run the next command only if the previous one **failed** (non-zero status). | `cd robot_ws \|\| echo "robot_ws missing"` |
| `&` | Run the command in the **background** and return the prompt immediately. | `python3 navigation.py &` |
| `*` | **Glob wildcard**: matches any string of characters (including none) in file names. | `ls *.log`, `rm -- *.tmp` |
| `$` | **Expansion**: variable (`$HOME`), command substitution (`$(date)`), last exit status (`$?`). | `echo "Hello $USER, today is $(date +%F)"` |

---

## Section C — Advanced Linux commands

### Q21 — Files larger than 500 MB in `/home`, without permission errors

```bash
find /home -type f -size +500M 2>/dev/null
# with sizes (optional):
find /home -type f -size +500M -exec ls -lh {} + 2>/dev/null
```

`2>/dev/null` discards stderr, where `Permission denied` messages are printed.

### Q22 — Active robots with battery above 70

`robots.txt` is comma-separated (`name,status,battery`).

```bash
awk -F, '$2=="active" && $3>70 {print $1}' robots.txt
```

Output:

```
robot1
robot3
```

`-F,` sets the field separator; the condition tests status (field 2) and battery (field 3,
compared numerically); `print $1` prints the name.

### Q25 — Symbolic and hard links

```bash
touch original.txt
ln original.txt hardlink.txt       # hard link
ln -s original.txt symlink.txt     # symbolic link
rm original.txt
```

Result (checked with `ls -li`):

```
before rm:
1237049 -rw-r--r-- 2 user user  3  hardlink.txt
1237049 -rw-r--r-- 2 user user  3  original.txt
1237050 lrwxrwxrwx 1 user user 12  symlink.txt -> original.txt

after rm original.txt:
1237049 -rw-r--r-- 1 user user  3  hardlink.txt          <- still works
1237050 lrwxrwxrwx 1 user user 12  symlink.txt -> original.txt   <- dangling
```

- **`hardlink.txt` still works; `symlink.txt` is broken** (`cat` reports *No such file or
  directory*).
- A file's data and metadata live in an **inode**. A file name is just a directory entry that
  points to an inode number. A **hard link** is another name for the *same inode* (same inode
  number, link count 2). `rm` only removes one name and decrements the link count; the data is freed
  only when the count reaches 0 (and nothing has the file open). Hard links cannot cross
  filesystems and cannot point to directories.
- A **symbolic link** is a *separate inode* whose content is the **path text** `original.txt`. It
  is resolved by name each time it is used; once that name is gone it dangles.

### Q26 — Network troubleshooting for a ROS 2 application

```bash
ip addr show                 # local IP addresses (or: hostname -I)
ip link show                 # network interfaces and their state (or: ip -br link)
ping -c 4 192.168.1.50       # connectivity to the remote host (replace with its IP)
ip route                     # routing table (or: ip route show / route -n)
ss -tulpn                    # listening TCP (-t) and UDP (-u) ports with processes (-p)
```

ROS 2-specific extras: `echo $ROS_DOMAIN_ID` (must match on both machines),
`ros2 multicast receive` on one machine and `ros2 multicast send` on the other (tests DDS
discovery), `sudo ufw status` (firewall), and make sure both machines are on the same subnet.

### Q27 — Find and delete `.log` files older than seven days

```bash
# 1. Display the matching files first
find ~/robot_ws/logs -type f -name "*.log" -mtime +7

# 2. Delete them (only after reviewing the list)
find ~/robot_ws/logs -type f -name "*.log" -mtime +7 -delete
```

`-mtime +7` means last modified more than 7 × 24 h ago.

### Q28 — System resources while Gazebo is slow

```bash
top -o %CPU                          # CPU per process, sorted by CPU (or: htop)
ps aux --sort=-%cpu | head           # CPU per process, snapshot
ps aux --sort=-%mem | head           # RAM per process, snapshot (or: top -o %MEM)
free -h                              # available memory (see the "available" column)
nvidia-smi                           # NVIDIA GPU utilisation and memory (watch -n 1 nvidia-smi)
df -h                                # disk usage per filesystem
du -sh ~/* 2>/dev/null | sort -h     # optional: which folders are large
ps aux --sort=-%mem | head -n 6      # five processes using the most memory (+1 header line)
```

### Q29 — Bash backup script

Save as `backup_robot_ws.sh`, then `chmod +x backup_robot_ws.sh` and run `./backup_robot_ws.sh`.

```bash
#!/usr/bin/env bash
# backup_robot_ws.sh - back up ./robot_ws into a dated .tar.gz
set -euo pipefail

SRC_DIR="robot_ws"

if [[ ! -d "$SRC_DIR" ]]; then
    echo "Error: directory '$SRC_DIR' does not exist in $(pwd)" >&2
    exit 1                                   # non-zero exit status
fi

BACKUP_FILE="${SRC_DIR}_backup_$(date +%Y-%m-%d_%H-%M-%S).tar.gz"
tar -czf "$BACKUP_FILE" "$SRC_DIR"
echo "Backup created: $BACKUP_FILE"
```

Tested: without `robot_ws` it prints the error and exits with status 1; with it, it creates e.g.
`robot_ws_backup_2026-12-02_11-11-04.tar.gz` and exits with 0.

### Q30 — Command analysis

```bash
ps aux | sort -nrk 3 | head -n 5
```

| Part | Meaning |
| :-- | :-- |
| `ps aux` | Lists **all** processes: `a` = processes of all users, `u` = user-oriented format, `x` = also processes without a terminal. Columns: `USER PID %CPU %MEM VSZ RSS TTY STAT START TIME COMMAND`. |
| `\| sort -nrk 3` | `-n` numeric sort, `-r` reverse (largest first), `-k 3` sort by the 3rd column = **%CPU**. The header line has the text `%CPU` there, which counts as 0, so it sinks to the bottom with the idle processes. |
| `\| head -n 5` | Keeps only the first 5 lines. |

**Final output:** the five processes using the most CPU, highest first.

**Sort by memory instead** (column 4 is `%MEM`):

```bash
ps aux | sort -nrk 4 | head -n 5
# or let ps sort (header is kept, so use 6 lines):
ps aux --sort=-%mem | head -n 6
```

---

## Section D — Linux permissions and ownership

### Q31 — Understanding permissions

`-rwxr-x---` — owner `ahmed`, group `robotics`, file `launch.sh`.

| Class | Symbolic | Value |
| :-- | :-- | :-- |
| Owner | `rwx` | 4+2+1 = **7** |
| Group | `r-x` | 4+0+1 = **5** |
| Others | `---` | **0** |

**a.** `r` = read the file's contents, `w` = modify it, `x` = execute it; a `-` means the right is
absent. Owner `ahmed` can read/write/execute; `robotics` members can read and execute only;
everyone else has no access.

**b.** No. The group has `r-x`, which has no write bit. A member of `robotics` cannot modify the
file (only `ahmed`, or root, can; the group could still replace it only if it had write permission
on the *directory* and the file is deleted/recreated).

**c.** No. Others have `---`, so they cannot read, write or execute it.

**d.** `750`.

### Q32 — Permission conversion

| Numeric permission | Symbolic permission |
| :-- | :-- |
| `755` | `rwxr-xr-x` |
| `644` | `rw-r--r--` |
| `700` | `rwx------` |
| `640` | `rw-r-----` |
| `770` | `rwxrwx---` |
| `640` | `rw-r-----` |
| `555` | `r-xr-xr-x` |
| `600` | `rw-------` |

### Q33 — Setting specific permissions on `controller.py`

Owner `rwx` = 7, group `r-x` = 5, others `r--` = 4 → **754** (`-rwxr-xr--`).

```bash
# a. numerical
chmod 754 controller.py

# b. symbolic
chmod u=rwx,g=rx,o=r controller.py
```

### Q34 — Modifying existing permissions (file currently `644`)

```bash
chmod u+x  file      # a. add execute for the owner:      644 -> 744  (rwxr--r--)
chmod o-r  file      # b. remove read from others:        744 -> 740  (rwxr-----)
chmod g+w  file      # c. add write to the group:         740 -> 760  (rwxrw----)
```

**d.** Final permission: **`760`** (`-rwxrw----`). The result was confirmed with `stat -c '%a %A'`.

### Q35 — Ownership and groups

```bash
# a. change the owner to developer
sudo chown developer robot_ws

# b. change the group to robotics
sudo chgrp robotics robot_ws          # same as: sudo chown :robotics robot_ws

# c. apply recursively (owner and group together)
sudo chown -R developer:robotics robot_ws

# d. add developer to robotics WITHOUT removing other groups (-a = append)
sudo usermod -aG robotics developer

# e. verify membership
id developer
groups developer
getent group robotics
```

Without `-a`, `usermod -G` would *replace* all supplementary groups. A running session only sees
the new group after logging out and in again (or `newgrp robotics`).

### Q36 — Directory permissions

`drwxr--r-- ahmed robotics workspace`: the group triplet is `r--`, so the group can **list the
names** in the directory but has **no `x` (execute/search) bit**. `cd workspace` needs `x` on the
directory, hence `Permission denied`.

| Permission | On a regular file | On a directory |
| :-- | :-- | :-- |
| `r` (read) | Read the file's contents. | **List** the names of the entries (`ls`). |
| `w` (write) | Modify the file's contents. | **Create, delete and rename** entries inside (also requires `x`). |
| `x` (execute) | Run the file as a program/script. | **Enter / traverse** the directory (`cd`) and access entries by name (their contents and metadata). |

Fix: `chmod g+x workspace` (the common directory mode is `755`/`750`, not `744`).

### Q37 — Recursive permission challenge

```bash
# 1. all directories -> 755
find robot_ws -type d -exec chmod 755 {} +

# 2. all regular files -> 644
find robot_ws -type f -exec chmod 644 {} +

# 3. shell scripts -> 755 (must run AFTER step 2)
find robot_ws -type f -name "*.sh" -exec chmod 755 {} +
```

These work for any depth or number of files. Tested on the given tree: directories and
`start.sh`/`stop.sh` end at `755`; `main.cpp`, `controller.cpp`, `params.yaml` end at `644`.

**Why `chmod -R 755 robot_ws` is inappropriate:** it applies `755` to *every* regular file too, so
source and config files (`main.cpp`, `params.yaml`, …) become executable, violating the `644`
requirement. Executable bits should only be on things that are meant to be run; the blanket change
also makes real executables indistinguishable from data files, and (in Git repositories) records
spurious mode changes for every file.

### Q38 — Understanding `umask`

```bash
umask 027
touch test.txt
mkdir test_dir
```

- **a.** `test.txt` → **`640`** (`-rw-r-----`)
- **b.** `test_dir` → **`750`** (`drwxr-x---`)
- **c.** New files are requested with mode `666` (no execute bit by default), new directories with
  `777`. The umask *clears* bits from that request: `666 & ~027 = 640`, `777 & ~027 = 750`. The
  directory keeps its `x` bits because it started from `777`.
- **d.** Only the owner has access: use **`umask 077`** (files `600`, directories `700`). Make it
  permanent with:

  ```bash
  echo "umask 077" >> ~/.bashrc      # or ~/.profile for login shells
  ```

### Q39 — Special permissions

| Permission | Numeric value | Purpose |
| :-- | :-- | :-- |
| SUID | `4000` | On an **executable**: the program runs with the privileges of the file's **owner** (e.g. `passwd` runs as root so it can update `/etc/shadow`). Ignored on directories in Linux. |
| SGID | `2000` | On an **executable**: runs with the file's **group**. On a **directory**: new files and subdirectories **inherit the directory's group** (and subdirectories inherit SGID) — used for shared team folders. |
| Sticky bit | `1000` | On a **directory**: even if others have write permission, only the file's owner, the directory's owner or root can **delete or rename** an entry. |

| Output | Reading |
| :-- | :-- |
| `-rwsr-xr-x` | Regular file, **SUID** set and owner has `x` (mode `4755`). A capital `S` would mean SUID without owner execute. |
| `drwxrwsr-x` | Directory with **SGID** set (mode `2775`); new files get the directory's group. |
| `drwxrwxrwt` | Directory with the **sticky bit** (mode `1777`). A capital `T` would mean sticky without `x` for others. |

**Why `/tmp` has the sticky bit:** it must be writable by every user so anyone can create temporary
files, but without the sticky bit any user could delete or rename other users' files. With it,
users can only remove their own files.

### Q40 — Shared engineering workspace

```bash
# 1. Group and membership (-f: no error if the group already exists)
sudo groupadd -f robotics
sudo usermod -aG robotics ahmed
sudo usermod -aG robotics omar
sudo usermod -aG robotics sara

# 2. Shared directory: group robotics, no access for others, SGID so new items inherit the group
sudo mkdir -p /opt/robot_project
sudo chown root:robotics /opt/robot_project     # or ahmed:robotics
sudo chmod 2770 /opt/robot_project              # rwxrws---

# 3. ACLs (install the tools first if needed: sudo apt install acl)
sudo setfacl -R -m g:robotics:rwx /opt/robot_project                 # existing content
sudo setfacl -R -d -m g:robotics:rwx,o::--- /opt/robot_project       # DEFAULT for new files/dirs

# 4. Verify (users must log out/in, or run `newgrp robotics`, to pick up the new group)
ls -ld /opt/robot_project          # expect: drwxrws---+ root robotics
getfacl /opt/robot_project
id ahmed; id omar; id sara
```

How each requirement is met:

| Requirement | Mechanism |
| :-- | :-- |
| All three users in `robotics` | `usermod -aG robotics …` |
| Read/create/modify shared files | group `robotics` has `rwx` (`chmod 2770` and the ACL entry) |
| Other users cannot access | `others` = `---` in the mode and in the default ACL (`o::---`) |
| New files inherit the `robotics` group | **SGID** (`2` in `2770`) on the directory |
| New ordinary files are group-writable by default | **Default ACL** `g:robotics:rwx`: with a default ACL the user's `umask` is *not* applied, so a new file (requested as `666`) becomes `rw-` for the group, regardless of each user's `umask 022` |
| New subdirectories stay accessible to the team | new directories inherit both SGID and the default ACL (`rwx` for `robotics`) |

Without the default ACL, a typical `umask 022` creates files as `644` and directories as `755`
(checked in a test directory: new files were `-rw-r--r--`, new subdirectories `drwxr-sr-x`, so the
group could not write). Alternative without ACLs: have every team member use `umask 002`.

---

## Section E — Git and real-world troubleshooting

### Q41 — Git fundamentals

| Area | What it is | Git command that moves changes **into** it |
| :-- | :-- | :-- |
| **Working directory** | The files on disk that you edit; may contain modified and untracked files. | You edit files; inspect with `git status` / `git diff`. |
| **Staging area (index)** | A snapshot of what will go into the **next** commit. | `git add <file>` (undo with `git restore --staged <file>`; inspect with `git diff --staged`). |
| **Local repository** | The commit history stored in `.git` on your machine. | `git commit -m "message"` |
| **Remote repository** | A copy of the repository on a server (GitHub); shared with the team. | `git push` (bring remote changes back with `git fetch` / `git pull`). |

Working directory → remote:

```bash
git add .                       # working directory -> staging area
git commit -m "Describe change" # staging area -> local repository
git push origin main            # local repository -> remote repository
```

### Q42 — Repository setup for `~/robot_ws`

```bash
cd ~/robot_ws
git init                                              # a. initialise
git config --global user.name  "Your Name"            # b. identity (omit --global for this repo only)
git config --global user.email "you@example.com"
git add .                                             # c. stage everything
git commit -m "Initial commit"                        # d. first commit
git branch -M main                                    # e. rename current branch to main
git remote add origin https://github.com/<user>/robot_ws.git   # f. connect to GitHub
git push -u origin main                               # g. push and set upstream tracking
```

Tip: create a `.gitignore` (see Q50) *before* `git add .` so `build/`, `install/` and `log/` are not
committed.

### Q43 — Branch management

```bash
git switch main
git switch -c feature/localization        # create and switch (older: git checkout -b ...)

# ... edit files ...
git add -A
git commit -m "Add localization module"

git push -u origin feature/localization   # publish the branch on GitHub

git switch main
git merge feature/localization            # merge locally (add --no-ff to force a merge commit)

git branch -d feature/localization        # delete the local feature branch
```

`-d` refuses to delete a branch that is not fully merged; it is safe here because the merge is done.

### Q44 — Git merge conflicts

```
<<<<<<< HEAD
double max_speed = 1.0;
=======
double max_speed = 2.0;
>>>>>>> feature/navigation
```

**a.** Both branches changed the **same line** of `controller.cpp` differently since their common
ancestor, so Git cannot decide automatically; it paused the merge, marked the file
(`both modified` in `git status`) and waits for you to resolve it.

**b.** `HEAD` is the commit currently checked out, i.e. **your current branch** (the one you are
merging *into*, "ours"). The part after `=======` comes from `feature/navigation` ("theirs").

**c.** Edit `controller.cpp`: delete the three marker lines and keep the agreed value:

```cpp
double max_speed = 1.5;
```

**d.** Complete the merge:

```bash
git add controller.cpp
git commit            # accepts the default "Merge branch 'feature/navigation'" message
# or: git merge --continue
```

**e.** Abort before completing:

```bash
git merge --abort     # returns to the state before the merge started
```

### Q45 — `git reset` and `git revert`

Assumed history (see notes): `A ← B ← C ← D`, `HEAD` on `D`. Results (each command applied
independently to this history and verified):

| Command | History (branch) | Staging area | Working directory |
| :-- | :-- | :-- | :-- |
| `git reset --soft HEAD~1` | Branch moves back: `A ← B ← C`; `D` no longer in the branch. | **Keeps** D's changes staged. | Unchanged (D's changes remain). |
| `git reset --mixed HEAD~1` (default) | Branch moves back: `A ← B ← C`. | **Reset** to match `C` (D's changes unstaged). | Unchanged (D's changes remain, as unstaged/untracked). |
| `git reset --hard HEAD~1` | Branch moves back: `A ← B ← C`. | Reset to `C`. | **Reset to `C`**: D's changes are discarded. |
| `git revert HEAD` | **Adds** a new commit `E` that undoes `D`: `A ← B ← C ← D ← E`. Nothing is rewritten. | Clean. | Files as in `C`. |

(After the three resets, `D` is still reachable through `git reflog`.)

**If `D` has already been pushed to a shared branch, use `git revert`.** It only *adds* history, so
everyone's clones stay compatible. `git reset` rewrites history; after pushing it teammates who
already have `D` would diverge and you would need a force push, which can overwrite their work.

### Q46 — Git stash

```bash
# on feature/slam with unfinished work and untracked files
git stash push -u -m "WIP slam"   # -u also stashes untracked files
git switch main

# fix the bug on main
git add <fixed files>
git commit -m "Fix <bug description>"
# git push origin main            # if the fix should be published now

git switch feature/slam
git stash pop                     # restore the unfinished work (including untracked files)
```

Useful helpers: `git stash list`, `git stash show -p`, `git stash drop`.

| Command | Effect |
| :-- | :-- |
| `git stash apply` | Re-applies the stash to the working directory but **keeps** it in the stash list (reusable, e.g. on another branch). |
| `git stash pop` | Re-applies the stash **and removes** it from the list (if there is a conflict, the stash is kept). |

### Q47 — Merge vs rebase

Assumed history (see notes): `feature` branched from `C`; `main` has an extra commit `M`.

```
Before:
A---B---C---M              main
         \
          F1---F2          feature
```

**Scenario A** — `git switch main && git merge feature`:

```
A---B---C---M-------N      main   (N = merge commit with two parents)
         \         /
          F1---F2          feature (unchanged commits F1, F2)
```

**Scenario B** — `git switch feature && git rebase main`:

```
A---B---C---M              main
             \
              F1'---F2'    feature (new commits F1', F2' on top of M; originals F1, F2 abandoned)
```

`main` is not changed in Scenario B; the history is linear, and a later `git switch main && git
merge feature` would fast-forward.

**Which rewrites history?** Rebase. It re-creates `F1` and `F2` as new commits (`F1'`, `F2'`) with
a new parent and new hashes, whereas merge keeps all existing commits unchanged and just adds `N`.

**Why rebasing a shared branch is a problem:** teammates already have the old `F1`, `F2`. After
you rebase and force-push, their history and yours diverge; when they pull they get duplicated
commits and conflicts, and any work based on the old commits has to be recovered manually. Rule of
thumb: rebase only local, unpublished branches; merge shared ones.

### Q48 — GitHub authentication and permissions

```
remote: Permission to company/robotics.git denied to developer.
fatal: unable to access repository: The requested URL returned error: 403
```

**a. Possible causes:**
- The account `developer` has only **read** access (not added as a collaborator/team member with
  write permission).
- Git is using **cached credentials of the wrong account** (the message says it authenticated as
  `developer`).
- The **personal access token** has no write scope (`repo` for classic tokens; *Contents:
  read/write* for fine-grained tokens), is expired/revoked, or is not authorised for the
  organisation (SAML SSO).
- The remote URL points to the **company** repository instead of your own fork.
- Branch protection/repository rules or an organisation policy block the push.

**b. Authentication vs authorization:** *authentication* proves **who you are** (token, SSH key,
login); *authorization* decides **what that identity may do** (read, write, admin on a given
repository).

**c. Check the remote URL:**

```bash
git remote -v
```

**d.** **No.** GitHub stopped accepting account passwords for Git operations over HTTPS (2021).
Use a **personal access token** (or a credential manager / `gh auth login`) or **SSH**.

**e. Configure authentication:**

*Personal access token (HTTPS):* create it at GitHub → Settings → Developer settings → Personal
access tokens, then:

```bash
git config --global credential.helper store    # or "cache"; or use: gh auth login
git push origin feature/navigation             # username = GitHub user, password = the TOKEN
```

*SSH:*

```bash
ssh-keygen -t ed25519 -C "you@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub        # add this at GitHub -> Settings -> SSH and GPG keys
ssh -T git@github.com            # test the connection
git remote set-url origin git@github.com:company/robotics.git
```

**f.** **No.** Successful authentication only identifies you; write access must be granted to your
account on that repository (authorization).

**g.** **No.** `sudo git push` runs Git as **root**, with root's Git config and SSH keys (usually
none), not yours. It does not change what GitHub allows, so the `403` stays, and it may create
root-owned files inside `.git` that cause further permission problems.

### Q49 — Recovering lost commits

```bash
git reset --hard HEAD~3        # the accident
```

**a. Find the hashes:**

```bash
git reflog          # e.g. 08710b3 HEAD@{1}: commit: D   <- the tip before the reset
```

**b. Recover:**

```bash
git reset --hard <hash>              # or: git reset --hard HEAD@{1}  (move the branch back)
# safer alternative: keep the current state and just create a branch at the lost tip
git branch recovered <hash>          # then merge/cherry-pick from it
```

(Verified: after `git reset --hard HEAD~3`, `git reflog` still listed the three lost commits and
`git reset --hard <hash>` restored them.)

**c.** **No** for uncommitted changes. `git reset --hard` overwrites tracked files in the
working directory and index; changes never committed cannot be restored by Git. (Only for files
you had staged with `git add` might blobs still exist; `git fsck --lost-found` can sometimes find
them, but this is unreliable.) Untracked files are not touched by `reset --hard`.

**d.** `git log` shows the commits **reachable from the current branch/HEAD** (the project
history, which is shared). `git reflog` is a **local journal of where `HEAD` and branch tips have
pointed** (every commit, checkout, reset, rebase, …) and therefore also lists commits that are no
longer reachable. Reflog entries are local only and expire (about 90 days for reachable and 30 days
for unreachable commits by default).

### Q50 — Final troubleshooting challenge

Problems, in order: `robot_ws` is owned by `root` with mode `700`; `start.sh` is not executable;
the push was rejected as non-fast-forward; build artifacts show up as untracked.

```bash
# 0. Diagnose
ls -ld robot_ws
id

# 1. Fix ownership and permissions (no chmod 777)
sudo chown -R "$USER":"$USER" robot_ws       # or $USER:robotics for a shared team workspace
chmod -R u+rwX robot_ws                      # owner can read/write; X = execute only on directories
cd robot_ws

# 2. Make the startup script executable
ls -l scripts/start.sh
chmod +x scripts/start.sh                    # or: chmod 755 scripts/start.sh
head -n 1 scripts/start.sh                   # should be a shebang, e.g. #!/usr/bin/env bash
./scripts/start.sh

# 3. Synchronise with the remote WITHOUT losing work (no force push)
git fetch origin
git log --oneline --graph --decorate main origin/main     # see how the branches diverged
git pull --rebase --autostash origin main                 # replay local commits on top of the remote ones
#   on conflicts: edit the files, `git add <file>`, `git rebase --continue`  (or abort: git rebase --abort)
#   (alternative: git pull --no-rebase origin main, which creates a merge commit)

# 4. Stop tracking/ignoring generated folders
printf 'build/\ninstall/\nlog/\n' >> .gitignore
git rm -r --cached build install log 2>/dev/null || true  # only needed if they were ever committed
git status --short

# 5. Commit only the intended changes (never `git add .` or `git add -A` here)
git add config/params.yaml
git commit -m "Update params.yaml"
git add .gitignore
git commit -m "Ignore ROS 2 build, install and log directories"
git status                                               # confirm nothing unintended is staged

# 6. Push
git push origin main
git log --oneline -3
```

Notes on the decisions:

- **Ownership instead of loosened permissions:** the root cause was the owner; `chown` fixes it
  while keeping `700`/`755`-style modes. `chmod -R u+rwX` does not make regular files executable, so
  Git does not see spurious mode changes. After `chown`, Git also stops complaining about
  "dubious ownership".
- `start.sh`: `chmod +x` makes it executable. If Git then reports a mode change for that script
  and the team needs it, commit it separately (`git add scripts/start.sh` →
  `git commit -m "Make start.sh executable"`); it is left out above to keep the commit limited to
  the requested changes.
- **Pull with rebase (+autostash):** the push was rejected because the remote has commits we do not
  have. Integrating them (rebase or merge) keeps both sides' work; `--autostash` temporarily
  saves the uncommitted `params.yaml` edit.
- `.gitignore` is enough for untracked folders; `git rm --cached` (keeps files on disk) is only
  needed if they were already committed.

**Why `sudo` for every command is bad practice:**
- It **hides the real problem** (wrong owner/mode) instead of fixing it, and gives every typo the
  power to damage the whole system (principle of least privilege).
- It creates **root-owned files** in your workspace (`build/`, `install/`, `.git` objects), which
  later fail for your normal user.
- `sudo git …` uses **root's** Git identity, config and SSH keys, so commits are authored as root
  or authentication fails.

**Why force-pushing to `main` is bad practice:** `git push --force` makes the remote branch
match your local one and **erases remote commits you do not have** (teammates' work), rewrites
shared history so every clone diverges, and bypasses review and CI. The right fix is to integrate
the remote changes (`pull --rebase` or `merge`). If a force push is ever unavoidable, do it only on
your own feature branch, with `--force-with-lease`.
