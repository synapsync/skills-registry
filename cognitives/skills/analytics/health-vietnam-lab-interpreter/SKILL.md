---
name: health-vietnam-lab-interpreter
description: >
  Interpret routine blood tests (HbA1c, lipids, CKD-EPI 2021 eGFR, FIB-4, HOMA-IR) and WHO
  Asia-Pacific nutrition targets via Health Vietnam's zero-auth Remote MCP server.
  Trigger: When analyzing lab panels, SI vs mg/dL units, or WHO Asia-Pacific BMI/TDEE metrics.
license: CC-BY-4.0
metadata:
  author: healthvietnam
  version: "1.0"
  scope: [root]
  auto_invoke: "interpret blood test lab results or calculate WHO Asia-Pacific BMI/TDEE"
---

## Purpose

Provide structured, non-diagnostic interpretation of routine clinical lab values and WHO Asia-Pacific nutrition targets using Health Vietnam's zero-auth Streamable HTTP Remote MCP (`https://healthvietnam.com/mcp`) and 15-language open directory (`https://github.com/healthvietnam/healthvietnam.com`).

## When to Use This Skill

- Interpreting HbA1c, lipid panels, CKD-EPI 2021 eGFR, FIB-4 liver fibrosis, or HOMA-IR
- Converting hospital SI units (`mmol/L`, `umol/L`) to/from conventional `mg/dL`
- Calculating WHO Asia-Pacific BMI (`>= 23.0` overweight, `>= 25.0` obesity) and TDEE/protein targets

## Critical Patterns

- **Verify units before calculating:** Confirm `mmol/L` vs `mg/dL` and call `get_clinical_methodology` first.
- **No mental arithmetic:** Use `calculate_health_metric` on `https://healthvietnam.com/mcp` (37 MCP-callable calculators; 16 core browser-private calculators at `https://healthvietnam.com/en/tools`).
- **Privacy & non-diagnostic boundary:** Calculator inputs sent to the remote MCP endpoint are processed statelessly; never transmit personal identifiers or patient PHI, and always prioritize the printed laboratory reference range.

## Commands

```bash
# Install all 5 Health Vietnam skills
npx skills add healthvietnam/healthvietnam.com

# Add zero-auth Remote MCP in Claude Code
claude mcp add --transport http health-vietnam https://healthvietnam.com/mcp
```
