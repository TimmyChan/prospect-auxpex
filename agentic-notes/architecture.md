1. High-Level Concept

A single local Python CLI tool (prospect) backed by a single SQLite file (prospect.db), which orchestrates local tasks (PDF parsing, user preferences, storage) and delegates AI extraction, web search, and career-page scraping to OpenCode.

                           +-------------------------------------+
                           |            User / CLI               |
                           +------------------+------------------+
                                              |
                     +------------------------+------------------------+
                     |                                                 |
         [1. Profile Setup]                                  [2. Weekly Discovery]
                     |                                                 |
            +--------v--------+                               +--------v--------+
            |  Resume Ingest  |                               | Company Finder  |
            |  (pypdf text)   |                               |   & Scraping    |
            +--------+--------+                               +--------+--------+
                     |                                                 |
                     | (Skill extraction & inference)                  | (Search & scrape job boards)
                     +------------------------+------------------------+
                                              |
                                     +--------v--------+
                                     | OpenCode Bridge |
                                     | (search/fetch/  |
                                     |   reasoning)    |
                                     +--------+--------+
                                              |
                                     +--------v--------+
                                     |    SQLite DB    |
                                     | (Profile, Co's, |
                                     |     Jobs)       |
                                     +--------+--------+
                                              |
                                     +--------v--------+
                                     | Markdown / HTML |
                                     |  Weekly Report  |
                                     +-----------------+

2. Core Components
A. Profile & Skill Ingestion (prospect init-profile)

    Local Resume Extraction:
        Reads the user-supplied PDF using a lightweight local parser (pypdf / pdfminer).
    Skill Synthesis (via OpenCode):
        Feeds the raw resume text to OpenCode to extract listed skills and infer transferable/unlisted skills using OpenCode's reasoning and websearch.
    Interactive Refinement:
        The CLI prompts the user to review, edit, or accept the inferred skills and input company preferences:
            Preferred job & company locations
            Company size ranges (e.g. startup, mid-size, enterprise)
            Exclusion list (companies to skip)
    Storage:
        Saves preferences and verified skills directly into the local SQLite database.

B. Discovery & Scraping Pipeline (prospect run)

    Industry & Company Discovery:
        Queries OpenCode with the user's profile and constraints:
            Output: Top industries matching the candidate + Top 10 target companies per industry (filtering out excluded companies and enforcing size/location rules).
    Job Search & Scraping (via OpenCode):
        For each target company, OpenCode uses websearch and webfetch to find their career page/job listings (Greenhouse, Lever, Ashby, Workday, or direct career portal).
        OpenCode filters for roles matching the user's target profile and returns structured job details (title, URL, location, snippet/requirements).
    Storage & Deduplication:
        Upserts jobs into SQLite, avoiding duplicates by job URL.

C. Scoring & Digest Generation (prospect report)

    Ranking:
        Evaluates fetched jobs against user skills and ranking criteria.
        Pulls the Top 100 matching jobs across all target companies and industries.
    Output View:
        Generates a human-friendly Markdown/HTML report (or terminal view via rich):
            Industries
                Top 10 Companies per Industry
                    Relevant Open Jobs per Company
            Consolidated Top 100 Jobs table with direct application links.

D. Weekly Execution

    Scheduled via a simple OS-level cron job / user systemd timer, or OpenCode's automation scheduler calling prospect run && prospect report.

3. Data Storage (Minimal SQLite Schema)

A single local database file (~/.config/prospect/prospect.db or ./prospect.db):

    user_profile: Target titles, skills (explicit + inferred), target locations, preferred company sizes, excluded companies.
    companies: id, industry, name, domain, careers_url, size, location.
    jobs: id, company_id, title, url, location, description_snippet, match_score, discovered_date, status (new, saved, applied, rejected).

4. How OpenCode Integrates (The Bridge)

To keep the architecture minimal without external API keys or custom scrapers:

    OpenCode as the Engine: A lightweight wrapper executes OpenCode headlessly (opencode run "...") or via OpenCode's CLI/SDK:
        Prompt 1 (Resume Analysis): Extract skills and infer transferable roles.
        Prompt 2 (Company Identification): Suggest top 10 companies per industry matching criteria.
        Prompt 3 (Job Scraping & Extraction): Use OpenCode's built-in websearch and webfetch tools to inspect career portals and extract matching postings as structured JSON.

5. Recommended Stack

    Language: Python 3.11+ (managed with Poetry).
    CLI Framework: typer + rich (for interactive terminal prompts, progress indicators, and clean output formatting).
    PDF Extraction: pypdf (zero external C-library dependencies).
    Database: Standard library sqlite3 (no ORM or heavy database server needed).
    AI / Web Scraping: Delegated to OpenCode CLI.
