# ScholarDirect-MCP

**English** | [Türkçe](README.tr.md)

ScholarDirect-MCP is an open-source [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) server for verified academic literature search, deterministic APA 7th citation generation, empirical data retrieval, and local statistical modeling. It runs on your own machine without uploading unpublished manuscripts or research datasets to third-party cloud platforms.

It connects MCP-compatible clients (Antigravity, Claude Desktop, Cursor, [ALP Terminal](https://github.com/netizen4-bit2/alpai), or local Ollama agents) to OpenAlex, Crossref, DergiPark, TR Dizin, World Bank API, and Yahoo Finance, and saves datasets, Python analysis scripts, 300-DPI figures, and formatted Word (`.docx`) manuscripts locally under `Desktop/Academic_Research_Workspace/`.

---

## Features

- **Verified literature search:** Queries peer-reviewed articles from OpenAlex, Crossref, DergiPark, and TR Dizin, filtering out retracted papers and broken DOIs.
- **Deterministic APA 7th citations:** Generates formatted in-text citations and reference lists directly from verified metadata instead of relying on LLM memory.
- **Bibliometric gap and journal mapping:** Summarizes publication trends, research gaps, and target journals across SSCI, SCI-E, Scopus, and TR Dizin.
- **Empirical data retrieval:** Fetches macro and financial datasets from World Bank API and Yahoo Finance directly to local storage.
- **Local quantitative and qualitative modeling:** Runs real statistical models locally in Python (`statsmodels`, `lifelines`, `scikit-learn`, OLS, panel regression, AHP-TOPSIS) and returns compact summary tables to keep LLM context small.
- **Manuscript and figure export:** Exports formatted Word (`.docx`) drafts, 300-DPI charts, and clean spreadsheets into `Desktop/Academic_Research_Workspace/<Project>_<Date>/`.

---

## Tools

| Tool | Purpose |
| :--- | :--- |
| `search_verified_literature` | Searches OpenAlex, Crossref, DergiPark, and TR Dizin for peer-reviewed papers with DOI and retraction checks. |
| `evaluate_paper_fit` | Scores retrieved papers against a research question, methodology, and journal tier criteria. |
| `bibliometric_gap_and_journal_report` | Generates a bibliometric overview, literature gap summary, and target journal shortlist. |
| `generate_deterministic_apa7` | Formats verified DOIs and metadata into strict APA 7th edition reference entries and in-text citations. |
| `fetch_empirical_dataset` | Pulls structured empirical datasets from World Bank API or Yahoo Finance into local CSV/Excel files. |
| `run_quantitative_or_qualitative_model` | Executes local statistical, econometric, or MCDM (AHP-TOPSIS) models in Python and exports tables and charts. |
| `export_academic_manuscript` | Compiles structured sections, tables, figures, and APA-7 references into a Word (`.docx`) document. |

---

## Quick start

ScholarDirect-MCP requires Python 3.10+ and Git.

```bash
git clone https://github.com/netizen4-bit2/scholardirect-mcp.git
cd scholardirect-mcp
pip install -r requirements.txt
```

### Configure in an MCP client

Add the server to your MCP client configuration (`mcp_config.json`, `claude_desktop_config.json`, or Cursor MCP settings):

```json
{
  "mcpServers": {
    "scholardirect": {
      "command": "python",
      "args": [
        "/path/to/scholardirect-mcp/scholar_direct.py"
      ]
    }
  }
}
```

On Windows, use forward slashes (`C:/path/to/scholardirect-mcp/scholar_direct.py`) or escaped backslashes (`\\`).

### Use with ALP Terminal

If you use [ALP Terminal](https://github.com/netizen4-bit2/alpai), paste `https://github.com/netizen4-bit2/scholardirect-mcp` into **Settings > Active MCP Servers** to install and register all 7 tools automatically.

---

## Project structure

```text
scholardirect-mcp/
├── scholar_direct.py        # FastMCP server exposing the 7 academic research tools
├── .agent/                  # Bundled academic research rules and skill definitions
├── requirements.txt         # Python dependencies (fastmcp, statsmodels, scikit-learn, python-docx, etc.)
├── README.md
└── README.tr.md
```

---

## Academic integrity and privacy

All data fetching, statistical computation, and document exports run locally on your machine; unpublished drafts and proprietary datasets remain on your local disk. Researchers remain responsible for verifying all citations, empirical assumptions, and institutional authorship policies before submission.

---

## License and support

Licensed under the [MIT License](LICENSE).

- Source: [github.com/netizen4-bit2/scholardirect-mcp](https://github.com/netizen4-bit2/scholardirect-mcp)
- Companion desktop client: [ALP Terminal](https://netizen4-bit2.github.io/alpai/)
- Support open development: [Open Collective](https://opencollective.com/alpai) · [Patreon](https://www.patreon.com/netizen4_bit)
- Custom research workflows: [LinkedIn](https://www.linkedin.com/in/nihatkasim)
