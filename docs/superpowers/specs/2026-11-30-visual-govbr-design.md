# Visual no padrão gov.br: design

Status: **aprovado em 2026-11-30 e implementado** em `feature/visual-govbr` (frontend). Layout responsivo é requisito.

Legenda: **[decidido]** foi dito pelo responsável pelo projeto; **[proposta]** é sugestão a confirmar na aprovação.

## Intenção

Melhorar o visual do frontend, sabendo que outras OMs vão instalar o próprio sistema. O visual passa a ser o mesmo em todas, no estilo gov.br.

## Objetivos

- **[decidido]** Usar o padrão visual do gov.br (DS-GOV), sem mudar muito o que existe hoje.
- **[decidido]** Só o azul gov.br, igual para todas as OMs.
- **[decidido]** Usar bastante ícone.
- **[proposta]** Manter por OM: nome (`APP_TITLE`), logo e fundo do login.
- **[proposta]** Telas, rotas, permissões, textos de regra e chamadas à API continuam iguais.

## Fora do escopo

- Trocar Chakra pelos componentes oficiais, trocar o CRA ou atualizar versões principais.
- Modo escuro.
- Mudanças no backend.
- Usar a marca ou o logo gov.br. O logo é sempre o da OM.

## O que seria um fracasso

- Ícone ou fonte que some sem internet (o sistema roda em intranet).
- A Guarda confundir Entrada com Saída.
- Placa ou CPF mais difícil de ler que hoje.
- Alguma ação, filtro ou coluna existente sumir.

## Restrições

- React 18 com CRA 5, Chakra 2.10, Tailwind 3.4, `react-icons` 5. O trabalho parte do `develop` do repositório `frontend` (submódulo).
- Nenhuma requisição externa em tempo de execução.
- `.env` existente com `APP_PRIMARY_COLOR` não pode impedir a subida: a variável é ignorada.

## Abordagens consideradas

| Abordagem | Ponto forte | Ponto fraco |
|---|---|---|
| **A. Tema do Chakra com valores do DS-GOV (escolhida)** | Menor mudança: as telas herdam boa parte do tema | Parecido com o oficial, não idêntico |
| B. Componentes oficiais `@govbr-ds` | Fidelidade | Reescreve os 41 arquivos que usam Chakra; ícones buscados na internet por padrão |
| C. Tailwind + shadcn/ui | Flexível | Refaz tudo e perde a cara institucional |

O pedido foi "padrão do gov, da melhor maneira que der, sem mudar muito". A abordagem A é a leitura dessa frase e foi apresentada como tal, sem objeção. Cor por OM foi considerada, vista em mockup e descartada.

## Design

### 1. Tema único

Novo arquivo de tema com os valores do `@govbr-ds/core` 3.7.0, usado pelo Chakra (`extendTheme`) e pelo Tailwind (`theme.extend`). Os valores são copiados; o pacote não é instalado, pois o CSS completo tem cerca de 720 KB.

| Uso | Valor |
|---|---|
| Azul principal | `#1351b4` |
| Azul escuro / muito escuro | `#0c326f` / `#071d41` |
| Azul claro de fundo | `#dbe8fb` / `#c5d4eb` |
| Texto / fundo alternativo | `#333` / `#f8f8f8` |
| Espaços | múltiplos de 8px |
| Cantos | 4px (cartões e campos), botões em pílula |
| Texto base | 16px, o padrão do app (o DS-GOV usa 14px; mantido maior para leitura em celular) |

### 2. Cores com significado

- **Azul:** marca, navegação e ação principal.
- **Verde:** Entrada, liberado, ativo.
- **Vermelho:** Saída, bloqueado, excluir, erro.
- **Amarelo:** aviso e pendência.

Hoje há 103 ocorrências de `colorScheme`, e o vermelho serve tanto para ação principal ("Novo Veículo", "Confirmar") quanto para Saída. Cada ocorrência deve ser classificada **pelo significado**. Não pode haver troca automática de vermelho por azul. As cores fixas do Tailwind (40 arquivos) seguem a mesma regra. Texto normal mantém contraste mínimo de 4,5:1.

### 3. Ícones

- Família única: Font Awesome, via `react-icons/fa`, já instalado e embutido no app. Os 4 arquivos que usam `react-icons/md` migram.
- Um arquivo central associa conceito a ícone, para o mesmo conceito ter sempre o mesmo ícone.
- **Ícone com texto** em menus, botões, títulos, campos de formulário, dados de cartão, estados e mensagens vazias. Hoje só 15 usos de `leftIcon` existem, para 79 botões.
- **Só ícone** apenas nas ações de linha de tabela, com `aria-label` e dica ao passar o mouse. Em tela estreita ou de toque, mostrar ícone com texto.
- Entrada, Saída, bloqueado e avisos nunca dependem só da cor: sempre ícone e texto.
- Ícone decorativo leva `aria-hidden`.

| Conceito | Ícone |
|---|---|
| Entrada / Saída | `FaSignInAlt` / `FaSignOutAlt` |
| Militar / Permissionário / Visitante | `FaUserShield` / `FaIdCard` / `FaUserPlus` |
| Veículo, placa | `FaCar` |
| Destino / Contato / Horário | `FaMapMarkerAlt` / `FaUserTie` / `FaClock` |
| QR Code | `FaQrcode` |
| Editar / Transferir / Inativar / Desfazer | `FaEdit` / `FaExchangeAlt` / `FaBan` / `FaUndo` |
| Agendamentos / Relatórios / Segurança / Configurações | `FaCalendarAlt` / `FaFileAlt` / `FaShieldAlt` / `FaCog` |

