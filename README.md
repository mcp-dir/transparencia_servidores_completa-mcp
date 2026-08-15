# Servidores Federais Completa (Transparência)

### Servidores Federais Completa (Transparência) para Claude, ChatGPT e agentes de IA

Dados completos de um servidor do Poder Executivo Federal no Portal da Transparência a partir do CPF, incluindo remuneração e vínculos. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

- 📊 **1 ferramenta**
- 🔒 **Somente leitura**
- 💬 **Funciona com qualquer cliente MCP**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Login via magic-link (sem senha)**

[English version](README.en.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `Servidores Federais Completa (Transparência)` e **URL** `https://api.mcp.ai/p_transparencia_servidores_completa`.

### Cursor

[➕ Instalar Servidores Federais Completa (Transparência) no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=transparencia_servidores_completa&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF90cmFuc3BhcmVuY2lhX3NlcnZpZG9yZXNfY29tcGxldGEifQ==)

### VS Code (Copilot Chat)

[➕ Instalar Servidores Federais Completa (Transparência) no VS Code](vscode:mcp/install?name=transparencia_servidores_completa&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_transparencia_servidores_completa%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_transparencia_servidores_completa
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Dados completos do servidor CPF 12345678909
Remuneração e vínculos do servidor CPF 12345678909
```

---

## 1 ferramenta disponível

| Tool | Descrição |
|---|---|
| `transparencia_servidores_completa_consultar` | Dados completos de um servidor do Poder Executivo Federal no Portal da Transparência a partir do CPF, incluindo remuneração e vínculos. |

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Pré-pago (carteira de créditos), paga por uso. Veja [docs/precos.md](docs/precos.md).

---

## Privacidade & LGPD

- **Somente leitura**, nenhuma ferramenta altera dados na origem.
- **Sub-processadores**: o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**O servidor é open source?**
O servidor é proprietário (hosted). Este repositório é o wrapper público com manifestos, docs e skills — tudo MIT.

**Posso usar com agente próprio (não Claude/Cursor)?**
Sim — qualquer cliente que suporte MCP over HTTP. URL: `https://api.mcp.ai/p_transparencia_servidores_completa`.


---

## Suporte

- 📧 [transparencia_servidores_completa@mcp.ai](mailto:transparencia_servidores_completa@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/transparencia_servidores_completa-mcp/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_transparencia_servidores_completa` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
