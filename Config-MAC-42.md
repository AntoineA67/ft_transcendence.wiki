.env : 
```
ENV=prod
APP_NAME=pingpanpong

REACT_APP_FRONTEND_URL=http://localhost:8080
REACT_APP_BACKEND_URL=http://localhost:8080/api

REACT_APP_FORTYTWO_APP_ID=<secret>
FORTYTWO_APP_SECRET=<secret>

POSTGRES_HOST=db
POSTGRES_PORT=5432
POSTGRES_USERNAME=postgres
POSTGRES_PASSWORD=<secret>
POSTGRES_NAME=transcendence

DATABASE_URL=postgresql://postgres:<secret>@db:5432/transcendence

JWT_SECRET=<secret>

REACT_APP_GITHUB_LINK=https://github.com/
```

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

makefile : 
```
dev :
	@echo "${GREEN}> Image building 🎉${END}"
	@docker compose --env-file ./srcs/.env -f ./srcs/docker-compose.yml build
	@echo "${GREEN}> Turning up images 🎉${END}"
	@docker compose -f ./srcs/docker-compose.yml up -d
	@sleep 5
	@success=false; \
	for i in $$(seq 1 ${RETRIES}); do \
		if curl -f http://localhost:8080/ > /dev/null 2>&1; then \
			success=true; \
			break; \
		else \
			echo "${BLUE}Health check failed (Attempt $$i of ${RETRIES})${END}"; \
			sleep 5; \
		fi; \
	done; \
	if $$success; then \
		echo "${GREEN}> Up and Running 🎉${END}"; \
	else \
		echo "${RED}Health check failed after ${RETRIES} attempts.${END}"; \
		exit 1; \
	fi
```

default (proxy) : 
```
    #listen 443 ssl;

    #ssl_certificate /etc/letsencrypt/fullchain.pem;
    #ssl_certificate_key /etc/letsencrypt/privkey.pem;
```