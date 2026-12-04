---
name: operar-tljus
description: Consulta casos, processos CNJ, prazos e tarefas da carteira jurídica conectada no TLJUS e registra tarefas internas com idempotência e respeito à Trava HITL.
---

# Operar Escritório no TLJUS

Use esta skill para trabalhar sobre a carteira jurídica do escritório autorizado via escopo OAuth `tljus.operacao`.

## Regras de operação

1. **Verifique o escopo ativo:** se `listar_casos` / `listar_processos` não estiverem disponíveis na sessão, chame `descobrir_cobertura` e peça ao operador para reconectar o OAuth selecionando também a permissão operacional (`tljus.operacao`) no escritório desejado.
2. **Consultas de leitura (sem confirmação prévia):**
   - `listar_casos` (por título, código ou área jurídica)
   - `listar_processos` (por `cnj` ou `casoId`)
   - `listar_prazos` (filtros ISO 8601 com fuso horário; mostre datas sempre no fuso de Brasília e informe `calculation_status`: sugerido, manual, confirmado ou em disputa)
   - `listar_tarefas` (`minhas`, `casoId`, `status`)
   - Paginação: use `proximoInicio` retornado quando houver mais registros.
3. **Escrita controlada (`criar_tarefa`):**
   - Só chame `criar_tarefa` quando o operador pedir explicitamente a criação da tarefa.
   - Confirme o vínculo de `casoId` se houver ambiguidade.
   - Gere um UUID v4 novo para `chave` e reutilize a **mesma** `chave` apenas em retentativa da mesma operação.
4. **Trava HITL:** nunca execute nem simule envio de comunicações externas, publicações, alterações de agenda externa, exclusões, assinaturas, protocolos ou movimentações financeiras sem confirmação explícita.
