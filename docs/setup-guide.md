# Setup Guide

Complete guide for setting up and deploying workflows from this portfolio.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [n8n Installation](#n8n-installation)
3. [API Key Setup](#api-key-setup)
4. [Importing Workflows](#importing-workflows)
5. [Testing](#testing)
6. [Deployment](#deployment)

## Prerequisites

### Required Tools

- **n8n** (v0.200.0 or higher)
  - Self-hosted or n8n Cloud account
  - Docker (for self-hosted)
- **Node.js** (v16+ for local development)
- **Git** (for cloning repository)

### Required Accounts

Depending on workflows you want to use:

- Google Workspace (Sheets, Gmail, Drive)
- Slack workspace with admin access
- Okta or Azure AD (for identity workflows)
- API accounts for enrichment services
- CRM system (Salesforce, HubSpot, etc.)

## n8n Installation

### Option 1: n8n Cloud (Easiest)

1. Sign up at [n8n.cloud](https://n8n.cloud)
2. Choose your plan
3. Your instance is ready immediately

### Option 2: Self-Hosted with Docker (Recommended)

```bash
# Create directory for n8n data
mkdir ~/.n8n

# Run n8n container
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

Access n8n at `http://localhost:5678`

### Option 3: Self-Hosted with npm

```bash
# Install n8n globally
npm install n8n -g

# Start n8n
n8n start

# Or with tunnel for webhooks
n8n start --tunnel
```

## API Key Setup

### 1. Google Sheets API

1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a new project
3. Enable Google Sheets API
4. Create OAuth 2.0 credentials
5. In n8n:
   - Go to **Credentials** → **New**
   - Select **Google Sheets OAuth2**
   - Enter Client ID and Client Secret
   - Complete OAuth flow

### 2. Clearbit API

1. Sign up at [Clearbit](https://clearbit.com)
2. Get your API key from dashboard
3. In n8n:
   - Go to **Credentials** → **New**
   - Select **Header Auth**
   - Name: `Authorization`
   - Value: `Bearer YOUR_API_KEY`

### 3. Hunter.io API

1. Sign up at [Hunter.io](https://hunter.io)
2. Get API key from settings
3. Use as query parameter in workflows

### 4. Slack Webhooks

1. Go to [Slack API](https://api.slack.com/apps)
2. Create new app
3. Enable Incoming Webhooks
4. Create webhook for your channel
5. Copy webhook URL for use in workflows

### 5. Okta API

1. Log into Okta admin panel
2. Go to Security → API
3. Create API token
4. In n8n:
   - Use HTTP Request node
   - Add Bearer token authentication

## Importing Workflows

### Method 1: Import from File

1. Download workflow JSON from this repository
2. In n8n, click **"Workflows"** → **"Import from File"**
3. Select the JSON file
4. Click **"Import"**

### Method 2: Import from URL

```bash
# In n8n interface
Workflows → Import from URL → Paste GitHub raw URL
```

### Method 3: Copy-Paste JSON

1. Open workflow JSON in text editor
2. Copy entire content
3. In n8n: **Workflows** → **"Import from File"** → **"Import from Text"**
4. Paste JSON and import

## Configuring Workflows

After importing, you'll need to:

### 1. Update Credentials

- Click on each node with a credential
- Select or create appropriate credential
- Test connection

### 2. Update IDs and URLs

Replace placeholders:
- `YOUR_SHEET_ID` → Your Google Sheet ID
- `YOUR_SLACK_WEBHOOK_URL` → Your webhook
- `YOUR_API_KEY` → Your actual keys

### 3. Adjust Data Mappings

- Review field mappings
- Adjust to match your data structure
- Update column names as needed

### 4. Configure Triggers

- Set up webhook URLs
- Configure polling intervals
- Test trigger activation

## Testing

### Test Individual Nodes

1. Click on a node
2. Click **"Execute Node"**
3. Review output in right panel
4. Verify data structure

### Test Entire Workflow

1. Click **"Execute Workflow"** button
2. Provide test data if needed
3. Monitor execution in real-time
4. Check each node's output
5. Verify final result

### Debug Mode

Enable debug mode for detailed logs:
```bash
# For self-hosted
N8N_LOG_LEVEL=debug n8n start
```

## Deployment

### Production Checklist

- [ ] All credentials configured and tested
- [ ] Webhook URLs are production URLs (not localhost)
- [ ] Error handling nodes in place
- [ ] Retry logic configured
- [ ] Rate limiting implemented
- [ ] Monitoring/alerts set up
- [ ] Documentation updated
- [ ] Team trained on workflow

### Activating Workflows

1. Test workflow thoroughly
2. Click **"Active"** toggle in top right
3. Workflow will now run automatically
4. Monitor execution history

### Monitoring

Set up monitoring:
```javascript
// Add error notification node
{
  "node": "Slack Notification - Error",
  "trigger": "On workflow error",
  "message": "Workflow {{$workflow.name}} failed: {{$error.message}}"
}
```

### Backup Workflows

Regular backups:
1. Export workflows as JSON
2. Commit to Git repository
3. Store credentials separately (encrypted)

## Environment-Specific Configuration

### Development

```env
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=yourpassword
N8N_HOST=localhost
N8N_PORT=5678
```

### Production

```env
N8N_BASIC_AUTH_ACTIVE=true
N8N_HOST=your-domain.com
N8N_PORT=443
N8N_PROTOCOL=https
WEBHOOK_URL=https://your-domain.com
N8N_LOG_LEVEL=info
```

## Troubleshooting

### Common Issues

**Issue**: "Workflow didn't return data"  
**Solution**: Check node connections, verify data structure

**Issue**: Authentication errors  
**Solution**: Refresh OAuth tokens, verify API keys

**Issue**: Webhook not triggering  
**Solution**: Check webhook URL, verify it's accessible from internet

**Issue**: Rate limit errors  
**Solution**: Add delay nodes, implement queuing

### Getting Help

- n8n Community: [community.n8n.io](https://community.n8n.io)
- n8n Docs: [docs.n8n.io](https://docs.n8n.io)
- This repo: Open an issue

## Security Best Practices

1. **Never commit credentials** to Git
2. **Use environment variables** for sensitive data
3. **Rotate API keys** regularly
4. **Implement rate limiting** to prevent abuse
5. **Use OAuth2** over API keys when possible
6. **Sanitize user inputs** to prevent injection
7. **Enable HTTPS** for production
8. **Restrict webhook access** with authentication

## Performance Optimization

- Use batch operations when possible
- Implement caching for repeated API calls
- Add delays to respect rate limits
- Use queues for high-volume processing
- Monitor execution times
- Optimize node configurations

## Next Steps

Once setup is complete:

1. Start with simple workflows
2. Test thoroughly in development
3. Deploy one workflow at a time
4. Monitor for issues
5. Iterate and improve
6. Add more complex automations

## Support

Questions? Contact frank@cloudcats.tech
