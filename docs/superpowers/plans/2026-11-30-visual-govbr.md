# Visual gov.br Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Dar ao frontend o visual gov.br em azul único, com muitos ícones e layout responsivo, sem mudar fluxos.

**Architecture:** Um arquivo de valores (`tokens.js`) alimenta o tema do Chakra e do Tailwind. Um teste-guarda lista os arquivos que ainda usam cor fixa ou emoji; cada tarefa migra telas e as tira da lista, até ela ficar vazia. Ícones e ações de tabela saem de módulos centrais.

**Tech Stack:** React 18, CRA 5, Chakra 2.10, Tailwind 3.4, react-icons 5 (`fa`), Jest do CRA.

**Spec:** `docs/superpowers/specs/2026-11-30-visual-govbr-design.md`

## Global Constraints

- Caminhos são relativos a `frontend/` (submódulo). Branch `feature/visual-govbr`, criada do `develop` do frontend. Arquivos marcados `[raiz]` ficam no repositório principal, em branch criada do `develop` dele (a worktree atual partiu de um commit mais antigo).
- Nenhuma requisição externa em tempo de execução.
- Azul principal `#1351b4`; contraste mínimo de 4,5:1 em texto normal.
- Rotas, permissões, chamadas à API, filtros, colunas e textos de regra não mudam.
- Ícones só de `react-icons/fa`, importados apenas em `src/components/icons.js`. Ícone decorativo com `aria-hidden`.
- Entrada, Saída, bloqueado e avisos: sempre ícone e texto.
- Alvo de toque mínimo 44px e campos com texto de 16px abaixo de 768px.
- Única dependência nova: `rawline-webfont@5.2.0` (OFL-1.1, sem script de instalação).
- O Jest do CRA não resolve o Chakra: testes de componente usam `jest.mock("@chakra-ui/react", ...)` como em `PersonPicker.test.js`.
- Linha de base: 5 suítes, 18 testes passando. Comando: `CI=true npx react-scripts test`.
- Commits terminam com `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`. Sem push sem pedido.

## Review Focus

1. Sair da câmera antes de ela terminar de abrir: a câmera deve ser desligada (Task 5). Hoje a limpeza lê `qrScanner` de um estado antigo e, pela leitura do código, não a desliga.
2. Leitor físico termina com Enter: logo após tocar no alternador, o Enter não pode acioná-lo de novo (Task 5).
3. `config.js` antigo com `primaryColor`: o app abre e fica azul (Task 4).
4. Perfil desconhecido ou posto da Guarda: menu mostra só o permitido (Task 3).
5. Tabela em cartões não pode afetar a impressão (Task 2).

## Classificação das cores

Os nomes valem para `colorScheme` e classes Tailwind. `gray` continua.

| Significado | Escala | Onde |
|---|---|---|
| Ação principal, navegação, marca, editar, QR Code, vincular | `brand` | Todo botão `red` que salva, cria, confirma vínculo ou busca (inclui `ReportFilters`, `Users`, `CsvImport`); `blue`, `purple`, `teal` e `green` de salvar, baixar ou fotografar |
| Entrada, liberado, ativo, reativar | `success` | `AccessModeToggle`, `ScanResult`, `RecentScans`, `PersonPicker`, `VehicleReport`, "Registrar Entrada", selo de Entrada, "Leitor pronto" |
| Saída, bloqueado, excluir, remover foto, erro, sem dono | `danger` | "Saída" do Dashboard e do `InsidePopup`; excluir em `ManageScheduledVisitors`, `PessoasNaoAutorizadas`, `Users` e `UnauthorizedPersonCard`; `UnauthorizedPanel`; selo de não autorizado; "Leitor sem foco" |
| Pendência, inativo, vencido, inativar, transferir de outro dono | `warning` | todo `orange` e `yellow` |

Antes de trocar um `red`, leia o texto e o `onClick`: se a ação salva ou cria é `brand`; se remove, registra saída ou bloqueia é `danger`. Nunca use `warning` em botão sólido; use `outline` ou selo.

---

### Task 1: Tema, fonte e teste-guarda

