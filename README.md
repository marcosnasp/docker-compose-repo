# docker-compose-repo

Coleção de `docker-compose.yaml` úteis para desenvolvimento e laboratório local: bancos de dados, CI/CD, identidade, mensageria, proxy e segredos.

> **Aviso:** os serviços estão configurados para uso local/dev. Não exponha portas, painéis ou senhas à internet sem TLS, autenticação e secrets adequados.

## Estrutura

| Pasta | Conteúdo |
| --- | --- |
| `continuos-delivery/` | Jenkins, agente SSH (build próprio), Nexus, SonarQube e PostgreSQL |
| `keycloak/` | Keycloak + PostgreSQL |
| `mongodb/` | MongoDB |
| `mysqldb/` | MySQL |
| `oracle-db/oracle-18c/` | Oracle XE 18c |
| `oracle-db/oracle-19c/` | Oracle XE 21c (compatível com SQL 19c) |
| `portainer/` | Portainer atrás do Traefik |
| `portainer-traefik/` | Script `setup.sh` para subir Traefik + Portainer |
| `postgres/` | PostgreSQL standalone |
| `registry/` | Docker Registry local + UI |
| `traefik/` | Traefik v3 |
| `vault/` | HashiCorp Vault (build próprio) |
| `zookeeper/` | Zookeeper em dois nós |

## Configuração: `.env`

Todas as senhas, usuários e caminhos de host foram removidos dos compose files e agora vêm de variáveis de ambiente.

```bash
cp .env.example .env
chmod 600 .env
# edite o .env e substitua todos os valores <...>
```

O `.env` está no `.gitignore` e **não deve ser commitado**. O `.env.example` contém apenas placeholders e comentários.

Os compose files usam `${VAR:?defina VAR no .env}` para variáveis obrigatórias e **Docker secrets do Compose** para todas as senhas. As senhas saem do `.env` no momento do `docker compose` e são montadas como arquivos em `/run/secrets/...` dentro dos containers; elas **não aparecem em `docker inspect`** nem em `docker compose config`. Se uma senha estiver ausente no `.env`, os serviços/wrappers validam o segredo e abortam na inicialização.

Os containers usam `*_FILE` quando a imagem suporta (PostgreSQL, MySQL, MongoDB, Oracle); Keycloak e SonarQube usam um wrapper mínimo que lê o segredo de `/run/secrets` e exporta a variável apenas no processo filho.

> O `.env` continua sendo um arquivo de texto claro no host. Para produção, proteja-o (`chmod 600`, dono restrito) ou troque o provider `environment:` dos secrets por `file:`/Docker Swarm secrets/secret manager externo.

### Uso

Execute a partir da raiz do repositório, apontando o compose file desejado:

```bash
docker compose --env-file .env -f keycloak/docker-compose.yaml up -d
docker compose --env-file .env -f vault/docker-compose.yaml up -d --build
```

Para validar a interpolação sem subir nada:

```bash
docker compose --env-file .env -f postgres/docker-compose.yaml config -q
```

### Variáveis por serviço

| Serviço | Variáveis |
| --- | --- |
| Keycloak/PostgreSQL | `KEYCLOAK_DB_NAME`, `KEYCLOAK_DB_USER`, `KEYCLOAK_DB_PASSWORD`, `KEYCLOAK_ADMIN_USER`, `KEYCLOAK_ADMIN_PASSWORD` |
| CI/CD/Sonar | `SONAR_DB_NAME`, `SONAR_DB_USER`, `SONAR_DB_PASSWORD`, `JENKINS_AGENT_SSH_PUBKEY` |
| PostgreSQL | `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` |
| MySQL | `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD` |
| MongoDB | `MONGO_ROOT_USER`, `MONGO_ROOT_PASSWORD` |
| Oracle 18c | `ORACLE_18C_PASSWORD` |
| Oracle 19c/21c | `ORACLE_19C_PASSWORD`, `ORACLE_19C_APP_USER`, `ORACLE_19C_APP_USER_PASSWORD` |

`JENKINS_AGENT_SSH_PUBKEY` deve receber o conteúdo de uma chave pública SSH (ex.: `ssh-ed25519 AAAA...`).

