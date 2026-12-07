# NOTES
- What broke: min_years used the last number, so "0-2 yrs" counted as 2 and freshers were dropped. City names and duplicates were also case-sensitive.
- What I changed: min_years now uses the smallest number. normalize_city and dedupe now ignore case and extra spaces.
- What I added: search() in jobfeed/feed.py, a Flask endpoint GET /jobs?city=Pune&q=analyst in app.py, and tests in tests/test_search.py.
- What I threw away: nothing.
- Limits: I did not deploy it. When duplicates disagree, dedupe keeps the first one. "Remote" is treated as a city.
- Prompts: (paste your prompts here)