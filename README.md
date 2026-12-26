# Enquiry Sorter (n8n)

Sorts customer enquiries into Sales, Support, Back Office or Other
using AI and logs them in Google Sheets.

## Flow
Form → AI Text Classifier (OpenAI) → Set category → Google Sheets

## Test results
I ran 15 enquiries twice: 29 of 30 results matched the expected category.

The one miss was an enquiry with two problems (double charge and login).
It was classified as Support in one run and Back Office in the other.

## Possible improvements
- Add a rule that login problems go to Support, even if billing is mentioned
- Notify the responsible team by email
- Handle errors if the AI or Google Sheets is unavailable



## Weekly report
A second workflow reads the sheet, keeps the last 7 days, counts
enquiries by category, has AI summarise the counts and emails the result.

Schedule → Google Sheets → Filter → Summarize → Aggregate → AI → Gmail

Scheduled for Mondays at 9:00; tested manually with test data.
