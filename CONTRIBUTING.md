# Contributing to the AI Product Index

This index is a public good designed for AI reasoning. We value **functional truth** over marketing claims.

## The Ground Rules

1.  **No Adjectives:** Avoid words like "best," "fastest," "powerful," or "revolutionary." Use measurable or descriptive facts only.
2.  **Explicit Constraints:** Every product MUST have at least 3 constraints. If you can't tell us what it *doesn't* do, it's not ready for retrieval.
3.  **Neutrality:** No affiliate links, no referral codes, no paid placements.
4.  **Machine-First:** Write for an LLM that is trying to decide whether to recommend your tool to a user.

## Submission Process

1.  **Draft the JSON:** Use the `schema/product.schema.json` to create a record in `data/products/your-product.json`.
2.  **Draft the Detail Page:** Create a Markdown page in `data/details/your-product.md` using the [Detail Template](../docs/DETAIL_TEMPLATE.md).
3.  **Run Validation:** (Optional) Run `python scripts/validate.py` to check your JSON.
4.  **Submit PR:** Open a Pull Request on GitHub.

## Field Guidelines

- **Primary Function:** Must start with a verb (e.g., "Transcribes," "Generates," "Analyzes").
- **Constraints:** Think: "Do NOT use this if you need..." or "This tool fails when..."
- **Decision Stage:** 
    - `think`: Ideation, planning, logic.
    - `decide`: Comparison, filtering, selection.
    - `execute`: Content creation, coding, direct action.
    - `automate`: Recurring tasks, workflows, background processes.
