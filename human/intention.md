## Intention for this App

## Intended User Experience
- Users: Humans seeking to find good job postings.
- User Input: Resume and company preferences.
- User sees: 
    - List of Industries that would hire them.
    - For each industry, top ten companies.
    - For each company, a list of relevant jobs based on user definitions.

## SWE Requirements
- Can integrate with opencode
- Assume local implementation except using opencode for some components.

## Logic
1. User provides pdf of resume
    - parse resume and get keywords of skills.
    - infer transferrable skills and unlisted skills related to job, using websearch
    - interactively prompt user for clarification
    - store in predetermined easily readable format.
2. User provides company and job filtering
    - company location, size, company exclusion list
    - job location
3. Scraping component --- getting and parsing web results using opencode
4. Weekly list of top 100 jobs
5. (long term plan) auto apply.