**Files:**
- Create: `src/theme/tokens.js` (CommonJS, lido também pelo Tailwind), `src/theme/index.js`
- Modify: `tailwind.config.js`, `src/index.css`, `src/index.js`, `src/App.js`, `package.json`, `package-lock.json`
- Test: `src/theme/tokens.test.js`, `src/theme/fixedColors.test.js`

**Interfaces:**
- Produces: `module.exports = { colors, fonts, radii }` em `tokens.js`; `colors` tem `brand|success|danger|warning`, chaves 50 a 900, mais `page` e `cardBorder`. `src/theme/index.js` exporta o tema como default.
- Produces: `PENDING: string[]` em `fixedColors.test.js`, caminhos relativos a `src` com `/`.

- [ ] **Step 1: Testes do tema**

```js
const { colors, fonts } = require("./tokens");
// contrast(a, b): razão WCAG 2.1 entre dois hex, definida no próprio teste
test.each(["brand", "success", "danger"])("%s: texto legível", (n) => {
  expect(contrast(colors[n][500], "#ffffff")).toBeGreaterThanOrEqual(4.5);
  expect(contrast(colors[n][600], "#ffffff")).toBeGreaterThanOrEqual(4.5);
});
test.each(["brand", "success", "danger", "warning"])("%s: selo legível", (n) =>
  expect(contrast(colors[n][800], colors[n][100])).toBeGreaterThanOrEqual(4.5));
test("azul gov.br", () => expect(colors.brand[500]).toBe("#1351b4"));
test("fonte", () => expect(fonts.body).toMatch(/^Rawline, Raleway/));
```

- [ ] **Step 2: Teste-guarda**

Percorre `src/**/*.{js,jsx,ts,tsx}`, exceto `theme/` e `*.test.*`. Arquivo infrator é o que casa com qualquer regra.

