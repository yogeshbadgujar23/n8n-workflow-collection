# 🚀 N8N PEDS Analysis Setup Guide

## **📁 Direct Import File**
**File**: `n8n_workflows/peds_claude_analysis_workflow.json`

This is a complete, ready-to-import n8n workflow that runs twice daily (10 AM & 2 PM weekdays) and processes PEDS tickets with Claude analysis.

---

## **🎯 Workflow Features**
✅ **Scheduled Execution**: 10 AM & 2 PM weekdays  
✅ **JQL Generation**: Automatic query for last 24 hours  
✅ **Duplicate Detection**: Skips tickets with existing analysis  
✅ **Claude Integration**: Uses Claude 3.5 Sonnet for analysis  
✅ **Individual Processing**: Processes tickets one by one  
✅ **Slack Notifications**: Real-time status updates  
✅ **Error Handling**: Comprehensive error management  
✅ **Final Summary**: Complete execution report  

---

## **📋 Step-by-Step Setup**

### **Step 1: Import Workflow**

1. **Open n8n Interface**
2. **Go to Workflows** → **Import from File**
3. **Select**: `n8n_workflows/peds_claude_analysis_workflow.json`
4. **Click Import**

### **Step 2: Configure Credentials**

#### **A. Jira Credentials (HTTP Basic Auth)**
1. **Go to**: Credentials → **Add Credential**
2. **Type**: HTTP Basic Auth
3. **Name**: `Jira-PEDS-Auth`
4. **Configuration**:
   ```
   Username: "your_email@example.com"
   Password: [Your Jira API Token]
   ```

#### **B. Claude API Credentials**
1. **Go to**: Credentials → **Add Credential** 
2. **Type**: HTTP Header Auth
3. **Name**: `Claude-API-Auth`
4. **Configuration**:
   ```
   Name: x-api-key
   Value: [Your Claude API Key]
   ```

#### **C. Slack Webhook**
1. **Create Slack App** (if not exists):
   - Go to https://api.slack.com/apps
   - Create new app → From scratch
   - Select your workspace

