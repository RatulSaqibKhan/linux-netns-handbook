# 08 — Process Communication Between Network Namespaces

Network namespaces isolate **network stacks**, not applications themselves.
This means processes in different namespaces **can communicate** — *but only if networking between the namespaces is explicitly configured*.

In this chapter, you will:

- Create **two network namespaces**
- Connect them using a **Linux bridge**
- Run a **Python Flask web server** in one namespace
- Access it from the **other namespace**
- Understand how process + network isolation work together

This mirrors how **microservices, containers, and pods** communicate in real systems.

## 🎯 What You Will Learn

By the end of this chapter, you will understand:

- How processes are tied to network namespaces
- How services bind to ports inside namespaces
- How traffic flows between namespaces
- Why “localhost” behaves differently in namespaces

## 🌐 Network & Process Topology

```bash
                 Linux Host
+------------------------------------------------+
|                                                |
|             br0 (Linux Bridge)                 |
|             172.20.0.1/24                      |
|          +----------------------+              |
|          |                      |              |
|      veth-br1               veth-br2           |
|          |                      |              |
+----------|----------------------|--------------+
           |                      |
        ns-server              ns-client
     172.20.0.2             172.20.0.3
     Flask app               curl / browser
     Port 5000
```

## 🛠 Step 1 — Prerequisites

Make sure Python and Flask are installed on your system:

```bash
python3 --version
pip3 --version
```

Install Flask (host installation is fine):

```bash
pip3 install flask
```

## 🛠 Step 2 — Create Network Namespaces

```bash
sudo ip netns add ns-server
sudo ip netns add ns-client
```

Verify:

```bash
ip netns list
```

## 🛠 Step 3 — Create a Bridge

```bash
sudo ip link add br0 type bridge
sudo ip addr add 172.20.0.1/24 dev br0
sudo ip link set br0 up
```

## 🛠 Step 4 — Create veth Pairs

```bash
sudo ip link add veth-server type veth peer name veth-br1
sudo ip link add veth-client type veth peer name veth-br2
```

Move namespace-side interfaces:

```bash
sudo ip link set veth-server netns ns-server
sudo ip link set veth-client netns ns-client
```

Attach host-side interfaces to bridge:

```bash
sudo ip link set veth-br1 master br0
sudo ip link set veth-br2 master br0

sudo ip link set veth-br1 up
sudo ip link set veth-br2 up
```

## 🛠 Step 5 — Configure Namespace Networking

### Enable loopback:

```bash
sudo ip netns exec ns-server ip link set lo up
sudo ip netns exec ns-client ip link set lo up
```

### Assign IP addresses:

```bash
sudo ip netns exec ns-server ip addr add 172.20.0.2/24 dev veth-server
sudo ip netns exec ns-client ip addr add 172.20.0.3/24 dev veth-client
```

Bring interfaces up:

```bash
sudo ip netns exec ns-server ip link set veth-server up
sudo ip netns exec ns-client ip link set veth-client up
```

## 🧪 Step 6 — Test Network Connectivity

From client namespace:

```bash
sudo ip netns exec ns-client ping 172.20.0.2 -c 3
```
If this works, networking is correctly configured.

## 🐍 Step 7 — Create a Simple Flask App

Create a file on the host (for simplicity):

```bash
mkdir -p ~/netns-demo
cd ~/netns-demo
```

Create `app.py`:

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello from Flask inside ns-server!"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

### Important Note

- `host="0.0.0.0"` is critical
- Binding to `127.0.0.1` would make the service unreachable from other namespaces

## ▶️ Step 8 — Run Flask Inside ns-server

```bash
sudo ip netns exec ns-server python3 app.py
```

You should see:

```bash
Running on http://0.0.0.0:5000
```

This Flask process now lives **inside the ns-server network namespace**.

## 🌍 Step 9 — Access Flask from ns-client

From another terminal:

```bash
sudo ip netns exec ns-client curl http://172.20.0.2:5000
```

Output:

```bash
Hello from Flask inside ns-server!
```

**🎉 Success!** \
A process in one namespace is serving traffic to a process in another namespace.

## 🧠 Key Concepts Explained (Beginner Friendly)

### 🔹 Processes belong to namespaces

When you run:

```bash
ip netns exec ns-server python3 app.py
```

The Python process:

- Sees only ns-server interfaces
- Uses ns-server routing table
- Binds ports inside ns-server

### 🔹 Ports are namespace-local

Port `5000` in `ns-server`:

- Is **not** the same as port `5000` on the host
- Is **not** visible in `ns-client` unless connected

Each namespace has its own port space.

### 🔹 localhost is NOT shared

Inside `ns-client`:

```bash
curl http://127.0.0.1:5000
```

❌ This will fail — because:

- `127.0.0.1` refers to **ns-client itself**
- Flask is running in `ns-server`

## 🔍 Inspect the Running Process

From the host:

```bash
lsns -t net
```

You can see which PID owns which network namespace.

To inspect open ports inside ns-server:

```bash
sudo ip netns exec ns-server ss -tulnp
```

## 🛠 Cleanup

Stop Flask (`Ctrl+C`), then:

```bash
sudo ip netns del ns-server
sudo ip netns del ns-client
sudo ip link delete br0
```

## 🎯 Summary

In this chapter, you learned:

✔ How processes run inside network namespaces \
✔ How ports are isolated per namespace \
✔ How to run a Flask server inside a namespace \
✔ How another namespace can connect to it \
✔ Why correct routing + bridging is essential

This model is the foundation of:

- Microservices communication
- Container networking
- Kubernetes pod-to-pod traffic
- Service meshes