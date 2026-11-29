# Salesforce Lead Management and Follow-up

**Independent Salesforce portfolio project by Adewale Joel**

A Salesforce Developer Edition demonstration for a fictional services business. It follows a lead from qualification through task creation, conversion and pipeline reporting.

> **Project context:** Northstar, the contacts, deal values and activity figures shown here are fictional. This is a learning project, not a client implementation or a Salesforce certification.

## The challenge

A sales team needs a consistent way to qualify enquiries, assign follow-up and keep track of potential deals. This project demonstrates a practical lead-to-opportunity workflow using Salesforce's standard objects, custom fields, Flow, reports and a dashboard.

## What I built

- **Lead qualification:** Created custom fields for Service Interest, Estimated Monthly Budget and Qualification Status.
- **Follow-up automation:** Configured an after-save, record-triggered Flow for an existing lead updated to meet the Qualified condition. It creates a task, links it to the lead and assigns it to the lead owner. The task is due on the current date, with Normal priority and Not Started status.
- **Lead conversion:** Converted a fictional lead into an account, contact and opportunity.
- **Reporting:** Built reports for opportunities by stage, leads by qualification status and open activities by assignee. A four-widget dashboard presents pipeline value by stage, opportunity count, qualification status and open activities.
- **Access configuration:** Created a Lead permission set and assigned it to a separate minimum-access test user. Diagnosed a blank lead page and assigned a Lead page layout to the test user's profile.

## Video walkthrough

[Watch the Salesforce lead qualification demonstration](https://drive.google.com/file/d/1bRdRmslYc3MPrWa0ghqPz0Xg1gHZtB-y/view)

## Workflow

```mermaid
flowchart LR
    A[Lead reviewed] --> B[Qualification updated]
    B -->|Qualified| C[Follow-up task created]
    C --> D[Lead conversion]
    D --> E[Opportunity reporting]
```

## Testing and results

- **Automation:** Updated a fictional lead to Qualified and checked that the expected follow-up task appeared. A subsequent unrelated edit while the lead stayed Qualified was reported to leave one task visible.
- **Pipeline:** The demo dashboard displayed four fictional opportunities across Prospecting, Qualification, Needs Analysis and Proposal/Price Quote, with a combined potential value of **₦1,950,000**. It also showed three demo leads by qualification status and one open activity at the time of the screenshot. These are sample figures, not actual revenue.
- **Permission test:** Signed in as the test user, opened a fictional lead and changed its Estimated Monthly Budget from ₦500 to ₦600. Salesforce recorded the test user as the last modifier.

## Scope and limitations

- The flow was configured for updates to existing leads. Leads created already qualified, queue-owned leads and repeat qualification require further design and testing.
- The permission test verified one user's access to a particular lead and one successful field edit. It was not a comprehensive assessment of sharing or security.
- The project runs in a Salesforce Developer Edition org. This repository is a written project showcase; it does not contain exported Salesforce metadata or a live Salesforce integration.
- A guided demonstration of the org can be provided on request. Screenshots can be added after review and appropriate redaction.

## Skills demonstrated

Salesforce Lead, Task, Account, Contact and Opportunity records; custom fields; record-triggered Flow; lead conversion; reports and dashboards; permission sets; page-layout troubleshooting; and hands-on testing.

## Contact

**Adewale Joel** · Lagos, Nigeria  
[LinkedIn](https://www.linkedin.com/in/digital-marketer-coach-adewale-joel/) · [Email](mailto:joel@clixales.com)
