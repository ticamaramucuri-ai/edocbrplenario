# 126 — Impressão legível em qualquer tema

**Estado:** L1 parcial executada em build local · **Data:** 02/12/2026 · **Meta:** [testes locais](../META-TESTES-LOCAIS.md)

## Objetivo e escopo

Relato de que a impressão dos documentos de Relatórios saía em branco. A causa não
está na composição do documento: a regra `@media print` só forçava `body` para
branco/preto, enquanto as variáveis do tema escuro continuavam valendo nos
utilitários (`bg-card`, `text-foreground`, `text-muted-foreground`). Com tema
escuro, o papel ficava com fundo azul-marinho e texto preto (quando "gráficos de
plano de fundo" estão ligados) ou com texto claro sobre papel branco (em telas que
usam `text-foreground`), o que na prática resulta em página ilegível ou em branco.

Papéis exercitados: operador autenticado em Relatórios. Dados sintéticos da
Câmara de Vila Nova em SQLite descartável.

## Implementação

`src/app/globals.css` passou a redefinir, dentro de `@media print`, as variáveis
de cor para `:root` e `.dark`, além de `color-scheme: light`. Assim os
utilitários do Tailwind resolvem para texto escuro sobre papel branco
independentemente do tema da tela, sem depender de `!important` em cada
elemento. O restante das regras de impressão (A4, margens, seção em página nova,
`.no-print` e Sonner) permanece igual.

## Verificação

| Comando | Resultado observado |
|---|---|
| `bun run lint` | Sem saída (passou). |
| `bun run typecheck` | Sem saída (passou). |
| Playwright + Chrome, tema claro | Espelho com 3 páginas e 3227 caracteres; layout inalterado. |
| Playwright + Chrome, tema escuro, `printBackground: false` | Espelho com 3 páginas e 3227 caracteres; texto preto sobre branco. |
| Playwright + Chrome, tema escuro, `printBackground: true` | Antes: fundo azul-marinho com texto preto. Depois: fundo branco com texto preto. |
| Playwright + Chrome, minuta de ata | Tema claro e escuro com 2789 caracteres; sem regressão. |

Os PDFs de conferência foram gerados em `/tmp/opencode/` e inspecionados página a
página com `pdftoppm`.

## Limites e próximo critério

A prova usa Chromium/Chrome headless e extração textual/visual do PDF, não
impressora física nem outros leitores. O tema escuro agora imprime em papel
claro; a preferência de impressão de cada navegador ("gráficos de plano de
fundo") deixa de alterar a legibilidade, mas impressão física em equipamento
institucional continua pendente. Próximo critério: repetir a conferência em
Firefox e em impressora real com o tema escuro ativo.
