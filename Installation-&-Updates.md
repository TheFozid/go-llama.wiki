# Installation & Updates

You can install go-llama either via **Docker** (recommended) or build from source.

---

## 🐋 Docker Installation

# Download compose and config templates
```
mkdir go-llama
cd go-llama
curl -L -o docker-compose.yml https://raw.githubusercontent.com/TheFozid/go-llama/main/docker-compose.yml.sample
curl -L -o config.json https://raw.githubusercontent.com/TheFozid/go-llama/main/config.sample.json
```
# Edit config with your DB, Redis, LLM and SearxNG settings
```
nano config.json
nano docker-compose.yml
```
# Start the services
```
docker compose up -d
```

This will start:
- go-llama, redis and postgresdb  
- connect to your specified models
- intergrate with your SearXNG instance

Access via:
```
http://localhost:8070/go-llama
```

---

## 🔄 Updating

To update your running instance:

```bash
docker compose pull
docker compose up -d
```

---

## Cloning and Building from source
```
git clone https://github.com/TheFozid/go-llama.git
cd go-llama
cp config.sample.json config.json
cp docker-compose.yml.sample docker-compose.yml
```
Edit docker-compose.yml by replacing the words "SAMPLE" with your chosen unique items and replace the image line with build .   
Edit config.json with your specific settings and replacing the JWTsecret
```
docker compose up --build -d
```