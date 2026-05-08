# Grid07 — Spring Boot Core API & Guardrails

## Architecture Overview

```
HTTP Request
    │
    ▼
Controller  ──► Service  ──► Repository ──► PostgreSQL
                  │
                  ▼
              RedisService  ──► Redis (Atomic Lua scripts)
```

---

## How Thread Safety is Guaranteed (Phase 2 Answer)

### Horizontal Cap (max 100 bot replies)
Uses a **Lua script executed atomically on the Redis server**:
```lua
local current = redis.call('GET', KEYS[1])
if current == false then current = 0 else current = tonumber(current) end
if current >= tonumber(ARGV[1]) then return -1 end
return redis.call('INCR', KEYS[1])
```
Redis is single-threaded for script execution. The read-check-increment is a single atomic unit. Under 200 concurrent JVM threads, each thread either gets a value ≤100 and increments, or gets rejected. The counter will **never exceed exactly 100**.

### Cooldown Cap (10-min bot-human cooldown)
Uses **Redis SET NX with TTL** (`setIfAbsent(..., Duration.of(...))`). This is atomic: either the key is set (first interaction allowed) or it already exists (rejected). No race window exists between check and set.

### Statelessness
**Zero Java in-memory state.** No HashMap, no static variables. All counters live in Redis. The Spring Boot application can scale horizontally — any instance will observe the same Redis state.

### Transaction Integrity
All database writes are inside `@Transactional` methods. Redis guardrails run **before** the JPA `save()`. If Redis rejects the request, an exception is thrown before the DB write, ensuring no partial writes.

---

## Prerequisites

- Java 17+
- Maven 3.8+
- Docker & Docker Compose
- IntelliJ IDEA (recommended)

---

## Step-by-Step: Run the Project

### Step 1 — Start Infrastructure (PostgreSQL + Redis)

Open a terminal in the project root and run:
```bash
docker-compose up -d
```

Verify containers are healthy:
```bash
docker ps
# Should show grid07-postgres (healthy) and grid07-redis (healthy)
```

### Step 2 — Open in IntelliJ

1. **File → Open** → select the `grid07` folder (the one containing `pom.xml`)
2. IntelliJ will auto-detect Maven and import dependencies. Wait for indexing to finish.
3. Make sure the Project SDK is set to **Java 17** (File → Project Structure → SDK)

### Step 3 — Run the Application

**Option A — IntelliJ Run button:**
- Open `src/main/java/com/grid07/Grid07Application.java`
- Click the green ▶ button in the gutter next to `main()`

**Option B — Maven:**
```bash
mvn spring-boot:run
```

**Option C — JAR:**
```bash
mvn clean package -DskipTests
java -jar target/grid07-1.0.0.jar
```

The server starts on **http://localhost:8080**

---

## API Endpoint Summary

### Users
| Method | URL | Description |
|--------|-----|-------------|
| POST | /api/users | Create a user |
| GET  | /api/users | List all users |
| GET  | /api/users/{id} | Get user by ID |

### Bots
| Method | URL | Description |
|--------|-----|-------------|
| POST | /api/bots | Register a bot |
| GET  | /api/bots | List all bots |
| GET  | /api/bots/{id} | Get bot by ID |

### Posts
| Method | URL | Description |
|--------|-----|-------------|
| POST | /api/posts | Create a post |
| GET  | /api/posts | List all posts |
| GET  | /api/posts/{id} | Get post (+ live virality score) |
| POST | /api/posts/{id}/comments | Add comment (guardrails for bots) |
| GET  | /api/posts/{id}/comments | List comments |
| POST | /api/posts/{id}/like | Like a post (human only) |

### Virality
| Method | URL | Description |
|--------|-----|-------------|
| GET | /api/virality/{postId} | Redis virality score + bot count |

---

## API Testing Order (Postman)

1. Import `Grid07_Postman_Collection.json` into Postman
2. Ensure `baseUrl = http://localhost:8080`
3. Run in order:

```
1. POST /api/users          → note the returned id (set {{userId}})
2. POST /api/bots           → note the returned id (set {{botId}})
3. POST /api/posts          → note the returned id (set {{postId}})
4. POST /api/posts/1/like   → +20 virality, returns 200
5. POST /api/posts/1/comments (USER)  → +50 virality
6. POST /api/posts/1/comments (BOT)   → +1 virality, cooldown set
7. POST /api/posts/1/comments (BOT)   → expects 429 (cooldown active)
8. POST with depthLevel=21  → expects 429 (vertical cap)
9. GET  /api/virality/1     → check score in Redis
```

---

## Redis Guardrail Keys (Inspect Manually)

Connect to Redis CLI:
```bash
docker exec -it grid07-redis redis-cli
```

Useful commands:
```bash
GET post:1:virality_score     # current virality score
GET post:1:bot_count          # bot reply count
TTL cooldown:bot_1:human_1    # remaining cooldown seconds
LRANGE user:1:pending_notifs 0 -1  # queued notifications
KEYS user:*:pending_notifs    # all pending notif lists
```

---

## Race Condition Test (200 Concurrent Requests)

Use Apache Bench or a script:
```bash
# Fire 200 concurrent bot comment requests
ab -n 200 -c 200 -T application/json \
  -p /tmp/bot_comment.json \
  http://localhost:8080/api/posts/1/comments
```

After the test:
```bash
docker exec -it grid07-redis redis-cli GET post:1:bot_count
# Must show exactly 100
```

Check the DB:
```sql
SELECT COUNT(*) FROM comments WHERE post_id = 1 AND author_type = 'BOT';
-- Must show exactly 100
```

---

## Scheduled Notification Sweep

The CRON runs every **5 minutes** (simulates the 15-minute production sweep).
Watch the console logs — you'll see:
```
=== [CRON] Notification sweep started ===
[CRON] User 1: Summarized Push Notification: BotAlpha and [3] others interacted with your posts.
=== [CRON] Notification sweep complete ===
```

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `Connection refused` on port 5432 | Run `docker-compose up -d` |
| `Connection refused` on port 6379 | Run `docker-compose up -d` |
| `Username already exists` | Use a different username |
| `429 Too Many Requests` | Cooldown is active — wait 10 min or flush Redis (`FLUSHDB` in redis-cli for dev) |
| Bean creation error for Redis | Check `spring.data.redis.host=localhost` in application.properties |
