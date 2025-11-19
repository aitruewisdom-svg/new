# N8N Integration Guide for CRM System

## Overview
This guide provides N8N workflow examples to integrate your chatbot and e-commerce platform with your Supabase CRM database.

---

## Table of Contents
1. [Setup & Configuration](#setup--configuration)
2. [Workflow 1: Chatbot Lead Capture](#workflow-1-chatbot-lead-capture)
3. [Workflow 2: E-commerce Order Sync](#workflow-2-e-commerce-order-sync)
4. [Workflow 3: Automated Follow-ups](#workflow-3-automated-follow-ups)
5. [Workflow 4: Lead Scoring Automation](#workflow-4-lead-scoring-automation)
6. [Workflow 5: Deal Pipeline Automation](#workflow-5-deal-pipeline-automation)

---

## Setup & Configuration

### 1. Supabase Credentials in N8N

Create a new credential in N8N for Supabase:
- **Type**: Supabase
- **Host**: Your Supabase project URL (e.g., `https://xxxxx.supabase.co`)
- **Service Role Key**: Your Supabase service role key (for server-side operations)

### 2. Environment Variables

Set these in your N8N environment:
```
SUPABASE_URL=https://xxxxx.supabase.co
SUPABASE_SERVICE_KEY=your_service_role_key
SUPABASE_ANON_KEY=your_anon_key
ORGANIZATION_ID=your_default_org_id
```

---

## Workflow 1: Chatbot Lead Capture

**Purpose**: Automatically create CRM clients from chatbot conversations

### Workflow Structure

```
1. Webhook Trigger (Chat Message Received)
   ↓
2. Check if Contact Exists (Supabase Query)
   ↓
3. IF Branch (Contact Exists?)
   ↓
4a. Update Existing Contact      4b. Create New Contact
   ↓                                 ↓
5. Check if CRM Client Exists    5. Create CRM Client
   ↓                                 ↓
6a. Update CRM Client            6b. Create New CRM Client
   ↓                                 ↓
7. Create Activity Record        7. Create Activity Record
   ↓                                 ↓
8. Update Lead Score             8. Set Initial Lead Score
   ↓                                 ↓
9. Send Response                 9. Send Response
```

### N8N Workflow JSON (Simplified)

#### Node 1: Webhook Trigger
```json
{
  "name": "Chatbot Webhook",
  "type": "n8n-nodes-base.webhook",
  "parameters": {
    "path": "chatbot-message",
    "responseMode": "responseNode",
    "httpMethod": "POST"
  }
}
```

#### Node 2: Check Contact Exists
```json
{
  "name": "Check Contact",
  "type": "n8n-nodes-base.supabase",
  "parameters": {
    "operation": "getAll",
    "tableId": "contacts",
    "returnAll": false,
    "filters": {
      "conditions": [
        {
          "column": "platform_user_id",
          "operator": "equals",
          "value": "={{ $json.body.sender_id }}"
        },
        {
          "column": "channel_id",
          "operator": "equals",
          "value": "={{ $json.body.channel_id }}"
        }
      ]
    }
  }
}
```

#### Node 3: Create/Update CRM Client
```json
{
  "name": "Create CRM Client",
  "type": "n8n-nodes-base.supabase",
  "parameters": {
    "operation": "insert",
    "tableId": "crm_clients",
    "fieldsUi": {
      "field": [
        {
          "fieldName": "organization_id",
          "fieldValue": "={{ $env.ORGANIZATION_ID }}"
        },
        {
          "fieldName": "contact_id",
          "fieldValue": "={{ $('Check Contact').item.json.id }}"
        },
        {
          "fieldName": "client_type",
          "fieldValue": "lead"
        },
        {
          "fieldName": "source",
          "fieldValue": "chatbot"
        },
        {
          "fieldName": "lifecycle_stage",
          "fieldValue": "lead"
        },
        {
          "fieldName": "lead_score",
          "fieldValue": "10"
        },
        {
          "fieldName": "email",
          "fieldValue": "={{ $json.body.email }}"
        },
        {
          "fieldName": "phone",
          "fieldValue": "={{ $json.body.phone }}"
        }
      ]
    }
  }
}
```

#### Node 4: Create Activity
```json
{
  "name": "Log Chatbot Activity",
  "type": "n8n-nodes-base.supabase",
  "parameters": {
    "operation": "insert",
    "tableId": "crm_activities",
    "fieldsUi": {
      "field": [
        {
          "fieldName": "organization_id",
          "fieldValue": "={{ $env.ORGANIZATION_ID }}"
        },
        {
          "fieldName": "client_id",
          "fieldValue": "={{ $('Create CRM Client').item.json.id }}"
        },
        {
          "fieldName": "activity_type",
          "fieldValue": "chatbot_interaction"
        },
        {
          "fieldName": "subject",
          "fieldValue": "Chatbot conversation"
        },
        {
          "fieldName": "description",
          "fieldValue": "={{ $json.body.message }}"
        },
        {
          "fieldName": "status",
          "fieldValue": "completed"
        },
        {
          "fieldName": "metadata",
          "fieldValue": "={{ JSON.stringify({ platform: $json.body.platform, session_id: $json.body.session_id }) }}"
        }
      ]
    }
  }
}
```

#### Node 5: Update Lead Score (Code Node)
```javascript
// Calculate lead score based on engagement
const client_id = $('Create CRM Client').item.json.id;
const message = $input.item.json.body.message;
const email_provided = $input.item.json.body.email ? true : false;
const phone_provided = $input.item.json.body.phone ? true : false;

let score_increase = 0;

// Scoring rules
if (email_provided) score_increase += 20;
if (phone_provided) score_increase += 15;
if (message.length > 50) score_increase += 5;
if (message.toLowerCase().includes('buy') || message.toLowerCase().includes('purchase')) {
  score_increase += 25;
}

return {
  client_id: client_id,
  score_increase: score_increase
};
```

#### Node 6: Update Score in Supabase
```json
{
  "name": "Update Lead Score",
  "type": "n8n-nodes-base.supabase",
  "parameters": {
    "operation": "update",
    "tableId": "crm_clients",
    "filterType": "manual",
    "filterValues": {
      "conditions": [
        {
          "column": "id",
          "operator": "equals",
          "value": "={{ $json.client_id }}"
        }
      ]
    },
    "fieldsUi": {
      "field": [
        {
          "fieldName": "lead_score",
          "fieldValue": "={{ $('Check Contact').item.json.lead_score + $json.score_increase }}"
        },
        {
          "fieldName": "lead_quality",
          "fieldValue": "={{ $('Check Contact').item.json.lead_score + $json.score_increase > 70 ? 'hot' : ($('Check Contact').item.json.lead_score + $json.score_increase > 40 ? 'warm' : 'cold') }}"
        }
      ]
    }
  }
}
```

---

## Workflow 2: E-commerce Order Sync

**Purpose**: Sync orders from your e-commerce platform to CRM

### Workflow Structure

```
1. E-commerce Webhook (New Order)
   ↓
2. Find/Create CRM Client by Email
   ↓
3. Create Order Record
   ↓
4. Check for Open Deal
   ↓
5. IF Deal Exists → Close as Won
   ↓
6. Update Client Revenue Metrics
   ↓
7. Refresh Analytics Views
   ↓
8. Send Confirmation
```

### Key Nodes

#### Node 1: E-commerce Webhook
```json
{
  "name": "Order Webhook",
  "type": "n8n-nodes-base.webhook",
  "parameters": {
    "path": "ecommerce-order",
    "httpMethod": "POST"
  }
}
```

#### Node 2: Find or Create Client
```javascript
// Code Node: Process order data
const orderData = $input.item.json.body;

return {
  email: orderData.customer.email,
  phone: orderData.customer.phone,
  company_name: orderData.customer.company || orderData.customer.name,
  ecommerce_customer_id: orderData.customer.id,
  order_total: orderData.total,
  order_number: orderData.order_number,
  items: orderData.line_items
};
```

#### Node 3: Upsert CRM Client
```json
{
  "name": "Upsert Client",
  "type": "n8n-nodes-base.supabase",
  "parameters": {
    "operation": "upsert",
    "tableId": "crm_clients",
    "fieldsUi": {
      "field": [
        {
          "fieldName": "organization_id",
          "fieldValue": "={{ $env.ORGANIZATION_ID }}"
        },
        {
          "fieldName": "ecommerce_customer_id",
          "fieldValue": "={{ $json.ecommerce_customer_id }}"
        },
        {
          "fieldName": "email",
          "fieldValue": "={{ $json.email }}"
        },
        {
          "fieldName": "phone",
          "fieldValue": "={{ $json.phone }}"
        },
        {
          "fieldName": "company_name",
          "fieldValue": "={{ $json.company_name }}"
        },
        {
          "fieldName": "client_type",
          "fieldValue": "customer"
        },
        {
          "fieldName": "lifecycle_stage",
          "fieldValue": "customer"
        },
        {
          "fieldName": "source",
          "fieldValue": "ecommerce"
        }
      ]
    }
  }
}
```

#### Node 4: Create Order
```json
{
  "name": "Create Order",
  "type": "n8n-nodes-base.supabase",
  "parameters": {
    "operation": "insert",
    "tableId": "crm_orders",
    "fieldsUi": {
      "field": [
        {
          "fieldName": "organization_id",
          "fieldValue": "={{ $env.ORGANIZATION_ID }}"
        },
        {
          "fieldName": "client_id",
          "fieldValue": "={{ $('Upsert Client').item.json.id }}"
        },
        {
          "fieldName": "order_number",
          "fieldValue": "={{ $('Process Order').item.json.order_number }}"
        },
        {
          "fieldName": "ecommerce_order_id",
          "fieldValue": "={{ $input.item.json.body.id }}"
        },
        {
          "fieldName": "total",
          "fieldValue": "={{ $('Process Order').item.json.order_total }}"
        },
        {
          "fieldName": "status",
          "fieldValue": "{{ $input.item.json.body.status }}"
        },
        {
          "fieldName": "items",
          "fieldValue": "={{ JSON.stringify($('Process Order').item.json.items) }}"
        }
      ]
    }
  }
}
```

#### Node 5: Close Related Deal
```json
{
  "name": "Find Open Deal",
  "type": "n8n-nodes-base.supabase",
  "parameters": {
    "operation": "getAll",
    "tableId": "crm_deals",
    "filters": {
      "conditions": [
        {
          "column": "client_id",
          "operator": "equals",
          "value": "={{ $('Upsert Client').item.json.id }}"
        },
        {
          "column": "stage",
          "operator": "not equals",
          "value": "closed_won"
        },
        {
          "column": "stage",
          "operator": "not equals",
          "value": "closed_lost"
        }
      ]
    }
  }
}
```

```json
{
  "name": "Close Deal as Won",
  "type": "n8n-nodes-base.supabase",
  "parameters": {
    "operation": "update",
    "tableId": "crm_deals",
    "filterType": "manual",
    "filterValues": {
      "conditions": [
        {
          "column": "id",
          "operator": "equals",
          "value": "={{ $('Find Open Deal').item.json.id }}"
        }
      ]
    },
    "fieldsUi": {
      "field": [
        {
          "fieldName": "stage",
          "fieldValue": "closed_won"
        },
        {
          "fieldName": "actual_close_date",
          "fieldValue": "={{ $now }}"
        },
        {
          "fieldName": "won_reason",
          "fieldValue": "Order placed via e-commerce"
        }
      ]
    }
  }
}
```

---

## Workflow 3: Automated Follow-ups

**Purpose**: Automatically send follow-up messages to clients based on schedule

### Workflow Structure

```
1. Schedule Trigger (Daily at 9 AM)
   ↓
2. Query Clients (next_follow_up_date = today)
   ↓
3. Loop Through Each Client
   ↓
4. Get Client's Preferred Channel
   ↓
5. Send Message via Channel
   ↓
6. Create Activity Record
   ↓
7. Update Next Follow-up Date (+7 days)
```

### Key Nodes

#### Node 1: Schedule Trigger
```json
{
  "name": "Daily Follow-up Check",
  "type": "n8n-nodes-base.scheduleTrigger",
  "parameters": {
    "rule": {
      "interval": [
        {
          "field": "cronExpression",
          "expression": "0 9 * * *"
        }
      ]
    }
  }
}
```

#### Node 2: Get Clients to Follow Up
```json
{
  "name": "Get Follow-up Clients",
  "type": "n8n-nodes-base.supabase",
  "parameters": {
    "operation": "getAll",
    "tableId": "crm_clients",
    "filters": {
      "conditions": [
        {
          "column": "organization_id",
          "operator": "equals",
          "value": "={{ $env.ORGANIZATION_ID }}"
        },
        {
          "column": "next_follow_up_date",
          "operator": "equals",
          "value": "={{ $now.toFormat('yyyy-MM-dd') }}"
        },
        {
          "column": "client_type",
          "operator": "in",
          "value": "lead,prospect"
        }
      ]
    }
  }
}
```

#### Node 3: Send Message Logic (Code)
```javascript
// Prepare follow-up message based on client stage
const client = $input.item.json;

let message = '';

switch(client.lifecycle_stage) {
  case 'lead':
    message = `Hi ${client.company_name || 'there'}! We noticed you showed interest in our products. Can we help you find what you're looking for?`;
    break;
  case 'mql':
    message = `Hello ${client.company_name}! Just following up on our previous conversation. Do you have any questions about our offerings?`;
    break;
  case 'sql':
    message = `Hi! We're ready to prepare a customized proposal for ${client.company_name}. When would be a good time to discuss?`;
    break;
  default:
    message = `Following up with ${client.company_name}`;
}

return {
  client_id: client.id,
  contact_id: client.contact_id,
  message: message,
  channel_id: client.channel_id
};
```

#### Node 4: Send via Channel (HTTP Request to your messaging API)
```json
{
  "name": "Send Message",
  "type": "n8n-nodes-base.httpRequest",
  "parameters": {
    "method": "POST",
    "url": "{{ your_messaging_api_endpoint }}",
    "authentication": "genericCredentialType",
    "jsonParameters": true,
    "options": {
      "body": {
        "channel_id": "={{ $json.channel_id }}",
        "contact_id": "={{ $json.contact_id }}",
        "message": "={{ $json.message }}"
      }
    }
  }
}
```

#### Node 5: Log Activity
```json
{
  "name": "Create Follow-up Activity",
  "type": "n8n-nodes-base.supabase",
  "parameters": {
    "operation": "insert",
    "tableId": "crm_activities",
    "fieldsUi": {
      "field": [
        {
          "fieldName": "organization_id",
          "fieldValue": "={{ $env.ORGANIZATION_ID }}"
        },
        {
          "fieldName": "client_id",
          "fieldValue": "={{ $('Send Message').item.json.client_id }}"
        },
        {
          "fieldName": "activity_type",
          "fieldValue": "email"
        },
        {
          "fieldName": "subject",
          "fieldValue": "Automated follow-up"
        },
        {
          "fieldName": "description",
          "fieldValue": "={{ $('Send Message').item.json.message }}"
        },
        {
          "fieldName": "status",
          "fieldValue": "completed"
        }
      ]
    }
  }
}
```

#### Node 6: Update Next Follow-up Date
```json
{
  "name": "Schedule Next Follow-up",
  "type": "n8n-nodes-base.supabase",
  "parameters": {
    "operation": "update",
    "tableId": "crm_clients",
    "filterType": "manual",
    "filterValues": {
      "conditions": [
        {
          "column": "id",
          "operator": "equals",
          "value": "={{ $('Send Message').item.json.client_id }}"
        }
      ]
    },
    "fieldsUi": {
      "field": [
        {
          "fieldName": "next_follow_up_date",
          "fieldValue": "={{ $now.plus({ days: 7 }).toISODate() }}"
        }
      ]
    }
  }
}
```

---

## Workflow 4: Lead Scoring Automation

**Purpose**: Automatically score leads based on engagement and behavior

### Scoring Rules

```javascript
// Code Node: Calculate Lead Score
const client = $('Get Client').item.json;
const activities = $('Get Activities').all();

let score = 0;

// Base scoring
if (client.email) score += 10;
if (client.phone) score += 10;
if (client.company_name) score += 5;

// Activity scoring
const chatbot_interactions = activities.filter(a => a.activity_type === 'chatbot_interaction').length;
const website_visits = activities.filter(a => a.activity_type === 'website_visit').length;
const email_opens = activities.filter(a => a.activity_type === 'email' && a.metadata?.opened).length;

score += Math.min(chatbot_interactions * 5, 25); // Max 25 points
score += Math.min(website_visits * 3, 15); // Max 15 points
score += email_opens * 2;

// Engagement recency (last 7 days)
const recent_activities = activities.filter(a => {
  const created = new Date(a.created_at);
  const week_ago = new Date();
  week_ago.setDate(week_ago.getDate() - 7);
  return created > week_ago;
});

if (recent_activities.length > 0) {
  score += 20;
}

// Intent signals
const intent_keywords = ['buy', 'purchase', 'price', 'demo', 'trial'];
const has_intent = activities.some(a => {
  if (!a.description) return false;
  return intent_keywords.some(keyword =>
    a.description.toLowerCase().includes(keyword)
  );
});

if (has_intent) score += 30;

// Determine quality
let quality = 'cold';
if (score >= 70) quality = 'hot';
else if (score >= 40) quality = 'warm';

return {
  client_id: client.id,
  score: Math.min(score, 100), // Cap at 100
  quality: quality
};
```

---

## Workflow 5: Deal Pipeline Automation

**Purpose**: Automatically move deals through pipeline based on conditions

### Auto-progression Rules

```javascript
// Code Node: Check Deal Progression
const deal = $input.item.json;
const client = $('Get Client').item.json;
const activities = $('Get Activities').all();

let new_stage = deal.stage;
let reason = '';

// Qualification → Proposal
if (deal.stage === 'qualification') {
  if (client.lead_score >= 70) {
    new_stage = 'proposal';
    reason = 'Lead score threshold reached';
  }
}

// Proposal → Negotiation
if (deal.stage === 'proposal') {
  const proposal_sent = activities.some(a =>
    a.subject && a.subject.toLowerCase().includes('proposal')
  );
  const client_responded = activities.some(a =>
    a.activity_type === 'email' &&
    new Date(a.created_at) > new Date(proposal_sent?.created_at || 0)
  );

  if (proposal_sent && client_responded) {
    new_stage = 'negotiation';
    reason = 'Client responded to proposal';
  }
}

// Auto-mark as lost if no activity for 60 days
const last_activity = activities.sort((a, b) =>
  new Date(b.created_at) - new Date(a.created_at)
)[0];

if (last_activity) {
  const days_since_activity = Math.floor(
    (new Date() - new Date(last_activity.created_at)) / (1000 * 60 * 60 * 24)
  );

  if (days_since_activity > 60 && !['closed_won', 'closed_lost'].includes(deal.stage)) {
    new_stage = 'closed_lost';
    reason = 'No activity for 60 days';
  }
}

return {
  deal_id: deal.id,
  current_stage: deal.stage,
  new_stage: new_stage,
  should_update: new_stage !== deal.stage,
  reason: reason
};
```

---

## Best Practices

### 1. Error Handling
Always add error handling nodes after critical operations:
```json
{
  "name": "Error Handler",
  "type": "n8n-nodes-base.noOp",
  "onError": "continueErrorOutput"
}
```

### 2. Rate Limiting
Add delays between bulk operations to avoid API limits:
```json
{
  "name": "Wait",
  "type": "n8n-nodes-base.wait",
  "parameters": {
    "time": 1,
    "unit": "seconds"
  }
}
```

### 3. Logging
Log all important actions for debugging:
```json
{
  "name": "Log Action",
  "type": "n8n-nodes-base.supabase",
  "parameters": {
    "operation": "insert",
    "tableId": "system_logs",
    "fieldsUi": {
      "field": [
        {
          "fieldName": "workflow_name",
          "fieldValue": "={{ $workflow.name }}"
        },
        {
          "fieldName": "action",
          "fieldValue": "Created new client"
        },
        {
          "fieldName": "details",
          "fieldValue": "={{ JSON.stringify($json) }}"
        }
      ]
    }
  }
}
```

### 4. Testing
Always test workflows with sample data before going live.

### 5. Monitoring
Set up alerts for failed workflows in N8N settings.

---

## Common Supabase RPC Calls

### Call Analytics Refresh
```json
{
  "name": "Refresh Analytics",
  "type": "n8n-nodes-base.supabase",
  "parameters": {
    "operation": "rpc",
    "function": "refresh_all_analytics"
  }
}
```

### Get Dashboard Summary
```json
{
  "name": "Get Dashboard Data",
  "type": "n8n-nodes-base.supabase",
  "parameters": {
    "operation": "rpc",
    "function": "get_crm_dashboard_summary",
    "parameters": {
      "org_id": "={{ $env.ORGANIZATION_ID }}"
    }
  }
}
```

---

## Webhook Security

Always validate webhook signatures:

```javascript
// Code Node: Validate Webhook
const crypto = require('crypto');

const payload = JSON.stringify($input.item.json.body);
const signature = $input.item.json.headers['x-signature'];
const secret = $env.WEBHOOK_SECRET;

const expectedSignature = crypto
  .createHmac('sha256', secret)
  .update(payload)
  .digest('hex');

if (signature !== expectedSignature) {
  throw new Error('Invalid webhook signature');
}

return $input.item.json;
```

---

## Next Steps

1. Import these workflows into your N8N instance
2. Configure Supabase credentials
3. Test each workflow with sample data
4. Set up error notifications
5. Monitor workflow executions
6. Optimize based on your specific needs

---

**Questions?** Refer to:
- N8N Documentation: https://docs.n8n.io/
- Supabase API: https://supabase.com/docs/reference/javascript/
