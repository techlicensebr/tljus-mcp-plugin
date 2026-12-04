---
name: auditar-citacoes
description: Audita citações de leis, decretos, instruções normativas, súmulas, temas repetitivos e acórdãos em peças jurídicas, pareceres ou recursos usando o TLJUS.
---

# Auditar Citações Jurídicas (TLJUS)

Use esta skill quando o usuário enviar uma minuta, petição, recurso administrativo, edital ou parecer e pedir verificação de citações legais e jurisprudenciais.

## Procedimento

1. Extraia todas as citações normativas e jurisprudenciais presentes no texto (leis, decretos, INs, súmulas, temas, acórdãos e números CNJ).
2. Para **cada** citação, execute `resolver_citacao` com o texto exato citado.
3. Quando o texto citar um artigo específico de lei ou código (ex.: `art. 75 da Lei 14.133/2021`, `art. 927 do CPC`, `art. 37 da CF/88`), confira também via `ler_artigo_lei` se o caput, incisos ou parágrafos conferem com a redação oficial vigente.
4. Para leis estaduais, municipais, regimentos ou normas não federais citadas no texto, consulte `pesquisar_acervo_conhecimento` (`categoria: "legislacao"`) para validar no acervo curado do TLJUS (Dropbox/`pgvector`).
5. Quando `resolver_citacao` retornar jurisprudência candidata, chame `fetch` no `id` relevante para conferir o teor da ementa, tribunal, data e eventual `alerta` de superação/cancelamento.

## Relatório de auditoria

Apresente uma tabela com as colunas:
- **Citação no texto**
- **Status**: `Confirmada` | `Divergente / Alerta` | `Não localizada no acervo`
- **Fonte e Referência Oficial** (com `urlOficial`)
- **Observação prática** (ex.: superação, diferença de ano/número, ou necessidade de conferência manual fora da cobertura atual).
