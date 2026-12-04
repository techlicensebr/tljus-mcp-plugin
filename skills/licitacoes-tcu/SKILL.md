---
name: licitacoes-tcu
description: Pesquisa especializada em licitações e contratos administrativos combinando Lei 14.133/2021, LC 123/2006, atos normativos do DOU (INLABS) e jurisprudência do TCU e STJ via TLJUS.
---

# Licitações, Contratos & TCU (TLJUS)

Use esta skill para dúvidas sobre licitações públicas, pregão eletrônico, habilitação, inexequibilidade, sanções, reequilíbrio econômico-financeiro, dispensa/inexigibilidade e fiscalização de contas.

## Roteiro de pesquisa

1. **Base legal:**
   - Resolva a norma principal com `resolver_citacao` e consulte a redação exata do artigo aplicável com `ler_artigo_lei` (ex.: `Lei 14.133/2021` art. `75`, `LC 123/2006` art. `44`). Busque instruções normativas ou portarias recentes no DOU usando `pesquisar_legislacao` (`tipo: "IN"` ou termo específico como `SEGES` / `pesquisa de preços`), e regulamentos estaduais/municipais de licitação com `pesquisar_acervo_conhecimento` (`categoria: "legislacao"`).
2. **Entendimento do TCU:**
   - Execute `pesquisar_jurisprudencia` com `tribunal: "TCU"` (e `area: "ADMINISTRATIVO"`) para localizar acórdãos recentes e sumários oficiais.
   - Abra os acórdãos principais com `fetch` para extrair a razão de decidir com fidelidade.
3. **Complemento judicial (STJ / STF):**
   - Quando a matéria envolver judicialização (ex.: mandado de segurança, improbidade, suspensão de licitação), execute também `pesquisar_jurisprudencia` com `tribunais: ["STJ", "STF"]`.

## Entrega

- Separe claramente: **1) Fundamento Legal e Regulamentar (Lei + DOU)**, **2) Jurisprudência do TCU** e **3) Jurisprudência Judicial (STJ/STF)**, sempre com links oficiais e sem inventar súmulas ou acórdãos.