```js
const C = "red|blue|green|orange|yellow|teal|purple|pink|indigo";
const RULES = [
  new RegExp(`["'](${C})(\\.\\d+)?["']`),
  new RegExp(`-(${C}|black)-\\d{2,3}\\b`),
  /#[0-9a-f]{6}\b/i,
  /\p{Extended_Pictographic}/u,
  /react-icons\/md/,
];
test("cor fixa ou emoji só nos arquivos pendentes", () => expect(offenders()).toEqual([...PENDING].sort()));
```

- [ ] **Step 3: Rodar.** `CI=true npx react-scripts test src/theme`. Esperado: FAIL (`tokens` não existe; `PENDING` vazio).
- [ ] **Step 4: Criar `tokens.js`** com estes valores exatos:

| | 50 | 100 | 200 | 300 | 400 | 500 | 600 | 700 | 800 | 900 |
|---|---|---|---|---|---|---|---|---|---|---|
| brand | #f0f5fd | #dbe8fb | #c5d4eb | #5992ed | #2670e8 | #1351b4 | #0c326f | #0c326f | #071d41 | #071d41 |
| success | #f0f8ef | #e3f5e1 | #b8dfb3 | #7fc276 | #4aa53f | #168821 | #0f5f18 | #0f5f18 | #0f5f18 | #0a4310 |
| danger | #fdf1ef | #fde0db | #f7bbb1 | #f0806e | #e52207 | #c7200a | #a81b08 | #8b0a03 | #8b0a03 | #5c0702 |
| warning | #fffbea | #fff3c4 | #ffe680 | #ffcd07 | #c2850c | #8a5a00 | #8a5a00 | #6b4e00 | #6b4e00 | #4a3600 |

`page: "#e6e6e6"`, `cardBorder: "#9e9d9d"`, `fonts.body` e `fonts.heading`: `Rawline, Raleway, "Segoe UI", sans-serif`; `radii`: cartão e campo `4px`, botão `999em`.

- [ ] **Step 5: Ligar o tema.** `theme/index.js` usa `extendTheme` com os tokens: `Button` em pílula, peso 600, altura mínima 44px nos tamanhos `sm` e `md` abaixo de 768px; `Input`, `Select` e `Textarea` com raio 4px e 16px abaixo de 768px; foco visível tracejado `warning.400`. `withDefaultColorScheme({ colorScheme: "brand", components: ["Checkbox", "Radio", "Switch"] })`. **Não** dar cor padrão ao `Button`: os de cancelar são cinza por não terem `colorScheme`. `App.js` passa `theme` ao `ChakraProvider`; `tailwind.config.js` põe `colors` e `fontFamily.sans` em `theme.extend`.
- [ ] **Step 6: Fonte.** `npm install --save-exact rawline-webfont@5.2.0`; importar `400.css`, `600.css` e `700.css` em `src/index.js`. Em `index.css`, `font-variant-numeric: lining-nums tabular-nums` no `body`.
- [ ] **Step 7: Preencher `PENDING`** com a lista que o teste imprime. Rodar tudo. Esperado: PASS.
- [ ] **Step 8:** `CI=false npm run build` sem erro; `grep -rE "https?://[^\"')]*\.(woff2?|css)" build/static/css` sem resultado.
- [ ] **Step 9: Commit** `feat: tema gov.br central e fonte local`

### Task 2: Ícones, cabeçalho de página e tabelas responsivas

**Files:**
- Create: `src/components/icons.js`, `src/components/RowAction.jsx`, `src/components/PageHeader.jsx`
- Modify: `src/index.css`
- Test: `src/components/icons.test.js`, `src/components/RowAction.test.js`, `src/theme/responsiveTable.test.js`

**Interfaces:**
- Produces: `ICONS`, objeto conceito para componente: `home, entrada, saida, militar, permissionario, visitante, veiculo, destino, contato, horario, data, nome, tipo, telefone, documento, qr, editar, transferir, inativar, reativar, excluir, desfazer, novo, buscar, importar, exportar, imprimir, salvar, cancelar, confirmar, voltar, agendamento, relatorio, seguranca, configuracoes, usuarios, usuario, senha, logout, entrarUsuario, leitor, camera, foto, trocarCamera, aviso, bloqueado, ok, semDono, vazio, menu, abrir, info`. Os da tabela do spec usam o componente indicado lá; `logout` é `FaPowerOff`, `leitor` é `FaBarcode`, `camera` é `FaCamera`.
- Produces: `<RowAction icon="editar" label="Editar" colorScheme? isDisabled? onClick? as? to? />`.
- Produces: `<PageHeader icon="veiculo" title="Veículos" subtitle? >ações</PageHeader>`, com `print:hidden` e `h1`.
- Produces: classe `tabela-cartoes` no `<Table>` e `data-label` em cada `<Td>`.

- [ ] **Step 1: Testes**

```js
test("todo conceito tem ícone", () => Object.values(ICONS).forEach((I) => expect(typeof I).toBe("function")));
test("Saída e logout são diferentes", () => expect(ICONS.saida).not.toBe(ICONS.logout));
// RowAction
expect(button.getAttribute("aria-label")).toBe("Editar");
expect(button.querySelector("svg").getAttribute("aria-hidden")).toBe("true");
expect(button.querySelector("span.md\\:hidden").textContent).toBe("Editar");
// responsiveTable: lê src/index.css
expect(css).toMatch(/@media screen and \(max-width: 767px\)[\s\S]*\.tabela-cartoes/);
```

- [ ] **Step 2: Rodar.** Esperado: FAIL.
- [ ] **Step 3: Implementar.** `RowAction` é um `Button size="sm" variant="ghost"` em `Tooltip`, ícone sempre visível e texto em `<span className="md:hidden">`. No CSS, abaixo de 768px: `thead` oculto visualmente, `tr` como bloco com borda, `td` em linha com `content: attr(data-label)`, quebra de linha permitida (`white-space: normal; overflow-wrap: anywhere`).
- [ ] **Step 4: Rodar.** Esperado: PASS.
- [ ] **Step 5: Commit** `feat: icones centrais e tabelas responsivas`

### Task 3: Cabeçalho e menu

**Files:**
- Create: `src/components/Navbar/menu.js`
- Modify: `src/components/Navbar/index.js`, `navButtons.js`, `InsidePopup.jsx`
- Test: `src/components/Navbar/menu.test.js`

**Interfaces:**
- Produces: `navMenu(user: { role, station? }) => Array<{ label, icon, to?, items?: Array<{ label, icon, to }> }>`, sem o logout.

- [ ] **Step 1: Teste**, com os rótulos e rotas atuais:

```js
const labels = (u) => navMenu(u).map((m) => m.label);
expect(labels({ role: "S2" })).toEqual(["Home", "Usuários", "Militares", "Veículos", "Permissionários", "Agendamentos", "Relatórios", "Segurança", "Configurações"]);
expect(labels({ role: "Guarda" })).toEqual(["Home", "Agendamentos", "Segurança", "Controle"]);
expect(labels({ role: "SFPC" })).toEqual(["Home", "Permissionários", "Agendamentos", "Mudar Senha"]);
expect(labels({ role: "Scmt" })).toEqual(["Home", "Relatórios", "Mudar Senha"]);
expect(labels({ role: "Outro" })).toEqual(["Home", "Mudar Senha"]);
const sub = (u, l) => navMenu(u).find((m) => m.label === l).items.map((i) => i.to);
expect(sub({ role: "Guarda" }, "Agendamentos")).toEqual(["/agendamentos"]);
expect(sub({ role: "S2" }, "Agendamentos")).toEqual(["/agendar-visitante", "/agendamentos", "/agendamentos/gerenciar"]);
expect(sub({ role: "SFPC" }, "Permissionários")).toEqual(["/lista-permissionarios"]);
```

- [ ] **Step 2: Rodar.** FAIL. **Step 3:** implementar `navMenu` copiando as condições de `navButtons.js`. **Step 4:** PASS.
- [ ] **Step 5: Layout.** Primeira linha: logo com `alt`, `branding.title`, perfil, "Militares na OM", "Veículos na OM" e Sair. Segunda: menu em links, com item ativo sublinhado e `aria-current="page"`. Com `user.station`, o logout aparece no menu como "Entrar com usuário". Até 800px, tudo na gaveta, aberta por `IconButton` com `aria-label="Abrir menu"`. Título longo quebra linha. Remover a tabela de hex, emojis e o bloco comentado.
- [ ] **Step 6:** tirar os 3 arquivos de `PENDING`; suíte completa PASS.
- [ ] **Step 7:** abrir em 375, 801 e 1280px como S2. Esperado: menu em uma linha em 1280, sem rolagem lateral.
- [ ] **Step 8: Commit** `feat: cabecalho gov.br`

### Task 4: Login e identidade sem cores

**Files:**
- Modify: `src/config/branding.ts`, `src/components/Login/index.tsx`, `public/config.js`, `public/index.html`, `docker/40-app-config.sh`
- Modify `[raiz]`: `.env.example`, `docker/compose.yaml`, `docs/deploy.md`, `branding/README.md`
- Test: `src/config/branding.test.js`

**Interfaces:**
- Produces: `Branding = { title, logo, background }`; título padrão `"Controle de Acesso"`.

- [ ] **Step 1: Teste**

```js
window.__APP_CONFIG__ = { title: "OM X", primaryColor: "#ff0000" };
const { branding } = require("./branding");
expect(branding.title).toBe("OM X");
expect(branding).not.toHaveProperty("primaryColor");
```
Segundo caso, com `jest.resetModules()` e sem config: `title` é `"Controle de Acesso"`.

- [ ] **Step 2:** FAIL. **Step 3:** remover as duas cores de `branding.ts`, `config.js`, script e arquivos `[raiz]`; título padrão novo em `branding.ts`, `config.js`, `index.html` e script; `index.html` com `lang="pt-BR"` e `theme-color` `#1351b4`. **Step 4:** PASS.
- [ ] **Step 5:** `d=$(mktemp -d); APP_HTML_DIR=$d APP_PRIMARY_COLOR=#ff0000 sh docker/40-app-config.sh && cat $d/config.js`. Esperado: só `title`, `logo` e `background`.
- [ ] **Step 6: Login.** Cartão de até 400px, `h1` com `branding.title`, campos com ícone (`usuario`, `senha`), botão `brand` com ícone `entrarUsuario`, sem degradê. Fundo, texto "Bom serviço!" e envio continuam. Nenhum estilo por `onFocus`/`onMouseEnter`.
- [ ] **Step 7:** tirar de `PENDING`; suíte PASS; conferir 375 e 1280px.
- [ ] **Step 8: Commit** nos dois repositórios: `feat: login gov.br e cor unica`

