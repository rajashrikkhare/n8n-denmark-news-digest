# Denmark Daily News: n8n + AI Automation

An automated workflow that sends a daily email with the 10 latest
Denmark news stories, summarised in English using Google Gemini.

## What does this do?
Every morning at 6 AM, the workflow collects news from four Google News
feeds, selects the 10 latest stories, asks an AI agent to summarise them,
and sends a formatted HTML newsletter by email.

## Why I built it
I built this to show how automation and AI can save time on repeated
tasks. It collects information from several sources, cleans it,
summarises it and delivers it by email, much like many business
reporting workflows.

## How it works
1. **Schedule Trigger**: runs every day at 6 AM
2. **RSS feeds**: four Google News searches (Denmark, Danish politics,
   Danish sport, Copenhagen), about 184 stories in one run
3. **Merge and filter**: combines the feeds, removes duplicate headlines,
   keeps stories from the last 24 hours, and selects the 10 latest
4. **Normalize**: puts headline, link, source and excerpt in one format
5. **AI Agent (Google Gemini)**: writes a short English summary for each story
6. **Validation**: checks that the AI returned exactly one valid summary
   per story, otherwise the workflow stops with an error
7. **HTML builder**: creates a newsletter layout
8. **Gmail**: sends the email

## Screenshots

### Workflow
![Workflow](workflow.png)

### Sample email
![Email](email-sample.png)

## Tools used
- n8n
- Google Gemini
- Gmail
- RSS feeds (Google News)
- JavaScript (data cleaning and HTML)

## How to use it
1. Download `denmark-daily-news-workflow.json` from this repository.
2. In n8n, choose **Import from File**.
3. Add your own Gmail and Google Gemini credentials.
4. Change the recipient email in the **Send_Email** node.
5. Set the timezone in the workflow settings and activate the workflow.

## What I learned
- Connecting several data sources in one workflow
- Using an AI agent for summarising and checking its output
- Cleaning data with JavaScript and automating a daily email

## Future improvements
- Add error alerts and retry if a step fails
- Add a Copenhagen IT jobs feed for my job search
- Save each digest to Google Sheets as an archive

## Note
Built with AI assistance. I designed the workflow, tested it,
and checked the output.
