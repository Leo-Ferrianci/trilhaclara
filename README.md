# TrilhaClara

![Figma](https://img.shields.io/badge/Figma-Protótipo-F24E1E?style=flat-square&logo=figma&logoColor=white)
![UX/UI](https://img.shields.io/badge/UX%2FUI-Design-4338CA?style=flat-square)
![Acessibilidade](https://img.shields.io/badge/Acessibilidade-WCAG%20AA-176647?style=flat-square)
![Instituição](https://img.shields.io/badge/UniFECAF%20%2F%20Rocketseat-IA%20%26%20Automação-0F172A?style=flat-square)

## Visão Geral

**TrilhaClara** — Plataforma Educacional de Micro-trilhas com IA.

Projeto de **UX/UI e Prototipagem no Figma**, desenvolvido na **Graduação Tecnológica em Inteligência Artificial e Automação Digital** (UniFECAF / Rocketseat).

**Autor:** Leonardo Souza Ferrianci

---

## Links do Protótipo no Figma

| Tipo | Link |
|------|------|
| **Arquivo completo** (telas, componentes e Design System) | [COLE_AQUI_O_LINK_DO_ARQUIVO_FIGMA](COLE_AQUI_O_LINK_DO_ARQUIVO_FIGMA) |
| **Protótipo navegável** (Present) | [COLE_AQUI_O_LINK_DO_PROTOTIPO_FIGMA](COLE_AQUI_O_LINK_DO_PROTOTIPO_FIGMA) |

> Substitua os placeholders pelos links reais do arquivo e do modo Present no Figma antes da entrega final.

---

## Objetivo do Produto e Problema Resolvido

Plataformas de estudo para concursos e certificações frequentemente sofrem com **sobrecarga cognitiva**: menus complexos, excesso de texto e fluxos longos. Isso gera baixa adesão e abandono nas primeiras interações — o usuário abre o app, se perde e desiste.

O **TrilhaClara** resolve esse problema dividindo o estudo em **micro-blocos guiados de 5 a 15 minutos**, com apoio sob demanda de IA. A proposta é clara:

- Uma ação principal por tela
- Progresso visível e imediato
- Explicações da IA só quando o aluno precisa
- Onboarding curto, sem fricção

Assim, o foco volta para o hábito diário de estudar — não para navegar pela interface.

---

## Fluxo Principal (Jornada do Usuário)

O protótipo cobre a jornada completa do primeiro contato até o fechamento da sessão. As telas usam **interações (hotspots)** e **variáveis de estado** no Figma para simular cadastro, respostas do diagnóstico, avanço de progresso e abertura do apoio de IA.

### 01 · Boas-vindas e cadastro

Primeiro contato com o produto. Cadastro enxuto com apenas **3 campos**, reduzindo atrito e acelerando o início da jornada.

![01 · Boas-vindas e cadastro](docs/telas/01-boas-vindas-cadastro.png)

*Figura 1 — Tela de boas-vindas e cadastro simplificado.*

### 02 · Diagnóstico rápido

Duas perguntas objetivas para calibrar o nível e a preferência de estudo. O diagnóstico alimenta a personalização da trilha sem exigir formulários longos.

![02 · Diagnóstico rápido](docs/telas/02-diagnostico-rapido.png)

*Figura 2 — Diagnóstico rápido com seletores de preferência.*

### 03 · Trilha do dia

Visão do plano diário em micro-blocos. O aluno vê o que estudar agora, o progresso acumulado e a próxima ação recomendada.

![03 · Trilha do dia](docs/telas/03-trilha-do-dia.png)

*Figura 3 — Trilha do dia com micro-blocos e indicador de progresso.*

### 04 · Sessão de estudo (com explicação de IA)

Conteúdo focado na sessão ativa. O apoio de IA aparece sob demanda — explicação, dica ou reforço — sem competir com o material principal.

![04 · Sessão de estudo](docs/telas/04-sessao-estudo.png)

*Figura 4 — Sessão de estudo com estado de apoio de IA.*

### 05 · Resumo da sessão

Fechamento da jornada: reforço do que foi concluído, feedback de progresso (ex.: **+10%**, passos finalizados) e incentivo para a próxima micro-trilha.

![05 · Resumo da sessão](docs/telas/05-resumo-sessao.png)

*Figura 5 — Resumo da sessão com feedback de progresso.*

**Sequência resumida:**  
`01 Boas-vindas e cadastro` → `02 Diagnóstico rápido` → `03 Trilha do dia` → `04 Sessão de estudo` → `05 Resumo da sessão`

---

## Decisões de Design (UX, UI e Acessibilidade)

### UX

- **Onboarding com baixo atrito:** apenas 3 campos no cadastro e 2 perguntas no diagnóstico
- **Uma ação principal por tela:** CTA claro, sem competição visual
- **Feedback imediato de progresso:** indicadores como +10% e passos concluídos para reforçar motivação e senso de avanço

### UI e Design System Básico

Referência visual consolidada no frame **00 · Design System**:

![00 · Design System](docs/telas/00-design-system.png)

*Figura 6 — Design System básico do TrilhaClara.*

| Token / Elemento | Decisão |
|------------------|---------|
| Tema | Claro e limpo, adequado à leitura prolongada |
| Cor primária | Índigo `#4338CA` — ações principais |
| Cor de progresso / conclusão | Verde `#176647` |
| Tipografia | Inter, com hierarquia clara de títulos, corpo e metadados |
| Componentes | Botões primários/secundários, cards de conteúdo e progresso, estados de apoio de IA e seletores de preferência |

### Acessibilidade (WCAG AA)

- **Contraste adequado** entre texto e fundo; textos secundários em `#475569` sobre superfícies claras
- **Botões amplos** com boa área de toque, pensados para viewport mobile **390×844**
- **Linguagem direta e inclusiva**, evitando jargão desnecessário e instruções ambíguas

---

## Estrutura do Repositório

```text
trilhaclara/
├── README.md
└── docs/
    └── telas/
        ├── 00-design-system.png
        ├── 01-boas-vindas-cadastro.png
        ├── 02-diagnostico-rapido.png
        ├── 03-trilha-do-dia.png
        ├── 04-sessao-estudo.png
        └── 05-resumo-sessao.png
```

---

## Tecnologias e Ferramentas

- **Figma** — design de telas, componentes, Design System e protótipo interativo
- **Git / GitHub** — versionamento e entrega acadêmica do material

---

## Autor

**Leonardo Souza Ferrianci**  
Graduação Tecnológica em Inteligência Artificial e Automação Digital — UniFECAF / Rocketseat

---

## Licença

Material acadêmico desenvolvido para fins educacionais.
