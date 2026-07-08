# 🍽️ Structured Meal & Grocery Planner — CrewAI + Claude

A five-agent AI system built with **CrewAI** and **Anthropic's Claude Opus 4.8** that turns a single meal request ("Chicken Stir Fry, 4 people, $25") into a complete plan: researched recipe, store-section-organized shopping list, budget analysis, leftover-management ideas, and a compiled report — all with **Pydantic-validated structured outputs**.

## 🧠 Architecture

Five specialized agents run sequentially, each feeding context to the next:

| Agent | Role | Tools | Output |
|---|---|---|---|
| **Meal Planner** | Researches recipes matching budget, servings, skill level, dietary needs | Serper web search | `MealPlan` (Pydantic) → `meals.json` |
| **Shopping Organizer** | Groups ingredients by store section with quantities & prices | — | `GroceryShoppingPlan` (Pydantic) → `shopping_list.json` |
| **Budget Advisor** | Verifies costs, suggests money-saving swaps | Serper web search | `shopping_guide.md` |
| **Leftover Manager** | Waste-reduction ideas (defined in YAML via `@CrewBase`) | — | text |
| **Report Compiler** | Merges everything into one user-friendly guide | — | final report |

```
kickoff(inputs) ─▶ Meal Planner ─▶ Shopping Organizer ─▶ Budget Advisor ─▶ Leftover Manager ─▶ Report Compiler
                        └────────────── context flows forward through Task.context ──────────────┘
```

Key CrewAI concepts demonstrated: `Agent`/`Task`/`Crew`, `Process.sequential`, `output_pydantic` structured outputs, task `context` chaining, YAML-configured agents with the `@CrewBase` decorator.

## 🤖 Why Claude?

The LLM is **Claude Opus 4.8** via CrewAI's LiteLLM integration — one line selects the provider:

```python
llm = LLM(model="anthropic/claude-opus-4-8", max_tokens=4096)
```

Claude's strong instruction-following keeps five sequential agents on-script, and its reliable JSON generation pairs well with CrewAI's `output_pydantic` schema enforcement.

## 🚀 Setup

1. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

2. **Configure API keys**

   ```bash
   cp .env.example .env
   ```

   Then edit `.env`:
   - `ANTHROPIC_API_KEY` — create at [platform.claude.com](https://platform.claude.com/)
   - `SERPER_API_KEY` — free tier at [serper.dev](https://serper.dev) (powers the recipe/price web search)

3. **Run the notebook**

   ```bash
   jupyter notebook meal-grocery-planner.ipynb
   ```

   The notebook fetches its YAML agent configs (`agents.yaml`, `tasks.yaml`) and the `@CrewBase` module (`leftover.py`) at runtime.

## 📝 What I built / changed

- Refactored the pipeline from IBM watsonx Granite 3.3 to **Anthropic Claude Opus 4.8** through CrewAI's LiteLLM layer
- Removed provider-specific dependencies (`langchain-openai`, `databricks-sdk`) no longer needed with Claude
- Replaced hardcoded API keys with environment-based secret management (`python-dotenv` + `.env`)

## 🙏 Attribution

Adapted from an IBM Skills Network lab on CrewAI. The pipeline has been substantially modified and re-targeted to the Anthropic Claude API.

## 📄 License

This project's code is released under the [MIT License](LICENSE).
