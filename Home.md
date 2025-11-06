# Welcome to the go-llama Wiki

**go-llama** is a lightweight self-hosted AI gateway designed to connect multiple LLMs (vLLM, llama.cpp, llamafiles or any other openai-API server) and web search (via SearXNG) with unified API access, streaming, and auth.

---

## 📚 Contents

- [Installation & Updates](./Installation-&-Updates)
- [Developer Installation](./Developer-Installation)
- [Configuration](./Configuration)
- [LLMs / llama.cpp](./LLMs-&-llama.cpp)
- [SearXNG Integration](./SearXNG)

---

### 🧠 Overview

`go-llama` provides:
- Multi-backend LLM routing with fallbacks.
- Streaming responses via WebSocket or HTTP SSE.
- Integrated SearXNG web search and auto-search logic.
- Simple token-based authentication and logging.
- Lightweight Go + Gin + SQLite/Postgres backend.

---

### 💡 Quick Start

# Download compose and config templates
```
curl -L -o docker-compose.yml https://raw.githubusercontent.com/TheFozid/go-llama/main/docker-compose.yml.sample
curl -L -o config.json https://raw.githubusercontent.com/TheFozid/go-llama/main/config.sample.json
```
# Edit config with your DB, Redis, LLM and SearxNG settings
```
nano config.json
```
# Start the services
```
docker compose up -d
```

Access your instance at:  
➡️ http://localhost:8070

---

### 🛠️ Related Links

- 🧩 [Project Repository](https://github.com/TheFozid/go-llama)
- 🐋 [Docker Images](https://github.com/users/thefozid/packages/container/package/go-llama)
- 💬 Discussions & Issues: [Open an Issue](https://github.com/TheFozid/go-llama/issues)

