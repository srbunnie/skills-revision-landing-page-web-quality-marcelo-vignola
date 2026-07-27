# Skills para Revisão de Landing Pages

Pacote consolidado de skills para analisar landing pages sob quatro perspectivas: usabilidade, conversão, qualidade visual e qualidade técnica da experiência web.

O conjunto foi organizado para apoiar revisões de páginas comerciais, institucionais, páginas de produto, campanhas e páginas orientadas à geração de leads ou vendas.

## Sumário

- [Objetivo](#objetivo)
- [Skills incluídas](#skills-incluídas)
- [Ordem recomendada de revisão](#ordem-recomendada-de-revisão)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Como usar](#como-usar)
- [Escopo e limitações](#escopo-e-limitações)

## Objetivo

Fornecer uma base reutilizável para revisar uma landing page sem limitar a análise à aparência. A revisão deve conectar:

- clareza da proposta de valor;
- hierarquia e qualidade visual;
- facilidade de uso e leitura;
- conversão, confiança e redução de objeções;
- responsividade e experiência mobile;
- acessibilidade;
- boas práticas de implementação web.

## Skills incluídas

### `ux-heuristics`

Avalia usabilidade com base nas heurísticas de Nielsen, princípios de Krug, reconhecimento, consistência, prevenção de erros, orientação e carga cognitiva. Também oferece severidade para priorizar problemas.

### `cro-methodology`

Analisa a capacidade da página de converter: proposta, funil, prova, objeções, fricções, chamadas para ação e hipóteses de experimentos.

### `refactoring-ui`

Revisa a qualidade visual: hierarquia, espaçamento, tipografia, contraste, cores, profundidade, imagens, alinhamento e composição.

### `web-design-guidelines`

Verifica a interface contra diretrizes gerais de interfaces web, incluindo padrões de interação e aspectos de acessibilidade.

### `responsive-design`

Avalia e orienta layouts adaptáveis, comportamento mobile-first, breakpoints, grid, container queries, tipografia fluida e diferentes tamanhos de tela.

### `accessibility`

Orienta auditorias baseadas em WCAG 2.2, incluindo semântica, contraste, navegação por teclado, foco, formulários e suporte a tecnologias assistivas.

### `web-quality-audit`

Abrange qualidade técnica geral: performance, acessibilidade, SEO e boas práticas, preferencialmente com validação por Lighthouse ou ferramentas equivalentes.

### `design-critique`

Faz uma revisão crítica e adversarial, procurando lacunas, inconsistências, decisões frágeis e problemas que podem passar despercebidos em uma avaliação superficial.

## Ordem recomendada de revisão

1. `ux-heuristics` — verificar clareza, orientação e facilidade de uso.
2. `cro-methodology` — avaliar conversão, confiança, objeções e CTA.
3. `refactoring-ui` — revisar hierarquia visual, espaçamento e acabamento.
4. `web-design-guidelines` — conferir padrões de interface e boas práticas.
5. `responsive-design` — revisar desktop, tablet e mobile.
6. `accessibility` — validar acessibilidade e inclusão.
7. `web-quality-audit` — medir performance, SEO e qualidade técnica.
8. `design-critique` — consolidar uma segunda opinião crítica e priorizar correções.

## Estrutura do repositório

Cada pasta contém a definição principal da skill e, quando aplicável, referências ou scripts auxiliares.

```text
skills-landing-page-review/
├── accessibility/
├── cro-methodology/
├── design-critique/
├── refactoring-ui/
├── responsive-design/
├── ux-heuristics/
├── web-design-guidelines/
├── web-quality-audit/
└── README.md
```

## Como usar

Leia o `SKILL.md` da pasta correspondente antes de iniciar a etapa da revisão. Para uma auditoria completa, combine as skills na ordem recomendada e registre cada achado com:

- problema observado;
- evidência ou trecho da página;
- impacto no usuário ou na conversão;
- severidade/prioridade;
- correção recomendada;
- critério de validação.

Uma revisão visual pode começar com screenshot ou Figma. Uma revisão técnica exige acesso ao código, URL publicada ou relatório de ferramentas como Lighthouse.

## Escopo e limitações

Este pacote oferece critérios e métodos de análise. Ele não substitui dados reais de analytics, testes com usuários, pesquisa qualitativa, experimentos A/B ou validação com o público-alvo.

As recomendações devem ser adaptadas ao objetivo da página, à oferta, ao público, ao canal de tráfego, à identidade da marca e às restrições técnicas do projeto.
