# 📐 Detalhes de Arquitetura — Compara Preços Já

Este documento aprofunda as decisões técnicas adotadas para manter o **Compara Preços Já** rápido, seguro e barato de operar em uma única VPS Linux.

---

## 1. Fluxo de Ingestão de Dados (Streaming CSV ➔ SQLite FTS5)

```mermaid
sequenceDiagram
    participant Cron as Agendador (24h)
    participant Feed as Feed Oficial CSV (~220 MB)
    participant Parser as Parser Streaming RFC 4180
    participant DB as SQLite (WAL + FTS5)
    participant Jarvis as Jarvis (Telegram)

    Cron->>Feed: HTTP GET (ReadableStream)
    loop Chunks UTF-8
        Feed-->>Parser: Stream de bytes
        Parser->>Parser: Valida preço, título e categoria
        Parser->>DB: BEGIN / INSERT 1.000 itens / COMMIT
    end
    Parser->>DB: Remove itens expirados (guarda >= 100 itens)
    Parser->>DB: REBUILD índice FTS5
    Parser->>Jarvis: Notifica total importado e duração
```

### Decisões-chave:
- **Guarda de integridade:** itens antigos só são removidos se a sincronização importar um volume mínimo válido, evitando apagar o catálogo em caso de queda momentânea do feed.
- **Índice FTS5 `external content`:** aponta para `catalogo_shopee` via `content_rowid='id'`, economizando ~50% de espaço em disco.

---

## 2. Algoritmo de Busca e Relevância

1. **Consulta FTS5** com remoção de diacríticos (`unicode61 remove_diacritics 2`) buscando até **300 candidatos** ordenados por `bm25` e engajamento.
2. **Fallback `AND` ➔ `OR`:** se uma busca composta com múltiplas palavras não retorna resultados com `AND`, amplia automaticamente para `OR`.
3. **Separação de Acessórios vs. Produto Principal:** analisa o termo buscado e o título do anúncio para rebaixar peças de reposição e acessórios (ex: adaptadores, capas, suportes, estatores), evitando que itens baratos distorçam o cálculo de *Menor Preço* e *Preço Médio*.
4. **Estatísticas reais:** métricas exibidas no topo (*Menor Preço*, *Preço Médio*, *Maior Desconto*, *Ofertas Analisadas*) são calculadas sobre todos os produtos principais encontrados antes do corte visual de 48 cards.
5. **Cache em memória (TTL 5 min):** buscas repetidas respondem em `< 1 ms`.

---

## 3. Resiliência da Camada de IA

- Descoberta dinâmica de modelos disponíveis na API do Google Gemini (`ListModels`) para evitar falhas por descontinuação de modelos.
- Rotação automática entre modelos candidatos em caso de `HTTP 404`, `429` ou `503`, com janelas de cooldown por modelo.
- Cache de análises por 30 minutos para economizar cota.
- **Fallback determinístico local:** se o provedor externo estiver indisponível, o motor heurístico local entrega um resumo consistente em milissegundos.

---

## 4. Segurança, Privacidade (LGPD) e Operação

| Controle | Implementação |
|---|---|
| **Autenticação Admin** | Middleware `adminAuth` com header `x-admin-key`, comportamento *fail-closed* (`403`) em produção caso a chave não esteja definida. |
| **Rate Limiting** | Sliding window por endpoint (geral, busca, IA, criação de alertas) com leitura de IP real via `cf-connecting-ip` / `x-real-ip`. |
| **Open Redirect & XSS** | Validação estrita de protocolo `http:`/`https:` no redirecionador de ofertas e escape HTML no frontend. |
| **LGPD** | Consentimento obrigatório no modal + validação no backend, mascaramento de telefone nas respostas públicas, comando `SAIR` no WhatsApp e limpeza automática de alertas disparados após 90 dias. |
| **Backup & Monitoramento** | Backup diário automatizado do SQLite via `cron`, watchdog de RAM + alertas em tempo real via Jarvis (Telegram) e monitoramento HTTP externo via UptimeRobot. |
