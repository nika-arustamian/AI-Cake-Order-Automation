# AI-Powered Cake Order Automation

**Intelligent email processing and automated customer proposals with n8n**

An end-to-end automation case study for a small bakery. The workflow identifies cake orders in incoming emails, extracts quantities with AI, calculates prices, creates personalized Google Docs proposals, records orders, and sends email replies.

| Project | Details |
| --- | --- |
| Category | AI Automation · Business Process Automation |
| Platform | Self-hosted n8n on Docker |
| Integrations | Google Gemini, Gmail, Google Sheets, Google Drive, Google Docs |
| Logic | JavaScript, JSON, conditional branches |
| Validation | Successful end-to-end test execution |
| Repository | Documentation-only case study; no workflow JSON or credentials |

---

## 1. Business Context

A small bakery receives orders alongside unrelated inquiries, promotional messages, and other emails. Manually reviewing each message, checking for duplicates, calculating prices, preparing proposals, and replying to customers takes time and creates opportunities for mistakes.

**Goal:** Demonstrate a workflow that handles a valid order from initial email to customer reply while keeping the process traceable.

### Problems addressed

- Separate order requests from unrelated correspondence.
- Extract structured details from unstructured email text.
- Reduce duplicate processing and repetitive data entry.
- Generate consistent, personalized proposals.
- Record order information and reply with the proposal link.

## 2. Solution Overview

I built the automation in **n8n**, combining AI-assisted email interpretation with Google Workspace actions.

| Stage | Component | Responsibility |
| --- | --- | --- |
| 1 | Gmail Trigger + Get Message | Detect and retrieve incoming emails |
| 2 | Google Sheets lookup + IF | Check whether the request has already been processed |
| 3 | Google Gemini AI Agent | Identify order requests and extract cake quantities |
| 4 | Structured Output Parser + IF | Validate structured AI data and select the order branch |
| 5 | JavaScript | Prepare values and calculate the total |
| 6 | Google Drive + Google Docs | Copy a template and fill in proposal placeholders |
| 7 | Google Sheets + Google Drive | Record the order and share the proposal |
| 8 | Gmail Reply | Send the proposal link to the original sender |

### Workflow architecture

```text
Gmail Trigger
    |
    v
Gmail: Get Message
    |
    v
Google Sheets: Lookup Existing Order
    |
    v
IF: Not Already Processed?
    |
    v
AI Agent (Google Gemini)
    +-- Structured Output Parser
    |
    v
IF: Valid Cake Order?
    |
    v
JavaScript: Calculate Total
    |
    v
Google Drive: Copy Template
    |
    v
Google Docs: Update Proposal
    |
    v
Google Sheets: Append Order
    |
    v
Google Drive: Share Proposal
    |
    v
Gmail: Reply to Message
```

The conditional branches allow the workflow to avoid generating proposals for messages that do not qualify as new cake orders.

## 3. AI Classification and Data Extraction

The AI Agent interprets an email and returns a predictable structure for the subsequent automation steps.

Example output:

```json
{
  "is_order_request": true,
  "cake_count": 5
}
```

| Field | Type | Meaning |
| --- | --- | --- |
| `is_order_request` | Boolean | Whether the email is a cake-order inquiry |
| `cake_count` | Number | Number of cakes requested |

The Structured Output Parser helps the workflow consume model responses reliably. An IF node uses the classification result to control the next actions.

## 4. Calculation and Proposal Generation

For this portfolio demonstration, the unit price was set to **100 CAD per cake**.

```text
Total price = Cake quantity × Unit price
5 cakes × 100 CAD = 500 CAD
```

A JavaScript node processes the extracted quantity and prepares values for the proposal. The Google Drive step copies an existing template; Google Docs then replaces placeholders such as:

```text
{{cake_count}}
{{total_price}}
```

### Example test result

| Field | Value |
| --- | --- |
| Sample customer | Victoria Anderson |
| Quantity | 5 cakes |
| Unit price | 100 CAD |
| Total | 500 CAD |
| Deliverable | Personalized Google Docs proposal |
| Response | Gmail reply containing the proposal link |

The customer name and amounts above describe a demonstration case, not a production customer order.

## 5. Order Tracking and Duplicate Checks

Google Sheets serves two purposes:

1. **Lookup:** Check for a previously recorded request before processing.
2. **Registration:** Append a new record after a valid order has been processed.

This design supports order traceability and helps reduce duplicate handling. The workflow also includes conditional branches for routing messages based on the lookup and AI classification results.

## 6. Testing and Evidence

The workflow was tested with example email orders. A recorded n8n execution reached the final Gmail reply step and completed with the status **Succeeded**.

The observed successful path included:

- Email retrieval and conditional checks.
- AI classification and structured output processing.
- Price calculation in JavaScript.
- Google Drive template copying.
- Google Docs proposal updates.
- Google Sheets order registration.
- Google Drive document sharing.
- Gmail response to the customer.

### Demonstration screenshots

Screenshots of the workflow, successful execution, generated proposal, and sample spreadsheet records can be added after removing personal addresses, document identifiers, and other sensitive information.

> Note: A successful demonstration confirms the tested scenario. It does not establish production reliability, measured time savings, or performance across all possible emails.

## 7. Implementation Challenges

| Challenge | Approach |
| --- | --- |
| Consistent AI responses | Structured JSON and an output parser |
| Duplicate requests | Google Sheets lookup with IF logic |
| Sharing data across services | Field mapping and JavaScript transformations |
| Personalized documents | Google Drive template copies and Google Docs replacements |
| End-to-end integration | Node-by-node testing followed by a full workflow test |

## 8. Technology Stack

| Technology | Role |
| --- | --- |
| n8n | Workflow design, branching, execution |
| Google Gemini | Natural-language classification and extraction |
| Gmail | Trigger, retrieval, and replies |
| Google Sheets | Duplicate checks and order tracking |
| Google Drive | Template copying and document permissions |
| Google Docs | Personalized proposal generation |
| JavaScript | Business logic and pricing |
| Docker | Local n8n environment |

## 9. Security and Repository Scope

This repository is **a public technical case study, not a runnable distribution**. It intentionally excludes:

- n8n workflow JSON exports and credentials.
- OAuth tokens, API keys, passwords, and authentication details.
- Personal email addresses and customer contact information.
- Private Google Drive, Sheets, and Docs identifiers.

Screenshots should be reviewed and redacted before publication. Describing an integration does **not** grant access to the connected accounts.

## 10. Future Improvements

- Error notifications and centralized execution monitoring.
- More robust input validation and edge-case handling.
- Support for multiple products and pricing rules.
- CRM integration and order status updates.
- Reporting dashboards for order volume and sales.
- Additional automated customer follow-ups.

## 11. Skills Demonstrated

- AI-assisted workflow design and structured extraction.
- Automation of business processes across multiple APIs.
- Conditional routing, duplicate checks, and data transformation.
- Automated generation and sharing of customer documents.
- Integration testing and debugging in n8n.
- Running n8n locally with Docker.


## Successful Workflow Execution

The following screenshot demonstrates a successful end-to-end execution of the AI-powered cake order automation workflow in n8n.

**Execution Status:** Succeeded

**Execution Time:** 16.558 seconds

![Successful n8n Workflow Execution](cake-order-execution.png)

**Project format:** Portfolio case study · **Executable workflow:** Private · **Documentation:** Public