### Docker secrets — como usar

As senhas **não** são passadas como variáveis de ambiente para os containers. Cada compose declara seus secrets no topo e os monta em `/run/secrets/<nome>`:

```yaml
secrets:
  postgres_password:
    environment: POSTGRES_PASSWORD

services:
  postgres:
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/postgres_password
    secrets:
      - postgres_password
```

O provider `environment:` lê o valor do `.env` (via `--env-file .env`) no momento do `docker compose` e o transforma em um arquivo dentro do container. Dentro do container, o serviço lê o arquivo (imagens que suportam `*_FILE`) ou um wrapper lê o arquivo e exporta a variável apenas no processo filho (Keycloak e SonarQube).

| Stack | Secret em `/run/secrets/` | Variável de origem no `.env` | Uso no container |
| --- | --- | --- | --- |
| Keycloak/PostgreSQL | `keycloak_db_password` | `KEYCLOAK_DB_PASSWORD` | `POSTGRES_PASSWORD_FILE`, wrapper Keycloak |
| Keycloak | `keycloak_admin_password` | `KEYCLOAK_ADMIN_PASSWORD` | wrapper Keycloak (`KC_BOOTSTRAP_ADMIN_PASSWORD`) |
| Continuous Delivery | `sonar_db_password` | `SONAR_DB_PASSWORD` | `POSTGRES_PASSWORD_FILE`, wrapper SonarQube |
| PostgreSQL | `postgres_password` | `POSTGRES_PASSWORD` | `POSTGRES_PASSWORD_FILE` |
| MySQL | `mysql_password` | `MYSQL_PASSWORD` | `MYSQL_PASSWORD_FILE` |
| MySQL | `mysql_root_password` | `MYSQL_ROOT_PASSWORD` | `MYSQL_ROOT_PASSWORD_FILE` |
| MongoDB | `mongo_root_password` | `MONGO_ROOT_PASSWORD` | `MONGO_INITDB_ROOT_PASSWORD_FILE` |
| Oracle 18c | `oracle_18c_password` | `ORACLE_18C_PASSWORD` | `ORACLE_PASSWORD_FILE` |
| Oracle 19c/21c | `oracle_19c_password` | `ORACLE_19C_PASSWORD` | `ORACLE_PASSWORD_FILE` e healthcheck |
| Oracle 19c/21c | `oracle_19c_app_user_password` | `ORACLE_19C_APP_USER_PASSWORD` | `APP_USER_PASSWORD_FILE` |

Passos:

1. Crie e proteja o `.env`:
   ```bash
   cp .env.example .env
   chmod 600 .env
   ```
2. Preencha as senhas no `.env`. O arquivo está no `.gitignore` (`.env` e `.env.*`, exceto `.env.example`); confirme com:
   ```bash
   git check-ignore -v .env
   ```
3. Suba as stacks sempre passando o arquivo:
   ```bash
   docker compose --env-file .env -f postgres/docker-compose.yaml up -d
   ```
4. Confira que o segredo não está no ambiente do container:
   ```bash
   docker inspect postgres --format '{{json .Config.Env}}'
   ```
   O comando mostra `POSTGRES_PASSWORD_FILE=/run/secrets/postgres_password`, não o valor da senha.

Observações:

- Se um segredo estiver ausente/vazio, serviços com `*_FILE` e os wrappers de Keycloak/SonarQube abortam na inicialização.
- Trocar o valor no `.env` e recriar o container (`up -d --force-recreate`) só altera a senha lida na inicialização; bancos já inicializados mantêm a senha antiga e precisam de `ALTER USER`/`ALTER ROLE` ou recriação do volume.
- Para produção, troque o provider `environment:` por arquivo ou secret externo (Swarm), mantendo os mesmos caminhos em `/run/secrets/`:
  ```yaml
  secrets:
    postgres_password:
      file: ./secrets/postgres_password.txt
  ```
  ou `external: true` para Docker Swarm. O `.env` local continua sendo texto claro no host; restrinja permissões e não o versione.

### Volumes

Os serviços seguem estas práticas:

