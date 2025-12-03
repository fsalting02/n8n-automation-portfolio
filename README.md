# n8n Automation Portfolio

A collection of production-ready automation workflows built with n8n, Make, and Zapier. These workflows demonstrate enterprise-grade automation for lead enrichment, employee onboarding, CRM integrations, and business process automation.

## 🎯 Overview

This repository showcases real-world automation solutions that eliminate manual tasks, improve data quality, and streamline business operations. Each workflow is designed to be:

- **Production-ready**: Tested and reliable for business use
- **Scalable**: Built to handle growing data volumes
- **Maintainable**: Well-documented with clear logic
- **Secure**: Follows best practices for API authentication and data handling

## 📁 Repository Structure

```
n8n-automation-portfolio/
├── workflows/
│   ├── lead-enrichment/
│   │   ├── lead-qualification-workflow.json
│   │   └── README.md
│   ├── employee-onboarding/
│   │   ├── automated-onboarding.json
│   │   └── README.md
│   ├── crm-integration/
│   │   ├── xero-invoice-sync.json
│   │   └── README.md
│   └── data-enrichment/
│       ├── company-data-enrichment.json
│       └── README.md
├── docs/
│   ├── setup-guide.md
│   ├── best-practices.md
│   └── troubleshooting.md
└── README.md
```

## 🚀 Featured Workflows

### 1. Lead Qualification & Enrichment
**Tools**: n8n, Google Sheets, LinkedIn API, Clearbit
- Automatically enriches new leads from Google Sheets
- Pulls company data, employee count, industry
- Adds LinkedIn profiles and social links
- Updates master sheet with enriched data
- Sends Slack notifications for high-value leads

[View Workflow →](workflows/lead-enrichment/)

### 2. Employee Onboarding Automation
**Tools**: n8n, Okta, Gmail, Jira, Slack
- Triggers when new hire added to HRIS
- Provisions accounts in Okta/Azure AD
- Sends personalized welcome email
- Creates IT equipment setup ticket in Jira
- Notifies manager in Slack with onboarding checklist

[View Workflow →](workflows/employee-onboarding/)

### 3. Invoice Sync to Xero
**Tools**: Make, Xero API, Internal CRM
- Syncs invoice data from CRM to Xero
- Maps data fields to Xero schema
- Handles OAuth2 token refresh automatically
- Sends Slack alerts for failed syncs
- Maintains audit log in Google Sheets

[View Workflow →](workflows/crm-integration/)

### 4. Company Data Enrichment
**Tools**: n8n, Clearbit, Hunter.io, Google Sheets
- Takes company domain as input
- Enriches with company size, revenue, tech stack
- Finds key decision-makers with contact info
- Validates email addresses
- Outputs structured data for sales team

[View Workflow →](workflows/data-enrichment/)

## 🛠️ Tech Stack

- **n8n** - Primary automation platform
- **Make (Integromat)** - Complex workflow orchestration
- **Zapier** - Quick integrations
- **Google Workspace APIs** - Sheets, Gmail, Drive
- **Okta/Azure AD** - Identity management
- **Jira/ServiceNow** - Ticketing systems
- **Slack/Teams** - Notifications
- **Xero** - Accounting integration
- **Various enrichment APIs** - Clearbit, Hunter.io, LinkedIn

## 📋 Prerequisites

To use these workflows, you'll need:

- n8n instance (self-hosted or cloud)
- API keys for relevant services
- Basic understanding of REST APIs and webhooks
- OAuth2 credentials where applicable

## 🚦 Getting Started

1. **Clone this repository**
   ```bash
   git clone https://github.com/fsalting02/n8n-automation-portfolio.git
   ```

2. **Choose a workflow** from the `workflows/` directory

3. **Import the JSON** into your n8n instance
   - Open n8n
   - Click "Import from File"
   - Select the workflow JSON

4. **Configure credentials**
   - Add your API keys in n8n credentials
   - Update webhook URLs
   - Test connections

5. **Customize for your use case**
   - Adjust data mappings
   - Modify notification channels
   - Add custom logic as needed

6. **Test and deploy**

## 📚 Documentation

- [Setup Guide](docs/setup-guide.md) - Detailed installation instructions
- [Best Practices](docs/best-practices.md) - Workflow design principles
- [Troubleshooting](docs/troubleshooting.md) - Common issues and solutions

## 🎓 Key Concepts Demonstrated

- **API Integration** - REST API calls, OAuth2, webhook handling
- **Error Handling** - Retry logic, fallback mechanisms, error notifications
- **Data Transformation** - Mapping, filtering, enrichment
- **Conditional Logic** - IF/THEN branching, switches
- **Multi-step Workflows** - Chaining multiple operations
- **Asynchronous Processing** - Handling delays and wait conditions
- **Security** - Secure credential management, data privacy

## 🔒 Security Notes

- Never commit real API keys or credentials
- Use environment variables for sensitive data
- Implement rate limiting where appropriate
- Follow OAuth2 best practices
- Sanitize user inputs
- Log access for audit trails

## 🤝 Use Cases

These workflows are designed for:
- **Sales Teams** - Lead enrichment and qualification
- **HR Departments** - Employee onboarding automation
- **Finance Teams** - Invoice and payment processing
- **IT Operations** - Account provisioning and ticketing
- **Marketing** - Campaign automation and data sync

## 💡 Why These Workflows Matter

**Time Savings**: Automating repetitive tasks saves 10-20 hours per week per team  
**Data Quality**: Automated enrichment reduces manual errors by 95%  
**Scalability**: Handle 10x more leads/employees without additional headcount  
**Consistency**: Every process follows the same reliable steps  
**Visibility**: Real-time notifications keep teams informed

## 📬 Contact

Built by **Frank Salting**
- Website: [cloudcats.tech](https://cloudcats.tech)
- Email: frank@cloudcats.tech
- GitHub: [@fsalting02](https://github.com/fsalting02)

## 📄 License

MIT License - feel free to use and modify these workflows for your projects.

---

*These workflows represent production-grade automation solutions built for real business needs. Each workflow is documented, tested, and ready for deployment.*
