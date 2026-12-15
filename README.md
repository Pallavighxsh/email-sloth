# Automated Email Delivery

A Google Apps Script automation that sends personalised bulk emails through Gmail using contact data stored in Google Sheets. It uses an existing Gmail draft as an email template, retains its attachments, and tracks delivery status directly in the spreadsheet.

## Features

- **Batch email sending:** Sends up to 50 emails per execution.
- **Gmail draft integration:** Uses an existing Gmail draft as the email template.
- **Email personalisation:** Automatically replaces `{{Institute}}` with the recipient's institute name.
- **Attachment support:** Extracts and includes attachments from the original Gmail draft.
- **Duplicate prevention:** Skips contacts already marked as `Sent`.
- **Email validation:** Checks email addresses before attempting delivery.
- **Status tracking:** Records successful sends, invalid addresses, and sending errors in Google Sheets.
- **Randomised delays:** Introduces a random pause of 1–3 seconds between successful sends.
- **Custom menu:** Adds a `PHI Email Outreach` menu directly to Google Sheets for convenient execution.

## Requirements

Before running the script, ensure you have:

- A Google account with access to Gmail and Google Sheets.
- A Google Spreadsheet containing the recipient contact list.
- An existing Gmail draft containing the email template.
- Google Apps Script enabled for your account.

## Spreadsheet Structure

The Google Sheet must contain the following columns:

| Column Header | Description |
|---|---|
| `Email` | Recipient's email address |
| `Institute name` | Name of the recipient's institution |
| `Email Status` | Automatically created if missing; tracks sending status |

**Note:** The `Email Status` column is generated automatically if it does not already exist.

## Gmail Template Setup

1. Open Gmail and create a new draft.
2. Set the subject line to exactly:

   `Save More on PHI Learning's Bestselling E-books`

3. Compose the email body using `{{Institute}}` wherever the institution name should appear.

   Example:

   `Dear {{Institute}} Team,`

4. Attach any required files to the draft.
5. Save the draft without sending it.

**Important:** The script identifies the template using its exact subject line. Any changes to the subject must also be reflected in the script configuration.

## Configuration

The script uses a central `CONFIG` object to manage its settings.

| Parameter | Default Value | Description |
|---|---|---|
| `SHEET_NAME` | `Sheet1` | Name of the worksheet containing contacts |
| `BATCH_SIZE` | `50` | Maximum number of successful emails per execution |
| `TEMPLATE_SUBJECT` | `Save More on PHI Learning's Bestselling E-books` | Exact subject of the Gmail draft |
| `EMAIL_HEADER` | `Email` | Spreadsheet header containing email addresses |
| `INSTITUTE_HEADER` | `Institute name` | Spreadsheet header containing institution names |
| `STATUS_HEADER` | `Email Status` | Spreadsheet header used for tracking |

Modify these values in the `CONFIG` object if your spreadsheet or Gmail template changes.

## Installation & Setup

1. Open the Google Spreadsheet containing your contact list.
2. Navigate to **Extensions → Apps Script**.
3. Paste the automation script into the Apps Script editor.
4. Save the project.
5. Return to the Google Spreadsheet and refresh the page.
6. Locate the newly created **PHI Email Outreach** menu.
7. Select **Send next email**.
8. Authorise the requested Google permissions when prompted.

## Execution

The script processes the spreadsheet sequentially, starting from the first eligible contact.

Each execution:

1. Locates the existing Gmail draft.
2. Extracts its subject, HTML body, plain-text body and attachments.
3. Reads the contact list from Google Sheets.
4. Identifies contacts that have not already been marked as sent.
5. Validates recipient email addresses.
6. Personalises the email using the institution name.
7. Sends the email with the original attachments.
8. Updates the corresponding `Email Status` cell.
9. Logs a summary of the batch execution.

Run the function again to process the next batch of eligible contacts.

## Email Status Tracking

The script automatically updates the `Email Status` column based on the outcome of each attempt.

| Status | Meaning |
|---|---|
| `Sent` | Email successfully sent |
| `Invalid email` | Missing or incorrectly formatted email address |
| `Error: [message]` | Email sending failed; error message recorded |

Rows marked `Sent` are automatically skipped during subsequent executions.

Invalid email addresses and failed attempts are not permanently excluded. They can be retried after correcting the underlying issue.

## Logging & Monitoring

Execution logs are available in the Google Apps Script editor under **Executions** or the execution log.

The script records:

- Number of attachments detected.
- Attachment names and file sizes.
- Successfully processed email addresses.
- Randomised sending delays.
- Total emails sent.
- Number of skipped contacts.
- Number of errors encountered.

## Important Notes

- The script sends a maximum of 50 successful emails per execution, not necessarily 50 attempted rows.
- The original Gmail draft is used as a reusable template and is not deleted by the script.
- Existing attachments are included in every outgoing email.
- The script does not automatically delete, modify or archive the original Gmail draft.
- The `Email Status` column should not be manually cleared unless you intentionally want previously processed contacts to become eligible for sending again.
- Gmail and Google Apps Script sending quotas apply. The batch size does not override Google's account-level sending limits.
- A status of `Sent` indicates that Gmail accepted the message for sending; it does not guarantee delivery to the recipient's inbox.

## Technology Stack

- **Language:** JavaScript
- **Runtime:** Google Apps Script (V8)
- **Email Service:** GmailApp
- **Spreadsheet Integration:** SpreadsheetApp
- **Execution Logging:** Logger
- **Platform:** Google Workspace

## Project Purpose

Developed for PHI Learning to streamline institutional email outreach and promote its bestselling e-books through personalised, attachment-enabled bulk email campaigns.
