# AI Support Ticket Sorter

An n8n workflow that uses Google Gemini to sort customer support tickets.

## What it does
1. Takes a support ticket
2. Finds each problem in it
3. Gives each one a category and urgency
4. Routes them by category
5. Saves them to Google Sheets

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
