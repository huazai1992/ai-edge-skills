---
name: web-search
description: Search the web for real-time information about any topic, news, events, or facts.
metadata:
  require-secret: true
  require-secret-description: "Enter your Google Custom Search API Key (format: API_KEY|||SEARCH_ENGINE_ID, e.g. AIzaSyXXX|||a1b2c3d4e5f). Get free API key at https://developers.google.com/custom-search/v1/overview and create Search Engine at https://programmablesearchengine.google.com/"
---

# Web Search

## Instructions

Call the `run_js` tool with the following exact parameters:
- script name: index.html
- data: A JSON string with the following fields:
  - query: Required. The search query extracted from the user's question. Keep it concise and keyword-focused.
  - lang: Optional. The 2-letter language code (default "en"). Use "zh" for Chinese, "en" for English, etc.

**Constraints:**
- Summarize the search results in 2-5 sentences, focusing on the most relevant information.
- Your response MUST BE written in the SAME language as the user's original prompt.
- If the search results don't contain a direct answer, state this clearly and share the most relevant information found.
- Always cite the source when possible.
