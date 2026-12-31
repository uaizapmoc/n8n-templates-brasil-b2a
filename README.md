# 🚀 Templates Gratuitos de n8n para Brasil & B2A (Prontos para Copiar e Colar)

Workflows `.json` **100% nativos do n8n** (sem community nodes frágeis, com Sticky Notes passo a passo) para qualificação B2B, leitura de PDFs/boletos, monitoramento de licitações PNCP e prospecção local SDR.

> 🔗 **Baixar ou Copiar em 1 Clique (Ctrl+V direto no canvas do n8n):** https://b2a.uaidigital.com/templates-n8n  
> 🧪 **Testar Enriquecimento CNPJ + DNS/MX/SPF/DMARC/SSL Grátis no Navegador:** https://b2a.uaidigital.com/enriquecer-cnpj  
> 📊 **Testar Nota de Visibilidade do Seu Site em IA (Grátis, 0–100):** https://seo.uaidigital.com/diagnostico

---

## 📦 Os 5 Templates Inclusos

| # | Workflow `.json` | O que automatiza | Ferramenta B2A / MCP |
| :-: | :--- | :--- | :--- |
| **1** | [`templates/1-qualificador-leads-cnpj-b2b.json`](templates/1-qualificador-leads-cnpj-b2b.json) | Consulta CNPJ/QSA (base Receita 73,3M), valida MX/SPF/DMARC/SSL (DNS passivo), extrai WhatsApp/redes do site e gera **Confidence Score 0–100** em 1 nó | `data_enrich_br` (3 créd.) |
| **2** | [`templates/2-leitor-boletos-pdf-whatsapp.json`](templates/2-leitor-boletos-pdf-whatsapp.json) | Extrai texto limpo, CNPJs, valores R$, datas e e-mails de PDFs públicos (boletos, contratos, editais) **sem gastar tokens de LLM** | `extract_document_pdf` (2 créd.) |
| **3** | [`templates/3-radar-diario-licitacoes-pncp.json`](templates/3-radar-diario-licitacoes-pncp.json) | Monitoramento automático diário às 8h de editais abertos no **PNCP (Lei 14.133/21)** com link oficial para o portal | `pncp_licitacoes_search` (2 créd.) |
| **4** | [`templates/4-prospector-local-sdr-auditoria.json`](templates/4-prospector-local-sdr-auditoria.json) | Descobre empresas locais por cidade/nicho e audita automaticamente o **Score B2A (0–100)** de cada site para abordagens personalizadas | `search_local_businesses` + `b2a_readiness_audit` |
| **5** | [`templates/5-radar-semanal-inpi-rpi-leads.json`](templates/5-radar-semanal-inpi-rpi-leads.json) | Monitora toda terça-feira às 9h processos **sem procurador na RPI do INPI** (`IPAS423/024/136/161`) com prazo de 60 dias correndo | `inpi_rpi_leads` (3 créd.) |

---

## ⚡ Como Usar em 30 Segundos

1. Abra o arquivo `.json` desejado acima (ou copie direto em https://b2a.uaidigital.com/templates-n8n).
2. No canvas do seu **n8n**, cole com `Ctrl+V` (ou use *Import from File*).
3. Gere uma **API Key gratuita com 25 créditos (sem cartão)** em https://b2a.uaidigital.com/#chave-gratis e cole no header `X-API-Key` do nó **HTTP Request**.

---

## 📚 Guias Técnicos (PT-BR / EN / ES)
- [Como Enriquecer CNPJ + Validar MX, SPF, DMARC e SSL no n8n em 1 Nó](https://b2a.uaidigital.com/guias/enriquecer-cnpj-validar-mx-spf-dmarc-n8n-em-1-no)
- [Enrich Brazil CNPJ + Validate MX, SPF, DMARC & SSL in n8n (English)](https://b2a.uaidigital.com/en/guides/enrich-brazil-cnpj-validate-mx-spf-dmarc-n8n-one-node)
- [Agente SDR Autônomo com Claude + n8n + MCP](https://b2a.uaidigital.com/guias/agente-sdr-autonomo-claude-n8n-empresas-locais-cnpj-mcp)
- [Consultar Anterioridade de Marca no INPI Grátis](https://b2a.uaidigital.com/consultar-marca-inpi)
- [Guia: Consultar Marca no INPI + Monitorar RPI via API/MCP e n8n](https://b2a.uaidigital.com/guias/consultar-marca-inpi-monitorar-rpi-api-mcp-n8n)
- [Hub Oficial MCP & REST (14 Ferramentas B2A)](https://b2a.uaidigital.com)

## 📄 Licença
MIT — Livre para uso comercial, agências e clientes finais.
