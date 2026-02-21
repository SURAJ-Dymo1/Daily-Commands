As an **MLOps / DevOps engineer**, **port-conflict debugging** is a *daily task*.
Below is a **clear, production-ready guide** with the **exact commands** you should memorize.

![Image](https://www.cyberciti.biz/media/new/faq/2016/11/Linux-check-if-port-is-in-use-using-ss-command.png)

![Image](https://www.net7.be/assets/images/news/netstat_output.png)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1400/0%2AYsS4GT23ibqyfux0)

---

## 🔍 1️⃣ Check if a port is busy (MOST IMPORTANT)

### ✅ Best & Modern (recommended)

```bash
ss -tulnp | grep :8080
```

* `t` TCP
* `u` UDP
* `l` listening
* `n` numeric
* `p` process

---

### 🔹 Using `lsof` (very popular)

```bash
sudo lsof -i :8080
```

Example output:

```text
python  12345  user  3u  IPv4  0t0  TCP *:8080 (LISTEN)
```

---

### 🔹 Old but still used (`netstat`)

```bash
sudo netstat -tulnp | grep 8080
```

⚠️ Might not be installed by default

---

## ⚡ 2️⃣ Kill process using the port

### 🔥 Fastest way (ONE command)

```bash
sudo kill -9 $(sudo lsof -t -i :8080)
```

---

### 🔹 Step-by-step (safer)

1. Find PID

```bash
sudo lsof -i :8080
```

2. Kill it

```bash
sudo kill PID
```

3. Force kill (if needed)

```bash
sudo kill -9 PID
```

---

## 🛑 3️⃣ Kill by process name

```bash
pkill -f python
pkill -f gunicorn
pkill -f nginx
```

⚠️ Be careful — this kills **all matching processes**

---

## 🔄 4️⃣ Restart service instead of killing

Best practice in production 👇

```bash
sudo systemctl restart nginx
sudo systemctl restart docker
sudo systemctl restart gunicorn
```

Check status:

```bash
systemctl status nginx
```

---

## 🌐 5️⃣ Check open ports on system

```bash
ss -tuln
```

Or:

```bash
sudo lsof -i -P -n | grep LISTEN
```

---

## 🧪 6️⃣ Check if app is reachable

```bash
curl http://localhost:8080
```

Check connectivity:

```bash
nc -zv localhost 8080
```

---

## ☸️ Kubernetes port conflicts

### Check NodePort

```bash
kubectl get svc
```

### Port forward conflict

```bash
kubectl port-forward pod-name 8080:80
```

Kill port-forward:

```bash
ps aux | grep port-forward
kill PID
```

---

## 🐳 Docker port conflicts

```bash
docker ps
docker stop container_id
docker rm container_id
```

Check port:

```bash
docker ps --format "table {{.Names}}\t{{.Ports}}"
```

---

## 🚨 Common DevOps Scenarios

| Problem             | Command             |
| ------------------- | ------------------- |
| Port already in use | `ss -tulnp`         |
| Find PID            | `lsof -i :PORT`     |
| Kill process        | `kill -9 PID`       |
| Restart service     | `systemctl restart` |
| Docker conflict     | `docker ps`         |
| K8s conflict        | `kubectl get svc`   |

---

## 🧠 Must-memorize combo (INTERVIEW GOLD)

```bash
ss -tulnp | grep 8080
sudo lsof -i :8080
sudo kill -9 $(sudo lsof -t -i :8080)
```

---

## ⚠️ Best Practices

✔ Prefer `systemctl restart` over `kill -9`
✔ Avoid killing production DB ports
✔ Check logs before killing
✔ Don’t run random services as root

---

## 🚀 Want next?

I can show:

* Port debugging **real incidents**
* Firewall (`ufw`, `iptables`) vs ports
* Kubernetes port-forward pitfalls
* Docker networking deep dive

Just tell me 👍
