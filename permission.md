As an **MLOps / DevOps engineer**, file **permissions & ownership** are **non-negotiable skills**.
Below is a **clear, practical, production-focused guide** with commands you’ll actually use.

![Image](https://linuxcommand.org/images/file_permissions.png)

![Image](https://i.sstatic.net/6pdvJm.png)

![Image](https://doimages.nyc3.cdn.digitaloceanspaces.com/006Community/Linux-Permissions/linux%20permissions.png)

---

## 🔐 Linux Permission Basics (Quick Ref)

### Permission types

| Symbol | Meaning |
| ------ | ------- |
| `r`    | read    |
| `w`    | write   |
| `x`    | execute |

### Applies to

* **u** → user (owner)
* **g** → group
* **o** → others
* **a** → all

---

## 1️⃣ View permissions & ownership

```bash
ls -l file.txt
```

Output example:

```bash
-rwxr-x--- 1 ubuntu devops 1024 file.txt
```

Meaning:

* Owner: `ubuntu`
* Group: `devops`
* Permissions:

  * user → `rwx`
  * group → `r-x`
  * others → `---`

---

## 2️⃣ Change permissions (`chmod`) — MOST USED

### 🔹 Numeric (recommended in production)

```bash
chmod 644 file.txt      # rw-r--r--
chmod 755 script.sh    # rwxr-xr-x
chmod 600 id_rsa       # rw-------
chmod 777 test.sh      # ⚠️ avoid unless testing
```

### Permission numbers

| Number | Permission |
| ------ | ---------- |
| 0      | ---        |
| 1      | --x        |
| 2      | -w-        |
| 4      | r--        |
| 5      | r-x        |
| 6      | rw-        |
| 7      | rwx        |

---

### 🔹 Symbolic (human-friendly)

```bash
chmod u+x script.sh
chmod g+w file.txt
chmod o-r file.txt
chmod a+x run.sh
```

---

## 3️⃣ Change owner & group (`chown`) — CRITICAL

```bash
chown user file.txt
chown user:group file.txt
chown :group file.txt
```

### Recursive (VERY COMMON)

```bash
chown -R ubuntu:docker /var/www/app
```

---

## 4️⃣ Change group only (`chgrp`)

```bash
chgrp docker file.txt
```

---

## 5️⃣ Recursive permission change

```bash
chmod -R 755 /opt/app
chmod -R u+rw,g+r,o-rwx /secure_dir
```

---

## 6️⃣ Special permissions (IMPORTANT)

### 🔹 Setuid (run as owner)

```bash
chmod u+s binary
```

### 🔹 Setgid (inherit group)

```bash
chmod g+s /shared_dir
```

### 🔹 Sticky bit (used in `/tmp`)

```bash
chmod +t /shared_dir
```

Example:

```bash
drwxrwxrwt  /tmp
```

---

## 7️⃣ Default permissions (`umask`)

```bash
umask
umask 022
```

* Files → `644`
* Directories → `755`

---

## 8️⃣ Sudo & authority

### Run command as root

```bash
sudo command
```

### Switch user

```bash
su - user
sudo su
```

---

## 9️⃣ Who am I? Who owns this?

```bash
whoami
id
groups
stat file.txt
```

---

## 🔐 SSH & keys (VERY IMPORTANT)

```bash
chmod 600 ~/.ssh/id_rsa
chmod 700 ~/.ssh
chmod 644 ~/.ssh/id_rsa.pub
```

❌ Wrong permissions → SSH WILL FAIL

---

## 🐳 Docker-related permissions

```bash
sudo usermod -aG docker $USER
newgrp docker
```

Check:

```bash
groups
```

---

## ☸️ Kubernetes file access

```bash
chmod 600 ~/.kube/config
```

---

## 🚫 Common Mistakes (AVOID)

❌ `chmod 777` in production
❌ Changing `/etc` blindly
❌ Wrong SSH key permissions
❌ Forgetting `-R` when needed
❌ Running everything as root

---

## 🎯 Real Production Scenarios

| Scenario                | Command                      |
| ----------------------- | ---------------------------- |
| Script not running      | `chmod +x script.sh`         |
| Permission denied       | `ls -l` → `chmod` / `chown`  |
| App can’t write logs    | `chown app:app /var/log/app` |
| Docker permission error | `usermod -aG docker`         |
| Shared folder           | `chmod g+s dir`              |
| Multiple users in dir   | `chmod +t dir`               |

---

## 🧠 Must-Memorize Set (Interview + Job)

```bash
ls -l
chmod 755
chmod 644
chown user:group
chown -R
chmod +x
chmod 600
sudo
id
groups
```

---

## 🚀 Want to go deeper?

I can help you with:

* Linux ACLs (`setfacl`, `getfacl`)
* SELinux basics (important in RHEL)
* Real permission debugging cases
* Secure production permission strategy

Just tell me 👍
