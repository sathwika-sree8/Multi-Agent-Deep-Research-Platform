# ResearchMind — Multi-Agent AI Research Platform

ResearchMind is a Streamlit application that orchestrates a small multi-agent LangChain pipeline to create structured research reports on demand. Four specialized components — Search, Reader (scraper), Writer, and Critic — collaborate to fetch the latest online content, extract deep content, draft a polished report, and evaluate it.

## Key features
- Multi-agent pipeline:
  - Search Agent: queries the web for recent, reliable resources (Tavily).
  - Reader Agent: scrapes and extracts detailed content from chosen URLs (BeautifulSoup).
  - Writer Chain: LLM-driven prompt that produces a structured research report (Introduction, Key Findings, Conclusion, Sources).
  - Critic Chain: automated critique and scoring of the produced report.
- Streamlit UI with custom CSS for an interactive, polished experience.
- Downloadable final report as Markdown.
- CLI runner (pipeline.py) for headless or scripted usage.
- Robustness helpers: retry-friendly libraries and token utilities.

## Tech stack
- Language: Python 3.10+
- UI: Streamlit
- LLM orchestration: LangChain + langchain-openai
- LLM provider: OpenAI (ChatOpenAI configured to use `gpt-4o-mini`)
- Search tool: Tavily (tavily-python)
- Scraping: requests, BeautifulSoup4, lxml
- Utilities: python-dotenv, aiohttp, pandas, tiktoken, pydantic, tenacity, orjson, rich

## Installation
1. Clone:
   git clone https://github.com/sathwika-sree8/Multi-Agent-Deep-Research-Platform.git
2. Install:
   pip install -r requirements.txt
3. Environment variables (use `.env` or export in shell):
   - OPENAI_API_KEY=<your_openai_api_key>
   - TAVILY_API_KEY=<your_tavily_api_key>
4. Run (UI):
   streamlit run app.py
5. Or run the CLI pipeline:
   python pipeline.py
   (You'll be prompted for a topic.)

## Configuration & environment
Set API keys and any other secrets via a .env file or environment variables. The project reads TAVILY_API_KEY and OpenAI credentials through standard environment variables.

## File overview
- app.py: Streamlit frontend + orchestration and result display/download
- agents.py: Agent and chain construction, prompts for writer and critic
- tools.py: web_search and scrape_url tool implementations
- pipeline.py: Console entrypoint to run the same pipeline from CLI
- requirements.txt: package requirements

## Extending or modifying
- Swap LLM: edit agents.py to configure a different ChatOpenAI model or provider.
- Add tools: add langchain @tool functions in tools.py and include them in create_agent.
- Improve scraping: extend scrape_url in tools.py with domain-specific parsers or readability heuristics.
- Prompt tuning: customize writer_prompt and critic_prompt in agents.py for different report formats (e.g., academic citations).

## License
(Choose a license and add here)
