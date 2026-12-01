# Primeira migração de produção (controle-gda → sistema novo)

Roteiro para trocar a instalação antiga (repo `controle-gda`, imagens `joaoprdo/controle-gda-back|front`, containers `db-roberti`, `back-roberti`, `front-roberti`, `nginx-roberti`) pelo sistema novo (projeto Compose `controle-prod`), sem perder dados.

Estratégia: **ensaiar num clone do LXC de produção** e, com o ensaio aprovado, **repetir os mesmos passos no LXC original**. Não promova o clone a produção: o que a Guarda registrar no original depois da clonagem não estaria nele.

## O que já foi verificado

Ensaio em 2026-11-30, em Postgres 15 isolado, com dados fictícios no formato antigo: 26 migrações antigas → dump → restore → sistema novo → scripts. **Ainda não foi feito com os dados reais**; esse é o papel do clone.

- **Migrações.** As 26 do `controle-gda` (`main` e `develop`) são idênticas, byte a byte, às 26 primeiras daqui. O sistema novo acrescenta três, que não apagam dados:
  - `20251217173955_add_system_settings_and_destinations`;
  - `20261126120000_permissionario_identidade_opcional`;
  - `20261130120000_militar_e_presenca_de_veiculos`.
  Uma migração a mais no histórico antigo (por exemplo a `20250602142318_02_06_25_11_23`, da pasta `prisma/` da raiz) não atrapalha.
- **Senhas.** Mesmo bcrypt: os usuários entram com a senha atual.
- **Fotos.** Mesmo diretório, algoritmo e derivação de chave. **Só abrem com o mesmo `IMAGE_ENCRYPTION_KEY` e o mesmo `JWT_SECRET`** do `.env` antigo: se a chave estava ausente ou tinha menos de 32 caracteres, ela vinha do `JWT_SECRET`. Copie os dois exatamente como estão.
- **QR já impressos.** Os de veículo e de permissionário continuam valendo, inclusive placa com hífen no QR.

## O que muda para os dados

| Situação no sistema antigo | O que fazer |
|---|---|
| Entrada de permissionário nunca é encerrada (a saída é um registro à parte); visitantes esquecidos | `close:legacy-entries`. **Sem ele, todo o histórico aparece como "dentro da OM"** |
| CPF, CNH e placa com máscara | `normalize:documents` |
| Foto de permissionário sem criptografia | `encrypt:permissionario-images` |
| Militar dentro do cadastro do veículo | `migrate:militares` cria o Militar e vincula |
| Identidade militar no lugar do CPF (formulário da `main`) ou `N/A` (CSV) | O militar é criado como "CPF pendente", **um por veículo**. O adesivo funciona; o crachá só depois que a S2 preencher o CPF. Quem tem dois carros vira dois cadastros, e a S2 unifica pela tela |
| Placa repetida (`OPQ-4567` e `opq4567`) | Não é normalizada e o adesivo dá "não encontrado" até a S2 corrigir |
| Usuários `Ofdia`, `RP`, `Sta`, `Fiscal` etc. | **Continuam entrando** (tela "Perfil não definido") e leem parte dos dados. Troque o perfil ou exclua o usuário |

## 1. Pré-requisitos

1. Decidir a versão (tag `sha-<commit>`):
   - **ensaio no clone:** a tag que o workflow de homolog publicou;
   - **corte:** de preferência a publicada a partir da `main`. Para isso, integrar os PRs abertos em `develop`, e depois `develop` → `homolog` → `main`. Com `PROD_DEPLOY_ENABLED` sem definir, o merge em `main` só publica as imagens.
2. A versão escolhida precisa ter o script `close:legacy-entries` (confira no passo 5).
3. O servidor precisa baixar as imagens do Docker Hub. Sem internet, baixe em outra máquina e leve com `docker save` / `docker load` (backend, frontend, `postgres:15` e `nginx:alpine`).
4. Espaço em disco para uma segunda cópia do banco e das fotos, mais as imagens (`df -h`, `docker system df`).

## 2. Clonar o LXC sem conflito

- Faça o backup do LXC **e também** o `pg_dump` do passo 4. O dump é o que será restaurado; o backup do LXC é a rede de segurança.
- O clone nasce com o mesmo IP, hostname e containers `restart: always`, que sobem sozinhos. **Antes de ligar o clone**, troque IP, MAC e hostname, ou deixe-o numa rede isolada.
- Se o LXC tiver runner do GitHub, **desative o runner no clone** antes de conectá-lo à rede (dois runners com a mesma credencial brigam, e um deploy pode cair na máquina errada). Confira também `crontab -l` e integrações de backup.
- Em nenhum momento rode `docker volume prune`, `docker system prune --volumes` ou `down -v`: apagariam o banco antigo.

