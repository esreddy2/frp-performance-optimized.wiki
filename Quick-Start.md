# Quick Start

## 1. Server (`frps`)

Create `frps.toml`:

```toml
bindPort = 7000
vhostHTTPPort = 80
vhostHTTPSPort = 443

auth.method = "token"
auth.token = "your_secure_cluster_token"

# Enable TCP stream multiplexing
transport.tcpMux = true

# Optional: enable Wire Protocol v2 with mandatory key agreement
transport.wireProtocol = "v2"
transport.requireKeyShare = true
```

Start the server:

```bash
./frps -c frps.toml
```

## 2. Client (`frpc`)

Create `frpc.toml`:

```toml
serverAddr = "x.x.x.x"
serverPort = 7000

auth.method = "token"
auth.token = "your_secure_cluster_token"

transport.tcpMux = true
transport.wireProtocol = "v2"
transport.requireKeyShare = true

# Standard TCP proxy
[[proxies]]
name = "ssh-internal"
type = "tcp"
localIP = "127.0.0.1"
localPort = 22
remotePort = 6000
```

Start the client:

```bash
./frpc -c frpc.toml
```

See [Home](Home) for the full feature overview and links to the advanced guides.