### Task 5: Guarda

**Files:**
- Modify: `src/routes/FrontControl.js`, `src/components/FrontControl/*.jsx`, `src/components/QRCodeInput/index.js`
- Test: `src/components/FrontControl/ScannerModeToggle.test.js`, `src/components/QRCodeInput/index.test.js`

**Interfaces:**
- Consumes: `ICONS`.
- Produces: `<ScannerModeToggle useCameraScanner onChange={(camera: boolean) => void} />` (substitui `onToggle`).

- [ ] **Step 1: Testes do alternador**

```js
expect(radios.map((r) => r.textContent)).toEqual(["Leitor físico", "Câmera"]);
expect(radios.map((r) => r.getAttribute("aria-checked"))).toEqual(["true", "false"]);
click(radios[1]); expect(onChange).toHaveBeenCalledWith(true);
expect(document.activeElement).not.toBe(radios[1]); // Enter do leitor não aciona de novo
```

- [ ] **Step 2: Testes da câmera**, com `html5-qrcode` simulado:

```js
test("desliga ao sair", async () => { /* start resolvido, unmount */ expect(stop).toHaveBeenCalledTimes(1); });
test("sair antes de abrir desliga quando abrir", async () => { /* unmount, depois resolve start */ expect(stop).toHaveBeenCalledTimes(1); });
test("trocar de câmera desliga a anterior", async () => { /* clique em Alternar Câmera */ expect(stop).toHaveBeenCalledTimes(1); expect(start).toHaveBeenCalledTimes(2); });
```