- Dados persistentes usam **volumes nomeados** declarados no topo de cada compose (`postgres_data`, `pg_data`, `mysql_data`, `mongo_data`, `oracle_data`, `oracle_backups`, `jenkins_home`, `nexus`, `sonarqube_*`, `postgresql`, `registry_data`, `vault_data`, `vault_logs`, `portainer_data`, `zoo1_data`, `zoo1_datalog`, `zoo2_data`, `zoo2_datalog`). O Docker gerencia os arquivos, permissões e caminho no host.
- Bind mounts são usados apenas para configuração/arquivos do host e, quando somente leitura, com `:ro` (`traefik.yaml`, config/policies do Vault, `init-scripts` do Oracle, `/etc/localtime`).
- O socket `/var/run/docker.sock` é montado apenas onde necessário (Jenkins, Traefik, Portainer; `:ro` no Traefik/Portainer).
- Diretórios usados como origem de bind mount existem no repositório (`.gitkeep` em `vault/vault/policies/` e `oracle-db/oracle-19c/init-scripts/`) para evitar que o Docker crie pastas root-owned inesperadas.
- Para listar/backup: use `docker volume ls` e um container temporário montando o volume em `/data`, por exemplo.

## Serviços

### Keycloak + PostgreSQL

```bash
docker compose --env-file .env -f keycloak/docker-compose.yaml up -d
```

UI em `http://localhost:8080`. PostgreSQL em `localhost:5432` com o banco/usuário definidos no `.env`. O Keycloak roda em `start-dev`; para produção, use imagem configurada para modo produção, TLS e banco dedicado.

### Continuous Delivery (Jenkins/Nexus/SonarQube/Agente)

```bash
docker compose --env-file .env -f continuos-delivery/docker-compose.yaml up -d --build
```

- Jenkins: `http://localhost:8080` (agente SSH na porta `50000`).
- Nexus: `http://localhost:8081`.
- SonarQube: `http://localhost:9000`.
- Agente SSH: construído de `continuos-delivery/Dockerfile` (base `jenkins/ssh-agent` fixada por digest, Maven 3.9.16 verificado por SHA-512, execução como usuário `jenkins`).

### PostgreSQL / MySQL / MongoDB / Oracle

```bash
docker compose --env-file .env -f postgres/docker-compose.yaml up -d
docker compose --env-file .env -f mysqldb/docker-compose.yaml up -d
docker compose --env-file .env -f mongodb/docker-compose.yaml up -d
docker compose --env-file .env -f oracle-db/oracle-18c/docker-compose.yaml up -d
docker compose --env-file .env -f oracle-db/oracle-19c/docker-compose.yaml up -d
```

Portas padrão: PostgreSQL/Keycloak `5432`, MySQL `3306`, MongoDB `27017`, Oracle `1521` (EM Express `5500`). A persistência usa volumes nomeados: `pg_data`, `mysql_data`, `mongo_data`, `oracle_data` (18c/19c) e `oracle_backups`. No Oracle 19c, `./init-scripts` é montado como somente leitura e `oracle_backups` como volume nomeado em `/backups`.

### Traefik + Portainer

Traefik usa a rede externa `proxy-net` e arquivo `traefik/traefik.yaml`.

```bash
# cria a rede caso ainda não exista
docker network create proxy-net
docker compose -f traefik/docker-compose.yaml up -d
docker compose -f portainer/docker-compose.yaml up -d
```

Ou use o script:

```bash
cd portainer-traefik
./setup.sh up
```

Painéis: Traefik `http://localhost:8080`, Portainer `http://localhost:9000` (e `http://portainer.local` via Traefik). O setup atual usa API/dashboard sem TLS e `--api.insecure=true`; restrito a dev.

### Registry local

```bash
docker compose -f registry/docker-compose.yaml up -d
```

- **UI:** `http://localhost:8080`
- **API do Registry:** `http://localhost:5000` (para `docker push`/`docker pull`)

> Abrir `http://localhost:5000` diretamente no navegador mostra uma tela branca: na raiz a API do Registry responde `200` com corpo vazio. A interface web fica na porta `8080`.

