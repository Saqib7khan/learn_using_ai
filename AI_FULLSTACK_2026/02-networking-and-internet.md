# 02 — Networking & the Internet

> Every system you will ever design runs on top of the internet. If you don't understand how data travels from a user's browser to your server and back, you'll make architectural mistakes that no amount of AI-generated code can fix.

---

## 1. Concept Explanation

### The Internet Is Just Computers Talking to Each Other

Strip away the jargon, and networking is simple: **one computer sends data to another computer through a series of intermediate computers (routers), following agreed-upon rules (protocols).**

The complexity lives in those rules and how they layer on top of each other.

### The OSI Model (The 7-Layer Blueprint)

Think of sending a letter. You write the message (Layer 7), put it in an envelope with an address (Layer 4-3), and hand it to the postal service (Layer 1-2). Networking works the same way, in layers:

| Layer | Name | What It Does | What You Need to Know |
|-------|------|--------------|----------------------|
| 7 | Application | HTTP, HTTPS, WebSocket, gRPC | **This is where your app lives** |
| 6 | Presentation | Encryption, compression, encoding | TLS/SSL operates here |
| 5 | Session | Managing connections | Session persistence |
| 4 | Transport | TCP (reliable) vs UDP (fast) | **Crucial for architecture decisions** |
| 3 | Network | IP addressing, routing | Public vs private IPs, subnets |
| 2 | Data Link | MAC addresses, Ethernet, Wi-Fi | Mostly abstracted away |
| 1 | Physical | Cables, radio waves, fiber | Entirely abstracted away |

**For AI-era development, you need deep understanding of layers 3-7.** The lower layers are handled by infrastructure.

### DNS: The Internet's Phone Book

When a user types `app.example.com` in their browser, here's what actually happens:

```
Browser: "What's the IP for app.example.com?"
    ↓
Browser Cache → (miss)
    ↓
OS Cache → (miss)
    ↓
ISP's DNS Resolver → (miss)
    ↓
Root DNS Server: "Ask the .com nameserver"
    ↓
.com Nameserver: "Ask example.com's nameserver at ns1.cloudflare.com"
    ↓
Cloudflare DNS: "app.example.com → 104.26.10.78"
    ↓
Browser: "Got it. Connecting to 104.26.10.78..."
```

**DNS Record Types You Must Know:**

| Record | Purpose | Example |
|--------|---------|---------|
| A | Maps domain to IPv4 address | `app.example.com → 104.26.10.78` |
| AAAA | Maps domain to IPv6 address | `app.example.com → 2606:4700::1` |
| CNAME | Alias one domain to another | `www.example.com → example.com` |
| MX | Mail server routing | `example.com → mail.google.com` |
| TXT | Arbitrary text (verification, SPF) | `v=spf1 include:_spf.google.com` |
| NS | Nameserver delegation | `example.com → ns1.cloudflare.com` |

**TTL (Time To Live)**: How long DNS records are cached. Short TTL (60s) = fast propagation but more DNS queries. Long TTL (86400s = 24h) = less load but slow changes.

**Why this matters**: When you deploy a new server and update DNS, users with cached DNS won't see the change until their TTL expires. This is why DNS changes "take time to propagate."

### TCP vs UDP: Reliability vs Speed