- [ ] **Step 3:** FAIL.
- [ ] **Step 4: Câmera.** O efeito guarda a instância em variável local e, na limpeza, marca `cancelled` e encadeia `stop()` e `clear()` na promessa do `start`. A troca de câmera só muda `isFacingUser`; a próxima instância espera a limpeza anterior por um `ref` de promessa.
- [ ] **Step 5: Alternador.** Dois `<button role="radio">` em `role="radiogroup"`, largura total até 400px, ícones `leitor` e `camera`; clique chama `onChange` e `blur()`. Trocar a forma de leitura não altera `mode`.
- [ ] **Step 6: Telas.** Ícones `entrada`/`saida` no `AccessModeToggle`; `ok`/`aviso` no selo do leitor; título do `ScanResult` com `entrada`, `saida` ou `bloqueado`; `⚠️` vira `aviso`; botões Visitante (sólido `brand`), Militar e Permissionário (`outline`), com largura total no celular. Textos continuam iguais. Cores pela tabela.
- [ ] **Step 7:** tirar de `PENDING`; suíte PASS, inclusive `PersonPicker.test.js`.
- [ ] **Step 8:** conferir 375 e 1280px nos dois modos e nas duas leituras.
- [ ] **Step 9: Commit** `feat: tela da Guarda gov.br e camera desligada ao sair`

### Task 6: Home

**Files:** Modify: `src/routes/Dashboard.js`, `src/components/VisitorImage/index.js` se estiver em `PENDING`

- [ ] **Step 1:** tirar `routes/Dashboard.js` de `PENDING`; rodar o guarda: FAIL.
- [ ] **Step 2:** fundo da página `page`; cartão branco com `border: 2px solid cardBorder`; grade `repeat(auto-fill, minmax(min(100%, 310px), 1fr))`; `h1` "No interior do quartel" com ícone; cada dado com ícone; "Saída" `danger` com ícone `saida`; remover `Bg`; `alert` vira toast de erro com o mesmo texto; rodapé do autor no fluxo da página, sem `position: fixed`. Manter o filtro de quem aparece e o botão só para a Guarda.
- [ ] **Step 3:** lista vazia mostra "Ninguém no interior do quartel" com ícone `vazio`.
- [ ] **Step 4:** suíte PASS; conferir 375 e 1280px com nome longo.
- [ ] **Step 5: Commit** `feat: home gov.br`

