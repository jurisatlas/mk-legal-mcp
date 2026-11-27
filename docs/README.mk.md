[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | **Македонски** | [Shqip](README.sq.md)

# Официјално правно истражување за вашиот AI асистент — Северна Македонија (`mk-legal-mcp`)

Овој бесплатен Model Context Protocol (MCP) сервер во режим на читање го поврзува вашиот AI асистент (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) со Службен весник на РСМ (`slvesnik.com.mk`) и националниот портал за судски одлуки (`sud.mk`) за **Северна Македонија** (основни судови, 4 апелациони судови, Управен суд, Врховен суд и Уставен суд).

**Бесплатно и Open Source (MIT) · Само читање од официјални портали · Без API клучеви · Не ги допира личните датотеки · Деинсталација со 1 клик**

---

## Едноставна инсталација (Без програмирање, без ZIP)

> [!TIP]
> **Инсталатор во 1 датотека (Не е потребен ZIP):** Преземете ја само датотеката подолу и двокликнете — автоматски ги презема сите потребни датотеки од GitHub во позадина и го отвора графичкиот прозорец. Целосниот ZIP (`<> Code` → `Download ZIP`) останува достапен како опција.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/mk-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/mk-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Користите повеќе држави? Користете го **[Обединетиот инсталатер (jurisatlas/cli)](https://github.com/jurisatlas/cli)** или **[обединетиот сервер (jurisatlas-mcp)](https://github.com/jurisatlas/jurisatlas-mcp)**.

1. **Преземете 1 датотека:** Кликнете на Windows (`.bat`) или macOS (`.command`) линкот погоре (или опционално целосниот ZIP).
2. **Двоклик за стартување:** Стартувачот автоматски ги презема најновите датотеки од GitHub во позадина и го отвора инсталаторот.
3. **Поврзување на AI апликациите:** Проверете ги автоматски откриените AI програми (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), кликнете **Install to Selected AI Clients** и рестартирајте ја AI апликацијата.

**Забелешка за ChatGPT Desktop / Web и Claude Web:** Овие апликации користат далечински HTTPS MCP URL (`--transport streamable-http`, видете подолу).

### Поврзување преку MCP линк или JSON

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `mk-legal-mcp` via `https://github.com/jurisatlas/mk-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `mk-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Гледате Windows SmartScreen или macOS Gatekeeper предупредување? (Нормално и безбедно)</b></summary>

- **Windows (SmartScreen):** Кликнете **More info** → **Run anyway**.
- **macOS (Gatekeeper / Sequoia):** Отворете **System Settings → Privacy & Security** и кликнете **Open Anyway**.

</details>

**Безбедност и деинсталација со 1 клик:** Работи исклучиво во режим на читање на јавни официјални регистри и не ги допира личните датотеки. За бришење отворете го инсталаторот и кликнете **Uninstall / Remove**.

---

## Пробајте веднаш: 3 примери на прашања

1. > Провери го цитатот `Рев1.бр.123/2023 or Службен весник на РСМ бр. 20/24` во официјалните регистри за Северна Македонија и сумирај го правниот став.
2. > Истражи важечки закони и судска пракса за Северна Македонија за конкретно правно прашање со официјални линкови.
3. > Прикажи ја тристепената судска хиерархија за Северна Македонија и пронајди понови одлуки на апелационите судови.

---

## Судска хиерархија и официјални извори

| Судски степен | Опфатени судови |
|:---|:---|
| **Првостепени (Основни) судови** | Osnovni sudovi (27 Basic Courts including Osnoven građanski sud Skopje & Osnoven krivičen sud Skopje) |
| **Апелациони и Управни судови** | 4 Apelacioni sudovi (Skopje, Bitola, Gostivar, Štip), Upravni sud & Viš upraven sud |
| **Врховен и Уставен суд** | Vrhoven sud na Republika Severna Makedonija (vsrm.mk) & Ustaven sud na RSM (ustavensud.mk) |

- **Služben vesnik na RSM (slvesnik.com.mk) & Akademika / Pravda Legislation:** [https://www.slvesnik.com.mk](https://www.slvesnik.com.mk) (`slvesnik.com.mk`, `pravo.org.mk`, `akademika.com.mk`, `pravda.gov.mk`)
- **Nacionalen portal na sudski odluki - Sud.mk (All Basic, Appellate, Administrative & Supreme Courts):** [http://www.sud.mk](http://www.sud.mk) (`sud.mk`, `vsrm.mk`, `ustavensud.mk`, `akademika.com.mk`)

---

<details>
<summary><b>Техничка референца за програмери (6 MCP алатки, 3 промптови, uvx, рачен JSON и Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in North Macedonia. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for North Macedonia, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Appellate & Administrative Courts (Апелациони судови), `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for North Macedonia. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every North Macedonia citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/mk-legal-mcp/archive/refs/heads/main.zip mk-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/mk-legal-mcp/archive/refs/heads/main.zip mk-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "mk-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/mk-legal-mcp/archive/refs/heads/main.zip",
        "mk-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

**VS Code (`Code/User/mcp.json` — uses `"servers"` + `"type": "stdio"`):**

```json
{
  "servers": {
    "mk-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/mk-legal-mcp/archive/refs/heads/main.zip",
        "mk-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

</details>

---

> **Не е правен совет:** JurisAtlas е алатка за истражување. Секогаш проверувајте ги текстовите во Службен весник. Само `VERIFIED_OFFICIAL_RECORD` потекнува од официјален API; `UNCONFIRMED_WEB_MATCH` бара рачна проверка. ([MIT License](../LICENSE))
