<div align="center">

# Controle de Acesso

**Visitantes, militares, permissionários e veículos no portão da OM, com QR Code e sem depender de internet.**

[![CI](https://github.com/joao-pedro-rdo/controle-visitantes-estacionamento/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/joao-pedro-rdo/controle-visitantes-estacionamento/actions/workflows/ci.yml)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Fastify](https://img.shields.io/badge/Fastify-4-000000?logo=fastify&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-5-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

<!-- Imagem principal: salve em docs/img/capa.png e troque a linha abaixo por:
<img src="docs/img/capa.png" alt="Descrição da imagem" width="820">
-->
<em>Imagem principal em breve</em>

</div>

## Sumário

- [Por que existe](#por-que-existe)
- [Telas](#telas)
- [Apresentação e tutoriais em vídeo](#apresentação-e-tutoriais-em-vídeo)
- [Funcionalidades](#funcionalidades)
  - [Perfis](#perfis)
- [Começar](#começar)
  - [Segredos do `.env`](#segredos-do-env)
- [Instalar na sua OM](#instalar-na-sua-om)
- [Comandos úteis](#comandos-úteis)
- [Problemas comuns](#problemas-comuns)
- [Arquitetura](#arquitetura)
- [Próximas funcionalidades](#próximas-funcionalidades)
- [Documentação](#documentação)

## Por que existe

Em muitas unidades, a entrada e a saída ainda são anotadas em papel: é lento, sujeito a erro e difícil de consultar. Este sistema registra tudo em segundos, mostra quem está dentro agora e guarda o histórico. Ele roda inteiro na rede interna da OM.

## Telas

<!-- Para colocar um print: salve o arquivo em docs/img/ e troque o "Em breve" da
     célula por <img src="docs/img/NOME.png" alt="Descrição da tela">.
     O repositório é público: use apenas dados fictícios nos prints. -->

| Quem está dentro | Tela da Guarda |
| :---: | :---: |
| _Em breve_ <!-- docs/img/home.png --> | _Em breve_ <!-- docs/img/guarda.png --> |
| **Registro de visitante** | **Veículos** |
| _Em breve_ <!-- docs/img/visitante.png --> | _Em breve_ <!-- docs/img/veiculos.png --> |
| **Relatórios** | **No celular** |
| _Em breve_ <!-- docs/img/relatorio.png --> | _Em breve_ <!-- docs/img/celular.png --> |

## Apresentação e tutoriais em vídeo

<!-- Troque "Em breve" pelo link: [Assistir](https://...). -->

| Vídeo | Para quem | Link |
| --- | --- | --- |
| Apresentação do sistema | Comando e outras OMs | _Em breve_ |
| Operação do portão: QR Code, entrada e saída | Guarda | _Em breve_ |
| Registro e agendamento de visitantes | Guarda, SFPC e S2 | _Em breve_ |
| Cadastros, relatórios e configurações | S2 | _Em breve_ |
| Instalação e atualização do sistema | Responsável técnico | _Em breve_ |

## Funcionalidades

- **Leitura de QR Code** por leitor físico ou câmera, com modo Entrada e Saída bem visível.
- **Crachá e adesivo separados:** o crachá registra a pessoa, o adesivo registra o veículo ([decisão](docs/adr/0001-militar-e-veiculo-separados.md)).
- **Visitantes** com foto, preenchimento automático pela última visita e agendamento.
- **Pessoas não autorizadas:** a leitura do QR é bloqueada, e o registro de visitante mostra um aviso quando o CPF está na lista.
- **Quem está dentro agora:** pessoas e veículos, com destaque para quem passou de 24 horas.
- **Relatórios** por período, com impressão e exportação para Excel.
- **Importação por CSV** de militares, permissionários e veículos.
- **Fotos criptografadas** no servidor (AES-256).
- **Uma imagem para qualquer OM:** nome, logo e fundo são definidos na instalação.
- **Sem internet no uso:** fontes e ícones vão embutidos no sistema.

### Perfis

| Perfil | O que faz |
| --- | --- |
| **S2** | Administra tudo: usuários, cadastros, agendamentos, relatórios, não autorizados e configurações |
| **Guarda** | Opera o portão: leitura de QR, entradas e saídas, visitantes e consulta de não autorizados |
| **SFPC** | Agenda visitantes e acompanha os agendamentos do dia |
| **Scmt** | Consulta os relatórios |

As máquinas da guarita podem entrar como **Guarda sem login**, liberadas por IP ([como configurar](docs/deploy.md#posto-da-guarda-sem-login)).

## Começar

Você precisa de [Git](https://git-scm.com/) e [Docker](https://www.docker.com/) com o Compose v2.

**1. Clone com os submódulos.** O backend e o frontend são repositórios próprios:

```bash
git clone --recurse-submodules https://github.com/joao-pedro-rdo/controle-visitantes-estacionamento.git
cd controle-visitantes-estacionamento
```

**2. Crie o `.env`** e troque os valores `change_me` ([detalhes](#segredos-do-env)):

```bash
cp .env.example .env
```

**3. Suba o ambiente de desenvolvimento:**

```bash
docker compose --env-file .env -f docker/compose.yaml -f docker/compose.dev.yaml up --build -d --wait
```

**4. Crie o primeiro usuário e as seções de destino:**

```bash
docker compose --env-file .env -f docker/compose.yaml -f docker/compose.dev.yaml exec backend node prisma/seed.js
docker compose --env-file .env -f docker/compose.yaml -f docker/compose.dev.yaml exec backend node prisma/seed-settings.js
```

**5. Acesse** `http://localhost:3000` com o usuário `teste` e a senha `teste`. A API fica em `http://localhost:5000`.

> [!WARNING]
> Troque essa senha logo no primeiro acesso. Ela está no código e serve só para começar.

### Segredos do `.env`

Use segredos fortes e diferentes em cada ambiente. Para gerar todos de uma vez:

```bash
for v in POSTGRES_PASSWORD JWT_SECRET JWT_REFRESH_SECRET COOKIE_SECRET IMAGE_ENCRYPTION_KEY; do
  echo "$v=$(openssl rand -hex 32)"
done
```

| Variável | Observação |
| --- | --- |
| `POSTGRES_PASSWORD` | Repita a mesma senha dentro de `DATABASE_URL`. Depois que o banco existe, mudar aqui não altera a senha do PostgreSQL. |
| `JWT_SECRET`, `JWT_REFRESH_SECRET`, `COOKIE_SECRET` | Trocar encerra as sessões abertas. |
| `IMAGE_ENCRYPTION_KEY` | **Defina uma vez e nunca troque.** As fotos salvas só abrem com a mesma chave. Guarde uma cópia em local seguro. |

> [!CAUTION]
> Nunca faça commit do `.env`.

## Instalar na sua OM

Cada OM faz a própria instalação, com os próprios dados. A mesma imagem Docker serve para todas, e a identidade fica fora do código:

| O quê | Onde |
| --- | --- |
| Nome do sistema | `APP_TITLE` no `.env` |
| Logo (cabeçalho, login e ícone da aba) | `branding/logo.png` |
| Fundo da tela de login | `branding/bg-cover.png` |

Depois de trocar, rode `docker compose ... up -d`. A cor é o azul no padrão gov.br, igual para todas as OMs.

Para servidor com HTTPS, veja [`docs/deploy.md`](docs/deploy.md).

## Comandos úteis

Para encurtar os comandos, crie este atalho no Bash (Linux, macOS ou Git Bash), na raiz do projeto:

```bash
dc() { docker compose --env-file .env -f docker/compose.yaml -f docker/compose.dev.yaml "$@"; }
```

| Para | Comando |
| --- | --- |
| Ver o estado dos serviços | `dc ps` |
| Acompanhar os logs do backend | `dc logs -f backend` |
| Parar, mantendo os dados | `dc down` |
| Popular um banco vazio com dados de teste | `dc exec backend node --import tsx prisma/seed-faker.js` |
| Métricas com Prometheus e Grafana | `dc --profile observability up -d` |

Os dados de teste criam os usuários `s2`, `guarda`, `scmt` e `sfpc`, todos com a senha `teste123`. Não use em produção.

<details>
<summary><b>Backup do banco</b></summary>

```bash
dc exec -T db sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc' > backup.dump
```

As fotos ficam no volume `visitor-images`, que precisa de cópia à parte.

</details>

<details>
<summary><b>Zerar tudo e recomeçar</b></summary>

> [!CAUTION]
> Apaga o banco e as fotos, sem volta. Confira se está no ambiente certo.

```bash
dc down -v
dc up --build -d --wait
```

Depois, repita o passo 4 de [Começar](#começar).

</details>

<details>
<summary><b>HTTPS local com Nginx</b></summary>

A câmera do celular só funciona em HTTPS. Gere um certificado autoassinado na raiz do projeto.

Linux e macOS:

```bash
mkdir -p ssl
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout ssl/server.key -out ssl/server.crt \
  -subj "/C=BR/ST=State/L=City/O=Organization/CN=localhost"
```

Windows (PowerShell, com o OpenSSL instalado):

```powershell
New-Item -ItemType Directory -Force -Path ssl
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout ssl/server.key -out ssl/server.crt -subj "/C=BR/ST=State/L=City/O=Organization/CN=localhost"
```

Depois suba com o Nginx:

```bash
docker compose --env-file .env -f docker/compose.yaml -f docker/compose.dev.yaml -f docker/compose.nginx.yaml up --build -d
```

Acesse `https://localhost`.

</details>

<details>
<summary><b>Rodar os testes</b></summary>

```bash
cd backend && npm ci && npm test
```

```bash
cd frontend && npm ci && npm test
```

</details>

## Problemas comuns

| Sintoma | Causa e solução |
| --- | --- |
| `role "-d" does not exist` ou `User was denied access` | O Compose subiu sem o `.env`. Rode da raiz do projeto, com `--env-file .env`. |
| `backend/` ou `frontend/` vazios | O clone foi feito sem os submódulos. Rode `git submodule update --init`. |
| `SELF_SIGNED_CERT_IN_CHAIN` ou `prisma: not found` no build | A rede ou o antivírus intercepta o HTTPS. No frontend, defina `NPM_CA_FILE` no `.env` com o certificado CA em PEM e inclua `-f docker/compose.dev-ca.yaml`. O build do backend ainda não aceita esse certificado. Não desative a validação TLS. |
| A câmera não abre no celular | O navegador exige HTTPS. Veja *HTTPS local com Nginx*. |
| A tela continua na versão antiga | Force a atualização com `Ctrl+F5`. |

## Arquitetura

```mermaid
flowchart LR
  N[Navegador<br>guarita, seções, celular] -->|HTTPS| X[Nginx]
  X --> F[Frontend<br>React]
  X -->|/api| B[Backend<br>Fastify + Prisma]
  B --> D[(PostgreSQL)]
  B --> I[(Fotos<br>criptografadas)]
```

| Parte | Tecnologias | Repositório |
| --- | --- | --- |
| Frontend | React 18, Chakra UI, Tailwind CSS | [controle-gda-frontend](https://github.com/joao-pedro-rdo/controle-gda-frontend) |
| Backend | Node.js, Fastify, Prisma, Zod | [controle-gda-backend](https://github.com/joao-pedro-rdo/controle-gda-backend) |
| Banco | PostgreSQL 15 | |
| Entrega | Docker Compose, Nginx, GitHub Actions | este repositório |

O fluxo de publicação é `develop` → `homolog` → `main`, e cada promoção valida, gera imagens e implanta.

## Próximas funcionalidades

Planejado, ainda sem data:

- [ ] **Prometheus e métricas exportáveis:** ampliar a base que já existe (rota de métricas no backend e perfil `observability` no Compose), com painéis prontos e exportação.
- [ ] **Logs com OpenTelemetry** ligados ao Grafana Loki.
- [ ] **Documentação dos endpoints** para integração com outros sistemas.
- [ ] **Leitura de placas:** compatibilidade e integração com sistemas de reconhecimento de placas (LPR).

## Documentação

- [Deploy, ambientes e CI/CD](docs/deploy.md)
- [Migração para produção](docs/migracao-producao.md)
- [Runners do GitHub Actions](runners/README.md)
- [Vocabulário do sistema](UBIQUITOUS_LANGUAGE.md)
- [Decisões de arquitetura](docs/adr/)
- [Identidade visual da OM](branding/README.md)

---

<div align="center">

Desenvolvido pelo 3° Sgt Ramos

</div>