### Task 7: Listas

**Files:** Modify: `src/routes/ListVehicles.js`, `ManageScheduledVisitors.js`, `PessoasNaoAutorizadas.js`, `ScheduledVisitors.js`, `PersonPages.js`; `src/components/CsvImport.jsx`; `src/components/features/Person/PersonList.jsx`, `PersonVehicles.jsx`; `src/components/features/Unauthorized/UnauthorizedPersonCard.jsx`; `src/components/features/Visitor/ScheduledVisitorCard.jsx`, `VisitorInfo.jsx`

**Interfaces:** Consumes: `PageHeader`, `RowAction`, `tabela-cartoes`, `ICONS`.

- [ ] **Step 1:** tirar os arquivos de `PENDING`; FAIL.
- [ ] **Step 2:** aplicar `PageHeader`; ações de linha em `RowAction` (`qr`, `transferir`, `editar`, `inativar`/`reativar`, `excluir`); tabelas com `tabela-cartoes` e `data-label` igual ao `Th`; selos com ícone; busca com ícone; mensagens vazias com `vazio`. O `RowAction` de vincular mantém o rótulo "Vincular" ou "Transferir".
- [ ] **Step 3:** suíte PASS; conferir 375px (sem rolagem lateral, ações com texto) e 1280px.
- [ ] **Step 4: Commit** `feat: listas gov.br`

### Task 8: Formulários

**Files:** Modify: `src/routes/CarCreate.js`, `Visitors.js`, `ScheduleVisitor.js`; todos os arquivos ainda em `PENDING` dentro de `src/components/features/`

- [ ] **Step 1:** tirar os arquivos de `PENDING`; FAIL.
- [ ] **Step 2:** `PageHeader`; `FormSection` aceita `icon`; `InputField` aceita `icon` e usa foco `brand`; botões com ícone; alertas de `ImageUpload` viram toast com o mesmo texto. Máscaras, validações, nomes de campo e ordem não mudam.
- [ ] **Step 3:** suíte PASS; em 375px, uma coluna e campos de 16px; salvar um registro de teste em cada formulário do ambiente local.
- [ ] **Step 4: Commit** `feat: formularios gov.br`

### Task 9: Relatórios, usuários e configurações

**Files:** Modify: `src/routes/Report.js`, `VehicleReport.js`, `Users.js`, `ChangePassword.js`; `src/components/Report/*`, `Settings/*`, `Unauthorized/index.js`, `AuthStatus/index.js`; `package.json`, `package-lock.json`

- [ ] **Step 1:** `PENDING = []`; FAIL.
- [ ] **Step 2:** migrar cores, ícones e `PageHeader`; `VehicleReport` usa `tabela-cartoes`; `ReportTable` mantém a tabela, com `overflow-x: auto` só na tela; alertas do `DestinationManager` viram toast, `window.confirm` continua; texto de Configurações passa a "Logo, imagem de fundo e título"; `npm uninstall react-toastify`.
- [ ] **Step 3:** suíte PASS; build sem erro.
- [ ] **Step 4:** comparar a impressão dos dois relatórios com a do `develop`: mesmas colunas, sem corte.
- [ ] **Step 5: Commit** `feat: relatorios e configuracoes gov.br`

### Task 10: Verificação final

- [ ] **Step 1:** suíte e build; `PENDING` vazio; `grep -rn "react-icons" src` só em `components/icons.js`.
- [ ] **Step 2:** app servido do build com a internet bloqueada: no painel de rede, nenhuma requisição fora da origem; fonte Rawline carregada.
- [ ] **Step 3:** S2, Guarda, SFPC, Scmt e posto da Guarda, em 375, 768 e 1280px: `document.documentElement.scrollWidth <= innerWidth` em todas as rotas permitidas.
- [ ] **Step 4:** todo botão sem texto visível tem nome acessível; alvos de toque de 44px em 375px.
- [ ] **Step 5:** leitor físico e câmera reais, em HTTPS, num celular. Se não houver aparelho disponível, registrar como não testado.
- [ ] **Step 6:** `[raiz]` atualizar o ponteiro do submódulo. Commit `feat: visual gov.br`
