# Template Makefile

Makefile base para projetos com Docker Compose. Serve para que todos os projetos
tenham os mesmos comandos (`make up`, `make logs`, `make bash`...) e um `make help`
que lista o que existe.

## Como usar num projeto novo

1. Copiar `Makefile` e `.env.example` para a raiz do projeto.
2. Ajustar o bloco `CONFIG` no topo do `Makefile`:
   - `SERVICE`: serviço principal do `docker-compose.yml` (usado por `logs` e `bash`)
   - `SHELL_BIN`: `bash`, ou `sh` em imagens alpine
   - `MAIN_BRANCH`: `main` ou `master` (usado por `sync`)
3. Editar o `.env.example` com as variáveis do projeto e pôr `.env` no `.gitignore`.
4. Correr `make` para ver os comandos.

## O que vem incluído

| Comando | O que faz |
|---|---|
| `make help` | Lista os comandos (com cowsay, se instalado) |
| `make build` | Build e arranque dos containers |
| `make up` / `stop` / `restart` | Arrancar, parar, reiniciar |
| `make destroy` | Remove containers e volumes (**apaga dados**) |
| `make rebuild` | `destroy` + `build` |
| `make logs` | Segue os logs do `SERVICE` |
| `make bash` | Abre uma shell no `SERVICE` |
| `make sync` | Muda para a branch principal, faz pull e apaga branches já integradas |

## Como funciona

- **`.env`**: se não existir, é copiado de `.env.example`. Depois é carregado e exportado,
  por isso `$(DB_USER)` funciona nos alvos e as variáveis chegam aos subprocessos.
  Sem `.env.example`, o make continua sem erro.
- **Compose**: usa `docker-compose` se existir, senão `docker compose`.
- **Help**: qualquer alvo com `## descrição` na mesma linha aparece em `make help`.
  Uma linha `## Título:` abre um novo grupo.
- **Cowsay**: `make help` mostra `PROJECT` (nome da pasta por defeito) se o `cowsay`
  estiver instalado (`brew install cowsay`). Se não, é ignorado.

## Adicionar comandos do projeto

No fim do `Makefile`, abrir um grupo e acrescentar os alvos:

```make
## Project commands:
.PHONY: test
test: ## Run the test suite
	$(DOCKER_COMPOSE) exec $(SERVICE) npm test
```

Para alvos que recebem argumentos, usar variáveis: `make db-restore FILE=dump.sql`.
Há exemplos comentados no próprio `Makefile`, incluindo o alvo coringa `%` que deixa
fazer `make artisan migrate` sem o make reclamar de `migrate`.

## Notas

- As linhas de comando dentro dos alvos têm de começar com **TAB**, não espaços.
- Comentários em variáveis ficam numa linha própria: `VAR := x # nota` guarda os
  espaços antes do `#` no valor.
