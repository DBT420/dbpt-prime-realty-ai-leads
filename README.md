# DBPT PRIME REALITY AI LEADS
End-to-end real estate lead qualification workflow integrating Gemini AI via Zapier to score leads, log records in Google Sheets, and trigger Gmail alerts.

## PROJECT OVERIEW
This portfolio project demonstrates how AI and workflow automation can streamline real estate inquiry management. 
When a new lead is submitted, the system evaluates the inquiry using AI, assigns a lead classification and score, recommends next steps, and drafts a personalized reply. 
It then updates the lead record in Google Sheets and sends a structured email alert to the real estate agent.

**NOTE:** Built for demonstration and learning purposes using a fictional real estate agency, DBPT Prime Realty. 

## OBJECTIVE
- Automate initial lead qualification and scoring.
- Assess customer's property interest, budget, and purchasing timelines using AI.
- Assign lead classifications and scores to help prioritize follow-ups.
- Generate actionable recommendations and personalized customer responses.
- Eliminate repetitive manual data entry and triage tasks.

## TECH STACK
- Zapier - Workflow automation and orchestration platform.
- Google AI Studio (Gemini 3.5 Flash Lite) - AI powered lead assessment and response generation.
- Code by Zapier (JavaScript) - Parses and structures AI outputs for downstream steps.
- Google Forms - Lead intake form for capturing prospective buyer inquiries.
- Google Sheets - Lead database and automated record logging.
- Gmail - Sends lead assessment and notification emails.

## AUTOMATION WORKFLOW
```text
Google Forms → New Lead (Google Sheets) → AI Analysis (Gemini) → Process Output (JavaScript) → Lookup Rows (Google Sheets) → Update Record (Google Sheets) → Agent Alert (Gmail)
```
0. **Google Forms (Intake):** Collects lead details (full name, contact info, property interest, budget, purchase timeline) and feeds them into Google Sheets.
1. **Google Sheets – New or Updated Spreadsheet Row:** Triggers when a new lead inquiry is logged.
2. **Google AI Studio (Gemini) – Send Prompt:** Analyzes the submitted information and generates a structured lead assessment.
3. **Code by Zapier – Run JavaScript:** Parses and organizes the AI-generated output into structured fields and formats the personalized response for email.
4. **Google Sheets – Lookup Spreadsheet Row:** Identifies the corresponding lead record using its timestamp.
5. **Google Sheets – Update Spreadsheet Row:** Saves the AI-generated assessment and recommendations into the appropriate spreadsheet row.
6. **Gmail** – Send Email: Sends the agent a notification containing the lead's details, AI assessment, recommended action, and ready-to-send response.

## AI-Generated Lead Assessment
The automation generates six key outputs:
- **Lead Classification:** Categorizes the lead as Hot, Warm, or Cold.
- **Lead Score:** Assigns a score from 1 to 10.
- **Customer Intent:** Summarizes the customer's property interest, budget, and purchase timeline.
- **Reason for Classification:** Explains the basis of the assigned classification and score.
- **Recommended Action:** Suggests appropriate follow-up actions for the agent.
- **Personalized Response:** Generates a professional email based on the submitted information.

## Testing & Validation
- Incoming lead data triggered the workflow reliably.
- AI outputs were accurately parsed and structured by the JavaScript step.
- Target rows in Google Sheets were matched and updated without overwriting errors.
- Personalized email drafts were formatted cleanly and Gmail notifications were delivered as expected.

## Limitations
- This is a demonstration project using a fictional real estate agency and sample inquiries for portfolio demonstration.
- AI classifications and drafted responses should be reviewed by a licensed real estate agent before sending.
- The automation depends on the availability and operating limits of its connected services and platforms.

## Project Status
**Completed and tested.**

## Project Screenshots
### 1. Complete Automation Workflow
![Complete Zap Workflow](01-zap-workflow.png)

### 2. Google Sheets – Customer Information
![Google Sheets Customer Data](02-google-sheets-customer-data.png)

### 3. Google Sheets – AI-Generated Results
![Google Sheets AI Results](03-google-sheets-ai-results.png)

### 4. Gmail – Customer Information and AI Assessment
![Gmail Notification Part 1](04-gmail-notification-part-1.png)

### 5. Gmail – Personalized Response and Closing
![Gmail Notification Part 2](05-gmail-notification-part-2.png)

### 6. Successful Results
![Successful Test Results](12-successful-test-result.png)

## Zap Configuration – Step-by-Step
### Step 1 - Google Sheets Trigger
![Google Sheets Trigger](06-step-1-google-sheets-trigger.png)

### Step 2 – Gemini AI Assessment
![Gemini AI Assessment](07-step-2-gemini-ai-assessment.png)

### Step 3 – Code by Zapier
![Code by Zapier](08-step-3-code-by-zapier.png)

### Step 4 – Lookup Spreadsheet Row
![Lookup Spreadsheet Row](09-step-4-lookup-spreadsheet-row.png)

### Step 5 – Update Spreadsheet Row
![Update Spreadsheet Row](10-step-5-update-spreadsheet-row.png)

### Step 6 – Gmail Send Email
![Gmail Send Email](11-step-6-gmail-send-email.png) 
