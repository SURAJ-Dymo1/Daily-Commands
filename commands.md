Below is a **battle-tested, industry-focused list of Linux commands** you should know as an **MLOps / DevOps engineer**.
This is **not beginner fluff** — these are the commands you’ll actually use in **production, debugging, CI/CD, Docker, Kubernetes, and cloud VMs**.

![Image](https://media.cheatography.com/storage/thumb/davechild_linux-command-line.750.jpg?last=1582977076)

![Image](https://doimages.nyc3.cdn.digitaloceanspaces.com/tutorials/linux/top-50-linux-commands.png)

![Image](https://media.licdn.com/dms/image/v2/D4D22AQF1wRadIBrwAw/feedshare-shrink_1280/B4DZj2TUOlHsAs-/0/1756478916410?e=2147483647\&t=J902pzKJAThSRkHhpikyAVNlOjiEK2beRzmPIQotWhk\&v=beta)

---

## 🔥 ABSOLUTE MUST-KNOW COMMANDS (Daily Use)

### 📁 Files & Directories

```bash
ls -lah        # list files with permissions & sizes
cd /path       # change directory
pwd            # current directory
mkdir -p a/b   # create nested directories
rm -rf dir     # delete directory (DANGEROUS)
cp -r src dst  # copy recursively
mv old new     # rename/move
```

---

### 📄 File Viewing & Editing

```bash
cat file
less file
head -n 50 file
tail -n 100 file
tail -f app.log     # live logs (VERY IMPORTANT)
nano file
vim file            # must know basics
```

---

## 🧠 Process, CPU, Memory (CRITICAL for Debugging)

```bash
ps aux | grep python
top
htop               # preferred (install it)
free -h            # memory usage
uptime
watch -n 1 df -h   # disk monitoring
```

Kill processes:

```bash
kill PID
kill -9 PID        # force kill
pkill python
```

---

## 💾 Disk & Storage (Very Important)

```bash
df -h              # disk usage
du -sh *           # directory sizes
lsblk              # disk layout
mount
umount
```

Docker disk cleanup:

```bash
docker system df
docker system prune -a
```

---

## 🌐 Networking & Ports (Production Issues!)

```bash
ip a
ip r
ss -tulnp          # ports in use (BETTER than netstat)
curl http://url
wget url
ping google.com
```

Check which process uses port:

```bash
sudo lsof -i :8080
```

---

## 🔐 Permissions & Ownership (VERY IMPORTANT)

```bash
chmod 755 file
chmod +x script.sh
chown user:group file
whoami
id
```

Common permission:

```bash
chmod 644 config.yaml
chmod 600 ssh_key
```

---

## ⚙️ System & Services (DevOps CORE)

```bash
systemctl status nginx
systemctl start nginx
systemctl stop nginx
systemctl restart nginx
systemctl enable nginx
journalctl -u nginx -f
```

---

## 📦 Package Management

### Ubuntu / Debian

```bash
apt update
apt install docker.io
apt remove package
```

### RedHat / CentOS

```bash
yum install docker
dnf install docker
```

---

## 🐳 Docker (MLOps MUST)

```bash
docker ps
docker ps -a
docker images
docker build -t app .
docker run -p 5000:5000 app
docker logs -f container
docker exec -it container bash
docker stop container
docker rm container
```

---

## ☸️ Kubernetes (If you’re MLOps / DevOps)

```bash
kubectl get pods
kubectl get svc
kubectl get nodes
kubectl describe pod pod-name
kubectl logs pod-name
kubectl exec -it pod -- bash
kubectl apply -f file.yaml
kubectl delete -f file.yaml
```

---

## 📜 Searching & Text Processing (EXTREMELY POWERFUL)

```bash
grep "ERROR" app.log
grep -R "config" .
awk '{print $1}' file
sed 's/old/new/g' file
cut -d',' -f1 file.csv
sort file
uniq
wc -l file
```

---

## 🔄 Environment Variables

```bash
env
printenv
export VAR=value
echo $VAR
source ~/.bashrc
```

---

## 🧪 Archives & Compression

```bash
tar -czvf file.tar.gz dir
tar -xzvf file.tar.gz
zip -r file.zip dir
unzip file.zip
```

---

## 🧰 SSH & Remote Access (Cloud Daily Work)

```bash
ssh user@server_ip
scp file user@ip:/path
rsync -av src/ dest/
```

---

## 🚀 CI/CD & Automation Helpers

```bash
bash script.sh
./script.sh
crontab -e
crontab -l
```

---

## 🧠 Commands You Should MASTER (Interview + Real Work)

| Category   | Commands                    |
| ---------- | --------------------------- |
| Processes  | `ps`, `top`, `htop`, `kill` |
| Logs       | `tail -f`, `journalctl`     |
| Disk       | `df`, `du`, `lsblk`         |
| Network    | `ip`, `ss`, `curl`, `lsof`  |
| Services   | `systemctl`                 |
| Containers | `docker`, `kubectl`         |
| Search     | `grep`, `awk`, `sed`        |

---

## 🎯 Real-World Scenarios

* **App down?** → `systemctl`, `journalctl`, `tail -f`
* **Disk full?** → `df -h`, `du -sh`, Docker prune
* **Port conflict?** → `ss -tulnp`, `lsof`
* **Model not loading?** → `docker logs`, `kubectl logs`
* **High memory?** → `htop`, `free -h`

---

## 🚀 What I can help you next with

* Linux commands **for interviews**
* Real **production debugging scenarios**
* Bash scripting for DevOps
* Linux permissions deep dive
* Docker + Linux internals
* Kubernetes troubleshooting commands

Just tell me 👍