## 3. Levantamento (no clone; só leitura)

No diretório do stack antigo:

```bash
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'
docker inspect db-roberti back-roberti --format '{{.Name}}{{range .Mounts}} {{.Name}}{{.Source}} -> {{.Destination}};{{end}}'
docker exec db-roberti postgres --version          # esperado: 15.x
ls -la prisma/schema.sql back/prisma/migrations    # montados no stack antigo
# tamanho da chave, sem mostrar o valor
docker exec back-roberti node -e 'console.log("IMAGE_ENCRYPTION_KEY:",(process.env.IMAGE_ENCRYPTION_KEY||"").length,"JWT_SECRET:",(process.env.JWT_SECRET||"").length)'
docker exec -it db-roberti sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```

```sql
-- 26 linhas com ok = t (uma a mais também serve)
SELECT migration_name, finished_at IS NOT NULL AS ok, rolled_back_at FROM _prisma_migrations ORDER BY started_at;
SELECT role, count(*) FROM "User" GROUP BY role;
-- quanto a S2 terá de revisar
SELECT count(*) AS veiculos,
       count(*) FILTER (WHERE length(regexp_replace("idNumber", '\D', '', 'g')) = 11) AS com_11_digitos
FROM "Vehicles";
SELECT upper(regexp_replace("licensePlate", '[\s.-]', '', 'g')) AS placa, count(*) FROM "Vehicles" GROUP BY 1 HAVING count(*) > 1;
SELECT "idNumber", count(*) FROM "Vehicles" WHERE length("idNumber") > 5 GROUP BY 1 HAVING count(*) > 1;
-- entradas abertas que o close:legacy-entries vai tratar
SELECT "isVisitor", "isPermissionario", count(*) FROM "Entry"
WHERE type = 'Entrada' AND exited IS NOT TRUE AND NOT "isScheduled" GROUP BY 1, 2;
-- para comparar depois da migração
SELECT (SELECT count(*) FROM "Entry") entradas, (SELECT count(*) FROM "Vehicles") veiculos,
       (SELECT count(*) FROM "Permissionario") permissionarios, (SELECT count(*) FROM "User") usuarios,
       (SELECT count(*) FROM pessoas_nao_autorizadas) nao_autorizadas;
```

- **Alguma linha com `ok = f`:** pare e resolva antes (`prisma migrate resolve`).
- **Tabela `_prisma_migrations` não existe** (banco criado pelo `schema.sql`): o backend novo falha com `P3005`. Use o passo 5a. Só vale se o banco tiver a estrutura das 26 migrações: compare com `\d "Entry"`, `\d "Permissionario"` e `\d pessoas_nao_autorizadas`.

## 4. Parar o antigo e copiar os dados

No corte, escolha um horário sem movimento na guarda. Pare **antes** do dump, para nada ser registrado depois da cópia. No diretório do stack antigo:

```bash
docker stop nginx-roberti front-roberti back-roberti       # o banco continua no ar
mkdir -p ~/migracao && chmod 700 ~/migracao && cp .env ~/migracao/env-antigo
docker exec db-roberti sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc' > ~/migracao/prod.dump
docker exec -i db-roberti pg_restore -l < ~/migracao/prod.dump | tail -3   # o dump é legível?
docker run --rm --volumes-from back-roberti:ro -v ~/migracao:/out postgres:15 tar czf /out/uploads.tar.gz -C /app/uploads .
ls -lh ~/migracao
docker compose -f compose-prod.yml down                    # sem -v
```

Copie `~/migracao` para fora do servidor. Ela contém segredos e dados pessoais.

## 5. Subir o sistema novo

Diretório novo (exemplo `/opt/controle-visitantes`), com `docker/compose.yaml`, `docker/compose.nginx.yaml` e `docker/nginx.conf` do **mesmo commit da tag**, `ssl/server.crt` e `ssl/server.key`, `branding/` (opcional) e `.env` a partir do `.env.example`:

- `IMAGE_ENCRYPTION_KEY` e `JWT_SECRET` **idênticos** aos de `~/migracao/env-antigo`;
- `POSTGRES_PASSWORD` só com letras e números (vai dentro de uma URL); `COOKIE_SECRET` e `JWT_REFRESH_SECRET` novos (`openssl rand -hex 32`);
- `SURVEILLANCE_*` como no antigo, se usar a câmera; `GUARDA_TRUSTED_IPS` só se for usar o posto sem login.

