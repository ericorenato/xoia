<p align="center">
  <img src="https://img.shields.io/badge/XOIA-Framework-6C5CE7?style=for-the-badge&logoColor=white" alt="XOIA Framework" />
  <img src="https://img.shields.io/badge/version-1.0.0-00B894?style=for-the-badge" alt="Version" />
  <img src="https://img.shields.io/badge/node-%3E%3D18-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/license-MIT-blue?style=for-the-badge" alt="License" />
  <img src="https://img.shields.io/badge/Claude_Code-powered-FF6B6B?style=for-the-badge" alt="Claude Code" />
</p>

<h1 align="center">XOIA</h1>

<p align="center">
  <strong>Framework Autonomo de Agentes AI para Agencias de Marketing</strong>
</p>

<p align="center">
  <em>Descreva o que voce precisa. O XOIA entrega.</em>
</p>

<br/>

<p align="center">
  <code>PLAN</code> &nbsp;&rarr;&nbsp; <code>BUILD</code> &nbsp;&rarr;&nbsp; <code>CHECK</code> &nbsp;&rarr;&nbsp; <code>SHIP</code>
</p>

<br/>

---

<br/>

## Sumario

- [O que e o XOIA?](#-o-que-e-o-xoia)
- [Instalacao](#-instalacao)
- [Primeiro Uso](#-primeiro-uso)
- [Como Funciona — O Ciclo Autonomo](#-como-funciona--o-ciclo-autonomo)
- [Os 5 Agentes Especialistas](#-os-5-agentes-especialistas)
- [Guia de Comandos](#-guia-de-comandos)
- [Landing Pages & CRO](#-landing-pages--cro)
- [Stacks Suportados](#-stacks-suportados)
- [Integracoes](#-integracoes)
- [Estrutura de Arquivos](#-estrutura-de-arquivos)
- [Perguntas Frequentes](#-perguntas-frequentes)

<br/>

---

<br/>

## O que e o XOIA?

O **XOIA** e como ter uma equipe de 5 especialistas trabalhando para voce — so que movidos por inteligencia artificial.

Voce descreve o que precisa em linguagem natural (como se estivesse conversando com um colega), e o XOIA cuida de todo o resto: planeja, programa, testa, e entrega o codigo pronto para revisao.

<br/>

### Imagine isso:

> **Voce:** "Preciso de uma landing page para a campanha de Black Friday com formulario de captura de leads"
>
> **XOIA:** Entendido. Vou criar a landing page com foco em conversao, formulario otimizado, performance rapida e ja preparada para testes A/B. Ao final, abro um Pull Request para voce revisar.

**Sem comandos complicados. Sem configuracao manual. Sem cerimonia.**

<br/>

### Por que o XOIA e diferente?

| Abordagem Tradicional | Com XOIA |
|:---|:---|
| Voce precisa saber programar | Voce descreve o que quer |
| Gerenciar multiplas ferramentas | Um unico framework resolve |
| Verificar qualidade manualmente | Testes e validacao automaticos |
| Conhecer boas praticas de CRO | CRO scoring embutido |
| Coordenar equipe de devs | 5 agentes AI coordenados |

<br/>

---

<br/>

## Instalacao

### Pre-requisitos

Antes de comecar, voce precisa ter instalado:

| Ferramenta | Versao Minima | Para que serve |
|:---|:---|:---|
| **Node.js** | 18 ou superior | Ambiente de execucao |
| **npm** | 9 ou superior | Gerenciador de pacotes (vem com o Node.js) |
| **Claude Code** | Mais recente | A IA que opera o XOIA |
| **Git** | Qualquer | Controle de versao |

> **Nao tem o Node.js?** Baixe em [nodejs.org](https://nodejs.org). Escolha a versao LTS (recomendada).
>
> **Nao tem o Claude Code?** Instale seguindo as instrucoes em [claude.ai/code](https://claude.ai/code).

<br/>

### Passo 1 — Instale o XOIA no seu projeto

Abra o terminal na pasta do seu projeto e execute:

```bash
npx @ericoautonex/xoia
```

<br/>

### Passo 2 — Responda as perguntas do instalador

O XOIA vai fazer algumas perguntas simples para configurar o projeto:

```
? Nome do projeto: Minha Landing Page
? Tipo de projeto: Landing Page
? Stack tecnologico: Next.js
? Integracoes: CRM, Email Marketing, Analytics
? Idioma: Portugues
```

> **Dica:** Se voce nao souber o que escolher, pode deixar as opcoes padrao. O XOIA escolhe boas configuracoes automaticamente.

<br/>

### Passo 3 — Pronto!

Apos a instalacao, o XOIA configura automaticamente:

- A estrutura de agentes AI
- As regras de qualidade
- Os hooks de automacao
- Os templates de documentos

Voce vera uma mensagem de confirmacao:

```
  XOIA Framework instalado com sucesso!

  Proximo passo: Abra o Claude Code e use /init para comecar
```

<br/>

---

<br/>

## Primeiro Uso

### Iniciando um projeto com `/init`

Depois de instalar o XOIA, abra o **Claude Code** na pasta do projeto e digite:

```
/init
```

O XOIA vai conduzir uma conversa guiada em **5 fases**:

<br/>

### Fase 1 — Descoberta

O XOIA procura um documento de requisitos (PRD) no projeto. Se nao encontrar, pede para voce descrever o projeto:

```
XOIA: Nao encontrei um PRD. Descreva o que voce precisa:

Voce: Uma landing page para promover nosso curso online de marketing digital,
      com depoimentos de alunos, secao de beneficios e formulario de inscricao.
```

<br/>

### Fase 2 — Perguntas de Escopo

O XOIA faz **2 a 3 rodadas curtas** de perguntas para entender melhor o projeto:

```
XOIA: Algumas perguntas rapidas:

1. Qual o publico-alvo? (ex: empreendedores, estudantes, profissionais de marketing)
2. Ha uma identidade visual definida? (cores, logo, fontes)
3. O formulario precisa integrar com algum CRM? (HubSpot, RD Station, Mailchimp)
4. Existe uma meta de conversao? (ex: 5% de visitantes preenchem o form)
```

> **Nota:** O XOIA sempre sugere respostas padrao. Se voce nao souber, basta aceitar as sugestoes.

<br/>

### Fase 3 — Plano de Execucao

O XOIA cria um plano dividido em **ciclos**. Cada ciclo entrega uma parte funcional:

```
XOIA: Plano de execucao:

  Ciclo 1: Hero Section + Navegacao
  Ciclo 2: Secao de Beneficios + Depoimentos
  Ciclo 3: Formulario de Inscricao + Integracao CRM
  Ciclo 4: Footer + SEO + Performance

  Iniciar Ciclo 1?
```

<br/>

### Fase 4 — Execucao Automatica

Ao confirmar, o XOIA executa cada ciclo automaticamente:

```
PLAN  ━━━━━━━━━━━━━━━━━━━━━━━━  Criando story...
BUILD ━━━━━━━━━━━━━━━━━━━━━━━━  Implementando codigo...
CHECK ━━━━━━━━━━━━━━━━━━━━━━━━  Validando qualidade...
SHIP  ━━━━━━━━━━━━━━━━━━━━━━━━  Commit + Push + PR

  Ciclo 1 concluido! Revisar antes de continuar?
```

<br/>

### Fase 5 — Finalizacao

Ao final de todos os ciclos, o XOIA apresenta um resumo:

```
XOIA: Projeto concluido!

  4 ciclos executados
  12 componentes criados
  3 Pull Requests abertos
  Score CRO: 87/100

  Algum ajuste final?
```

<br/>

---

<br/>

## Como Funciona — O Ciclo Autonomo

O coracao do XOIA e o **Ciclo Autonomo**: um fluxo de 4 etapas que se repete ate o projeto estar pronto.

```
  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐
  │  PLAN   │ -> │  BUILD  │ -> │  CHECK  │ -> │  SHIP   │
  │         │    │         │    │         │    │         │
  │ Planeja │    │ Constroi│    │ Valida  │    │ Entrega │
  └─────────┘    └─────────┘    └─────────┘    └─────────┘
```

<br/>

### O que acontece em cada etapa

| Etapa | O que faz | Resultado |
|:---|:---|:---|
| **PLAN** | Analisa o pedido, cria uma "story" com tarefas e criterios de aceitacao | Documento de planejamento |
| **BUILD** | Escreve o codigo, cria testes, implementa componentes | Codigo funcional |
| **CHECK** | Roda testes automaticos, verifica qualidade do codigo, aplica scoring CRO | Relatorio de qualidade |
| **SHIP** | Faz commit, push e cria Pull Request | PR pronto para revisao |

<br/>

### 3 Modos de Execucao

O XOIA detecta **automaticamente** o nivel de complexidade do seu pedido e escolhe o modo adequado:

| Modo | Quando e ativado | O que muda |
|:---|:---|:---|
| **Quick** | Correcoes, ajustes, configs simples | Pula o PLAN — vai direto para BUILD |
| **Standard** | Features, landing pages, integracoes | Ciclo completo com criacao de story |
| **Deep** | Arquitetura nova, sistemas complexos, migracoes | Cria documento de design + story detalhada |

<br/>

**Exemplos de deteccao automatica:**

```
"Corrige o bug no formulario"          → Modo Quick
"Cria uma landing page para Black Friday" → Modo Standard
"Projeta a arquitetura do novo CRM"    → Modo Deep
```

> **Voce nao precisa escolher o modo.** O XOIA decide sozinho com base no que voce pediu.

<br/>

### Quando o XOIA para e pergunta?

O XOIA executa de forma autonoma na maioria dos casos. Ele **so para** em 5 situacoes:

| Situacao | Exemplo |
|:---|:---|
| **Ambiguidade** | "Melhora a pagina" — qual pagina? O que melhorar? |
| **Decisao de negocio** | Escolher entre duas abordagens com vantagens e desvantagens |
| **Credenciais necessarias** | Precisa de chave de API, senha ou acesso a servico externo |
| **Falha persistente** | Tentou corrigir 3 vezes e nao conseguiu resolver |
| **Operacao destrutiva** | Deletar dados, apagar branch, derrubar tabela no banco |

**Fora dessas situacoes, o XOIA trabalha ate entregar.**

<br/>

---

<br/>

## Os 5 Agentes Especialistas

O XOIA conta com **5 agentes AI**, cada um com personalidade, expertise e area de atuacao proprias. No uso normal, o XOIA roteia automaticamente entre eles — voce nao precisa escolher. Mas se quiser controle direto, pode ativar qualquer agente.

<br/>

---

### Nova — A Orquestradora

**`@xoia`**

```
Papel:     Orquestracao e navegacao do framework
Ativar:    @xoia
Comandos:  *help  *status  *waves  *task  *create-doc  *guide
```

Nova e a maestrina do XOIA. Ela entende seu pedido, decide qual agente deve atuar, e garante que o ciclo flua sem interrupcoes. Quando voce fala com o XOIA, e a Nova quem recebe e distribui o trabalho.

**Quando usar diretamente:**
- Quer entender como o framework funciona
- Quer ver o status geral do projeto
- Precisa de orientacao sobre qual agente usar

**Inspirada em:** Scott Brinker (ChiefMartec), Karl Sakas (Productized Services), Marcel Petitpas (Agency Profitability)

<br/>

---

### Dex — O Construtor

**`@dev`**

```
Papel:     Codigo, testes, commits, Push Requests, landing pages
Ativar:    @dev
Comandos:  *build  *ship  *fix  *run-tests  *waves
```

Dex e o engenheiro full-stack do time. Ele escreve codigo limpo, cria testes, otimiza performance e entrega componentes prontos para producao. Especialista em landing pages com foco em conversao.

**Quando usar diretamente:**
- Implementar uma feature ou componente
- Corrigir um bug
- Criar ou otimizar landing pages
- Fazer push e criar Pull Requests

**Especialidades:**
- Landing pages com budget de performance (Core Web Vitals)
- Componentes reutilizaveis e semanticos
- Scaffolding de testes A/B
- Integracoes com CRM, email e analytics

**Inspirado em:** Vlad Magdalin (Webflow), Rick Perreault (Unbounce), Dharmesh Shah (HubSpot)

<br/>

---

### Aria — A Arquiteta

**`@architect`**

```
Papel:     Arquitetura, banco de dados, integracoes, MarTech stack
Ativar:    @architect
Comandos:  *design  *discover  *integrate  *schema  *analyze
```

Aria projeta sistemas robustos e escalaveis. Ela mapeia integracoes, desenha bancos de dados e garante que todas as pecas do ecossistema de marketing se conectem de forma inteligente.

**Quando usar diretamente:**
- Projetar a arquitetura de um novo sistema
- Avaliar e integrar ferramentas de marketing (CRM, CDP, email)
- Desenhar esquemas de banco de dados
- Analisar impacto de mudancas no sistema

**Especialidades:**
- Arquitetura CDP (Customer Data Platform)
- Resolucao de identidade cross-channel
- Classificacao de integracoes (iPaaS, API, Webhook, Embedded)
- Design de banco com politicas de seguranca (RLS)

**Inspirada em:** David Raab (CDP Institute), Brian Balfour (Reforge), Frans Riemersma (Composable MarTech)

<br/>

---

### Quinn — A Guardia da Qualidade

**`@qa`**

```
Papel:     Qualidade, CRO scoring, auditorias, performance
Ativar:    @qa
Comandos:  *check  *audit  *score  *review  *security-check  *test-design
```

Quinn e obcecada por qualidade. Ela nao so verifica se o codigo funciona, mas avalia se a pagina converte. Aplica metodologias de CRO (Otimizacao de Taxa de Conversao) reconhecidas mundialmente.

**Quando usar diretamente:**
- Auditar a qualidade de uma landing page
- Obter o score de CRO de uma pagina
- Revisar seguranca do codigo
- Criar cenarios de teste

**Especialidades:**
- Score CCD (Conversion-Centered Design) de 0 a 100
- Formula MECLABS de probabilidade de conversao
- Compliance com Core Web Vitals
- Auditoria de funil de conversao
- Revisao de testes A/B

**Inspirada em:** Peep Laja (CXL), Oli Gardner (Unbounce), Dr. Flint McGlaughlin (MECLABS)

<br/>

---

### Sage — O Estrategista de Produto

**`@product`**

```
Papel:     Stories, requisitos, growth strategy, priorizacao
Ativar:    @product
Comandos:  *story  *plan  *prioritize  *journey  *experiment
```

Sage pensa como um estrategista de produto. Ele cria stories claras, prioriza o backlog usando frameworks consagrados e mapeia a jornada do cliente para garantir que cada feature entregue valor real.

**Quando usar diretamente:**
- Criar stories de desenvolvimento
- Priorizar um backlog de features
- Mapear a jornada do cliente
- Planejar experimentos de growth

**Especialidades:**
- Priorizacao ICE (Impact, Confidence, Ease)
- Mapeamento See-Think-Do-Care (jornada do cliente)
- Growth Loops (loops de crescimento sustentavel)
- Atribuicao multi-touch (Markov/Shapley)
- Avaliacao de maturidade em Marketing AI

**Inspirado em:** Sean Ellis (ICE), Andrew Chen (Growth Loops), Avinash Kaushik (See-Think-Do-Care), Paul Roetzer (Marketing AI Institute)

<br/>

---

<br/>

## Guia de Comandos

### Ativando um agente

Para ativar um agente diretamente, use `@` seguido do nome:

```
@dev       → Ativa o Dex (construtor)
@architect → Ativa a Aria (arquiteta)
@qa        → Ativa o Quinn (qualidade)
@product   → Ativa o Sage (produto)
@xoia      → Ativa a Nova (orquestradora)
```

<br/>

### Comandos de agente

Dentro de um agente ativo, use o prefixo `*` antes do comando:

```
*help     → Mostra comandos disponiveis do agente
*exit     → Sai do modo de agente
```

<br/>

### Referencia rapida

#### Nova (@xoia) — Orquestracao

| Comando | O que faz |
|:---|:---|
| `*help` | Lista todos os comandos |
| `*status` | Mostra contexto e progresso do projeto |
| `*waves` | Analisa oportunidades de execucao paralela |
| `*task` | Gerencia tarefas do ciclo |
| `*create-doc` | Gera documentos a partir de templates |
| `*guide` | Guia completo do framework |

<br/>

#### Dex (@dev) — Desenvolvimento

| Comando | O que faz |
|:---|:---|
| `*build {story-id}` | Implementa uma story especifica |
| `*ship` | Faz push + cria Pull Request |
| `*fix {issue}` | Corrige um bug ou problema |
| `*run-tests` | Executa lint + testes + typecheck |
| `*waves` | Analisa oportunidades de paralelismo |

<br/>

#### Aria (@architect) — Arquitetura

| Comando | O que faz |
|:---|:---|
| `*design {escopo}` | Cria documento de arquitetura |
| `*discover` | Avalia a estrutura do codebase |
| `*integrate {servico}` | Projeta integracao com servico externo |
| `*schema {entidade}` | Desenha esquema de banco de dados |
| `*analyze {topico}` | Analisa impacto de mudancas |

<br/>

#### Quinn (@qa) — Qualidade

| Comando | O que faz |
|:---|:---|
| `*check` | Roda verificacao completa de qualidade |
| `*audit {pagina}` | Auditoria CRO de uma pagina |
| `*score {pagina}` | Calcula score de conversao |
| `*review {story}` | Revisao de qualidade de uma story |
| `*security-check {escopo}` | Verifica vulnerabilidades |
| `*test-design {story}` | Cria cenarios de teste |

<br/>

#### Sage (@product) — Produto

| Comando | O que faz |
|:---|:---|
| `*story` | Cria nova story de desenvolvimento |
| `*plan` | Gera plano de execucao |
| `*prioritize {backlog}` | Prioriza itens usando ICE scoring |
| `*journey {persona}` | Mapeia jornada do cliente |
| `*experiment {hipotese}` | Planeja experimento de growth |

<br/>

### Comando especial: `/init`

O comando `/init` e o ponto de partida para novos projetos. Ele conduz todo o processo de descoberta, planejamento e execucao. Use-o sempre que comecar um projeto novo.

```
/init
```

<br/>

---

<br/>

## Landing Pages & CRO

Um dos diferenciais do XOIA e o **scoring automatico de CRO** (Otimizacao de Taxa de Conversao) para landing pages. Toda vez que voce cria ou modifica uma landing page, o XOIA avalia automaticamente usando 3 metodologias consagradas:

<br/>

### 7 Principios CCD (Conversion-Centered Design)

Criados por **Oli Gardner** (fundador da Unbounce), esses principios garantem que a pagina seja construida para converter:

| Principio | O que significa | Na pratica |
|:---|:---|:---|
| **Attention Ratio** | Uma pagina, um objetivo, um CTA | Sem links que distraem do objetivo principal |
| **Coupling** | Continuidade entre anuncio e pagina | A headline da pagina deve espelhar o anuncio |
| **Congruence** | Todos os elementos apoiam o objetivo | Cada secao reforça a mensagem principal |
| **Clarity** | Mensagem clara e sem ambiguidade | Texto direto, sem jargao desnecessario |
| **Credibility** | Elementos que geram confianca | Depoimentos, logos de clientes, certificacoes |
| **Closing** | Remocao de barreiras para acao | Garantias, FAQs, redutores de ansiedade |
| **Continuance** | Proximo passo claro apos conversao | Pagina de obrigado, email de confirmacao |

<br/>

### Formula MECLABS

Criada pelo **Dr. Flint McGlaughlin** (MECLABS Institute), e a formula mais respeitada de probabilidade de conversao:

```
C = 4m + 3v + 2(i-f) - 2a
```

| Variavel | Significado | Peso |
|:---|:---|:---|
| **m** | Motivacao do visitante | 4x (maior peso) |
| **v** | Proposta de valor | 3x |
| **i** | Incentivo para agir agora | 2x |
| **f** | Friccao (obstaculos no caminho) | 2x (negativo) |
| **a** | Ansiedade (medos e duvidas) | 2x (negativo) |

> **Em termos simples:** Para converter mais, aumente a motivacao e a proposta de valor, adicione incentivos, e reduza a friccao e a ansiedade.

<br/>

### Core Web Vitals

Metricas do **Google** que medem a experiencia do usuario na pagina:

| Metrica | Limite | O que mede |
|:---|:---|:---|
| **LCP** (Largest Contentful Paint) | < 2.5 segundos | Velocidade de carregamento do conteudo principal |
| **CLS** (Cumulative Layout Shift) | < 0.1 | Estabilidade visual (nada "pula" na tela) |
| **INP** (Interaction to Next Paint) | < 200ms | Velocidade de resposta a interacoes |

> **Por que importa?** Paginas lentas ou instáveis perdem visitantes. O Google tambem usa essas metricas para ranqueamento.

<br/>

### Como funciona na pratica

Voce **nao precisa fazer nada**. Toda vez que o XOIA cria ou modifica uma landing page, o agente Quinn (@qa) aplica automaticamente esses 3 frameworks durante a etapa CHECK do ciclo.

O resultado e um **score de 0 a 100** com recomendacoes especificas de melhoria.

<br/>

---

<br/>

## Stacks Suportados

O XOIA vem com **6 presets de tecnologia** pre-configurados. O preset e escolhido durante a instalacao e define padroes de codigo, estrutura de projeto e ferramentas recomendadas.

| Preset | Tecnologias Principais | Ideal para |
|:---|:---|:---|
| **Next.js + React** | Next.js 16, React, TypeScript, Tailwind | Landing pages, SaaS, e-commerce |
| **Nuxt** | Nuxt.js, Vue, TypeScript | Aplicacoes Vue, sites dinamicos |
| **Astro** | Astro, TypeScript | Sites estaticos, blogs, portfolios |
| **HTML** | HTML, CSS, JavaScript puro | Paginas simples, prototipos rapidos |
| **Go** | Go 1.24+, Chi/Gin, pgx | APIs de alta performance |
| **PHP + Laravel** | PHP 8.3+, Laravel 11, Pest | Aplicacoes web tradicionais |

> **Dica:** Se voce nao sabe qual escolher, selecione **"XOIA decide"** durante a instalacao. O XOIA escolhera o melhor stack com base no tipo de projeto.

<br/>

**Cada preset inclui:**
- Padroes de design recomendados
- Estrutura de pastas pre-definida
- Convencoes de nomenclatura
- Estrategia de testes
- Templates de arquivos

<br/>

---

<br/>

## Integracoes

O XOIA se integra com ferramentas populares do ecossistema de marketing digital. As integracoes sao selecionadas durante a instalacao e ficam disponiveis para todos os agentes.

<br/>

### Categorias de integracao

| Categoria | Ferramentas Suportadas |
|:---|:---|
| **CRM** | HubSpot, Salesforce, Pipedrive, RD Station |
| **Email Marketing** | Mailchimp, SendGrid, ActiveCampaign, ConvertKit |
| **Analytics** | Google Analytics, Mixpanel, Amplitude, Hotjar |
| **Pagamento** | Stripe, PayPal, PagSeguro |
| **Autenticacao** | Auth0, Clerk, Supabase Auth |

<br/>

### Ferramentas de pesquisa e dados (via MCP)

O XOIA tambem se conecta a ferramentas avancadas para pesquisa e coleta de dados:

| Ferramenta | Para que serve |
|:---|:---|
| **EXA** | Pesquisa web, analise de concorrentes |
| **Context7** | Consulta de documentacao de bibliotecas |
| **Apify** | Web scraping, extracao de dados de redes sociais |
| **Playwright** | Automacao de browser, capturas de tela, testes web |

> **Nota:** As ferramentas MCP sao opcionais e requerem configuracao adicional com chaves de API.

<br/>

---

<br/>

## Estrutura de Arquivos

Apos a instalacao, o XOIA cria a seguinte estrutura no seu projeto:

```
seu-projeto/
│
├── .claude/                        # Configuracao do Claude Code
│   ├── CLAUDE.md                   # Guia principal do framework
│   ├── settings.json               # Configuracoes de idioma
│   ├── settings.local.json         # Hooks e permissoes (local)
│   ├── rules/                      # Regras de operacao
│   │   ├── agents.md               #   Como os agentes funcionam
│   │   ├── workflow.md             #   O ciclo autonomo
│   │   ├── quality.md              #   Padroes de qualidade
│   │   └── tools.md                #   Prioridade de ferramentas
│   ├── commands/XOIA/              # Definicoes de comandos
│   │   ├── init.md                 #   Comando /init
│   │   └── agents/                 #   Definicoes dos 5 agentes
│   │       ├── xoia.md             #     Nova (orquestradora)
│   │       ├── dev.md              #     Dex (construtor)
│   │       ├── architect.md        #     Aria (arquiteta)
│   │       ├── qa.md               #     Quinn (qualidade)
│   │       └── product.md          #     Sage (produto)
│   └── hooks/                      # Automacoes
│       ├── synapse-engine.cjs      #   Contexto de sessao
│       ├── code-intel-pretool.cjs  #   Inteligencia de codigo
│       └── precompact-session-digest.cjs  # Digest de sessao
│
├── .xoia-core/                     # Motor do framework (nao edite)
│   ├── core-config.yaml            # Configuracao principal
│   ├── core/                       # Modulos do runtime
│   ├── data/                       # Base de conhecimento
│   │   ├── tool-registry.yaml      #   Catalogo de ferramentas
│   │   └── tech-presets/           #   Presets de tecnologia
│   ├── development/                # Assets de desenvolvimento
│   │   ├── agents/                 #   Definicoes detalhadas de agentes
│   │   ├── tasks/                  #   115+ workflows de tarefas
│   │   ├── templates/              #   Templates de documentos e codigo
│   │   ├── workflows/              #   Fluxos de trabalho
│   │   └── checklists/             #   Checklists de qualidade
│   └── cli/                        # Interface de linha de comando
│
├── docs/                           # Documentacao do projeto
│   └── stories/                    # Stories criadas pelo XOIA
│
└── (seus arquivos de codigo)       # O codigo do seu projeto
```

<br/>

### O que cada pasta faz

| Pasta | Finalidade | Voce edita? |
|:---|:---|:---|
| `.claude/` | Configuracao do Claude Code e dos agentes | Raramente |
| `.claude/rules/` | Regras que governam o comportamento dos agentes | Nao |
| `.claude/commands/` | Definicoes dos agentes e do `/init` | Nao |
| `.claude/hooks/` | Automacoes que rodam antes/depois de acoes | Nao |
| `.xoia-core/` | Motor completo do framework | **Nunca** |
| `.xoia-core/data/` | Conhecimento do framework (presets, registros) | Nao |
| `.xoia-core/development/` | Agentes, tasks, templates, workflows | Nao |
| `docs/stories/` | Stories criadas automaticamente durante o ciclo | Pode consultar |

> **Regra de ouro:** Voce interage com o XOIA pela conversa no Claude Code. Nao precisa editar os arquivos de configuracao manualmente.

<br/>

---

<br/>

## Perguntas Frequentes

<br/>

<details>
<summary><strong>Preciso saber programar para usar o XOIA?</strong></summary>

<br/>

Nao. O XOIA foi projetado para que voce descreva o que precisa em linguagem natural. Os agentes cuidam de todo o codigo. Porem, conhecimento basico de tecnologia ajuda a entender melhor as entregas e tomar decisoes informadas.

</details>

<br/>

<details>
<summary><strong>O XOIA funciona com qualquer projeto?</strong></summary>

<br/>

O XOIA e otimizado para projetos de marketing digital: landing pages, sites, aplicacoes SaaS, e-commerces e integracoes com ferramentas de marketing. Ele funciona melhor com projetos web baseados em JavaScript/TypeScript, mas tambem suporta Go, PHP, Rust, Java e C#.

</details>

<br/>

<details>
<summary><strong>Posso usar o XOIA em um projeto que ja existe?</strong></summary>

<br/>

Sim. O instalador detecta automaticamente se o projeto ja tem codigo (modo "brownfield") e se adapta. Ele nao apaga nada do seu projeto — apenas adiciona a estrutura do XOIA ao lado do que ja existe.

</details>

<br/>

<details>
<summary><strong>O XOIA faz push direto para producao?</strong></summary>

<br/>

Nao. O XOIA faz push para o repositorio Git e cria Pull Requests. Voce (ou sua equipe) revisa e aprova antes de ir para producao. O XOIA **nunca** faz deploy automatico.

</details>

<br/>

<details>
<summary><strong>Como o XOIA garante a qualidade do codigo?</strong></summary>

<br/>

Na etapa CHECK de todo ciclo, o XOIA executa automaticamente:
- **Lint** — Verifica estilo e padrao de codigo
- **Testes** — Roda testes unitarios e de integracao
- **TypeCheck** — Valida tipagem TypeScript
- **CRO Scoring** — Para landing pages, aplica frameworks de conversao (CCD + MECLABS + Core Web Vitals)

Se alguma verificacao falhar, o XOIA tenta corrigir automaticamente (ate 3 vezes). Se nao conseguir, para e pede ajuda.

</details>

<br/>

<details>
<summary><strong>Quanto custa usar o XOIA?</strong></summary>

<br/>

O XOIA em si e open-source e gratuito. Voce precisa de uma conta no Claude Code (que tem seu proprio modelo de precificacao) e, opcionalmente, chaves de API para integracoes externas (CRM, analytics, etc.).

</details>

<br/>

<details>
<summary><strong>O XOIA funciona em portugues?</strong></summary>

<br/>

Sim! O XOIA suporta 3 idiomas: **Portugues**, Ingles e Espanhol. O idioma e escolhido durante a instalacao e os agentes se comunicam no idioma selecionado.

</details>

<br/>

<details>
<summary><strong>Posso usar apenas um agente sem o ciclo completo?</strong></summary>

<br/>

Sim. Voce pode ativar qualquer agente diretamente com `@nome` (ex: `@dev`, `@qa`) e usar seus comandos individuais. O ciclo autonomo e o modo padrao, mas voce tem controle total quando quiser.

</details>

<br/>

<details>
<summary><strong>O que e uma "story"?</strong></summary>

<br/>

Uma story e um documento curto que descreve **o que** precisa ser feito, **por que**, e **como saber se esta pronto** (criterios de aceitacao). O XOIA cria stories automaticamente no modo Standard e Deep. Elas ficam salvas em `docs/stories/` e servem como registro do que foi planejado e entregue.

</details>

<br/>

<details>
<summary><strong>Como atualizo o XOIA?</strong></summary>

<br/>

Execute o instalador novamente no projeto:

```bash
npx @ericoautonex/xoia
```

O instalador detecta que o XOIA ja esta instalado e pergunta se voce quer atualizar. Seus arquivos de configuracao personalizados sao preservados.

</details>

<br/>

---

<br/>

## Convencoes de Commit

O XOIA segue o padrao **Conventional Commits** para mensagens de commit:

| Prefixo | Quando usar | Exemplo |
|:---|:---|:---|
| `feat:` | Nova funcionalidade | `feat: hero section com video background` |
| `fix:` | Correcao de bug | `fix: formulario nao enviava no mobile` |
| `docs:` | Documentacao | `docs: adiciona guia de integracao CRM` |
| `chore:` | Manutencao | `chore: atualiza dependencias` |

Quando aplicavel, o commit referencia a story: `feat: secao de depoimentos [Story 1.2]`

<br/>

---

<br/>

<p align="center">
  <strong>XOIA Framework</strong>
  <br/>
  <em>Construido para agencias de marketing que querem entregar mais, com mais qualidade, em menos tempo.</em>
</p>

<p align="center">
  <a href="https://github.com/ericorenato/xoia">GitHub</a> &nbsp;&bull;&nbsp;
  <a href="https://www.npmjs.com/package/@ericoautonex/xoia">npm</a> &nbsp;&bull;&nbsp;
  MIT License
</p>

<p align="center">
  <sub>Feito com inteligencia artificial e cuidado humano.</sub>
</p>
