# HR Copilot AI

Private, skills-first HR assistant package for a technology company of approximately 51–200 employees.

## Included
- `hr-operations`: workflows and templates across recruitment, employee management, onboarding/offboarding, leave/attendance, payroll preparation, performance, employee helpdesk, and training/development.
- `hr-analytics`: metric definitions, data-quality workflow, privacy guidance, and dashboard/report structure.

## Important initial-release limitation
This is a skills-only starter release. It does not yet connect to Google Sheets, Gmail, Google Calendar, Excel, Teams, Slack, Notion, or an HRMS. It cannot read or update those systems, send messages, approve requests, or execute payroll. Integrations require verified connectors or a hosted MCP server, authentication, permissions, and testing with synthetic data before live employee data is used.

## Suggested integration sequence
1. Read-only policy and handbook search from Notion or an approved document source.
2. Read-only employee and requisition reporting from a restricted HRMS export or Google Sheet.
3. Calendar and email drafting for interviews and onboarding, with human confirmation before sending.
4. Controlled write workflows for leave, onboarding tasks, and HR records only after access controls, audit logs, and approvals are designed.
5. Payroll integration last, with separate finance approval and reconciliation.