A chave privada `ssl/server.key` antiga está versionada no repositório `controle-gda`. Prefira gerar um certificado novo.

```bash
cd /opt/controle-visitantes
export IMAGE_TAG=sha-<commit>
DC="docker compose -p controle-prod --env-file .env -f docker/compose.yaml -f docker/compose.nginx.yaml"
docker login                    # se as imagens forem privadas
$DC pull
docker run --rm "joaoprdo/controle-visitantes-backend:$IMAGE_TAG" grep close:legacy-entries package.json   # tem de aparecer
$DC up -d --wait db
$DC exec -T db sh -c 'pg_restore -U "$POSTGRES_USER" -d "$POSTGRES_DB" --no-owner --no-acl --exit-on-error' < ~/migracao/prod.dump
$DC create backend              # cria o volume das fotos
docker run --rm -v controle-prod_visitor-images:/data -v ~/migracao:/in:ro postgres:15 tar xzf /in/uploads.tar.gz -C /data
```

Grave `IMAGE_TAG=sha-<commit>` também no `.env`, senão um `up` futuro usa outra imagem.

### 5a. Somente se não existia `_prisma_migrations`

```bash
$DC run --rm backend sh -c 'for m in $(ls prisma/migrations | grep -E "^20" | head -26); do ./node_modules/.bin/prisma migrate resolve --applied "$m" || exit 1; done'
```

### 5b. Migrar e corrigir os dados

Suba só o backend (o Nginx fica parado: ninguém usa o sistema ainda). As migrações rodam no início dele:

```bash
$DC up -d --wait --wait-timeout 300 backend
$DC logs backend | grep -iE 'migrat|error' | head -20
```

Rode **nesta ordem**. Cada um sem `--apply` primeiro (só simula); guarde as listas para a S2:

```bash
$DC exec -T backend npm run normalize:documents             | tee ~/migracao/1-normalize.txt
$DC exec -T backend npm run normalize:documents             -- --apply
$DC exec -T backend npm run encrypt:permissionario-images   | tee ~/migracao/2-fotos.txt
$DC exec -T backend npm run encrypt:permissionario-images   -- --apply
$DC exec -T backend npm run close:legacy-entries            | tee ~/migracao/3-abertas.txt
$DC exec -T backend npm run close:legacy-entries            -- --apply
$DC exec -T backend npm run migrate:militares               | tee ~/migracao/4-militares.txt
$DC exec -T backend npm run migrate:militares               -- --apply
$DC up -d --wait --wait-timeout 300
$DC ps
```

`close:legacy-entries` mantém dentro quem entrou há menos de 24h. Para outro limite: `-- --hours=12`. Não rode de novo depois que o sistema estiver em uso: ele também encerraria visitantes com mais de 24h.

## 6. Conferir

- As contagens do passo 3: `Entry`, `User` e `pessoas_nao_autorizadas` iguais; `Permissionario` igual; `Vehicles` maior só pelos carros de permissionário.
- Login de S2 e Guarda com a senha antiga; usuários de perfil extinto ajustados ou excluídos.
- Fotos antigas de visitante, permissionário e pessoa não autorizada abrindo.
- Tela inicial, "Militares na OM" e "Veículos na OM" só com quem está mesmo dentro.
- Leitura de adesivo e de QR de permissionário **já impressos**, com o leitor físico e com a câmera, em Entrada e em Saída.
- Visitante novo com foto; baixa manual; relatórios com período antigo e de hoje.
- Cadastrar os destinos (Configurações), que o sistema antigo não tinha.

No ensaio, anote o tempo total: é a janela de parada do corte.

## 7. Voltar atrás

Os volumes antigos não foram tocados, mas **o que for registrado no sistema novo não volta para o antigo**. Decida cedo.

```bash
cd /opt/controle-visitantes && $DC down                     # sem -v
cd <diretório do stack antigo> && docker compose -f compose-prod.yml up -d
```

Para repetir o ensaio do zero **no clone**: `$DC down`, remova só os volumes `controle-prod_db` e `controle-prod_visitor-images`, e volte ao passo 5.

## 8. Depois de estabilizar

- Backup diário do banco e das fotos. O `pg_dump` automático só acontece a cada deploy.
- Runner de produção (labels `self-hosted`, `linux`, `prod`), Environment `production` com `DEPLOY_PATH` e *Required reviewers*. Só então `PROD_DEPLOY_ENABLED = true`.
- Guarde o stack antigo parado por algumas semanas antes de apagar qualquer coisa.