Sair do sistema usa `FaPowerOff`, para não se confundir com a Saída da Guarda. **[proposta]**

### 4. Fonte

Rawline, dentro do app. O `@govbr-ds/core` não inclui os arquivos. Candidato: pacote npm `rawline-webfont` 5.2.0 (OFL-1.1), de terceiro, cujo conteúdo e licença **precisam ser conferidos antes**. Se não servir: `@fontsource/raleway` (OFL-1.1), a segunda fonte da lista oficial, com `font-variant-numeric: lining-nums tabular-nums` para placas e CPF. Em último caso, fonte do sistema.

### 5. Telas

- **Cabeçalho:** logo e nome da OM na primeira linha, com perfil e Sair à direita; menus na segunda. Os botões "Militares na OM" e "Veículos na OM", que existem hoje e não apareceram no mockup, ficam na primeira linha, ao lado do perfil **[proposta]**. No posto da Guarda, "Entrar com usuário" fica no menu. No mockup, o menu completo do S2 quebrou em 1280px com o Sair junto dos demais. A gaveta lateral do celular continua.
- **Login:** mesmo formato; sai o degradê; título passa a ser o nome do sistema; fundo da OM continua.
- **Dashboard (Home):** **[decidido]** cartões brancos com borda um pouco mais grossa e levemente mais escura, e fundo um pouco mais escuro para os cartões se destacarem. **[proposta]** Borda de 2px `#9e9d9d`, fundo `#e6e6e6`, sem imagem de fundo, título "No interior do quartel". O rodapé "Desenvolvido pelo 3° Sgt Ramos" continua.
- **Guarda:** modo Entrada/Saída continua grande e colorindo a tela. **[decidido]** Junto do "Leitor pronto" há um alternador entre leitor físico e câmera de QR Code. **[proposta]** Dois botões lado a lado, com ícone e texto (`FaBarcode` Leitor físico, `FaCamera` Câmera), no lugar do `Switch` do `ScannerModeToggle`, com a mesma função e começando no leitor físico. No leitor físico aparece o estado "Leitor pronto" ou "Leitor sem foco: clique na tela"; na câmera, a imagem toma esse lugar. Trocar a forma de leitura não muda o modo Entrada/Saída, e ao sair da câmera ela é desligada. Desfazer e lista recente continuam.
- **Listas, formulários, relatórios e configurações:** mesma estrutura, com tema e ícones. Filtros e colunas continuam. Impressão dos relatórios não pode piorar.
- **Emojis** usados como ícone (👥 🚗 ⚠️ 🗂️) viram ícones Font Awesome.
- **Mensagens:** os `alert(` (6 usos em 3 arquivos) viram avisos do Chakra; `confirm(` mantém a confirmação.

### Cadastros (aprovado em 2026-11-30, com mockup)

- Visitante, Agendamento, Veículo, Militar e Permissionário usam o mesmo layout (`FormLayout.jsx`): seções em cartão, campos em 12 colunas, coluna lateral (foto ou orientação) à direita a partir de 1280px e embaixo em telas menores. No celular as ações ficam fixas embaixo.
- Campos obrigatórios com `*` visual; a validação no envio não muda. Cancelar volta à tela anterior.
- Não autorizados: fechado por padrão, em pop-up, só no Registro de Visitantes. CPF digitado que esteja na lista mostra um aviso; o registro não é bloqueado (o backend só confere a lista na leitura do QR).

### 6. Celular

**[decidido]** O layout é responsivo para dispositivos móveis. Regras **[proposta]**:

- Até 800px: menu na gaveta lateral, como hoje. Até 767px: uma coluna, botões de ação com largura total.
- Área de toque mínima de 44px em botões, menus e campos. Campos com texto de 16px, para o iPhone não dar zoom.
- Abaixo de 768px, cada linha das tabelas de listagem vira um cartão com o nome da coluna ao lado do valor, sem rolagem lateral. Vale só na tela, não na impressão.
- O relatório de impressão (`ReportTable`) mantém a rolagem dentro da própria tabela.
- Na Guarda, Entrada/Saída, o alternador e o resultado cabem em 375px. Câmera no celular exige HTTPS.

### 7. Configuração por OM

Saem `APP_PRIMARY_COLOR` e `APP_SECONDARY_COLOR` de: `.env.example`, `docker/compose.yaml`, `docs/deploy.md`, `branding/README.md`, `frontend/docker/40-app-config.sh`, `frontend/public/config.js`, `frontend/src/config/branding.ts` e do texto da tela de Configurações. O padrão de título deixa de ser o de uma OM específica: "Controle de Acesso". **[proposta]**

## Ordem de entrega

1. Tema, fonte e ícones centrais.
2. Cabeçalho e Login.
3. Guarda e Dashboard.
4. Listas e formulários.
5. Relatórios, usuários e configurações.
6. Remoção das cores do `.env` e documentação.

Cada etapa deixa o app funcionando.

## Como saber que deu certo

- Build e testes existentes passam.
- Com a internet bloqueada, nenhuma requisição sai da rede e fonte e ícones aparecem.
- As telas de cada perfil (S2, Guarda, SFPC, Scmt) conferidas em 375px e 1280px, sem rolagem lateral da página.
- Nenhuma cor de marca fixa fora do tema.
- Com `APP_PRIMARY_COLOR` no `.env`, o app sobe e continua azul.
- Todo botão só com ícone tem nome acessível.

## A cargo de quem implementa

Nomes e organização dos arquivos de tema e ícones, remoção gradual do `styled-components` (6 arquivos) e retirada do `react-toastify` (nenhum uso encontrado).
