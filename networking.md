# Networking Concepts

## Table of Contents
1. [TCP Connection Lifecycle](#tcp-connection-lifecycle)
2. [SSH (Secure Shell)](#ssh-secure-shell)
3. [SSL/TLS & HTTPS](#ssltls--https)
4. [Browser to Server SSL Connection](#browser-to-server-ssl-connection)
5. [Common Confusions Clarified](#common-confusions-clarified)
6. [Diffie-Hellman Key Exchange](#5-diffie-hellman-key-exchange-explained)

---

## TCP Connection Lifecycle

### 3-Way Handshake (Connection Establishment)

TCP uses a 3-way handshake to establish a reliable connection before data transfer.

```
Client                                Server
   |                                     |
   |  1. SYN (seq=100)                   |
   |  ─────────────────────────────────► |
   |     "I want to connect"             |
   |                                     |
   |  2. SYN-ACK (seq=300, ack=101)      |
   |  ◄───────────────────────────────── |
   |     "OK, I acknowledge"             |
   |                                     |
   |  3. ACK (seq=101, ack=301)          |
   |  ─────────────────────────────────► |
   |     "Connection established"        |
   |                                     |
   |  ═══════ DATA TRANSFER ═══════════  |
```

**Step-by-step:**

| Step | Flag | Meaning |
|------|------|---------|
| 1 | **SYN** | Client sends synchronization request with initial sequence number |
| 2 | **SYN-ACK** | Server acknowledges and sends its own sequence number |
| 3 | **ACK** | Client acknowledges server's sequence number |

**Why 3 steps?**
- Both sides need to agree on initial sequence numbers
- Prevents old duplicate packets from being accepted
- Ensures both sides are ready to communicate

---

### 4-Way Teardown (Connection Termination)

TCP uses a 4-way handshake to gracefully close a connection.

```
Client                                Server
   |                                     |
   |  1. FIN (seq=500)                   |
   |  ─────────────────────────────────► |
   |     "I'm done sending"              |
   |                                     |
   |  2. ACK (ack=501)                   |
   |  ◄───────────────────────────────── |
   |     "OK, I received your FIN"       |
   |                                     |
   |  3. FIN (seq=700)                   |
   |  ◄───────────────────────────────── |
   |     "I'm also done sending"         |
   |                                     |
   |  4. ACK (ack=701)                   |
   |  ─────────────────────────────────► |
   |     "OK, connection closed"         |
   |                                     |
   ═══════ CONNECTION CLOSED ═══════════
```

**Why 4 steps (not 3)?**
- Each side must independently signal they're done sending
- Server might still have data to send after client is done
- Ensures all data is delivered before closing

**Connection States:**

| State | Description |
|-------|-------------|
| **FIN_WAIT_1** | Sent FIN, waiting for ACK |
| **FIN_WAIT_2** | Received ACK for FIN, waiting for server's FIN |
| **TIME_WAIT** | Received server's FIN, waiting before fully closing (2*MSL) |
| **CLOSE_WAIT** | Received FIN, waiting for application to close |
| **LAST_ACK** | Sent FIN, waiting for final ACK |

---

## SSH (Secure Shell)

SSH provides secure remote access to servers over an unsecured network.

### How SSH Works

```
Client                                     Server
   |                                          |
   |  1. TCP Connection (port 22)             |
   |  ──────────────────────────────────────► |
   |                                          |
   |  2. Protocol version exchange            |
   |  ◄────────────────────────────────────►  |
   |                                          |
   |  3. Key Exchange (Diffie-Hellman)        |
   |     - Agree on encryption algorithm      |
   |     - Generate shared session key        |
   |  ◄────────────────────────────────────►  |
   |                                          |
   |  4. Server Authentication                |
   |     - Server sends host key              |
   |     - Client verifies against known_hosts|
   |  ◄──────────────────────────────────────  |
   |                                          |
   |  5. Client Authentication                |
   |     - Password OR                        |
   |     - Public key authentication          |
   |  ──────────────────────────────────────► |
   |                                          |
   |  6. Encrypted Session Established        |
   |  ◄══════════════════════════════════════►|
```

### SSH Key-Based Authentication

```
┌─────────────────────────────────────────────────────────────┐
│                    KEY GENERATION                           │
│                                                             │
│  $ ssh-keygen -t ed25519 -C "your_email@example.com"        │
│                                                             │
│  Creates:                                                   │
│    ~/.ssh/id_ed25519      (PRIVATE KEY - never share!)      │
│    ~/.ssh/id_ed25519.pub  (PUBLIC KEY - share with servers) │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                 AUTHENTICATION FLOW                         │
│                                                             │
│  Client                              Server                 │
│     |                                   |                   │
│     |  "I want to auth with this key"  |                   │
│     |  ──────────────────────────────► |                   │
│     |                                   |                   │
│     |  Server checks authorized_keys    |                   │
│     |  Sends encrypted challenge        |                   │
│     |  ◄────────────────────────────── |                   │
│     |                                   |                   │
│     |  Client decrypts with private key |                   │
│     |  Sends response                   |                   │
│     |  ──────────────────────────────► |                   │
│     |                                   |                   │
│     |  Server verifies → Access granted |                   │
│     |  ◄────────────────────────────── |                   │
└─────────────────────────────────────────────────────────────┘
```

---

### Important SSH Files

#### ~/.ssh/authorized_keys (Server-side)

Contains public keys that are allowed to connect to this server.

```bash
# Location: ~/.ssh/authorized_keys on the SERVER

# Format: <key-type> <public-key> <comment>
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGtQ... user@laptop
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQC... user@desktop

# To add your key to a server:
ssh-copy-id user@server
# OR manually:
cat ~/.ssh/id_ed25519.pub >> ~/.ssh/authorized_keys
```

**Purpose:** Server checks this file to verify if the connecting client's public key is authorized.

---

#### ~/.ssh/known_hosts (Client-side)

Contains fingerprints of servers you've connected to before.

```bash
# Location: ~/.ssh/known_hosts on the CLIENT

# Format: <hostname> <key-type> <public-key>
github.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl
192.168.1.100 ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQC...

# First connection prompt:
# "The authenticity of host 'server (192.168.1.100)' can't be established.
#  ED25519 key fingerprint is SHA256:abc123...
#  Are you sure you want to continue connecting (yes/no)?"
```

**Purpose:** Prevents Man-in-the-Middle attacks by verifying server identity on subsequent connections.

---

### SSH Config File (~/.ssh/config)

Simplify SSH connections with aliases and default settings.

```bash
# Location: ~/.ssh/config

# Default settings for all hosts
Host *
    AddKeysToAgent yes
    IdentitiesOnly yes
    ServerAliveInterval 60
    ServerAliveCountMax 3

# Specific host configuration
Host myserver
    HostName 192.168.1.100
    User admin
    Port 22
    IdentityFile ~/.ssh/id_ed25519

# Jump host / Bastion
Host production
    HostName 10.0.0.50
    User deploy
    ProxyJump bastion

Host bastion
    HostName bastion.example.com
    User jump-user
    IdentityFile ~/.ssh/bastion_key

# GitHub with specific key
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_key

# Multiple servers with pattern
Host dev-*
    User developer
    IdentityFile ~/.ssh/dev_key

Host dev-web
    HostName 10.0.1.10

Host dev-db
    HostName 10.0.1.20
```

**Usage after config:**
```bash
# Instead of:
ssh -i ~/.ssh/id_ed25519 -p 22 admin@192.168.1.100

# Just use:
ssh myserver
```

---

### How SCP Works

SCP (Secure Copy) uses SSH protocol to transfer files securely.

```
┌─────────────────────────────────────────────────────────────┐
│                      SCP FLOW                               │
│                                                             │
│  1. Establish SSH connection (same as regular SSH)          │
│  2. Start SCP subsystem on remote server                    │
│  3. Transfer file data over encrypted SSH channel           │
│  4. Close connection                                        │
└─────────────────────────────────────────────────────────────┘
```

**Common SCP Commands:**

```bash
# Copy local file to remote server
scp file.txt user@server:/path/to/destination/

# Copy remote file to local machine
scp user@server:/path/to/file.txt ./local/path/

# Copy entire directory recursively
scp -r ./local-folder user@server:/remote/path/

# Copy with specific SSH key
scp -i ~/.ssh/mykey file.txt user@server:/path/

# Copy with specific port
scp -P 2222 file.txt user@server:/path/

# Copy between two remote servers (via local machine)
scp user1@server1:/file.txt user2@server2:/path/

# Using SSH config alias
scp file.txt myserver:/path/
```

**SCP vs SFTP vs rsync:**

| Tool | Use Case |
|------|----------|
| **scp** | Simple one-time file transfers |
| **sftp** | Interactive file browsing and transfer |
| **rsync** | Syncing directories, incremental transfers, better for large files |

---

### How SSH Prevents Man-in-the-Middle Attacks

```
                    MITM ATTACK SCENARIO
                    
User ──────► Attacker ──────► Real Server
        (pretends to be server)

Without protection:
- Attacker intercepts connection
- Attacker presents fake host key
- User unknowingly sends credentials to attacker
```

**SSH Protection Mechanisms:**

#### 1. Host Key Verification (known_hosts)

```
First Connection:
┌─────────────────────────────────────────────────────────────┐
│ $ ssh server.example.com                                    │
│                                                             │
│ The authenticity of host 'server.example.com' can't be      │
│ established.                                                │
│ ED25519 key fingerprint is SHA256:Uxyz123...                │
│ Are you sure you want to continue connecting (yes/no)?      │
│                                                             │
│ → User verifies fingerprint (e.g., calls admin, checks docs)│
│ → Types "yes" → Key saved to ~/.ssh/known_hosts             │
└─────────────────────────────────────────────────────────────┘

Subsequent Connections:
┌─────────────────────────────────────────────────────────────┐
│ SSH client automatically checks:                            │
│                                                             │
│ Server's host key == Stored key in known_hosts?             │
│                                                             │
│ ✓ Match     → Connection proceeds                           │
│ ✗ Mismatch  → WARNING! Possible MITM attack!                │
└─────────────────────────────────────────────────────────────┘
```

**MITM Warning:**
```
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that a host key has just been changed.
The fingerprint for the ED25519 key sent by the remote host is
SHA256:DifferentKey123...
```

#### 2. Key Exchange (Diffie-Hellman)

```
┌─────────────────────────────────────────────────────────────┐
│              DIFFIE-HELLMAN KEY EXCHANGE                    │
│                                                             │
│  Client                              Server                 │
│     |                                   |                   │
│     |  Public value A                   |                   │
│     |  ──────────────────────────────► |                   │
│     |                                   |                   │
│     |  Public value B                   |                   │
│     |  ◄────────────────────────────── |                   │
│     |                                   |                   │
│     |  Both compute same shared secret  |                   │
│     |  (without ever transmitting it!)  |                   │
│                                                             │
│  Even if attacker captures A and B, they CANNOT compute     │
│  the shared secret without private values.                  │
└─────────────────────────────────────────────────────────────┘
```

#### 3. Public Key Authentication

```
┌─────────────────────────────────────────────────────────────┐
│  - Private key NEVER leaves client machine                  │
│  - Server sends challenge encrypted with YOUR public key    │
│  - Only YOUR private key can decrypt it                     │
│  - Attacker cannot forge responses without private key      │
└─────────────────────────────────────────────────────────────┘
```

---

## SSL/TLS & HTTPS

SSL (Secure Sockets Layer) and its successor TLS (Transport Layer Security) provide encryption for web traffic.

### How SSL/TLS Works

```
┌─────────────────────────────────────────────────────────────┐
│                    TLS HANDSHAKE                            │
│                                                             │
│  Client                              Server                 │
│     |                                   |                   │
│     |  1. ClientHello                   |                   │
│     |     - TLS version                 |                   │
│     |     - Cipher suites supported     |                   │
│     |     - Random number               |                   │
│     |  ──────────────────────────────► |                   │
│     |                                   |                   │
│     |  2. ServerHello                   |                   │
│     |     - Chosen cipher suite         |                   │
│     |     - Random number               |                   │
│     |     - Server certificate          |                   │
│     |  ◄────────────────────────────── |                   │
│     |                                   |                   │
│     |  3. Client verifies certificate   |                   │
│     |     - Signed by trusted CA?       |                   │
│     |     - Domain name matches?        |                   │
│     |     - Not expired?                |                   │
│     |                                   |                   │
│     |  4. Key Exchange                  |                   │
│     |     - Client generates premaster  |                   │
│     |       secret                      |                   │
│     |     - Encrypts with server's      |                   │
│     |       public key                  |                   │
│     |  ──────────────────────────────► |                   │
│     |                                   |                   │
│     |  5. Both derive session keys      |                   │
│     |     from premaster secret         |                   │
│     |                                   |                   │
│     |  6. Finished (encrypted)          |                   │
│     |  ◄────────────────────────────►  |                   │
│     |                                   |                   │
│     |  ════ ENCRYPTED DATA TRANSFER ═══ |                   │
└─────────────────────────────────────────────────────────────┘
```

### Certificate Chain of Trust

```
┌─────────────────────────────────────────────────────────────┐
│                  CERTIFICATE HIERARCHY                      │
│                                                             │
│  ┌─────────────────────────────────┐                        │
│  │      ROOT CA CERTIFICATE        │  ← Pre-installed in    │
│  │   (DigiCert, Let's Encrypt)     │    browsers/OS         │
│  └───────────────┬─────────────────┘                        │
│                  │ signs                                    │
│                  ▼                                          │
│  ┌─────────────────────────────────┐                        │
│  │   INTERMEDIATE CA CERTIFICATE   │                        │
│  └───────────────┬─────────────────┘                        │
│                  │ signs                                    │
│                  ▼                                          │
│  ┌─────────────────────────────────┐                        │
│  │     YOUR DOMAIN CERTIFICATE     │  ← Installed on your   │
│  │      (example.com)              │    server/LB           │
│  └─────────────────────────────────┘                        │
│                                                             │
│  Browser validates entire chain back to trusted root        │
└─────────────────────────────────────────────────────────────┘
```

### Symmetric vs Asymmetric Encryption in TLS

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  ASYMMETRIC (Public/Private Key)                            │
│  ─────────────────────────────────                          │
│  - Used ONLY for handshake & key exchange                   │
│  - Slow but secure for small data                           │
│  - Server's public key in certificate                       │
│  - Server's private key kept secret                         │
│                                                             │
│  SYMMETRIC (Shared Session Key)                             │
│  ─────────────────────────────────                          │
│  - Used for ALL actual data transfer                        │
│  - Fast encryption/decryption                               │
│  - Same key on both sides                                   │
│  - Generated fresh for each session                         │
│                                                             │
│  WHY BOTH?                                                  │
│  ─────────────────────────────────                          │
│  - Asymmetric: Securely exchange the symmetric key          │
│  - Symmetric: Fast encryption for actual data               │
│  - Best of both worlds!                                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Where Certificates Are Installed

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  SCENARIO 1: Direct Server                                  │
│  ─────────────────────────────                              │
│  Browser ──► Nginx/Apache                                   │
│                   ↑                                         │
│              Certificate here                               │
│                                                             │
│  SCENARIO 2: Load Balancer                                  │
│  ─────────────────────────────                              │
│  Browser ──► Load Balancer ──► Backend (HTTP)               │
│                   ↑                                         │
│              Certificate here                               │
│                                                             │
│  SCENARIO 3: CDN/Proxy (Cloudflare)                         │
│  ─────────────────────────────                              │
│  Browser ──► Cloudflare ──► Your Server                     │
│                   ↑              ↑                          │
│              Their cert     Origin cert (optional)          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Getting SSL Certificates

| Provider | Cost | Validity | Best For |
|----------|------|----------|----------|
| **Let's Encrypt** | Free | 90 days (auto-renew) | Most use cases |
| **AWS ACM** | Free | Auto-renew | AWS infrastructure |
| **Cloudflare** | Free | Auto-managed | Using Cloudflare CDN |
| **Commercial CAs** | $10-$500/yr | 1-2 years | Enterprise, EV certs |

**Let's Encrypt with Certbot:**
```bash
# Install certbot
sudo apt install certbot python3-certbot-nginx

# Get certificate and auto-configure Nginx
sudo certbot --nginx -d example.com -d www.example.com

# Auto-renewal is configured automatically
# Test renewal:
sudo certbot renew --dry-run
```

### How TLS Prevents MITM Attacks

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  1. CERTIFICATE VALIDATION                                  │
│     - Certificate must be signed by trusted CA              │
│     - Domain name must match certificate                    │
│     - Certificate must not be expired                       │
│     - Attacker cannot forge valid certificate               │
│                                                             │
│  2. PUBLIC KEY PINNING (HPKP) - Deprecated but concept      │
│     - Browser remembers server's public key                 │
│     - Rejects different keys on subsequent visits           │
│                                                             │
│  3. CERTIFICATE TRANSPARENCY                                │
│     - All certificates logged publicly                      │
│     - Domain owners can monitor for fake certs              │
│                                                             │
│  4. HSTS (HTTP Strict Transport Security)                   │
│     - Browser remembers to always use HTTPS                 │
│     - Prevents SSL stripping attacks                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**MITM Attack Failure:**
```
Attacker tries to intercept:

User ──────► Attacker ──────► Real Server
        
Attacker presents fake certificate:
  ✗ Not signed by trusted CA → Browser rejects
  ✗ Wrong domain name → Browser rejects
  ✗ Self-signed → Browser shows scary warning

User sees: "Your connection is not private" / "Certificate error"
```

---

## Browser to Server SSL Connection

This section walks through exactly what happens when you type `https://example.com` in your browser.

### Complete Flow: Browser → Server

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    COMPLETE HTTPS CONNECTION FLOW                           │
│                                                                             │
│  USER TYPES: https://example.com                                            │
│                                                                             │
│  ┌─────────┐         ┌─────────┐         ┌─────────┐         ┌─────────┐   │
│  │ Browser │         │   DNS   │         │   LB    │         │ Server  │   │
│  └────┬────┘         └────┬────┘         └────┬────┘         └────┬────┘   │
│       │                   │                   │                   │        │
│       │  1. DNS Query     │                   │                   │        │
│       │  "example.com"    │                   │                   │        │
│       │──────────────────►│                   │                   │        │
│       │                   │                   │                   │        │
│       │  2. IP Address    │                   │                   │        │
│       │  "93.184.216.34"  │                   │                   │        │
│       │◄──────────────────│                   │                   │        │
│       │                   │                   │                   │        │
│       │  3. TCP 3-Way Handshake (port 443)    │                   │        │
│       │──────────────────────────────────────►│                   │        │
│       │◄──────────────────────────────────────│                   │        │
│       │──────────────────────────────────────►│                   │        │
│       │                   │                   │                   │        │
│       │  4. TLS Handshake │                   │                   │        │
│       │  (see detailed    │                   │                   │        │
│       │   flow below)     │                   │                   │        │
│       │◄═════════════════════════════════════►│                   │        │
│       │                   │                   │                   │        │
│       │  5. Encrypted HTTP Request            │                   │        │
│       │  GET / HTTP/1.1   │                   │  6. Forward to    │        │
│       │══════════════════════════════════════►│     backend       │        │
│       │                   │                   │─────────────────► │        │
│       │                   │                   │                   │        │
│       │                   │                   │  7. Response      │        │
│       │  8. Encrypted HTTP Response           │◄─────────────────│        │
│       │◄══════════════════════════════════════│                   │        │
│       │                   │                   │                   │        │
│  ═════════════════════════════════════════════════════════════════════════ │
│       │                   │                   │                   │        │
│       │  9. Browser renders page              │                   │        │
│       │     🔒 Shows padlock icon             │                   │        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Step-by-Step Breakdown

#### Step 1-2: DNS Resolution
```
Browser: "What's the IP for example.com?"
DNS:     "It's 93.184.216.34"
```
- Browser checks local cache first
- Then OS cache, then DNS resolver
- Gets IP address of the server (or load balancer)

#### Step 3: TCP Connection (3-Way Handshake)
```
Browser → Server:  SYN         "I want to connect"
Server → Browser:  SYN-ACK     "OK, acknowledged"
Browser → Server:  ACK         "Connection established"
```
- Connection is to port **443** (HTTPS)
- At this point, connection is NOT encrypted yet

#### Step 4: TLS Handshake (The Important Part)

```
                         TLS 1.3 HANDSHAKE
                         
  Browser                                                Server
     │                                                      │
     │                                                      │
     │  ──────────────── CLIENT HELLO ────────────────────► │
     │     • Supported TLS versions (1.2, 1.3)              │
     │     • Supported cipher suites                        │
     │     • Random number (client_random)                  │
     │     • Key share (for Diffie-Hellman)                 │
     │                                                      │
     │                                                      │
     │  ◄───────────────── SERVER HELLO ─────────────────── │
     │     • Chosen TLS version (1.3)                       │
     │     • Chosen cipher suite                            │
     │     • Random number (server_random)                  │
     │     • Key share (server's DH public value)           │
     │                                                      │
     │  ◄───────────────── CERTIFICATE ──────────────────── │
     │     • Server sends its SSL certificate               │
     │     • Contains: domain name, public key, CA signature│
     │     • Also sends intermediate CA certificates        │
     │                                                      │
     │  ◄───────────────── CERTIFICATE VERIFY ───────────── │
     │     • Server proves it owns the certificate          │
     │     • See detailed flow below                        │
     │                                                      │
     │  ◄───────────────── SERVER FINISHED ────────────────  │
     │     • At this point, both sides can compute the      │
     │       session key from the DH key exchange           │
     │     • Server encrypts "finished" message with this   │
     │       NEW session key                                │
     │     • If browser can decrypt it → both have same key │
     │                                                      │
     │                                                      │
     │  ┌─────────────────────────────────────────────┐     │
     │  │  BROWSER VERIFIES (locally, no network):    │     │
     │  │  ✓ Certificate signed by trusted CA?        │     │
     │  │  ✓ Domain name matches certificate?         │     │
     │  │  ✓ Certificate not expired?                 │     │
     │  │  ✓ Certificate not revoked? (OCSP check)    │     │
     │  └─────────────────────────────────────────────┘     │
     │                                                      │
     │                                                      │
     │  ──────────────── CLIENT FINISHED ─────────────────► │
     │     • Browser's finished message                     │
     │     • Proves browser has correct keys                │
     │                                                      │
     │                                                      │
     ╔══════════════════════════════════════════════════════╗
     ║         ENCRYPTED SESSION ESTABLISHED                ║
     ║                                                      ║
     ║  Both sides now have:                                ║
     ║  • Same session keys (derived from DH exchange)      ║
     ║  • All further communication is encrypted            ║
     ╚══════════════════════════════════════════════════════╝
```

**Summary of messages:**

| # | Direction | Message | Purpose |
|---|-----------|---------|---------|
| 1 | Browser → Server | Client Hello | "Here's what I support" |
| 2 | Server → Browser | Server Hello | "Here's what we'll use" |
| 3 | Server → Browser | Certificate | "Here's my identity proof" |
| 4 | Server → Browser | Certificate Verify | "I own this certificate" |
| 5 | Server → Browser | Server Finished | "I'm ready, here's proof" |
| 6 | Browser → Server | Client Finished | "I'm ready too, here's proof" |

#### How Certificate Verify Works (Signature Verification)

The server needs to PROVE it owns the certificate (anyone can copy a public certificate).

```
                    SERVER                              BROWSER
                      │                                    │
                      │                                    │
    ┌─────────────────┴─────────────────┐                  │
    │                                   │                  │
    │  1. Take all handshake messages:  │                  │
    │     ClientHello + ServerHello +   │                  │
    │     Certificate                   │                  │
    │                                   │                  │
    │  2. Compute hash:                 │                  │
    │     hash = SHA256(all_messages)   │                  │
    │          = "abc123def456..."      │                  │
    │                                   │                  │
    │  3. Sign hash with PRIVATE KEY:   │                  │
    │     signature = Encrypt(hash,     │                  │
    │                 PRIVATE_KEY)      │                  │
    │               = "xyz789..."       │                  │
    │                                   │                  │
    └─────────────────┬─────────────────┘                  │
                      │                                    │
                      │  Sends: signature ("xyz789...")    │
                      │ ─────────────────────────────────► │
                      │                                    │
                      │                  ┌─────────────────┴─────────────────┐
                      │                  │                                   │
                      │                  │  1. Compute hash of same messages │
                      │                  │     hash = SHA256(all_messages)   │
                      │                  │          = "abc123def456..."      │
                      │                  │                                   │
                      │                  │  2. Decrypt signature using       │
                      │                  │     PUBLIC KEY from certificate:  │
                      │                  │     decrypted = Decrypt(signature,│
                      │                  │                 PUBLIC_KEY)       │
                      │                  │               = "abc123def456..." │
                      │                  │                                   │
                      │                  │  3. Compare:                      │
                      │                  │     hash == decrypted ?           │
                      │                  │                                   │
                      │                  │     "abc123..." == "abc123..."    │
                      │                  │                                   │
                      │                  │     ✅ MATCH → Server is real!    │
                      │                  │     ❌ NO MATCH → Fake server!    │
                      │                  │                                   │
                      │                  └─────────────────┬─────────────────┘
                      │                                    │
```

**Why this works:**
- Only the real server has the PRIVATE KEY
- What PRIVATE KEY encrypts, only PUBLIC KEY can decrypt
- If browser decrypts and gets correct hash → server must have the private key
- Certificates are public (anyone can copy), but private keys are secret

#### Step 5-8: Encrypted Data Transfer

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      ENCRYPTED HTTP COMMUNICATION                           │
│                                                                             │
│  What browser sends (encrypted):                                            │
│  ┌────────────────────────────────────────────────────────────────────┐     │
│  │  GET / HTTP/1.1                                                    │     │
│  │  Host: example.com                                                 │     │
│  │  User-Agent: Mozilla/5.0 ...                                       │     │
│  │  Accept: text/html,application/xhtml+xml...                        │     │
│  │  Cookie: session=abc123...                                         │     │
│  └────────────────────────────────────────────────────────────────────┘     │
│                                                                             │
│  What actually goes over the wire:                                          │
│  ┌────────────────────────────────────────────────────────────────────┐     │
│  │  17 03 03 00 5a 8c 7f 2a 4b 9e 3d 1c 8f 6a 2b 4d 9c 1e 7f 3a...   │     │
│  │  (encrypted gibberish - unreadable without session key)            │     │
│  └────────────────────────────────────────────────────────────────────┘     │
│                                                                             │
│  What server sends back (encrypted):                                        │
│  ┌────────────────────────────────────────────────────────────────────┐     │
│  │  HTTP/1.1 200 OK                                                   │     │
│  │  Content-Type: text/html                                           │     │
│  │  Set-Cookie: session=xyz789...                                     │     │
│  │                                                                    │     │
│  │  <!DOCTYPE html><html>...</html>                                   │     │
│  └────────────────────────────────────────────────────────────────────┘     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### What Each Party Knows

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         WHO KNOWS WHAT?                                     │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  YOUR ISP / NETWORK ADMIN CAN SEE:                                  │    │
│  │  ✓ That you connected to example.com (DNS query)                    │    │
│  │  ✓ IP address of the server                                         │    │
│  │  ✓ Amount of data transferred                                       │    │
│  │  ✓ Timing of requests                                               │    │
│  │  ✗ CANNOT see: URL path, headers, cookies, request/response body    │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  ATTACKER ON SAME WIFI CAN SEE:                                     │    │
│  │  ✓ Same as ISP (encrypted traffic to example.com)                   │    │
│  │  ✗ CANNOT decrypt the traffic without session keys                  │    │
│  │  ✗ CANNOT impersonate server (no valid certificate)                 │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  THE SERVER CAN SEE:                                                │    │
│  │  ✓ Everything - full request, cookies, your IP                      │    │
│  │  ✓ Decrypted request body                                           │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Certificate Verification Deep Dive

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    HOW BROWSER VERIFIES CERTIFICATE                         │
│                                                                             │
│  Server sends certificate chain:                                            │
│                                                                             │
│  ┌─────────────────────────┐                                                │
│  │ example.com certificate │ ← Server's certificate                        │
│  │ Issued by: Let's Encrypt│                                                │
│  │ Public Key: [key data]  │                                                │
│  │ Valid: 2024-01-01 to    │                                                │
│  │        2024-03-31       │                                                │
│  │ Signature: [signed by   │                                                │
│  │  Let's Encrypt]         │                                                │
│  └───────────┬─────────────┘                                                │
│              │ signed by                                                    │
│              ▼                                                              │
│  ┌─────────────────────────┐                                                │
│  │ Let's Encrypt R3        │ ← Intermediate CA                              │
│  │ Issued by: ISRG Root X1 │                                                │
│  │ Signature: [signed by   │                                                │
│  │  ISRG Root X1]          │                                                │
│  └───────────┬─────────────┘                                                │
│              │ signed by                                                    │
│              ▼                                                              │
│  ┌─────────────────────────┐                                                │
│  │ ISRG Root X1            │ ← Root CA (pre-installed in browser/OS)       │
│  │ Self-signed             │                                                │
│  │ TRUSTED by browser      │                                                │
│  └─────────────────────────┘                                                │
│                                                                             │
│  Browser verification steps:                                                │
│  1. ✓ Is ISRG Root X1 in my trusted store? YES                              │
│  2. ✓ Did ISRG Root X1 sign Let's Encrypt R3? YES (verify signature)        │
│  3. ✓ Did Let's Encrypt R3 sign example.com cert? YES (verify signature)    │
│  4. ✓ Is example.com cert valid for "example.com"? YES (domain match)       │
│  5. ✓ Is certificate not expired? YES (check dates)                         │
│  6. ✓ Is certificate not revoked? YES (check OCSP/CRL)                      │
│                                                                             │
│  ALL CHECKS PASS → 🔒 Show padlock, proceed with connection                 │
│  ANY CHECK FAILS → ⚠️  Show warning, block or warn user                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Real-World Example: What You See

```bash
# Use openssl to see the actual TLS handshake
$ openssl s_client -connect example.com:443 -showcerts

CONNECTED(00000003)
depth=2 C = US, O = Internet Security Research Group, CN = ISRG Root X1
verify return:1
depth=1 C = US, O = Let's Encrypt, CN = R3
verify return:1
depth=0 CN = example.com
verify return:1
---
Certificate chain
 0 s:CN = example.com
   i:C = US, O = Let's Encrypt, CN = R3
 1 s:C = US, O = Let's Encrypt, CN = R3
   i:C = US, O = Internet Security Research Group, CN = ISRG Root X1
---
Server certificate
-----BEGIN CERTIFICATE-----
MIIFLTCCBBWgAwIBAgISA...
-----END CERTIFICATE-----
---
SSL handshake has read 3122 bytes and written 395 bytes
---
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
Server public key is 256 bit
```

### Timeline Summary

| Step | Time | What Happens |
|------|------|-------------|
| 1 | ~1-50ms | DNS lookup |
| 2 | ~10-100ms | TCP handshake (1 RTT) |
| 3 | ~10-100ms | TLS handshake (1-2 RTT for TLS 1.3) |
| 4 | ~10-500ms | HTTP request + response |
| **Total** | **~30-750ms** | **Page starts loading** |

*RTT = Round Trip Time (time for packet to go to server and back)*

---

## Quick Reference

### SSH Commands
```bash
# Generate key pair
ssh-keygen -t ed25519 -C "email@example.com"

# Copy public key to server
ssh-copy-id user@server

# Connect with specific key
ssh -i ~/.ssh/mykey user@server

# Connect through jump host
ssh -J jumphost user@destination

# Port forwarding (local)
ssh -L 8080:localhost:80 user@server

# Port forwarding (remote)
ssh -R 8080:localhost:80 user@server
```

### SCP Commands
```bash
# Upload file
scp file.txt user@server:/path/

# Download file
scp user@server:/path/file.txt ./

# Recursive directory copy
scp -r folder/ user@server:/path/
```

### SSL/TLS Commands
```bash
# Check certificate of a website
openssl s_client -connect example.com:443

# View certificate details
echo | openssl s_client -connect example.com:443 2>/dev/null | openssl x509 -text

# Check certificate expiry
echo | openssl s_client -connect example.com:443 2>/dev/null | openssl x509 -noout -dates

# Generate self-signed certificate (testing only)
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes
```

---

## Common Confusions Clarified

### 1. IdentityFile — Public or Private Key?

**It's the PRIVATE key.**

```
~/.ssh/bastion_key       ← Private key (IdentityFile points to THIS)
~/.ssh/bastion_key.pub   ← Public key (SSH finds this automatically)
```

In your SSH config:
```bash
Host bastion
    HostName bastion.example.com
    User jump-user
    IdentityFile ~/.ssh/bastion_key    # ← This is the PRIVATE key
```

**Why?**
- SSH needs your private key to prove your identity
- The `.pub` file is automatically derived/found when needed
- You NEVER share or specify the private key path publicly

---

### 2. Server Fingerprint — Is it the Public Key?

**It's a HASH of the server's public key** (not the key itself).

```
Server's Public Key (long - hard to verify visually):
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl

                    ↓ SHA256 hash

Fingerprint (short - easy to verify):
SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU
```

**What you see on first connection:**
```
The authenticity of host 'server.com (192.168.1.100)' can't be established.
ED25519 key fingerprint is SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU
Are you sure you want to continue connecting (yes/no)?
```

**Why hash instead of full key?**
- Easier to verify visually (shorter)
- Same security — if fingerprint matches, key matches
- You can call the server admin and read out the fingerprint to verify

**What gets stored:**
- `known_hosts` stores the **full public key** (not just fingerprint)
- Fingerprint is just for human verification

---

### 3. SSL Certificate — Public or Private Key?

**Certificate contains the PUBLIC key.**

```
┌─────────────────────────────────────────────────────────────┐
│  SSL CERTIFICATE CONTENTS                                   │
│                                                             │
│  - Domain name (e.g., example.com)                          │
│  - Organization info                                        │
│  - PUBLIC KEY  ← This is what's in the certificate          │
│  - Validity period                                          │
│  - CA's signature                                           │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  PRIVATE KEY                                                │
│                                                             │
│  - Stored separately on the server                          │
│  - NEVER included in certificate                            │
│  - NEVER transmitted over network                           │
│  - Used to decrypt data encrypted with public key           │
└─────────────────────────────────────────────────────────────┘
```

**File types you'll see:**
```bash
# Certificate (contains public key) - SAFE TO SHARE
example.com.crt
example.com.pem
fullchain.pem

# Private key - NEVER SHARE
example.com.key
privkey.pem
```

---

### 4. Summary: What's Public vs Private

| Item | Contains | Share? |
|------|----------|--------|
| `~/.ssh/id_ed25519` | Private key | ❌ NEVER |
| `~/.ssh/id_ed25519.pub` | Public key | ✅ Yes (add to servers) |
| `IdentityFile` in SSH config | Points to private key | N/A (it's a path) |
| Server fingerprint | Hash of server's public key | ✅ Yes (for verification) |
| `known_hosts` | Server public keys | ✅ Safe (it's public keys) |
| `authorized_keys` | Client public keys | ✅ Safe (it's public keys) |
| SSL Certificate (`.crt`) | Public key + metadata | ✅ Yes (sent to browsers) |
| SSL Private Key (`.key`) | Private key | ❌ NEVER |

---

### 5. Diffie-Hellman Key Exchange Explained

Diffie-Hellman allows two parties to create a shared secret over an insecure channel.

#### What are g and p?

```
p = A very large PRIME number (2048+ bits)
    Both sides know this beforehand (standardized)

g = A "generator" number (base for math)
    Both sides know this beforehand (standardized)

These are PUBLIC and pre-agreed — defined in TLS specification.
When browser says "let's use ffdhe2048", both sides already know g and p.
```

#### How It Works (With Real Numbers)

```
PUBLIC PARAMETERS (everyone knows):
  p = 23  (prime number)
  g = 5   (generator)


BROWSER                                           SERVER
   │                                                 │
   │  Pick private key: a = 6                        │
   │  (random, secret, NEVER sent)                   │
   │                                                 │
   │  Compute public value:                          │
   │  A = g^a mod p                                  │
   │  A = 5^6 mod 23                                 │
   │  A = 15625 mod 23                               │
   │  A = 8                                          │
   │                                                 │
   │  ─────────── Send A = 8 ──────────────────────► │
   │              (in Client Hello)                  │
   │                                                 │
   │                       Pick private key: b = 15  │
   │                       (random, secret, NEVER sent)
   │                                                 │
   │                       Compute public value:     │
   │                       B = g^b mod p             │
   │                       B = 5^15 mod 23           │
   │                       B = 19                    │
   │                                                 │
   │  ◄────────── Send B = 19 ─────────────────────  │
   │              (in Server Hello)                  │
   │                                                 │
   │  Compute shared secret:   Compute shared secret:│
   │  secret = B^a mod p       secret = A^b mod p   │
   │         = 19^6 mod 23            = 8^15 mod 23 │
   │         = 2                      = 2           │
   │                                                 │
   │              ┌─────────────────────────┐        │
   │              │  SAME SECRET = 2        │        │
   │              │  Never sent over wire!  │        │
   │              └─────────────────────────┘        │
   │                                                 │
   │  Session keys derived from this shared secret   │
```

#### What "mod" Means

```
mod = remainder after division

15625 mod 23 = ?
15625 ÷ 23 = 679 remainder 8
So: 15625 mod 23 = 8

Why use mod?
  • Keeps numbers small (doesn't explode to infinity)
  • Makes it IMPOSSIBLE to reverse (discrete logarithm problem)
  
Given A=8, g=5, p=23 → finding 'a' is easy with small numbers
But with 2048-bit p → would take billions of years!
```

#### What's Sent vs What's Secret

| Variable | What It Is | Sent? | Who Knows? |
|----------|-----------|-------|------------|
| **p** | Prime number (modulus) | Pre-agreed | Everyone |
| **g** | Generator (base) | Pre-agreed | Everyone |
| **a** | Browser's private key | ❌ Never | Browser only |
| **b** | Server's private key | ❌ Never | Server only |
| **A** | Browser's public value (g^a mod p) | ✅ Client Hello | Everyone |
| **B** | Server's public value (g^b mod p) | ✅ Server Hello | Everyone |
| **secret** | Shared secret (g^ab mod p) | ❌ Never | Browser + Server |

#### Why Attackers Can't Compute the Secret

```
Attacker sees: A=8, B=19, g=5, p=23

To find shared secret, attacker needs 'a' or 'b'

To get 'a' from 'A = g^a mod p':
  "What power of 5 gives 8 (mod 23)?"
  
This is the DISCRETE LOGARITHM PROBLEM.
  • Easy with small numbers (just try all)
  • IMPOSSIBLE with 2048-bit numbers (more combinations than atoms in universe)

So attacker sees A and B but CANNOT compute the shared secret!
```

#### Named Groups in TLS 1.3

```
Instead of sending g and p, TLS uses "named groups":

  • x25519      ← Most popular (elliptic curve variant)
  • secp256r1   ← Elliptic curve
  • ffdhe2048   ← Traditional DH, 2048-bit prime
  • ffdhe3072   ← Traditional DH, 3072-bit prime

Client Hello: "I support x25519, ffdhe2048"
Server Hello: "Let's use x25519"

Both already know the parameters for x25519 — no need to send them!
```