**TCP (Transmission Control Protocol)**:
- Establishes a connection (3-way handshake: SYN → SYN-ACK → ACK)
- Guarantees delivery (retransmits lost packets)
- Guarantees order (packets arrive in sequence)
- Flow control (doesn't overwhelm the receiver)
- **Used by**: HTTP, HTTPS, WebSocket, databases, email

Think of TCP as a phone call — you establish a connection, confirm the other person hears you, and speak in order.

**UDP (User Datagram Protocol)**:
- No connection setup
- No delivery guarantee (fire and forget)
- No order guarantee
- Much faster, lower latency
- **Used by**: Video streaming, online gaming, DNS queries, WebRTC, IoT

Think of UDP as throwing letters over a fence — fast, but you don't know if they arrived or in what order.

**Architecture decision**: If you're building a chat app, which protocol? TCP (via WebSockets) — you can't afford to lose messages. If you're building a live video feature? UDP (via WebRTC) — a dropped frame is fine, but lag is not.

### HTTP: How the Web Talks

HTTP (Hypertext Transfer Protocol) is the language browsers and servers speak.

**Anatomy of an HTTP Request:**
```
GET /api/users/123 HTTP/2
Host: api.example.com
Authorization: Bearer eyJhbGciOi...
Accept: application/json
Content-Type: application/json
```

**HTTP Methods (Verbs):**
| Method | Purpose | Idempotent? | Has Body? |
|--------|---------|-------------|-----------|
| GET | Read data | Yes | No |
| POST | Create data | No | Yes |
| PUT | Replace entire resource | Yes | Yes |
| PATCH | Update partial resource | No* | Yes |
| DELETE | Remove data | Yes | No |

**HTTP Status Codes (Know These by Heart):**
| Code | Meaning | When |
|------|---------|------|
| 200 | OK | Successful GET/PUT/PATCH |
| 201 | Created | Successful POST |
| 204 | No Content | Successful DELETE |
| 301 | Moved Permanently | URL redirect (SEO) |
| 302 | Found (Temporary Redirect) | Temporary redirect |
| 304 | Not Modified | Cached response is still valid |
| 400 | Bad Request | Client sent invalid data |
| 401 | Unauthorized | Not authenticated |
| 403 | Forbidden | Authenticated but not authorized |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Resource state conflict |
| 422 | Unprocessable Entity | Validation failed |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Server crashed |
| 502 | Bad Gateway | Upstream server failed |
| 503 | Service Unavailable | Server overloaded |
| 504 | Gateway Timeout | Upstream server too slow |

**HTTP/1.1 vs HTTP/2 vs HTTP/3:**

| Feature | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---------|----------|--------|--------|
| Connections | One request per connection | Multiplexed (many requests, one connection) | Multiplexed over QUIC |
| Header Compression | No | HPACK | QPACK |
| Transport | TCP | TCP | UDP (QUIC) |
| Head-of-Line Blocking | Yes (both TCP and HTTP level) | TCP level only | Eliminated |
| Adoption | Legacy | Majority of web | Growing fast |

HTTP/3 uses **QUIC** (built on UDP) to eliminate the head-of-line blocking problem. If one packet is lost, only that stream is affected, not ALL streams on the connection.

### TLS/SSL: Encrypting Everything

When you see `https://` instead of `http://`, TLS (Transport Layer Security) is at work.

**The TLS Handshake (simplified):**
```
Client: "Hello, I support these encryption methods"
    ↓
Server: "Let's use this one. Here's my certificate (signed by Let's Encrypt)"
    ↓
Client: "I trust Let's Encrypt. Here's a shared secret, encrypted with your public key"
    ↓
Server: "Got it. We now have a shared symmetric key"
    ↓
[All subsequent data encrypted with shared key]
```

**Why symmetric + asymmetric?** Asymmetric encryption (public/private key) is slow but secure for key exchange. Symmetric encryption (shared key) is fast for data transfer. TLS uses asymmetric to establish a shared symmetric key.

**Let's Encrypt**: Free, automated TLS certificates. No excuse not to use HTTPS in 2026.

### WebSockets: Persistent Bidirectional Communication

HTTP is request-response: the client asks, the server answers. What if the server needs to push data to the client unprompted?

WebSockets create a persistent connection that either side can send data through at any time.

```
Client                          Server
  |--- HTTP Upgrade Request --->  |
  |<-- 101 Switching Protocols -- |
  |                               |
  |<===== WebSocket Open ======>  |
  |                               |
  |--- "Hello" ----------------> |
  |<-- "Hi there" --------------- |
  |<-- "New notification" ------- |  (server pushes without request)
  |<-- "Price update: $142.50" -- |  (real-time data)
  |                               |
  |--- Close ------------------> |
```

**Use cases**: Chat applications, live dashboards, collaborative editing, real-time gaming, stock tickers.

### Server-Sent Events (SSE): One-Way Server Push

Simpler than WebSockets when you only need server → client streaming.

```
Client                          Server
  |--- GET /events ------------> |
  |<-- data: {"price": 142.50} - |
  |<-- data: {"price": 142.75} - |
  |<-- data: {"price": 143.00} - |
  |     (keeps streaming...)      |
```

**ChatGPT uses SSE** for streaming responses token-by-token. So does Claude. So does every LLM-powered chat UI.

**When to use SSE vs WebSockets:**
| SSE | WebSockets |
|-----|------------|
| One-way (server → client) | Bidirectional |
| Auto-reconnects | Manual reconnection |
| Works over HTTP/2 naturally | Separate protocol |
| Simple to implement | More complex |
| Use for: notifications, feeds, AI streaming | Use for: chat, collab editing, gaming |

### gRPC: Fast Machine-to-Machine Communication

REST is human-readable (JSON over HTTP). gRPC is machine-optimized (Protocol Buffers over HTTP/2).

```protobuf
// user.proto — schema definition
service UserService {
  rpc GetUser (GetUserRequest) returns (User);
  rpc ListUsers (ListUsersRequest) returns (stream User);
}

message User {
  string id = 1;
  string name = 2;
  string email = 3;
}
```

**Why gRPC?**
- 5-10x smaller payloads than JSON
- Strongly typed (schema enforced)
- Bidirectional streaming
- Auto-generated clients in any language

**When to use**: Microservice-to-microservice communication. NOT for browser clients (browsers don't natively support HTTP/2 trailers that gRPC needs, though gRPC-Web exists as a workaround).

### CORS: Why Your Frontend Gets Blocked

**CORS (Cross-Origin Resource Sharing)** is a browser security mechanism.

When your frontend at `app.example.com` tries to call your API at `api.example.com`, the browser blocks it by default. **Different subdomains = different origins.**

```
Browser: "Hey api.example.com, can app.example.com make requests?"
    ↓
Server response headers:
  Access-Control-Allow-Origin: https://app.example.com
  Access-Control-Allow-Methods: GET, POST, PUT, DELETE
  Access-Control-Allow-Headers: Authorization, Content-Type
```

**Common CORS mistakes:**
- Setting `Access-Control-Allow-Origin: *` in production (allows ANY website to call your API)
- Forgetting to handle `OPTIONS` preflight requests
- Not including credentials support when using cookies

### CDNs: Bringing Content Closer to Users

A CDN (Content Delivery Network) caches your content at **edge locations** worldwide.

```
Without CDN:
  User in Tokyo → Request → Your server in Virginia (200ms latency)

With CDN:
  User in Tokyo → Request → CDN edge in Tokyo (20ms latency)
```

**What CDNs cache**: Static assets (images, CSS, JS), API responses (with cache headers), entire pages (SSG/ISR).

**Major CDNs**: Cloudflare (also WAF, DDoS protection), CloudFront (AWS), Fastly (Varnish-based), Vercel Edge Network.

### Load Balancers: Distributing Traffic

When one server isn't enough, you run multiple servers behind a load balancer.

**Layer 4 (TCP) Load Balancer:**
- Routes based on IP + port
- Doesn't inspect HTTP content
- Faster, less intelligent
- AWS NLB, HAProxy in TCP mode

**Layer 7 (HTTP) Load Balancer:**
- Routes based on URL path, headers, cookies
- Can do SSL termination
- Can route `/api/*` to backend servers, `/` to frontend servers
- AWS ALB, Nginx, Cloudflare Load Balancer

**Load Balancing Algorithms:**
| Algorithm | How It Works | Best For |
|-----------|-------------|----------|
| Round Robin | Rotate through servers | Equal-capacity servers |
| Least Connections | Send to least-busy server | Variable request times |
| IP Hash | Same IP always goes to same server | Sticky sessions |
| Weighted | Some servers get more traffic | Mixed-capacity fleet |

---

## 2. Why This Matters in Real Companies

**At every company, networking decisions affect:**

- **Performance**: A missing CDN means your Australian users have 500ms latency. A missing index on your API means 2s response times under load.
- **Cost**: Data transfer is expensive ($0.09/GB on AWS). Efficient protocols and caching save thousands per month.
- **Reliability**: DNS misconfiguration can take your entire app offline. TLS certificate expiry is a common outage cause.
- **Security**: HTTP without TLS leaks user data. Missing CORS headers expose your API. Unprotected WebSocket endpoints become attack vectors.

**Stripe** processes millions of API calls per day. Their API response time averages 200ms globally because they invested heavily in edge routing, connection pooling, and HTTP/2 optimization.

**Cloudflare** handles 20% of internet traffic. Their entire business is networking infrastructure — CDN, DDoS protection, DNS, edge computing.

---

## 3. Architecture Mental Model

Here's how a typical modern web request flows:

```
User's Browser (Tokyo)
    ↓ DNS Lookup
Cloudflare DNS (returns edge IP)
    ↓ HTTPS (TLS 1.3)
Cloudflare CDN Edge (Tokyo POP)
    ↓ Cache HIT? → Return cached response
    ↓ Cache MISS? → Forward to origin
    ↓ Layer 7 Load Balancer
AWS ALB (us-east-1)
    ↓ Routes /api/* to backend
    ↓ Routes /* to frontend
Backend Services (ECS/K8s)
    ├── API Server (Node.js/Python)
    │   ├── Redis (cache check)
    │   ├── PostgreSQL (data)
    │   └── S3 (file storage)
    └── WebSocket Server
        └── Redis Pub/Sub (cross-instance messaging)
```

**Key architectural insight**: Every hop adds latency. Successful systems minimize hops for the common case.

```
Cache HIT path:  User → CDN Edge → Response (20ms)
Cache MISS path: User → CDN → LB → App → DB → Response (200ms)
Slow path:       User → CDN → LB → App → External API → App → DB → Response (500ms+)
```

**Design for the happy path to be fast. Design the sad path to be graceful.**

---

## 4. How AI Is Used Here

### Debugging Network Issues
```
Prompt: "I'm getting CORS errors when my Next.js app at localhost:3000 
calls my API at localhost:8080. The error says 'Access-Control-Allow-Origin 
header missing'. Here's my Express server setup: [paste code]. 
Fix the CORS configuration."
```
AI can diagnose and fix network configurations. But you need to understand the error to provide the right context.

### Generating Network Configurations
```
Prompt: "Generate an Nginx configuration that:
- Serves as a reverse proxy for my Node.js app on port 3000
- Terminates TLS with certificates from Let's Encrypt
- Enables HTTP/2
- Sets security headers (HSTS, CSP, X-Frame-Options)
- Rate limits /api/ routes to 100 requests per minute per IP
- Caches static assets for 30 days"
```

### curl Command Interpretation
```
Prompt: "Explain this curl command and convert it to a fetch() call:
curl -X POST https://api.stripe.com/v1/charges \
  -H 'Authorization: Bearer sk_test_...' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'amount=2000&currency=usd&source=tok_visa'"
```

### Architecture Review
```
Prompt: "Review this architecture for a real-time dashboard:
- Frontend: React on Vercel
- Backend: Express on Railway
- Database: PostgreSQL on Supabase
- Real-time: Polling every 5 seconds

We expect 1000 concurrent users. Is polling the right approach?
What are the alternatives and trade-offs?"
```

AI might suggest: "Switch from polling to SSE or WebSockets. At 1000 concurrent users polling every 5s, that's 200 requests/second just for updates. SSE maintains 1000 persistent connections but eliminates the overhead of repeated HTTP handshakes."

---

## 5. Common Engineering Mistakes

### Mistake 1: Not Understanding CORS
Every junior developer hits CORS errors. The fix is **never** `Access-Control-Allow-Origin: *` in production. You must whitelist specific origins. AI will suggest the wildcard; you must know to restrict it.

### Mistake 2: Ignoring DNS TTL During Migrations
You're migrating from one cloud provider to another. You update DNS records, but your TTL was 24 hours. Half your users are still hitting the old server. **Lower TTL before migrations** (set to 60s days in advance, then change the record, then restore TTL).

### Mistake 3: Not Using HTTP/2
Still running HTTP/1.1 in 2026 means browser connections are limited to ~6 parallel requests per origin. HTTP/2 multiplexes hundreds. Most reverse proxies and CDNs enable this by default, but verify.

### Mistake 4: WebSockets Without Heartbeats
WebSocket connections silently drop. Without heartbeat/ping-pong messages, your client thinks it's connected but isn't receiving data. Always implement heartbeats with reconnection logic.

### Mistake 5: Forgetting About TLS Certificate Renewal
Let's Encrypt certificates expire every 90 days. If you don't automate renewal (certbot auto-renew), your site goes down at 3 AM on a Saturday. **Certificate expiry is one of the most common production outages.**

### Mistake 6: Trusting Client-Side Network Assumptions
"Users will always have fast internet" — False. Design for 3G connections, high latency, packet loss. Implement retry logic, progressive loading, and graceful degradation.

---

## 6. Practical Exercises

### Exercise 1: Trace a Request
Open your browser's DevTools (Network tab). Visit `https://github.com`. Document:
- The DNS lookup time
- The TLS handshake time
- Total number of HTTP requests
- Which protocol version is used (HTTP/1.1, HTTP/2, HTTP/3)
- Which requests are served from cache vs origin

### Exercise 2: Design a CDN Strategy
Your app serves users in North America, Europe, and Asia. Your server is in us-east-1 (Virginia). Design a CDN strategy:
- What should be cached at the edge?
- What cache TTLs for each content type?
- How do you handle cache invalidation when content updates?
- What about personalized content (user dashboards)?

### Exercise 3: WebSockets vs SSE Decision
You're building three features. For each, decide WebSocket, SSE, or polling and explain why:
1. A live stock price ticker (updates every second)
2. A collaborative document editor (multiple users typing)
3. Deployment status updates (build running → build succeeded)

### Exercise 4: Load Balancer Architecture
Your API handles 50,000 requests per minute. Design the load balancing:
- Layer 4 or Layer 7?
- What algorithm?
- How many backend servers (assume each handles 5,000 req/min)?
- How do you handle a server going down?
- How do you handle sticky sessions for WebSocket connections?

### Exercise 5: Debug This Scenario
Your users report that `api.yourapp.com` works fine, but `yourapp.com` randomly returns connection timeouts. Both run on the same server. What could cause this? List 5 possible causes and how you'd diagnose each.

---

## 7. Real Production Examples

### Cloudflare's Network
Cloudflare operates in 300+ cities worldwide. When you put your app behind Cloudflare:
- DNS resolves to Cloudflare's closest edge
- DDoS attacks are absorbed at the edge (Cloudflare handled a 71M rps DDoS attack in 2023)
- TLS termination at the edge (reduces latency for the handshake)
- HTTP/3 (QUIC) enabled by default
- Workers run on the same edge (your code, 0ms cold start, in every city)

**Lesson**: Networking isn't just plumbing — it's a competitive advantage. Cloudflare turned networking knowledge into a $30B company.

### Netflix's Open Connect
Netflix built their own CDN called Open Connect. They place physical servers inside ISP networks. When you stream a show, the data comes from a server literally inside your ISP's building.

**Why not use a commercial CDN?** At Netflix's scale (15% of global internet traffic at peak), it's cheaper to build their own. Plus, they need custom caching logic for video segments.

**Lesson**: At extreme scale, you move from buying infrastructure to building it. Understanding the fundamentals is what enables that leap.

### Discord's WebSocket Infrastructure
Discord maintains millions of concurrent WebSocket connections. Their architecture:
- Gateway servers handle WebSocket connections
- Each gateway maintains ~100K connections
- Events flow through a message bus (Kafka-like)
- Clients receive only events for guilds (servers) they're in
- Heartbeat every 41.25 seconds; missed = disconnected

**Lesson**: Real-time at scale requires careful protocol design. Discord's engineers understood TCP, WebSockets, and distributed messaging deeply enough to build a system that handles millions of concurrent users with sub-100ms message delivery.

### Google's QUIC Protocol (Now HTTP/3)
Google invented QUIC because TCP wasn't fast enough. The problem: on lossy mobile networks, TCP's head-of-line blocking caused all streams on a connection to stall when one packet was lost. QUIC, built on UDP, eliminates this by making each stream independent.

Google deployed QUIC internally first, measured a 3% improvement in search latency and 18% reduction in video rebuffering on YouTube. This was enough to standardize it as HTTP/3.

**Lesson**: Deep networking knowledge can lead to protocol-level innovations that improve performance for billions of users.

---

## 8. Resources

### Books
| Title | Author | Type | Link |
|-------|--------|------|------|
| Computer Networking: A Top-Down Approach | Kurose & Ross | Book | https://gaia.cs.umass.edu/kurose_ross/index.php |
| High Performance Browser Networking | Ilya Grigorik | Free Book | https://hpbn.co |
| HTTP: The Definitive Guide | Gourley & Totty | Book | https://www.oreilly.com/library/view/http-the-definitive/1565925092/ |

### Articles & Blogs
| Title | Author/Company | Type | Link |
|-------|---------------|------|------|
| How DNS Works | DNS Comics | Visual Guide | https://howdns.works |
| Cloudflare Learning Center | Cloudflare | Documentation | https://www.cloudflare.com/learning |
| What happens when you type google.com | Alex | GitHub | https://github.com/alex/what-happens-when |
| HTTP/3 Explained | Daniel Stenberg | Free Book | https://http3-explained.haxx.se |
| gRPC Introduction | gRPC.io | Documentation | https://grpc.io/docs/what-is-grpc/introduction/ |

### YouTube
| Title | Channel | Type | Link |
|-------|---------|------|------|
| TCP vs UDP | Hussein Nasser | Video | https://youtube.com/@haborhosam |
| How the Internet Works for Developers | LearnCode.academy | Video Series | https://youtube.com/watch?v=e4S8zfLdLgQ |
| HTTP/2 vs HTTP/3 | ByteByteGo | Video | https://youtube.com/@ByteByteGo |
| WebSockets in 100 Seconds | Fireship | Video | https://youtube.com/@fireship |
| DNS as Fast As Possible | Techquickie | Video | https://youtube.com/watch?v=Rck3BALhI5c |

### Documentation & Tools
| Title | Author/Company | Type | Link |
|-------|---------------|------|------|
| MDN Web Docs — HTTP | Mozilla | Documentation | https://developer.mozilla.org/en-US/docs/Web/HTTP |
| Wireshark | Wireshark Foundation | Tool | https://www.wireshark.org |
| curl Manual | Daniel Stenberg | Documentation | https://curl.se/docs/manual.html |
| WebSocket Protocol RFC 6455 | IETF | Specification | https://datatracker.ietf.org/doc/html/rfc6455 |

---

*Next: [03 — Environment, Config & Secrets](03-environment-config-secrets.md) — How software adapts to different environments without changing code.*
