# ⚡ Compara Preços Já — Case Study & Arquitetura

[![Site no Ar](https://img.shields.io/badge/Produção-comparaprecosja.com.br-10b981?style=for-the-badge&logo=googlechrome&logoColor=white)](https://comparaprecosja.com.br)
[![Node.js](https://img.shields.io/badge/Node.js-22_LTS-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![SQLite FTS5](https://img.shields.io/badge/SQLite-FTS5_%2B_WAL-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/fts5.html)
[![Cloudflare](https://img.shields.io/badge/Cloudflare-DNS_%2B_SSL-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://www.cloudflare.com/)
[![LGPD](https://img.shields.io/badge/Conformidade-LGPD_%2B_CDC-2563eb?style=for-the-badge)](https://comparaprecosja.com.br/privacidade)

> **Plataforma web em produção para comparação de ofertas reais (+109.000 produtos indexados), monitoramento de preços via WhatsApp, painel executivo PWA mobile e observabilidade 24/7 via Telegram.**
>
> 🔗 **Acesse em produção:** [https://comparaprecosja.com.br](https://comparaprecosja.com.br)

---

## 📸 Visão Geral em Produção

### Página Inicial e Catálogo Oficial (+109 mil ofertas)
![Página Inicial — Compara Preços Já](./docs/home.jpg)

### Busca Real Ordenada por Menor Preço + Atalhos Multiloja
![Busca em Produção — Compara Preços Já](./docs/busca-parafusadeira.jpg)

---

## 🎯 O Problema e a Solução

Comprar online hoje exige abrir várias abas, lidar com anúncios irrelevantes (como acessórios baratos poluindo buscas de menor preço) e acompanhar oscilações diárias de valor.

O **Compara Preços Já** foi projetado e colocado em produção do zero para resolver isso com foco em **velocidade, baixo custo de infraestrutura e transparência com o consumidor**:

- **Busca instantânea em catálogo oficial:** +109.000 produtos reais sincronizados diariamente e indexados com busca full-text (**SQLite FTS5**).
- **Ranqueamento inteligente:** separa automaticamente produtos principais de acessórios/peças de reposição (ex: ao buscar *"parafusadeira"*, prioriza parafusadeiras reais sobre adaptadores e bolsas) e calcula *Menor Preço*, *Preço Médio* e *Maior Desconto* sobre até 300 ofertas relevantes.
- **Comparação entre grandes varejistas:** resultados oficiais da **Shopee** combinados com atalhos diretos rastreados para **Mercado Livre**, **Amazon** e **Magalu**.
- **Análise automatizada de ofertas:** resumo de custo-benefício com **Google Gemini** e fallback heurístico local (garante 100% de disponibilidade mesmo quando a API externa sofre instabilidade).
- **Alertas de preço no WhatsApp:** monitoramento recorrente com consentimento explícito (LGPD), comando `SAIR` para exclusão imediata e limpeza automática após 90 dias.
- **Painel Administrativo Mobile (PWA):** dashboard instalável na tela inicial do celular (`/admin`) protegido por autenticação, com métricas de cliques por loja, ranking de produtos e status do servidor.
- **Observabilidade 24/7 ("Jarvis"):** bot dedicado no Telegram que monitora memória RAM da VPS, notifica cliques/alertas em tempo real, envia relatório diário às 20h e responde comandos (`/status`, `/hoje`, `/top`, `/sync`).

---

## 🏗️ Arquitetura em Produção

```mermaid
flowchart LR
    U[Usuário Desktop / Mobile] -->|HTTPS| CF[Cloudflare DNS + SSL + Bot Protection]
    CF --> NG[Nginx Reverse Proxy]
    NG --> APP[Node.js 22 + Express · PM2]

    APP --> DB[(SQLite · WAL + FTS5\n+109k produtos)]
    APP --> FEED[Streaming CSV Importer\nSync diário 24h]
    APP --> AI[Google Gemini API\n+ Fallback Heurístico]
    APP --> BOT[Jarvis · Telegram Bot\nObservabilidade 24/7]
    APP --> ZAP[WhatsApp Bot · Baileys\nAlertas & Comando SAIR]

    APP -->|Redirecionamento 302\ncom rastreio| LOJAS[Shopee · Mercado Livre\nAmazon · Magalu]
```

📄 Quer ver os detalhes de modelagem, streaming e segurança? Leia [ARCHITECTURE.md](./ARCHITECTURE.md).

---

## ⚡ Principais Desafios de Engenharia Resolvidos

### 1. Ingestão de ~200 MB de CSV sem estourar a RAM da VPS
Os feeds oficiais de produtos somam ~220 MB em CSV com descrições multilinhas. Carregar tudo em memória derrubaria uma VPS enxuta.
- **Solução:** Parser CSV RFC 4180 **em streaming** (`ReadableStream` + `TextDecoder`) com inserção em **transações em lote** (1.000 registros por `COMMIT`) e reconstrução única do índice `FTS5` ao final.
- **Resultado:** +109.600 produtos importados mantendo o processo Node.js em **~46 MB de RAM**.

### 2. Busca Full-Text instantânea sem Elasticsearch
- **Solução:** Uso do módulo nativo `node:sqlite` (Node.js 22) em modo `WAL` combinado com tabela virtual **FTS5** (`external content` + `unicode61 remove_diacritics 2`) para buscas rápidas com acentuação e prefixos, sem duplicar texto em disco e sem custo mensal de servidor de busca externo.

### 3. Segurança, Zero Dependências Desnecessárias e Conformidade Legal
- **Rate Limiter próprio** (sliding window em memória) utilizando IP real entregue pelo Cloudflare/Nginx (`cf-connecting-ip` / `x-real-ip`), evitando falsificação de cabeçalho `X-Forwarded-For`.
- **Fail-closed no Painel Admin:** rotas administrativas (`/api/admin/*`, métricas e notificações) bloqueiam acesso por padrão em produção caso `ADMIN_API_KEY` não esteja configurada.
- **Proteções web:** validação estrita de protocolo contra *Open Redirect*, sanitização XSS no frontend, CORS restritivo por domínio e mascaramento de telefones em APIs públicas.
- **Conformidade (LGPD, CDC e CONAR):** páginas dedicadas (`/privacidade`, `/termos`, `/afiliados`), consentimento explícito no cadastro de alertas, comando `SAIR`, retenção máxima de 90 dias e transparência total sobre atualização de preços e links de afiliado.

---

## 🛠️ Stack Tecnológica

| Camada | Tecnologias |
|---|---|
| **Backend** | Node.js 22 (ESM), Express, `node:sqlite` (SQLite + FTS5 + WAL) |
| **Frontend** | HTML5, Tailwind CSS, JavaScript Vanilla (ES6+), PWA (`manifest.json`) |
| **IA & Automação** | Google Gemini API (descoberta automática de modelo + cache + fallback), Telegram Bot API, Baileys (WhatsApp) |
| **Infraestrutura** | VPS Linux (Ubuntu 24.04), Nginx, PM2, Cloudflare (DNS/SSL), Cron Backup diário do SQLite, UptimeRobot |
| **SEO** | `sitemap.xml`, `robots.txt`, Open Graph, Twitter Cards, Google Search Console |

---

## 📌 Nota sobre este Repositório

Este é um repositório público de **Case Study / Showcase** criado para apresentar a arquitetura, decisões técnicas e resultados do projeto em produção. O código-fonte comercial e as credenciais de ambiente permanecem em repositório privado por motivos de segurança e propriedade intelectual.

---

## 👤 Autor

**Bruno Ectory**
- 🌐 Projeto ao vivo: [comparaprecosja.com.br](https://comparaprecosja.com.br)
- 💼 GitHub: [@brunoectory](https://github.com/brunoectory)
- 📧 Contato: brunoectoryy@gmail.com
