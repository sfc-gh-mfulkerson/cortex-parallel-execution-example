# Cortex Parallel Execution Example (Snowflake)

This project contains a single notebook that demonstrates an end-to-end AI summarization workflow entirely inside Snowflake: it generates synthetic healthcare call center transcripts, stores/queries them with Snowpark, summarizes at scale via Snowflake Cortex (GPT-4.1), and visualizes results with Streamlit. It shows batching, SQL partitioning, and asynchronous parallel execution patterns suitable for high-volume text analytics—without moving data out of Snowflake.

## Contents
- `cortex-parallel-execution-example.ipynb`: The complete notebook.

## Prerequisites
- A Snowflake account with access to Snowflake Cortex models (e.g., `openai-gpt-4.1`).
- Snowpark for Python and Streamlit available in your Snowflake environment (Snowflake Notebooks or Snowsight Streamlit).

## How to Run (Recommended: Snowflake Notebooks)
1. Upload `cortex-parallel-execution-example.ipynb` to Snowflake Notebooks.
2. Ensure the worksheet/role has permissions to call Snowflake Cortex models.
3. Run cells top-to-bottom. The notebook will:
   - Create a synthetic transcripts table
   - Generate summaries with Cortex
   - Display metrics and interactive views
   - Demonstrate batch/partition/async execution patterns

## Alternative: Run as Streamlit in Snowflake
- Copy the cell contents into a Snowsight Streamlit app (or a Python script) if you prefer an app view. The code uses `get_active_session()` to work within Snowflake-managed sessions.

## Notes
- The examples use healthcare payer call scenarios for realism; adapt the pattern to your own transcripts (claims notes, tickets, sales calls, etc.).
- For local execution outside Snowflake, you would need to initialize a Snowpark `Session` explicitly and configure credentials; the notebook is optimized for Snowflake-hosted execution.


