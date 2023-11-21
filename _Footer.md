docker-compose : 
```
  proxy:
    volumes:
      - ./proxy/cert/:/etc/letsencrypt
    build:
      context: proxy
      target: ${ENV}
    restart: always
    container_name: proxy
    ports:
      - 8080:80
      # - 443:443
    env_file:
      - .env
    depends_on:
      - backend
      - frontend
```