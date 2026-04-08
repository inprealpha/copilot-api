# Deployment Feasibility: Free Platforms for Personal Use

**Created:** 2026-04-08
**Repository:** [inprealpha/copilot-api](https://github.com/inprealpha/copilot-api)

This document analyzes the feasibility of deploying copilot-api on various free hosting platforms for personal use.

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Project Requirements](#project-requirements)
3. [Platform Analysis](#platform-analysis)
4. [Free Tier Usage Calculations](#free-tier-usage-calculations)
5. [Recommended Platforms](#recommended-platforms)
6. [Implementation Plans](#implementation-plans)
7. [Conclusion](#conclusion)

---

## Executive Summary

**TL;DR:** Due to the stateful nature of copilot-api (persistent token storage, background refresh loops, long-running processes), **traditional serverless platforms like Vercel and Cloudflare Workers are NOT suitable**. The best free options are:

1. ✅ **Fly.io** - Excellent support, free tier adequate for personal use
2. ✅ **Render** - Good support, free tier available with persistent storage
3. ✅ **Railway.app** - Good support, reasonable free tier
4. ⚠️ **Oracle Cloud Always Free** - Best value but requires credit card
5. ⚠️ **Self-hosted VPS** - Full control, many cheap/free options available

**NOT Recommended:**
- ❌ Vercel (10-second timeout, no persistent storage)
- ❌ Cloudflare Suite (even with KV/R2/D1 - 30s timeout, no background processes)
- ❌ AWS Lambda Free Tier (cold starts, no persistent storage)
- ❌ Netlify Functions (timeout limits, no persistent storage)

**Best Use of Cloudflare:** Use Cloudflare Tunnel with self-hosted Docker (free, secure, no rewrite needed)

---

## Project Requirements

### Technical Requirements

Based on the codebase analysis, copilot-api requires:

| Requirement | Details | Impact on Deployment |
|-------------|---------|---------------------|
| **Runtime** | Node.js >= 20 or Bun >= 1.2.x | Most platforms support Node 20+ |
| **Persistent Storage** | File system at `~/.local/share/copilot-api/` | **Critical blocker for serverless** |
| **Background Process** | Token refresh loop (runs continuously) | Requires always-on or container service |
| **Long Request Duration** | Streaming AI responses (can be 30s+) | Requires adequate timeout limits |
| **Memory** | ~100-200MB typical | Within free tier limits |
| **CPU** | Minimal (mostly I/O bound) | Within free tier limits |
| **Network** | Outbound HTTPS to GitHub APIs | All platforms support |
| **Port** | Default 4141 (configurable) | HTTP/HTTPS reverse proxy needed |

### Critical Dependencies

```json
{
  "node": ">=20.0.0",
  "storage": "Persistent filesystem (tokens, config)",
  "process": "Long-running background worker",
  "timeout": "60+ seconds for streaming responses",
  "state": "In-memory state for tokens and models"
}
```

### Why Serverless Doesn't Work

**Serverless platforms (Vercel, Cloudflare Workers, Lambda) are designed for:**
- Stateless request/response cycles
- Short-lived functions (seconds to minutes)
- No persistent local storage
- Cold starts acceptable

**copilot-api requires:**
- Stateful token management
- Persistent file storage
- Always-running background process
- Long-lived streaming connections

**Fundamental Mismatch:** The architecture of copilot-api is incompatible with Function-as-a-Service (FaaS) platforms.

---

## Platform Analysis

### 1. Fly.io ✅ **RECOMMENDED**

**Deployment Model:** Container-based (Docker)

**Free Tier Details:**
- 3 shared-cpu-1x VMs with 256MB RAM each
- 3GB persistent storage (across all apps)
- 160GB outbound data transfer/month
- Automatic HTTPS/SSL certificates
- Custom domains supported
- Always-on possible (1 instance)

**Compatibility:** ✅ Excellent
- Full Docker support (project has Dockerfile)
- Persistent volumes for token storage
- Always-on containers (no cold starts)
- No timeout limits for HTTP requests
- Built-in health checks

**Free Tier Calculation:**

| Resource | Free Allowance | Estimated Usage (copilot-api) | Headroom |
|----------|----------------|-------------------------------|----------|
| **RAM** | 256MB per VM | ~150MB | ✅ 100MB buffer |
| **Storage** | 3GB total | <100MB (tokens/logs) | ✅ 2.9GB buffer |
| **Bandwidth** | 160GB/month | ~1-5GB/month (personal use) | ✅ 150GB+ buffer |
| **Instances** | 3 VMs | 1 VM needed | ✅ 2 spare |

**Estimated Monthly API Calls on Free Tier:**
- Assuming 100KB per request/response cycle (streaming)
- 160GB ÷ 100KB = **~1,600,000 API calls/month**
- Personal use typically: **1,000-10,000 calls/month**
- **More than adequate for personal use**

**Pros:**
- ✅ Excellent free tier for personal use
- ✅ Native Docker support
- ✅ Persistent volumes
- ✅ Always-on containers
- ✅ No request timeout issues
- ✅ Easy deployment (`flyctl deploy`)
- ✅ Great documentation

**Cons:**
- ⚠️ Requires credit card for verification
- ⚠️ Will charge if you exceed free tier
- ⚠️ Shared CPU (acceptable for personal use)

**Implementation Complexity:** 🟢 Easy (Docker-native)

---

### 2. Render ✅ **RECOMMENDED**

**Deployment Model:** Container-based or native Dockerfile

**Free Tier Details:**
- 750 hours/month free (1 instance always-on)
- 512MB RAM
- Automatic HTTPS/SSL
- Custom domains supported
- Persistent disks (paid, but can use external storage)
- Services spin down after 15 minutes inactivity

**Compatibility:** ⚠️ Good with caveats
- Full Docker support
- **Free tier spins down after inactivity** (cold starts)
- No persistent disk on free tier (need external storage)
- No timeout issues for requests
- Can stay awake with periodic pings

**Free Tier Calculation:**

| Resource | Free Allowance | Estimated Usage | Headroom |
|----------|----------------|-----------------|----------|
| **RAM** | 512MB | ~150MB | ✅ 350MB buffer |
| **Bandwidth** | 100GB/month | ~1-5GB/month | ✅ 95GB+ buffer |
| **Compute** | 750 hours | 730 hours (always-on) | ✅ Adequate |
| **Storage** | None (free tier) | Need external | ❌ Requires workaround |

**Estimated Monthly API Calls:**
- 100GB bandwidth ÷ 100KB per call = **~1,000,000 calls/month**
- **More than adequate for personal use**

**Storage Workaround:**
Since free tier doesn't include persistent disk, you need to:
1. Store tokens in environment variables (less secure)
2. Use external storage (S3, Google Cloud Storage free tier)
3. Upgrade to paid persistent disk ($1-5/month)

**Pros:**
- ✅ Good free tier
- ✅ Docker support
- ✅ Always-on possible (with keep-alive)
- ✅ No credit card required
- ✅ Easy deployment

**Cons:**
- ❌ No persistent disk on free tier
- ⚠️ Spins down after 15 min inactivity
- ⚠️ Cold start delay (30-60 seconds)
- ⚠️ Need workaround for token storage

**Implementation Complexity:** 🟡 Moderate (need storage solution)

---

### 3. Railway.app ✅ **VIABLE**

**Deployment Model:** Container/Dockerfile or buildpack

**Free Tier Details:**
- $5 free credit/month (previously unlimited, now credit-based)
- ~500 hours compute on lowest tier
- Persistent volumes included
- Custom domains supported
- Always-on

**Compatibility:** ✅ Excellent
- Full Docker support
- Persistent volumes for storage
- No cold starts
- No timeout limits
- Built-in monitoring

**Free Tier Calculation:**

| Resource | Free Allowance | Estimated Usage | Headroom |
|----------|----------------|-----------------|----------|
| **Credit** | $5/month | ~$3-4/month | ✅ Tight but works |
| **Storage** | Included in credit | <100MB | ✅ Minimal cost |
| **Bandwidth** | Included | ~1-5GB/month | ✅ Minimal cost |

**Credit Burn Rate:**
- Starter instance: ~$0.007/hour
- 730 hours/month = ~$5.11/month
- **Slightly over free tier but close**

**Estimated Monthly API Calls:**
- Limited by $5 credit, not bandwidth
- **~5,000-10,000 calls/month** (conservative estimate)

**Pros:**
- ✅ Persistent storage included
- ✅ Docker support
- ✅ Always-on
- ✅ Easy deployment
- ✅ Great developer experience

**Cons:**
- ⚠️ Free tier might not cover full month
- ⚠️ Credit-based (not resource-based)
- ⚠️ May need to pause service near month end

**Implementation Complexity:** 🟢 Easy (Docker-native)

---

### 4. Oracle Cloud Always Free ⚠️ **BEST VALUE (if acceptable)**

**Deployment Model:** VM or Container Instance

**Free Tier Details (Always Free - Forever):**
- 2 AMD-based Compute VMs (1/8 OCPU, 1GB RAM each)
- OR 4 Arm-based Ampere A1 cores + 24GB RAM (can split)
- 200GB block storage
- 10TB outbound data transfer/month
- Load balancers, DNS, more

**Compatibility:** ✅ Excellent
- Full VM control (Ubuntu, etc.)
- Run Docker directly
- Persistent storage
- No timeout limits
- Always-on

**Free Tier Calculation:**

| Resource | Free Allowance | Estimated Usage | Headroom |
|----------|----------------|-----------------|----------|
| **RAM** | 1GB (x86) or 24GB (ARM) | ~150MB | ✅ Massive buffer |
| **Storage** | 200GB | <1GB | ✅ 199GB buffer |
| **Bandwidth** | 10TB/month | ~1-5GB/month | ✅ 9.99TB buffer |
| **Compute** | Always-on | 24/7 | ✅ Perfect |

**Estimated Monthly API Calls:**
- 10TB bandwidth ÷ 100KB = **~100,000,000 calls/month**
- **Far exceeds any personal use scenario**

**Pros:**
- ✅ **Best free tier available** (by far)
- ✅ Always free (not trial)
- ✅ Full VM control
- ✅ Massive bandwidth
- ✅ Can run multiple services

**Cons:**
- ❌ Requires credit card
- ❌ More complex setup (VM management)
- ⚠️ Oracle may shut down unused resources
- ⚠️ UI can be confusing

**Implementation Complexity:** 🔴 Harder (VM setup, security, etc.)

---

### 5. Vercel ❌ **NOT RECOMMENDED**

**Deployment Model:** Serverless functions

**Free Tier Details:**
- 100GB bandwidth/month
- Serverless function invocations: unlimited
- Function execution: 100 hours/month
- Function timeout: **10 seconds**

**Compatibility:** ❌ Poor
- **10-second timeout kills streaming responses**
- No persistent filesystem
- Cold starts
- Stateless functions only

**Why It Doesn't Work:**
1. ❌ Copilot tokens stored in files → no persistence
2. ❌ Background token refresh → can't run in functions
3. ❌ Streaming responses take 10-60s → timeout kills them
4. ❌ Stateful token management → incompatible

**Workarounds (Complex):**
- Store tokens in KV database (Vercel KV - paid)
- Split token refresh to separate cron job
- Hope requests finish in 10s (unreliable)

**Implementation Complexity:** 🔴 Very Hard (major refactoring needed)

**Verdict:** Not worth the effort. Use a platform designed for this.

---

### 6. Cloudflare Suite ❌ **NOT RECOMMENDED** (Even with Full Suite)

Cloudflare offers multiple services that could theoretically be combined. Let's analyze if using the full suite makes deployment viable.

#### Cloudflare Services Available

| Service | Free Tier | Purpose |
|---------|-----------|---------|
| **Workers** | 100k requests/day, 10ms CPU/request | Serverless edge functions |
| **Pages** | Unlimited requests, 500 builds/month | Static sites + Functions |
| **KV** | 100k reads/day, 1k writes/day, 1GB storage | Key-value storage |
| **R2** | 10GB storage, 1M Class A ops/month | S3-compatible object storage |
| **D1** | 5GB storage, 5M reads/day | SQLite database |
| **Durable Objects** | Not free (paid feature) | Stateful edge objects |
| **Queues** | 1M operations/month | Message queues |

#### Option A: Cloudflare Workers + KV

**Deployment Model:** Workers for API, KV for token storage

**Free Tier Combined:**
- 100,000 requests/day (Workers)
- 1GB storage (KV)
- 100k reads/day, 1k writes/day (KV)
- 30-second timeout (Workers)

**Compatibility:** ❌ Poor

**Why It Still Doesn't Work:**
1. ❌ **No background processes** - Workers only execute during requests
   - Token refresh must happen on-demand (not ideal)
   - Can't run continuous background loop
   - Tokens might expire between requests
2. ⚠️ **30-second timeout risky** for streaming responses
   - AI completions can take 60+ seconds
   - Timeout will kill long responses
3. ⚠️ **KV write limits** too low for token refresh
   - 1k writes/day = ~40 writes/hour
   - Token refresh every hour → might work
   - But risky if multiple refreshes needed
4. ❌ **Complete rewrite required**
   - Replace all file I/O with KV operations
   - Redesign token refresh mechanism
   - Handle streaming differently

**Free Tier Calculation:**
- 100k requests/day = 3M requests/month
- 1k KV writes/day might suffice for token refresh
- But 30s timeout still problematic

**Implementation Complexity:** 🔴 Very Hard (major refactoring)

#### Option B: Cloudflare Workers + R2

**Deployment Model:** Workers for API, R2 for storage

**Why It Doesn't Work:**
- Same issues as Workers + KV
- R2 has higher latency than KV (not designed for frequent small reads)
- Still no background processes
- Still 30-second timeout

**Verdict:** Not better than KV option.

#### Option C: Cloudflare Workers + D1

**Deployment Model:** Workers for API, D1 SQLite for storage

**Why It Doesn't Work:**
- Same core issues: no background processes, 30s timeout
- D1 overkill for simple token storage
- Still requires major refactoring

**Verdict:** Doesn't solve fundamental problems.

#### Option D: Cloudflare Pages Functions

**Deployment Model:** Pages for dashboard, Functions for API

**Free Tier:**
- Unlimited requests (Functions inherit Workers limits)
- Same 10ms CPU time per request
- Same 30-second timeout

**Why It Doesn't Work:**
- Functions are just Workers under the hood
- Same limitations: no background processes, timeouts
- Not suitable for long-running API proxy

**Verdict:** Same issues as Workers.

#### Option E: Cloudflare Durable Objects

**Deployment Model:** Durable Objects for stateful token management

**Free Tier:** ❌ **Not available** - Durable Objects require paid Workers plan ($5/month minimum)

**Could It Work?**
If you're willing to pay $5/month:
- ✅ Durable Objects provide in-memory state
- ✅ Can maintain background processes within object
- ⚠️ Still 30-second request timeout
- ⚠️ Complex to implement
- ⚠️ Better to use Fly.io/Render at that price point

**Verdict:** Technically possible with paid plan, but not worth it.

#### Full Cloudflare Suite Summary

**Pros:**
- ✅ Generous free tier for requests (100k/day)
- ✅ Global edge network (low latency)
- ✅ Multiple storage options (KV, R2, D1)

**Cons:**
- ❌ No background process support on free tier
- ❌ 30-second timeout insufficient for streaming
- ❌ Requires complete architectural rewrite
- ❌ Token refresh coordination difficult
- ❌ Durable Objects (stateful solution) requires paid plan

**Best Cloudflare Use Case:**
Cloudflare Tunnel for **self-hosted** deployment (covered in Plan 4)
- ✅ Free secure tunnel to localhost
- ✅ No rewrite needed
- ✅ Works with existing Docker setup
- ✅ Automatic HTTPS

**Free Tier Capacity (if it worked):**
- 100k requests/day × 30 days = **3M requests/month**
- More than adequate for personal use
- **But architecture incompatible**

**Implementation Complexity:** 🔴 Very Hard

**Estimated Refactoring Effort:**
- **Time:** 30-50 hours
- **Risk:** High (streaming timeouts, token expiry)
- **Maintenance:** Complex (edge-specific code)

**Final Verdict on Cloudflare Suite:**

❌ **Not recommended** even with full suite access:
1. Free tier lacks Durable Objects (stateful support)
2. 30-second timeout problematic for AI streaming
3. No native background process support
4. Requires extensive refactoring for marginal benefit

**Better alternatives at similar price:**
- **Free:** Fly.io, Render, self-host with Cloudflare Tunnel
- **$5/month:** Railway, Fly.io (more resources), Render (persistent disk)

**Recommended Cloudflare Usage:**
Use **Cloudflare Tunnel** with self-hosted Docker (Plan 4) instead of Workers:
- ✅ Free
- ✅ No refactoring needed
- ✅ Secure tunnel to localhost
- ✅ Automatic HTTPS
- ✅ Best of both worlds

---

### 7. AWS Lambda Free Tier ❌ **NOT RECOMMENDED**

**Deployment Model:** Serverless functions

**Free Tier Details (Permanent):**
- 1M requests/month
- 400,000 GB-seconds compute/month
- 15-minute maximum timeout

**Compatibility:** ⚠️ Marginal
- 15-minute timeout sufficient
- No persistent storage (need EFS - extra cost)
- Cold starts problematic
- Complex setup

**Why It's Difficult:**
1. ⚠️ Need EFS for persistent storage (extra cost)
2. ⚠️ Cold starts interrupt token refresh
3. ⚠️ Complex deployment (API Gateway, Lambda, EFS, IAM)
4. ⚠️ Token refresh coordination hard

**Free Tier Calculation:**
- 1M requests/month adequate
- But EFS costs extra (~$0.30/GB-month)

**Implementation Complexity:** 🔴 Very Hard

**Verdict:** Possible but overly complex for personal use.

---

### 8. Self-Hosted Options ✅ **FULL CONTROL**

#### Option A: Free VPS Providers

**Oracle Cloud Always Free** (covered above)
- Best option for free VM

**Google Cloud Free Tier:**
- 1 f1-micro instance (US regions)
- 30GB-month standard persistent disk
- 1GB network egress/month (very limited)
- ⚠️ 1GB bandwidth too low for API proxy

**AWS EC2 Free Tier:**
- t2.micro instance (750 hours/month, 12 months only)
- 30GB storage
- 15GB data out/month
- ❌ Only free for 1 year

#### Option B: Cheap VPS ($3-5/month)

**Recommended providers:**
- Hetzner Cloud: €3.79/month (CAX11: 2 vCPU, 4GB RAM, 40GB SSD)
- DigitalOcean: $4/month (1GB RAM, 25GB SSD)
- Linode: $5/month (1GB RAM, 25GB SSD)
- Vultr: $2.50/month (512MB RAM, 10GB SSD)

#### Option C: Home Server

**Free if you have:**
- Old laptop/desktop
- Raspberry Pi
- Docker installed
- Dynamic DNS (free from services like DuckDNS)

**Pros:**
- ✅ Totally free (electricity cost minimal)
- ✅ Full control
- ✅ No quotas
- ✅ Learning opportunity

**Cons:**
- ⚠️ Uptime depends on your hardware
- ⚠️ ISP may block port 80/443
- ⚠️ Dynamic IP needs DDNS
- ⚠️ Security responsibility is yours

---

## Free Tier Usage Calculations

### Bandwidth Requirements

**Typical Request/Response Sizes:**

| Operation | Approximate Size | Notes |
|-----------|------------------|-------|
| Simple completion | 5-20KB | Short code snippet |
| Chat completion | 10-50KB | Conversation turn |
| Long streaming response | 50-200KB | Large code generation |
| Model list | 2-5KB | Cached usually |

**Personal Use Estimates:**

| Usage Pattern | Requests/Day | Requests/Month | Bandwidth/Month |
|---------------|--------------|----------------|-----------------|
| Light (hobbyist) | 10-50 | 300-1,500 | 3-75MB |
| Moderate (active dev) | 50-200 | 1,500-6,000 | 75-600MB |
| Heavy (daily coding) | 200-500 | 6,000-15,000 | 600MB-1.5GB |
| Very Heavy | 500+ | 15,000+ | 1.5GB+ |

### Platform Capacity vs Usage

| Platform | Free Bandwidth | Light Use | Moderate Use | Heavy Use | Very Heavy |
|----------|----------------|-----------|--------------|-----------|------------|
| **Fly.io** | 160GB | ✅✅✅ | ✅✅✅ | ✅✅✅ | ✅✅ |
| **Render** | 100GB | ✅✅✅ | ✅✅✅ | ✅✅✅ | ✅✅ |
| **Railway** | ~$5 credit | ✅✅ | ✅ | ⚠️ | ❌ |
| **Oracle Cloud** | 10TB | ✅✅✅ | ✅✅✅ | ✅✅✅ | ✅✅✅ |

**Legend:**
- ✅✅✅ More than adequate
- ✅✅ Comfortable headroom
- ✅ Adequate
- ⚠️ Tight but possible
- ❌ Insufficient

### Storage Requirements

**copilot-api Storage Footprint:**

```
~/.local/share/copilot-api/
├── copilot-token.txt       # ~2KB (refreshed periodically)
├── github-token.txt        # ~500 bytes (persistent)
├── config.json            # ~2-5KB (user config)
├── models.json            # ~5-10KB (cached model list)
└── (optional logs)        # Variable (0-100MB)
```

**Total Storage Needed:** <100MB typically (excluding logs)

All platforms listed provide sufficient storage for this minimal footprint.

---

## Recommended Platforms

### For Absolute Beginners

**🥇 Render** (No credit card, easy start)
1. Sign up (GitHub OAuth)
2. Connect repository
3. Create Web Service (Docker)
4. Add environment variables
5. Deploy

**Limitations:**
- Spins down after 15 min inactivity
- No persistent disk (need workaround)
- Cold starts when spinning up

**Best for:** Testing, learning, occasional use

---

### For Personal Daily Use

**🥇 Fly.io** (Best balance)
1. Excellent free tier
2. Always-on
3. Persistent storage
4. Professional setup

**Setup:**
```bash
# Install flyctl
curl -L https://fly.io/install.sh | sh

# Clone and deploy
git clone https://github.com/inprealpha/copilot-api.git
cd copilot-api
flyctl launch
flyctl deploy
```

**Best for:** Regular personal use, production-like environment

---

### For Maximum Free Resources

**🥇 Oracle Cloud Always Free** (Most generous)
1. Create Always Free account
2. Spin up Ampere A1 instance (4 cores, 24GB RAM)
3. Install Docker
4. Deploy copilot-api container

**Best for:** Power users, running multiple services, learning cloud infrastructure

---

### For Zero Cost (No Credit Card)

**🥇 Self-Hosted** (Raspberry Pi, old laptop, etc.)
1. Install Docker
2. Pull/build copilot-api image
3. Run container
4. Setup port forwarding (optional)

**Best for:** Learning, full control, local network use

---

## Implementation Plans

### Plan 1: Deploy to Fly.io (Recommended)

**Prerequisites:**
- Fly.io account (requires credit card verification)
- `flyctl` CLI installed
- GitHub account with Copilot access

**Step-by-Step:**

1. **Install Fly.io CLI:**
   ```bash
   curl -L https://fly.io/install.sh | sh
   ```

2. **Login to Fly.io:**
   ```bash
   flyctl auth login
   ```

3. **Clone Repository:**
   ```bash
   git clone https://github.com/inprealpha/copilot-api.git
   cd copilot-api
   ```

4. **Create `fly.toml` Configuration:**
   ```toml
   app = "my-copilot-api"
   primary_region = "iad"  # Choose closest region

   [build]
     dockerfile = "Dockerfile"

   [env]
     PORT = "4141"

   [http_service]
     internal_port = 4141
     force_https = true
     auto_stop_machines = false  # Keep always-on
     auto_start_machines = false
     min_machines_running = 1

   [[vm]]
     memory = '256mb'
     cpu_kind = 'shared'
     cpus = 1

   [[mounts]]
     source = "copilot_data"
     destination = "/root/.local/share/copilot-api"
     initial_size = "1gb"
   ```

5. **Create Persistent Volume:**
   ```bash
   flyctl volumes create copilot_data --size 1
   ```

6. **Deploy:**
   ```bash
   flyctl deploy
   ```

7. **Run Initial Authentication:**
   ```bash
   # SSH into the machine
   flyctl ssh console

   # Inside the container
   cd /app
   ./docker-entrypoint.sh auth

   # Follow OAuth flow (device code will be shown)
   # Exit after auth completes
   exit
   ```

8. **Restart to Start Server:**
   ```bash
   flyctl apps restart
   ```

9. **Get Your API URL:**
   ```bash
   flyctl status
   # Your API will be at: https://my-copilot-api.fly.dev
   ```

10. **Test:**
    ```bash
    curl https://my-copilot-api.fly.dev/v1/models
    ```

**Estimated Time:** 15-30 minutes

**Cost:** $0/month (within free tier for personal use)

---

### Plan 2: Deploy to Render

**Prerequisites:**
- Render account (no credit card required)
- GitHub account with Copilot access

**Step-by-Step:**

1. **Fork Repository:**
   - Go to https://github.com/inprealpha/copilot-api
   - Click "Fork"

2. **Create External Storage for Tokens** (Workaround for no persistent disk):

   Option A: Use environment variables
   ```bash
   # After first auth locally, export token
   export GH_TOKEN="your_github_token_here"
   ```

   Option B: Use Render Secrets (one-time setup)
   - Run auth locally first
   - Copy token from `~/.local/share/copilot-api/github-token.txt`
   - Add as Render environment variable

3. **Deploy on Render:**
   - Login to Render.com
   - Click "New +" → "Web Service"
   - Connect your GitHub repository fork
   - Configure:
     - Name: `copilot-api`
     - Environment: `Docker`
     - Region: Choose closest
     - Branch: `main`
     - Instance Type: `Free`
   - Environment Variables:
     ```
     GH_TOKEN=your_github_token
     PORT=4141
     ```
   - Click "Create Web Service"

4. **Keep Service Awake** (Prevent spin-down):
   - Use cron-job.org or similar to ping every 10 minutes:
     ```
     https://copilot-api-xxxx.onrender.com/
     ```

5. **Test:**
   ```bash
   curl https://copilot-api-xxxx.onrender.com/v1/models
   ```

**Limitations:**
- Cold start delay (30-60s) after inactivity
- Need external token management
- Free tier may spin down

**Estimated Time:** 20-40 minutes

**Cost:** $0/month

---

### Plan 3: Deploy to Railway.app

**Prerequisites:**
- Railway account
- GitHub account with Copilot access

**Step-by-Step:**

1. **Login to Railway:**
   - Go to https://railway.app
   - Sign up with GitHub

2. **Create New Project:**
   - Click "New Project"
   - Select "Deploy from GitHub repo"
   - Choose `inprealpha/copilot-api` (or your fork)

3. **Configure Service:**
   - Railway auto-detects Dockerfile
   - Add environment variables:
     ```
     PORT=4141
     ```

4. **Add Persistent Volume:**
   - In service settings → "Volumes"
   - Add volume:
     - Mount path: `/root/.local/share/copilot-api`
     - Size: 1GB

5. **Deploy:**
   - Railway automatically deploys
   - Wait for build to complete

6. **Run Initial Auth:**
   - In Railway dashboard, open "Terminal" for your service
   - Run:
     ```bash
     ./docker-entrypoint.sh auth
     ```
   - Follow OAuth device flow
   - Restart service after auth

7. **Get Domain:**
   - Click "Generate Domain" in Railway dashboard
   - Your API: `https://copilot-api-production-xxxx.up.railway.app`

8. **Monitor Credits:**
   - Check usage in Railway dashboard
   - $5 credit should last ~1 month for personal use

**Estimated Time:** 15-25 minutes

**Cost:** $0/month (within $5 credit for light use)

---

### Plan 4: Self-Host with Docker (Free, No Cloud)

**Prerequisites:**
- Machine with Docker installed (PC, Mac, Raspberry Pi, etc.)
- GitHub account with Copilot access

**Step-by-Step:**

1. **Clone Repository:**
   ```bash
   git clone https://github.com/inprealpha/copilot-api.git
   cd copilot-api
   ```

2. **Build Docker Image:**
   ```bash
   docker build -t copilot-api .
   ```

3. **Run Authentication:**
   ```bash
   docker run -it --rm \
     -v copilot-data:/root/.local/share/copilot-api \
     copilot-api auth

   # Follow OAuth device code flow
   # Open browser to GitHub
   # Enter code shown
   # Return to terminal when complete
   ```

4. **Start Server:**
   ```bash
   docker run -d \
     --name copilot-api \
     -p 4141:4141 \
     -v copilot-data:/root/.local/share/copilot-api \
     --restart unless-stopped \
     copilot-api start
   ```

5. **Test Locally:**
   ```bash
   curl http://localhost:4141/v1/models
   ```

6. **Optional: Expose to Internet**

   **Option A: Use Cloudflare Tunnel (Free):**
   ```bash
   # Install cloudflared
   brew install cloudflare/cloudflare/cloudflared  # macOS
   # Or download from https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/install-and-setup/installation/

   # Authenticate
   cloudflared tunnel login

   # Create tunnel
   cloudflared tunnel create copilot-api

   # Configure tunnel (create config.yml)
   cat > ~/.cloudflared/config.yml <<EOF
   tunnel: <TUNNEL-ID>
   credentials-file: /root/.cloudflared/<TUNNEL-ID>.json

   ingress:
     - hostname: copilot-api.yourdomain.com
       service: http://localhost:4141
     - service: http_status:404
   EOF

   # Run tunnel
   cloudflared tunnel run copilot-api
   ```

   **Option B: Use ngrok (Free tier):**
   ```bash
   # Install ngrok
   brew install ngrok  # macOS
   # Or download from https://ngrok.com/download

   # Run tunnel
   ngrok http 4141

   # Use provided URL (e.g., https://xxxx.ngrok.io)
   ```

   **Option C: Port Forward (Router config):**
   - Forward external port 80/443 → internal 4141
   - Setup dynamic DNS (DuckDNS, No-IP, etc.)
   - Configure reverse proxy (nginx, caddy) for HTTPS

**Estimated Time:** 20-40 minutes

**Cost:** $0/month (just electricity)

---

### Plan 5: Oracle Cloud Always Free (Most Resources)

**Prerequisites:**
- Oracle Cloud account (requires credit card)
- GitHub account with Copilot access

**Step-by-Step:**

1. **Create Oracle Cloud Account:**
   - Go to https://www.oracle.com/cloud/free/
   - Sign up for Always Free tier
   - Verify with credit card (won't charge for Always Free resources)

2. **Create Compute Instance:**
   - Login to Oracle Cloud Console
   - Navigate to Compute → Instances
   - Click "Create Instance"
   - Configure:
     - Name: `copilot-api`
     - Image: Ubuntu 22.04 (minimal)
     - Shape: VM.Standard.A1.Flex (Ampere ARM)
       - 2 OCPUs, 12GB RAM (within free tier)
     - Networking: Create new VCN (default)
     - SSH Keys: Upload or generate
   - Click "Create"

3. **Configure Firewall:**
   - In instance details → Attached VCNs → Subnets
   - Click on subnet → Security Lists
   - Add Ingress Rule:
     - Source CIDR: `0.0.0.0/0`
     - Destination Port: `4141`
     - Protocol: TCP

4. **SSH into Instance:**
   ```bash
   ssh ubuntu@<instance-public-ip>
   ```

5. **Install Docker:**
   ```bash
   # Update system
   sudo apt update && sudo apt upgrade -y

   # Install Docker
   curl -fsSL https://get.docker.com -o get-docker.sh
   sudo sh get-docker.sh

   # Add user to docker group
   sudo usermod -aG docker ubuntu

   # Logout and login again for group to take effect
   exit
   ssh ubuntu@<instance-public-ip>
   ```

6. **Deploy copilot-api:**
   ```bash
   # Clone repository
   git clone https://github.com/inprealpha/copilot-api.git
   cd copilot-api

   # Build image
   docker build -t copilot-api .

   # Run auth
   docker run -it --rm \
     -v ~/copilot-data:/root/.local/share/copilot-api \
     copilot-api auth

   # Start service
   docker run -d \
     --name copilot-api \
     -p 4141:4141 \
     -v ~/copilot-data:/root/.local/share/copilot-api \
     --restart unless-stopped \
     copilot-api start
   ```

7. **Configure OS Firewall:**
   ```bash
   # Allow port 4141
   sudo ufw allow 4141/tcp
   sudo ufw enable
   ```

8. **Test:**
   ```bash
   curl http://<instance-public-ip>:4141/v1/models
   ```

9. **Optional: Setup Domain + HTTPS:**
   ```bash
   # Install Caddy (auto HTTPS)
   sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https
   curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
   curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
   sudo apt update
   sudo apt install caddy

   # Configure Caddyfile
   sudo nano /etc/caddy/Caddyfile

   # Add:
   your-domain.com {
     reverse_proxy localhost:4141
   }

   # Restart Caddy
   sudo systemctl restart caddy
   ```

**Estimated Time:** 45-90 minutes

**Cost:** $0/month (Always Free tier)

---

## Architectural Modifications for Serverless (Advanced)

If you **really** want to run on Vercel/Cloudflare Workers/Pages, you'd need to refactor significantly:

### Required Changes

1. **Remove File-Based Storage:**
   - Replace filesystem with KV store (Vercel KV, Cloudflare KV, Redis)
   - Store tokens in database instead of files
   - Cost: ~$5-10/month for managed KV
   - Cloudflare KV free tier: 1k writes/day (tight for token refresh)

2. **Remove Background Token Refresh:**
   - Move to on-demand refresh (check expiry on each request)
   - Or use scheduled cron job (separate function)
   - Risk: Token expiry between refreshes
   - Cloudflare: Could use Cron Triggers (Workers Paid plan required)

3. **Optimize for Short Execution:**
   - Pre-fetch and cache tokens aggressively
   - Minimize cold start time
   - May break with long streaming responses

4. **State Management:**
   - Move all state to external store
   - Stateless function instances
   - Increased latency and complexity

### Estimated Refactoring Effort

- **Time:** 20-40 hours of development
- **Complexity:** High (major architectural changes)
- **Maintenance:** Ongoing (different from current design)
- **Reliability:** Lower (more failure points)

### Recommendation

**Don't do it.** The effort required to make copilot-api work on pure serverless platforms far exceeds the benefit. Use a container platform (Fly.io, Render, Railway, Oracle Cloud) instead.

---

## Conclusion

### Best Platform by Use Case

| Use Case | Recommended Platform | Why |
|----------|---------------------|-----|
| **Simplest Setup** | Render | No credit card, easy deploy, GitHub integration |
| **Best Free Tier** | Fly.io | Generous limits, always-on, professional |
| **Most Resources** | Oracle Cloud Always Free | 10TB bandwidth, 24GB RAM, free forever |
| **Learning/Testing** | Self-hosted Docker | Full control, free, educational |
| **Daily Production Use** | Fly.io or Railway | Reliable, good DX, adequate free tier |

### Quick Decision Tree

```
Do you have a credit card for verification?
├─ YES → Use Fly.io (best balance) or Oracle Cloud (most resources)
└─ NO  → Use Render (easy) or Self-host (free)

Do you want zero maintenance?
├─ YES → Use Fly.io or Railway (managed platforms)
└─ NO  → Use Oracle Cloud VM or Self-host (more control)

How much will you use it?
├─ Light (occasional)    → Render or Railway
├─ Moderate (daily)      → Fly.io
├─ Heavy (production)    → Oracle Cloud or paid tier
└─ Learning/Development  → Self-host Docker
```

### Final Recommendation

**For most users:** Start with **Fly.io**
- Best balance of ease-of-use and features
- Free tier adequate for personal use
- Professional-grade infrastructure
- Easy to upgrade if needed

**If no credit card:** Use **Render** or **self-host**

**If maximum free resources needed:** Use **Oracle Cloud Always Free**

**Avoid:** Vercel, Cloudflare Workers/Suite, AWS Lambda (not worth the effort - use Cloudflare Tunnel for self-hosting instead)

---

### Next Steps

1. Choose platform based on your needs
2. Follow implementation plan above
3. Deploy and test
4. Monitor usage to ensure staying within free tier
5. Consider upgrading to paid tier if needed (~$5-10/month)

### Support

For issues or questions:
- copilot-api GitHub: https://github.com/inprealpha/copilot-api/issues
- Platform-specific documentation linked in each implementation plan

---

**Document Version:** 1.0
**Last Updated:** 2026-04-08
**Author:** Technical feasibility analysis for personal deployment
