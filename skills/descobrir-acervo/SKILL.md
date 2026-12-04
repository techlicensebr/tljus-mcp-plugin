---
name: descobrir-acervo
description: Verifica quais tribunais, fontes de legislação, ferramentas MCP e cota diária estão disponíveis na conexão atual do TLJUS antes de iniciar pesquisas amplas.
---

# Descobrir Acervo e Cota (TLJUS)

Use esta skill quando o usuário perguntar o que o TLJUS cobre hoje, quantas consultas ainda restam na cota diária ou por que determinado tribunal ainda não apareceu numa busca.

## Passos

1. Chame `descobrir_cobertura` (sem argumentos).
2. Apresente de forma direta:
   - **Modo da conta (`modoConta`):** `escritorio` (acervo completo) ou `pesquisa_publica` (modo gratuito com legislação, leitura de artigos e DOU).
   - **Fontes de jurisprudência disponíveis** (`STJ`, `TCU`, `STF`, `CNJ/BNPR`, `TST`, `TJDFT`, `CARF`, `CRPS`, no modo `escritorio`).
   - **Fontes de legislação e diários** (`Câmara Texto Compilado`, `Senado Dados Abertos`, `DOU INLABS`, `Planalto`, `Base de Conhecimento Dropbox + pgvector`).
   - **Escopos e ferramentas ativas na sessão** (`ferramentas`).
   - **Resumo da cota diária** (`usadas`, `limite`, `restantes` e `dataBrasilia`), quando disponível.
   - **Limitações atuais** listadas pela própria ferramenta, sem ocultar lacunas.
