This app is very simple to configure.  

# config.json
This is where most of the settings are made.  
   
Set the port, subpath and host ip here (default settings will work for most people).  
Please ensure you change the jwtsecret to a long (32+ characters) random string.
```
{
  "server": {
    "host": "0.0.0.0",
    "port": 8070,
    "subpath": "/go-llama",
    "jwtSecret": "REPLACE_ME_WITH_A_LONG_RANDOM_STRING"
  },
```
Next ensure the settings for postgres and redis match the values in the docker-compose.yml file.
```
  "postgres": {
    "dsn": "host=postgres port=5432 user=SAMPLE password=SAMPLE dbname=SAMPLE sslmode=disable"
  },
  "redis": {
    "addr": "redis:6379",
    "password": "",
    "db": 0
  },
```
Next set the details of your llm model's server and details.  
You can add as few or as many models as you like.  
The name is how you want the model to show up in the UI.  
The URL needs to be based on how this apps docker container can access the models.  
If your models are also running inside a docker container, the IP address should be the models container name.  
You can also set the context length limit here.
```
  "llms": [
    {
      "name": "qwen3_4b-cpp",
      "url": "http://192.168.1.4:11431/v1/chat/completions",
      "context_size": 4096
    },
```
Searxng intergration is configured in this section.  
You just need to add the address you want to use.  
Again, if you run searxng inside docker, you will need to replace the IP address with the containers name.  
You can adjust how many results get passed to the llm model by changing max_results.  
You can also disable web search entirely by setting it to o.
```

  ],
  "searxng": {
    "url": "http://192.168.1.4:8123/search",
    "max_results": 10
  }
}
```

# docker-compose.yml
The only section that needs editing is the postgres part.  
Replace the word SAMPLE with the entries you used in config.json
```
postgres:
    image: postgres:16  # Latest stable
    restart: always
    environment:
      POSTGRES_DB: SAMPLE
      POSTGRES_USER: SAMPLE
      POSTGRES_PASSWORD: SAMPLE
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
```