# AI Support Ticket Sorter

An n8n workflow that uses Google Gemini to sort customer support tickets.

## What it does
1. Takes a ticket from a web form
2. Uses Google Gemini to find each problem
3. Gives each one a category and urgency
4. Routes them by category
5. Saves them to Google Sheets
6. Sends a Gmail alert for high urgency

## Example
Ticket: "I was charged twice this month and now my internet is also not working."

| Category | Urgency |
|---|---|
| network | high |
| billing | medium |

## Tools
n8n, Google Gemini, Google Sheets

## Workflow
![Workflow](workflow.png)

## Output
![Google Sheet output](sheets.png)
