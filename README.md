# -Data-Modelling-Studio-planning-
Enterprise-grade ERD, ontology, taxonomy, and business glossary in a single offline HTML file. No installation.
[![License](https://img.shields.io/badge/license-Proprietary-red.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-alpha-orange.svg)](https://github.com/yourusername/data-modelling-studio)
[![Version](https://img.shields.io/badge/version-v14--alpha-blue.svg)](https://github.com/yourusername/data-modelling-studio)
[![PRs](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## ⚠️ Alpha Release — Important Notes

This is an **alpha release** intended for:
- Solo data architects building personal/portfolio models
- Small teams (<10 people) evaluating the tool for internal use
- Early adopters willing to provide feedback

**What "alpha" means for you:**
- ✅ Core features are stable (ERD, glossary, ontology, DDL import)
- ⚠️ Some edge cases may cause rendering issues (complex nested DDL)
- ⚠️ Schema diff tool works for entity comparison, field-level diff is basic
- ❌ No automated test suite yet (manual testing only)
- 📮 Breaking changes possible before v1.0

**When to use v14-alpha:** When you need a free, offline data modelling tool and can tolerate occasional rough edges.

**When to wait for v1.0:** If you need guaranteed stability for a production compliance audit this quarter.

---

## 🎯 What It Does

**Data Modelling Studio** is a complete, single-file HTML application that replaces expensive desktop tools like Erwin, PowerDesigner, or Ellie.ai. It runs entirely in your browser — no installation, no server, no subscription.

| Capability | Status | Notes |
|------------|--------|-------|
| ERD with crow's foot notation | ✅ Stable | 6 cardinalities, colour-coded entity types |
| Business glossary | ✅ Stable | Status workflow, steward assignment, image support |
| DDL reverse engineering | ✅ Stable | Teradata, SQL Server, Oracle, Snowflake, SQLite, ANSI |
| Ontology graph (OWL/SKOS) | ✅ Stable | Force/ring/grid/radial layouts |
| Taxonomy hierarchy | ✅ Stable | Drag-to-reorder, CSV export |
| Impact analysis | ✅ Stable | Upstream/downstream dependency trees |
| Snapshot versioning | ✅ Stable | Named saves, diff comparison |
| Schema diff | ⚠️ Alpha | Entity-level diff only |
| Data dictionary HTML | ✅ Stable | Auditor-ready standalone report |
| Share via URL (LZ compressed) | ✅ Stable | No server required |
| Export formats | ✅ Stable | JSON, SQL, Mermaid, Markdown, CSV, OWL, SKOS, Turtle, JSON-LD |

---



---

## 🚀 Quick Start

### Option 1: Use Online (No Installation)
1. Download `data-modelling-studio-v14.html`
2. Double-click to open in any modern browser (Chrome, Firefox, Safari, Edge)
3. Start modelling immediately

### Option 2: Host Locally
```bash
# Clone the repo
git clone https://github.com/yourusername/data-modelling-studio.git
cd data-modelling-studio

# Serve with any static server
python3 -m http.server 8080
# or
npx serve .