2. **Enable Incoming Webhooks**:
   - Go to Incoming Webhooks
   - Turn on "Activate Incoming Webhooks"
   - Click "Add New Webhook to Workspace"
   - Select channel (e.g., #peds-analysis)
   - Copy webhook URL

### **Step 3: Set Environment Variables**

1. **Go to**: n8n Settings → **Environment Variables**
2. **Add Variables**:
   ```bash
   CLAUDE_API_KEY=your_claude_api_key_here
   SLACK_WEBHOOK_URL=your_slack_webhook_url_here
   ```

### **Step 4: Configure Workflow Nodes**

#### **Node: Get PEDS Tickets**
1. **Open node settings**
2. **Authentication**: Select `Jira-PEDS-Auth`
3. **Verify URL**: `https://netcoresolutions.atlassian.net/rest/api/3/search`

#### **Node: Claude Analysis** 
1. **Open node settings**
2. **Authentication**: Select `Claude-API-Auth`
3. **Verify URL**: `https://api.anthropic.com/v1/messages`

#### **Node: Add Jira Comment**
1. **Open node settings**
2. **Authentication**: Select `Jira-PEDS-Auth`
3. **Verify URL pattern**: `https://netcoresolutions.atlassian.net/rest/api/3/issue/{{ticket_key}}/comment`

#### **All Slack Notification Nodes**
1. **Open each Slack node**
2. **Update URL**: Use your Slack webhook URL
3. **Test**: Send test message to verify

### **Step 5: Test the Workflow**

#### **Manual Test**
1. **Click**: "Test workflow" button
2. **Or**: "Execute Workflow" manually
3. **Monitor**: Execution progress in real-time
4. **Check**: Slack channel for notifications

#### **Scheduled Test**
1. **Activate**: Toggle workflow to "Active"
2. **Wait**: For next scheduled execution (10 AM or 2 PM)
3. **Monitor**: Slack notifications for results

---

## **🔧 Detailed Configuration**

### **Schedule Configuration**
- **Cron Expression**: `0 10,14 * * 1-5`
- **Meaning**: 10:00 AM and 2:00 PM, Monday through Friday
- **Timezone**: Uses n8n server timezone

### **JQL Query Logic**
```javascript
// Generates dynamic JQL for last 24 hours
const now = new Date();
const yesterday = new Date(now.getTime() - (24 * 60 * 60 * 1000));
const startDate = yesterday.toISOString().split('T')[0];
const endDate = now.toISOString().split('T')[0];

const jql = `project = PEDS AND issuetype = Bug AND created >= "${startDate}" AND created <= "${endDate}" ORDER BY created DESC`;
```

### **Duplicate Detection Logic**
```javascript
// Check for existing analysis comments
const comments = ticket.fields.comment?.comments || [];
const hasAnalysis = comments.some(comment => 
  comment.body && comment.body.includes('🎫') && comment.body.includes('Analysis Report')
);
```

### **Claude Analysis Prompt**
The workflow sends a comprehensive prompt to Claude that includes:
- Complete ticket data (JSON format)
- Specific formatting requirements
- Analysis structure template
- Requirements for standardized output

### **Error Handling Scenarios**
- **No tickets found**: Sends Slack notification, ends gracefully
- **Claude API failure**: Logs error, sends detailed Slack alert
- **Jira API failure**: Captures error, sends diagnostic information
- **Analysis failure**: Continues with other tickets, reports failures

---

## **📊 Slack Notification Types**

### **1. Start Notification**
```
🚀 PEDS Analysis Started
📅 Date Range: 2025-08-06 to 2025-08-07
🔍 JQL: project = PEDS AND issuetype = Bug...
⏰ Started at: 2025-08-07T10:00:00Z
```

### **2. Individual Ticket Success**
```
✅ Analysis Complete
🎫 PEDS-10454: API timeout issue in contact endpoint
📝 Analysis added to Jira ticket
🔗 View: https://netcoresolutions.atlassian.net/browse/PEDS-10454
```

### **3. Skip Duplicate**
```
⏭️ Skipped Duplicate
🎫 PEDS-10455: Issue already analyzed
✅ Analysis already exists
```

### **4. Analysis Failed**
```
❌ Analysis Failed
🎫 PEDS-10456: Database connection timeout
🚨 Error: Claude API returned empty response
🔧 Action Needed: Check Claude API connectivity and quota
```

### **5. Final Summary**
```
🏁 PEDS Analysis Complete

📊 Summary:
• Total Tickets: 5
• ✅ Analyzed: 3
• ⏭️ Skipped (duplicates): 1
• ❌ Failed: 1

⏰ Duration: 10:00:00Z → 10:05:30Z

✅ Successfully Analyzed:
• PEDS-10454
• PEDS-10457
• PEDS-10458

❌ Failed Tickets:
• PEDS-10456
🔧 Action Required: Review failed tickets manually
```

---

## **🛠️ Troubleshooting**

### **Common Issues & Solutions**

#### **1. Workflow Import Fails**
```bash
Error: Invalid JSON format
```
**Solution**: 
- Ensure file is completely downloaded
- Check file encoding (should be UTF-8)
- Try importing in smaller browser window

#### **2. Jira Authentication Fails**
```bash
Error: 401 Unauthorized
```
**Solution**:
- Verify API token is current and valid
- Check username format (email address)
- Test credentials manually: `curl -u user:token https://netcoresolutions.atlassian.net/rest/api/3/myself`

#### **3. Claude API Fails**
```bash
Error: 429 Too Many Requests
```
**Solution**:
- Check Claude API rate limits
- Verify API key has sufficient credits
- Add delay between requests if needed

#### **4. Slack Notifications Not Working**
```bash
Error: Webhook URL invalid
```
**Solution**:
- Regenerate Slack webhook URL
- Check channel permissions
- Test webhook manually: `curl -X POST -H 'Content-type: application/json' --data '{"text":"Test"}' YOUR_WEBHOOK_URL`

#### **5. No Tickets Found**
```bash
JQL returns empty results
```
**Solution**:
- Check date range logic
- Verify project key ("PEDS")
- Test JQL in Jira directly
- Ensure tickets exist in the date range

### **Debug Mode**

To enable detailed logging:

1. **Go to**: Workflow Settings → **Execution Settings**
2. **Enable**: "Save execution progress"
3. **Set**: Log level to "Debug"
4. **Check**: Execution logs for detailed information

### **Manual Testing Commands**

#### Test Jira Connection:
```bash
curl -u ""your_email@example.com":YOUR_TOKEN" \
"https://netcoresolutions.atlassian.net/rest/api/3/search?jql=project=PEDS&maxResults=1"
```

#### Test Claude API:
```bash
curl -X POST https://api.anthropic.com/v1/messages \
-H "Content-Type: application/json" \
-H "x-api-key: YOUR_CLAUDE_KEY" \
-H "anthropic-version: 2023-06-01" \
-d '{"model":"claude-3-5-sonnet-20241022","max_tokens":100,"messages":[{"role":"user","content":"Hello"}]}'
```

#### Test Slack Webhook:
```bash
curl -X POST -H 'Content-type: application/json' \
--data '{"text":"Test from n8n setup"}' \
YOUR_SLACK_WEBHOOK_URL
```

---

## **🎯 Expected Behavior**

### **Normal Operation**
1. **10:00 AM & 2:00 PM**: Workflow triggers automatically
2. **JQL Generation**: Creates query for tickets from last 24 hours
3. **Ticket Retrieval**: Gets tickets from Jira
4. **Processing**: Each ticket processed individually
5. **Duplicate Check**: Skips tickets with existing analysis
6. **Claude Analysis**: Sends ticket data to Claude for analysis
7. **Jira Update**: Adds analysis comment to ticket
8. **Slack Updates**: Real-time notifications for each step
9. **Summary**: Final report with complete statistics

### **Performance Expectations**
- **Typical Runtime**: 2-5 minutes for 5-10 tickets
- **Claude Response Time**: 3-10 seconds per ticket
- **Jira API Calls**: ~3 per ticket (get, check comments, add comment)
- **Slack Notifications**: Real-time (immediate)

---

## **🔒 Security Considerations**

1. **API Keys**: Store in n8n environment variables, not in workflow
2. **Permissions**: Ensure Jira user has comment permissions on PEDS project
3. **Slack Channel**: Use dedicated channel for analysis notifications
4. **Rate Limits**: Monitor Claude API usage and costs
5. **Error Logs**: Avoid logging sensitive information in error messages

---

## **📈 Monitoring & Maintenance**

### **Daily Checks**
- Review Slack notifications for failures
- Check execution history in n8n
- Monitor Claude API usage/costs

### **Weekly Reviews**
- Analyze success/failure rates
- Review analysis quality
- Update prompts if needed

### **Monthly Maintenance**
- Update API tokens if needed
- Review and optimize workflow performance
- Archive old execution logs

---

## **🎉 You're Ready to Go!**

After completing these steps, your workflow will:
✅ Run automatically twice daily  
✅ Process new PEDS tickets with Claude analysis  
✅ Update Jira with comprehensive analysis  
✅ Send real-time Slack notifications  
✅ Handle errors gracefully  
✅ Provide complete execution summaries  

**Next Step**: Import the workflow and start with a manual test execution to verify everything works correctly!