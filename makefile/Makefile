# ---------------------------------------------------------------------------
# Template Makefile — copiar para a raiz do projeto e ajustar a secção CONFIG.
# Cada alvo com `## descrição` aparece em `make help`; `## Título:` abre um grupo.
# ---------------------------------------------------------------------------

# CONFIG ---------------------------------------------------------------------
# Serviço principal do docker-compose (logs, bash)
SERVICE := app
# Texto do cowsay no `make help` (opcional: brew install cowsay)
PROJECT := $(notdir $(CURDIR))
# Shell aberta por `make bash` (sh em imagens alpine)
SHELL_BIN := bash
# Branch usada por `make sync`
MAIN_BRANCH := main

# .env: cria a partir de .env.example na primeira execução e exporta as variáveis
ifeq (,$(wildcard .env))
$(shell test -f .env.example && cp .env.example .env)
endif
-include .env
export

# Cores
NOCOLOR := \033[0m
GREEN   := \033[0;32m
BGREEN  := \033[1;32m
YELLOW  := \033[0;33m
CYAN    := \033[0;36m
RED     := \033[0;31m

# docker-compose (v1) se existir, senão `docker compose` (v2)
DOCKER_COMPOSE := $(if $(shell command -v docker-compose 2>/dev/null),docker-compose,docker compose)

.DEFAULT_GOAL := help

## General commands:
.PHONY: help
help: ## Display this help message
	@command -v cowsay >/dev/null && cowsay "$(PROJECT)" || true
	@awk 'BEGIN {FS = ":.*##"; printf "\n${YELLOW}Usage:${NOCOLOR}\n  ${CYAN}make [target]${NOCOLOR}\n"} \
		/^## / {printf "\n${YELLOW}%s${NOCOLOR}\n", substr($$0, 4)} \
		/^[a-zA-Z0-9_-]+:.*##/ {printf "  ${BGREEN}%-18s${NOCOLOR} %s\n", $$1, $$2}' $(MAKEFILE_LIST)

.PHONY: build
build: ## Build and start all containers
	$(DOCKER_COMPOSE) up --build -d

.PHONY: up
up: ## Start all containers in detached mode
	$(DOCKER_COMPOSE) up -d

.PHONY: stop
stop: ## Stop all containers
	$(DOCKER_COMPOSE) stop

.PHONY: restart
restart: stop up ## Restart all containers

.PHONY: destroy
destroy: ## Remove containers, orphans and volumes (DATA LOSS)
	@printf "${RED}Warning: this will destroy all containers and data${NOCOLOR}\n"
	$(DOCKER_COMPOSE) down --remove-orphans -v

.PHONY: rebuild
rebuild: destroy build ## Destroy and rebuild everything

.PHONY: logs
logs: ## Follow logs of the main service
	$(DOCKER_COMPOSE) logs -f $(SERVICE)

.PHONY: bash
bash: ## Open a shell in the main service container
	$(DOCKER_COMPOSE) exec $(SERVICE) $(SHELL_BIN)

## Git commands:
.PHONY: sync
sync: ## Checkout main branch, pull and delete merged local branches
	@git checkout $(MAIN_BRANCH)
	@git pull
	@git branch --merged | grep -vE '^\*|$(MAIN_BRANCH)|develop' | xargs -r git branch -d
	@printf "${GREEN}$(MAIN_BRANCH) is up to date and merged branches removed${NOCOLOR}\n"

# Alvos da stack: abrir com `## Project commands:` e adicionar abaixo. Exemplos:
#
# .PHONY: test
# test: ## Run the test suite
# 	$(DOCKER_COMPOSE) exec $(SERVICE) npm test
#
# .PHONY: db-restore
# db-restore: ## Restore a dump (make db-restore FILE=dump.sql)
# 	@test -n "$(FILE)" || (echo "Use: make db-restore FILE=dump.sql" && exit 1)
# 	$(DOCKER_COMPOSE) exec -T db sh -c 'mysql -u"$(DB_USER)" -p"$(DB_PASSWORD)" "$(DB_NAME)"' < $(FILE)

# Opcional: ignora alvos desconhecidos, para `make artisan migrate` passar "migrate" como argumento
# .PHONY: %
# %:
# 	@:
