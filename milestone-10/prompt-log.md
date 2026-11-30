# Milestone 10 - AI-Assisted Coding Prompt Log

**Project:** Wasatch Outfitters Collective (WOC)
**Group:** 14
**Course:** IS 3060
**Date:** November 29, 2026
**AI Tool:** ChatGPT

## Prompt 1 - Initial Prototype

Create a functional customer support website for Wasatch Outfitters Collective (WOC) for our IS 3060 KPMG consulting project.

Our group recommends a centralized customer support system that incorporates responsible AI and reduces repetitive work for employees.

Include the following features:

- Customer support assistant for rental questions, class information, and late fees.
- Customer inquiry submission form.
- Human escalation for complex or unanswered questions.
- Employee dashboard to view and resolve customer inquiries.
- Metrics showing total, open, and resolved inquiries.
- Local storage so inquiries are saved when the page is refreshed.

Use a professional outdoor-inspired design with dark green, cream, and white colors.

Build everything in a single HTML file using HTML, CSS, and JavaScript so it can be hosted through GitHub Pages. Use simulated data and rule-based responses rather than requiring an external AI API. Clearly identify the website as a demonstration prototype.

### Result

ChatGPT created the initial website. However, during manual testing, the Ask Assistant and Submit Inquiry buttons did not work.

## Prompt 2 - First Revision

Testing feedback:
- Ask Assistant button does not work.
- Submit Inquiry button does not work.
- Employee dashboard is open.

### Result

ChatGPT revised the website and added a JavaScript status indicator. Both buttons still failed during testing.

## Prompt 3 - Second Revision

"both buttons still don't work"

### Result

ChatGPT revised the forms and added visible feedback for missing information. Unfortunately, the buttons still did not work.

## Prompt 4 - Final Revision

"oh my gosh. it still doesn't work. just fix it"

### Result

ChatGPT rewrote the buttons to use direct click handlers instead of relying on form submission. The revised website successfully passed manual functionality testing.

## Final Testing Results

| Test | Result |
|---|---|
| Rental questions | Passed |
| Class information | Passed |
| Late fee questions | Passed |
| Complex equipment safety question | Passed |
| Human escalation recommendation | Passed |
| Send question to employee queue | Passed |
| Enter customer inquiry | Passed |
| Submit customer inquiry | Passed |
| Submission confirmation | Passed |
| Display submitted inquiry | Passed |
| Display escalated question | Passed |
| Resolve inquiry | Passed |
| Reopen inquiry | Passed |
| Update dashboard metrics | Passed |
| Refresh website | Passed |
| Preserve saved inquiries and statuses | Passed |

Total: 16/16 manual tests passed.

## Business Value

The prototype demonstrates how WOC could centralize customer inquiries, reduce repetitive employee work, provide consistent responses to routine questions, and escalate more complicated issues to employees.

## Limitations and Human Oversight

The prototype uses rule-based responses rather than a live AI model. Customer inquiries are stored locally in the browser rather than in a shared CRM database. Policies and customer information are simulated.

Before implementing this system, WOC would need approved company information, secure customer data storage, employee access controls, and human review of automated responses.

## Reflection

AI-assisted coding helped turn our proposed solution into a functional website. However, multiple revisions and manual testing were necessary before the website worked correctly. This demonstrated the importance of human oversight and testing when using AI-generated code.