A UI usa o proxy interno `/v2` do nginx para falar com o Registry (evita CORS) e `NGINX_RESOLVER=127.0.0.11` para resolver o container novamente se ele for recriado. As portas ficam publicadas apenas em `127.0.0.1`, as imagens estão fixadas por tag + digest e a UI aguarda o healthcheck do registry. Sem autenticação nem TLS; use apenas em rede local/confiável. A exclusão de imagens está habilitada (`REGISTRY_STORAGE_DELETE_ENABLED=true` e `DELETE_IMAGES=true`).

### Vault

O Dockerfile em `vault/vault/` faz build multi-stage:

- Alpine `3.25.1` fixada por digest.
- Download do Vault `2.2.3` com verificação SHA-256.
- `strip` no binário antes de copiar para a imagem final.
- Usuário não-root `vault` (uid `10001`) e capability `cap_ipc_lock` no binário.
- `.dockerignore` restringe o contexto de build a `Dockerfile`/config necessária.

```bash
docker compose --env-file .env -f vault/docker-compose.yaml up -d --build
docker compose -f vault/docker-compose.yaml exec vault vault operator init
```

A UI/API fica em `http://localhost:8200`. `config/` e `policies/` são montados como somente leitura; `data/` e `logs/` usam volumes nomeados (`vault_data`, `vault_logs`) para permitir escrita pelo usuário não-root. O `vault-config.json` atual usa `tls_disable: 1` e `log_level: trace`, adequado apenas para desenvolvimento.

### Zookeeper

```bash
docker compose -f zookeeper/docker-compose.yaml up -d
```

Dois nós (`2181` e `2182`) com dados em volumes nomeados: `zoo1_data`/`zoo1_datalog` e `zoo2_data`/`zoo2_datalog`.

## Builds e endurecimento

- Bases fixadas por tag + digest nos Dockerfiles próprios.
- Downloads externos verificados por checksum (Maven SHA-512, Vault SHA-256).
- Multi-stage no Vault; ferramentas de download não vão para a imagem final.
- `--no-install-recommends` e limpeza de cache apt onde aplicável.
- Agentes Jenkins executam como `jenkins` (não-root) e sem `privileged: true`.
- `.dockerignore` mínimo em `continuos-delivery/`, `continuos-delivery/agent-ssh/` e `vault/vault/`.
- Tamanhos medidos após otimização: agente Jenkins ~640 MB (antes ~933 MB); Vault ~531 MB (antes ~1,52 GB).

## Validação

```bash
# valida interpolação de todas as stacks
for f in keycloak/docker-compose.yaml continuos-delivery/docker-compose.yaml \
         mongodb/docker-compose.yaml mysqldb/docker-compose.yaml \
         oracle-db/oracle-18c/docker-compose.yaml oracle-db/oracle-19c/docker-compose.yaml \
         postgres/docker-compose.yaml registry/docker-compose.yaml \
         vault/docker-compose.yaml zookeeper/docker-compose.yaml; do
  docker compose --env-file .env -f "$f" config -q || exit 1
done

# valida builds próprios
docker build -t local/jenkins-agent continuos-delivery
docker build -t local/jenkins-agent-ssh continuos-delivery/agent-ssh
docker build -t local/vault vault/vault
```

## Segurança — riscos residuais conhecidos

- **Jenkins** continua com `user: root` e acesso RW a `/var/run/docker.sock`, o que equivale a root no host. Para produção, use socket proxy restritivo ou DinD rootless.
- **Segredos**: senhas foram removidas do ambiente dos containers e são injetadas via Docker secrets (`/run/secrets`), sem aparecer em `docker inspect`/`docker compose config`. O `.env` local ainda guarda os valores em texto claro; para produção use `chmod 600` ou Docker Swarm secrets/secret manager externo com provider `file:`/`external:`.
- **Portas publicadas em `0.0.0.0`** (bancos, Keycloak, Jenkins, Sonar, Vault etc.). Restrinja binds a `127.0.0.1` ou use firewall/rede interna. O Registry já usa `127.0.0.1`.
- **TLS desabilitado** em Vault, Keycloak dev, Traefik/Portainer e Registry.
- **Sem autenticação** no Registry local e UI.
- `vault/consul/Dockerfile` e `vault/consul/config/consul-config.json` estão vazios e não são usados por nenhum compose.
