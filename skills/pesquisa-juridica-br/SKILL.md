---
name: pesquisa-juridica-br
description: Pesquisa legislação federal, atos do DOU e jurisprudência oficial brasileira (STJ, TCU, STF, CNJ/BNPR, TST, TJDFT, CARF e CRPS) com citações e links oficiais verificados via TLJUS.
---

# Pesquisa Jurídica Brasileira (TLJUS)

Use esta skill para responder dúvidas jurídicas com base exclusiva em fontes oficiais brasileiras retornadas pelo servidor MCP `tljus-brasil`.

## Fluxo obrigatório

1. **Entenda a pergunta e identifique citações diretas:**
   - Se o usuário mencionou uma norma ou precedente específico (ex.: `art. 75, II da Lei 14.133/2021`, `art. 37 da CF/88`, `Súmula 473 STF`, `REsp 1.987.654`), chame primeiro `resolver_citacao`.
   - Para ler a redação exata de qualquer artigo de lei federal, código ou Constituição, chame `ler_artigo_lei` (`norma`, `artigo`).
2. **Pesquise normas e atos oficiais:**
   - Chame `pesquisar_legislacao` filtrando por `query`, `tipo` (`LEI`, `LCP`, `EMC`, `MPV`, `DEC`, `DEL`, `IN`, `PORTARIA`, `RESOLUCAO`, `ATO`) e `ano` quando aplicável.
   - Para **leis estaduais, municipais, decretos locais, regimentos, doutrina ou acervo próprio curado no Dropbox (`pgvector`)**, chame `pesquisar_acervo_conhecimento` (filtrando por `categoria`: `legislacao`, `jurisprudencia`, `doutrina`, `modelo`, `publicacao`).
3. **Pesquise jurisprudência qualificada (quando disponível na sessão):**
   - Chame `pesquisar_jurisprudencia` com filtros (`tribunal`, `tribunais`, `area`, `tipo`, `relator`, `orgao`, `resultado`, `precedente`, `de`, `ate`) para focar nas fontes certas.
   - Sempre que precisar da ementa ou do sumário completo de um item encontrado, chame `fetch` com o `id` retornado.
4. **Verifique limites do acervo antes de concluir ausência:**
   - Se não encontrar resultado para um tribunal estadual ou fonte específica, chame `descobrir_cobertura` para confirmar se o tribunal já está no acervo conectado e informe com transparência.

## Formato da resposta

- Comece com resposta objetiva à tese ou dúvida.
- Liste cada dispositivo legal e julgado com **tribunal/órgão, referência, data, ementa resumida fiel ao retorno e link oficial**.
- Se houver `alerta` de superação ou precedente qualificado (`status_precedente`), destaque claramente.
