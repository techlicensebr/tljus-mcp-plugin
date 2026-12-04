# TLJUS · Direito Brasileiro (Plugin para Antigravity)

Plugin oficial de pesquisa jurídica brasileira e operação de carteira jurídica do **TLJUS** (TechLicense) via servidor MCP remoto (`https://api.tljus.techlicense.com.br/mcp`).

## O que este plugin entrega

- **Leitura artigo por artigo oficial (`ler_artigo_lei`):** extrai o texto compilado vigente da Câmara dos Deputados (via Senado/LexML) para CF/88, códigos (CPC, CC, CLT, CTN, CDC, CP), LGPD, Lei 14.133/2021, LC 123/2006 e leis federais.
- **Legislação e Diário Oficial:** Senado Federal (Dados Abertos histórico e atual), DOU (INLABS) e seleção editorial do Planalto.
- **Acervo curado e busca semântica (`pesquisar_acervo_conhecimento`):** busca híbrida (`pgvector` + palavras-chave) no Dropbox conectado ao TLJUS (leis estaduais/municipais, decretos locais, regimentos, súmulas e doutrina).
- **Jurisprudência oficial em 8 fontes (contas com escritório):** STJ (Dados Abertos), TCU (Dados Abertos), STF, CNJ/BNPR, TST, TJDFT, CARF e CRPS.
- **Resolvedor anti-alucinação (`resolver_citacao`):** valida citações brasileiras (`art. 75, II da Lei 14.133/2021`, `art. 37 da CF/88`, `art. 927 do CPC`, `Súmula 473 STF`, `REsp...`, número CNJ) retornando registro, artigo compilado e URL oficial.
- **Modo Pesquisa Pública Gratuita:** contas sem escritório autorizado podem conectar com `jurisprudence.read` e consultar legislação federal, artigos compilados, DOU e acervo global curado (25 consultas/dia).
- **Operação de escritório (opcional via escopo `tljus.operacao`):** consulta casos, processos CNJ, prazos, tarefas e cria tarefas internas com idempotência.

## Ferramentas MCP incluídas

### Pesquisa Pública (`jurisprudence.read`)
- `pesquisar_legislacao` — busca em normas federais (Senado Dados Abertos) e atos do DOU (INLABS)
- `ler_artigo_lei` — extrai texto compilado vigente artigo por artigo na Câmara dos Deputados
- `resolver_citacao` — resolução de citações normativas (com artigo) e jurisprudenciais brasileiras
- `pesquisar_acervo_conhecimento` — busca híbrida (`pgvector` + texto) no acervo curado Dropbox (global e, no modo escritório, pasta privada)
- `descobrir_cobertura` — transparência de fontes, modo da conta (`escritorio` / `pesquisa_publica`), escopos ativos e cota diária
- `search`, `fetch` e `pesquisar_jurisprudencia` — disponíveis em contas vinculadas a um escritório no TLJUS (8 fontes oficiais + filtros)

### Operação do Escritório (`tljus.operacao`)
- `listar_casos`, `listar_processos`, `listar_prazos`, `listar_tarefas`, `criar_tarefa`

## Skills incluídas

- `/pesquisa-juridica-br` — pesquisa integrada de legislação, DOU e jurisprudência
- `/auditar-citacoes` — conferência de citações em minutas, pareceres e recursos
- `/licitacoes-tcu` — Lei 14.133/2021, LC 123/2006, DOU e acórdãos do TCU
- `/operar-tljus` — consulta à carteira jurídica e gestão de tarefas do escritório
- `/descobrir-acervo` — diagnóstico de cobertura de tribunais e cota diária

## Instalação local no Antigravity

Copie ou aponte esta pasta (`plugins/tljus-antigravity`) para o diretório de plugins do Antigravity ou instale pela CLI:

```bash
agy plugin install ./plugins/tljus-antigravity
```

Na primeira chamada, conclua o fluxo OAuth (PKCE `S256` em loopback local) escolhendo o seu espaço de trabalho no TLJUS.

## Privacidade, proveniência e limites

- Consultas e registros de clientes não são usados para treinamento de modelos de IA.
- Todos os resultados públicos mantêm a referência e a URL da fonte oficial de origem.
- Ferramentas de pesquisa pública nunca expõem documentos privados internos (`DOCUMENTOS_TLJUS`).
- O TLJUS apoia fluxos jurídicos e **não substitui revisão por profissional habilitado**.
