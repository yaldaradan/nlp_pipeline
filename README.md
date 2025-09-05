# nlp_pipeline
This project ingests a list of Canada.ca newsroom URLs, fetches each page with requests, parses the HTML with BeautifulSoup, and extracts structured fields—title, date, main content blocks (.cmp-text), quotes, and quick facts, then writes a normalized dataset to CSV. It’s a Stage-1 building block for an NLP pipeline (topic tagging, summarization, Label Studio QA).
