# CRM Database & Analytics Plan for Supabase

## Overview
This plan extends your existing multi-channel messaging system with comprehensive CRM and analytics capabilities for managing e-commerce clients, deals, and business intelligence.

---

## 1. Current Schema Analysis

### Existing Tables (Foundation)
- ✅ `organizations` - Multi-tenant structure
- ✅ `profiles` - User management
- ✅ `channels` - Multi-platform communication (WhatsApp, FB, etc.)
- ✅ `contacts` - Customer contact records with interaction tracking
- ✅ `messages` - Full message history with AI/agent tracking

### Integration Points
Your existing `contacts` table will serve as the foundation. We'll extend it with CRM-specific data while maintaining the messaging functionality.

---

## 2. CRM Schema Design

### 2.1 Core CRM Tables

#### Table: `crm_clients`
Extends contacts with full CRM capabilities.

```sql
CREATE TABLE public.crm_clients (
  id UUID PRIMARY KEY DEFAULT extensions.uuid_generate_v4(),
  organization_id UUID NOT NULL REFERENCES public.organizations(id) ON DELETE CASCADE,
  contact_id UUID REFERENCES public.contacts(id) ON DELETE SET NULL,

  -- Client Information
  client_type TEXT NOT NULL DEFAULT 'lead' CHECK (client_type IN ('lead', 'prospect', 'customer', 'partner', 'inactive')),
  company_name TEXT,
  email TEXT,
  phone TEXT,
  secondary_phone TEXT,
  address JSONB, -- {street, city, state, country, postal_code}

  -- E-commerce Integration
  ecommerce_customer_id TEXT, -- Link to your e-commerce platform
  total_orders INTEGER DEFAULT 0,
  total_revenue NUMERIC(12, 2) DEFAULT 0,
  average_order_value NUMERIC(12, 2) DEFAULT 0,

  -- Lead Source & Attribution
  source TEXT, -- 'website', 'chatbot', 'referral', 'social_media', etc.
  source_details JSONB, -- Additional attribution data
  utm_data JSONB, -- {campaign, source, medium, content, term}

  -- Lifecycle
  lifecycle_stage TEXT DEFAULT 'lead' CHECK (lifecycle_stage IN ('lead', 'mql', 'sql', 'opportunity', 'customer', 'evangelist', 'churned')),
  lead_score INTEGER DEFAULT 0,
  lead_quality TEXT CHECK (lead_quality IN ('hot', 'warm', 'cold')),

  -- Relationship
  assigned_to UUID REFERENCES public.profiles(id) ON DELETE SET NULL,
  tags TEXT[],
  custom_fields JSONB,

  -- Tracking
  first_contact_date TIMESTAMPTZ DEFAULT NOW(),
  last_contact_date TIMESTAMPTZ,
  next_follow_up_date TIMESTAMPTZ,

  -- Timestamps
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

  CONSTRAINT unique_ecommerce_customer UNIQUE (organization_id, ecommerce_customer_id)
);

CREATE INDEX idx_crm_clients_organization ON public.crm_clients(organization_id);
CREATE INDEX idx_crm_clients_contact ON public.crm_clients(contact_id);
CREATE INDEX idx_crm_clients_type ON public.crm_clients(client_type);
CREATE INDEX idx_crm_clients_assigned ON public.crm_clients(assigned_to);
CREATE INDEX idx_crm_clients_lifecycle ON public.crm_clients(lifecycle_stage);
```

#### Table: `crm_deals`
Sales pipeline and opportunity tracking.

```sql
CREATE TABLE public.crm_deals (
  id UUID PRIMARY KEY DEFAULT extensions.uuid_generate_v4(),
  organization_id UUID NOT NULL REFERENCES public.organizations(id) ON DELETE CASCADE,
  client_id UUID NOT NULL REFERENCES public.crm_clients(id) ON DELETE CASCADE,

  -- Deal Information
  name TEXT NOT NULL,
  description TEXT,
  deal_value NUMERIC(12, 2) NOT NULL DEFAULT 0,
  currency TEXT NOT NULL DEFAULT 'USD',

  -- Pipeline
  stage TEXT NOT NULL DEFAULT 'prospecting' CHECK (stage IN (
    'prospecting', 'qualification', 'proposal', 'negotiation',
    'closed_won', 'closed_lost'
  )),
  probability INTEGER DEFAULT 0 CHECK (probability >= 0 AND probability <= 100),
  expected_close_date DATE,
  actual_close_date DATE,

  -- Products/Services
  products JSONB, -- [{product_id, quantity, price, discount}]

  -- Ownership
  owner_id UUID REFERENCES public.profiles(id) ON DELETE SET NULL,

  -- Loss/Win Tracking
  lost_reason TEXT,
  lost_reason_details TEXT,
  won_reason TEXT,
  competitor TEXT,

  -- Tracking
  tags TEXT[],
  custom_fields JSONB,

  -- Timestamps
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  stage_changed_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_crm_deals_organization ON public.crm_deals(organization_id);
CREATE INDEX idx_crm_deals_client ON public.crm_deals(client_id);
CREATE INDEX idx_crm_deals_stage ON public.crm_deals(stage);
CREATE INDEX idx_crm_deals_owner ON public.crm_deals(owner_id);
CREATE INDEX idx_crm_deals_close_date ON public.crm_deals(expected_close_date);
```

#### Table: `crm_deal_stages_history`
Track deal progression through pipeline.

```sql
CREATE TABLE public.crm_deal_stages_history (
  id UUID PRIMARY KEY DEFAULT extensions.uuid_generate_v4(),
  organization_id UUID NOT NULL REFERENCES public.organizations(id) ON DELETE CASCADE,
  deal_id UUID NOT NULL REFERENCES public.crm_deals(id) ON DELETE CASCADE,

  from_stage TEXT,
  to_stage TEXT NOT NULL,
  changed_by UUID REFERENCES public.profiles(id) ON DELETE SET NULL,
  notes TEXT,

  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_deal_stages_history_deal ON public.crm_deal_stages_history(deal_id);
```

#### Table: `crm_products`
Product/service catalog for your e-commerce.

```sql
CREATE TABLE public.crm_products (
  id UUID PRIMARY KEY DEFAULT extensions.uuid_generate_v4(),
  organization_id UUID NOT NULL REFERENCES public.organizations(id) ON DELETE CASCADE,

  -- Product Info
  name TEXT NOT NULL,
  description TEXT,
  sku TEXT,
  category TEXT,

  -- Pricing
  price NUMERIC(12, 2) NOT NULL DEFAULT 0,
  cost NUMERIC(12, 2),
  currency TEXT NOT NULL DEFAULT 'USD',

  -- E-commerce Integration
  ecommerce_product_id TEXT,

  -- Status
  is_active BOOLEAN NOT NULL DEFAULT TRUE,

  -- Metadata
  custom_fields JSONB,

  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

  CONSTRAINT unique_ecommerce_product UNIQUE (organization_id, ecommerce_product_id)
);

CREATE INDEX idx_crm_products_organization ON public.crm_products(organization_id);
```

#### Table: `crm_orders`
E-commerce order tracking linked to CRM.

```sql
CREATE TABLE public.crm_orders (
  id UUID PRIMARY KEY DEFAULT extensions.uuid_generate_v4(),
  organization_id UUID NOT NULL REFERENCES public.organizations(id) ON DELETE CASCADE,
  client_id UUID NOT NULL REFERENCES public.crm_clients(id) ON DELETE CASCADE,
  deal_id UUID REFERENCES public.crm_deals(id) ON DELETE SET NULL,

  -- Order Info
  order_number TEXT NOT NULL,
  ecommerce_order_id TEXT, -- Link to your e-commerce platform

  -- Financial
  subtotal NUMERIC(12, 2) NOT NULL DEFAULT 0,
  tax NUMERIC(12, 2) DEFAULT 0,
  shipping NUMERIC(12, 2) DEFAULT 0,
  discount NUMERIC(12, 2) DEFAULT 0,
  total NUMERIC(12, 2) NOT NULL DEFAULT 0,
  currency TEXT NOT NULL DEFAULT 'USD',

  -- Status
  status TEXT NOT NULL DEFAULT 'pending' CHECK (status IN (
    'pending', 'processing', 'shipped', 'delivered', 'cancelled', 'refunded'
  )),

  -- Items
  items JSONB, -- [{product_id, name, quantity, price, total}]

  -- Shipping
  shipping_address JSONB,
  tracking_number TEXT,

  -- Dates
  order_date TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  shipped_date TIMESTAMPTZ,
  delivered_date TIMESTAMPTZ,

  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

  CONSTRAINT unique_order_number UNIQUE (organization_id, order_number)
);

CREATE INDEX idx_crm_orders_organization ON public.crm_orders(organization_id);
CREATE INDEX idx_crm_orders_client ON public.crm_orders(client_id);
CREATE INDEX idx_crm_orders_status ON public.crm_orders(status);
CREATE INDEX idx_crm_orders_date ON public.crm_orders(order_date);
```

#### Table: `crm_activities`
Track all activities, tasks, and interactions.

```sql
CREATE TABLE public.crm_activities (
  id UUID PRIMARY KEY DEFAULT extensions.uuid_generate_v4(),
  organization_id UUID NOT NULL REFERENCES public.organizations(id) ON DELETE CASCADE,
  client_id UUID REFERENCES public.crm_clients(id) ON DELETE CASCADE,
  deal_id UUID REFERENCES public.crm_deals(id) ON DELETE CASCADE,
  message_id UUID REFERENCES public.messages(id) ON DELETE SET NULL,

  -- Activity Info
  activity_type TEXT NOT NULL CHECK (activity_type IN (
    'call', 'email', 'meeting', 'task', 'note', 'chatbot_interaction', 'website_visit'
  )),
  subject TEXT NOT NULL,
  description TEXT,

  -- Task Management
  status TEXT DEFAULT 'pending' CHECK (status IN ('pending', 'completed', 'cancelled')),
  priority TEXT CHECK (priority IN ('low', 'medium', 'high', 'urgent')),
  due_date TIMESTAMPTZ,
  completed_at TIMESTAMPTZ,

  -- Assignment
  assigned_to UUID REFERENCES public.profiles(id) ON DELETE SET NULL,
  created_by UUID REFERENCES public.profiles(id) ON DELETE SET NULL,

  -- Metadata
  metadata JSONB, -- Additional data like call duration, email opens, etc.

  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_crm_activities_organization ON public.crm_activities(organization_id);
CREATE INDEX idx_crm_activities_client ON public.crm_activities(client_id);
CREATE INDEX idx_crm_activities_deal ON public.crm_activities(deal_id);
CREATE INDEX idx_crm_activities_type ON public.crm_activities(activity_type);
CREATE INDEX idx_crm_activities_assigned ON public.crm_activities(assigned_to);
CREATE INDEX idx_crm_activities_due ON public.crm_activities(due_date);
```

#### Table: `crm_notes`
Detailed notes about clients, deals, and interactions.

```sql
CREATE TABLE public.crm_notes (
  id UUID PRIMARY KEY DEFAULT extensions.uuid_generate_v4(),
  organization_id UUID NOT NULL REFERENCES public.organizations(id) ON DELETE CASCADE,
  client_id UUID REFERENCES public.crm_clients(id) ON DELETE CASCADE,
  deal_id UUID REFERENCES public.crm_deals(id) ON DELETE CASCADE,

  -- Note Content
  title TEXT,
  content TEXT NOT NULL,
  note_type TEXT CHECK (note_type IN ('general', 'call_log', 'meeting_summary', 'important')),

  -- Metadata
  is_pinned BOOLEAN DEFAULT FALSE,
  tags TEXT[],

  -- Authorship
  created_by UUID REFERENCES public.profiles(id) ON DELETE SET NULL,

  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_crm_notes_organization ON public.crm_notes(organization_id);
CREATE INDEX idx_crm_notes_client ON public.crm_notes(client_id);
CREATE INDEX idx_crm_notes_deal ON public.crm_notes(deal_id);
```

#### Table: `crm_tags`
Centralized tag management for categorization.

```sql
CREATE TABLE public.crm_tags (
  id UUID PRIMARY KEY DEFAULT extensions.uuid_generate_v4(),
  organization_id UUID NOT NULL REFERENCES public.organizations(id) ON DELETE CASCADE,

  name TEXT NOT NULL,
  color TEXT DEFAULT '#3B82F6',
  category TEXT, -- 'client', 'deal', 'product', 'general'

  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

  CONSTRAINT unique_tag_per_org UNIQUE (organization_id, name)
);

CREATE INDEX idx_crm_tags_organization ON public.crm_tags(organization_id);
```

---

## 3. Analytics Schema Design

### 3.1 Materialized Views for Performance

#### View: `analytics_deal_metrics`
Real-time deal pipeline metrics.

```sql
CREATE MATERIALIZED VIEW public.analytics_deal_metrics AS
SELECT
  d.organization_id,
  d.stage,
  d.owner_id,
  COUNT(*) as deal_count,
  SUM(d.deal_value) as total_value,
  AVG(d.deal_value) as avg_deal_size,
  SUM(CASE WHEN d.stage = 'closed_won' THEN d.deal_value ELSE 0 END) as won_value,
  SUM(CASE WHEN d.stage = 'closed_lost' THEN d.deal_value ELSE 0 END) as lost_value,
  AVG(d.probability) as avg_probability,
  AVG(EXTRACT(EPOCH FROM (COALESCE(d.actual_close_date::timestamptz, NOW()) - d.created_at)) / 86400) as avg_deal_cycle_days,
  DATE_TRUNC('month', d.created_at) as period_month
FROM public.crm_deals d
GROUP BY d.organization_id, d.stage, d.owner_id, DATE_TRUNC('month', d.created_at);

CREATE UNIQUE INDEX idx_analytics_deal_metrics ON public.analytics_deal_metrics(organization_id, stage, COALESCE(owner_id, '00000000-0000-0000-0000-000000000000'::uuid), period_month);
```

#### View: `analytics_client_metrics`
Client acquisition and lifecycle metrics.

```sql
CREATE MATERIALIZED VIEW public.analytics_client_metrics AS
SELECT
  c.organization_id,
  c.lifecycle_stage,
  c.client_type,
  c.source,
  c.assigned_to,
  COUNT(*) as client_count,
  SUM(c.total_revenue) as total_revenue,
  AVG(c.total_revenue) as avg_revenue_per_client,
  AVG(c.total_orders) as avg_orders_per_client,
  AVG(c.average_order_value) as avg_order_value,
  AVG(c.lead_score) as avg_lead_score,
  DATE_TRUNC('month', c.created_at) as period_month
FROM public.crm_clients c
GROUP BY c.organization_id, c.lifecycle_stage, c.client_type, c.source, c.assigned_to, DATE_TRUNC('month', c.created_at);

CREATE UNIQUE INDEX idx_analytics_client_metrics ON public.analytics_client_metrics(
  organization_id,
  COALESCE(lifecycle_stage, 'unknown'),
  COALESCE(client_type, 'unknown'),
  COALESCE(source, 'unknown'),
  COALESCE(assigned_to, '00000000-0000-0000-0000-000000000000'::uuid),
  period_month
);
```

#### View: `analytics_revenue_metrics`
Revenue tracking and forecasting.

```sql
CREATE MATERIALIZED VIEW public.analytics_revenue_metrics AS
SELECT
  o.organization_id,
  SUM(o.total) as total_revenue,
  COUNT(DISTINCT o.client_id) as unique_customers,
  COUNT(*) as order_count,
  AVG(o.total) as avg_order_value,
  SUM(CASE WHEN o.status = 'delivered' THEN o.total ELSE 0 END) as delivered_revenue,
  SUM(CASE WHEN o.status = 'cancelled' OR o.status = 'refunded' THEN o.total ELSE 0 END) as lost_revenue,
  DATE_TRUNC('day', o.order_date) as period_day,
  DATE_TRUNC('week', o.order_date) as period_week,
  DATE_TRUNC('month', o.order_date) as period_month,
  DATE_TRUNC('year', o.order_date) as period_year
FROM public.crm_orders o
GROUP BY o.organization_id,
  DATE_TRUNC('day', o.order_date),
  DATE_TRUNC('week', o.order_date),
  DATE_TRUNC('month', o.order_date),
  DATE_TRUNC('year', o.order_date);

CREATE UNIQUE INDEX idx_analytics_revenue_metrics ON public.analytics_revenue_metrics(organization_id, period_day);
```

#### View: `analytics_channel_performance`
Multi-channel communication effectiveness.

```sql
CREATE MATERIALIZED VIEW public.analytics_channel_performance AS
SELECT
  ch.organization_id,
  ch.id as channel_id,
  ch.name as channel_name,
  ch.platform,
  COUNT(DISTINCT c.id) as total_contacts,
  COUNT(DISTINCT m.id) as total_messages,
  COUNT(DISTINCT CASE WHEN m.sender_type = 'user' THEN m.id END) as incoming_messages,
  COUNT(DISTINCT CASE WHEN m.sender_type IN ('agent', 'ai') THEN m.id END) as outgoing_messages,
  COUNT(DISTINCT CASE WHEN m.sender_type = 'ai' THEN m.id END) as ai_responses,
  AVG(EXTRACT(EPOCH FROM (m.sent_at - LAG(m.sent_at) OVER (PARTITION BY m.contact_id ORDER BY m.sent_at))) / 60) as avg_response_time_minutes,
  DATE_TRUNC('month', m.sent_at) as period_month
FROM public.channels ch
LEFT JOIN public.contacts c ON c.channel_id = ch.id
LEFT JOIN public.messages m ON m.channel_id = ch.id
GROUP BY ch.organization_id, ch.id, ch.name, ch.platform, DATE_TRUNC('month', m.sent_at);

CREATE UNIQUE INDEX idx_analytics_channel_performance ON public.analytics_channel_performance(organization_id, channel_id, period_month);
```

#### View: `analytics_chatbot_effectiveness`
N8N chatbot performance metrics.

```sql
CREATE MATERIALIZED VIEW public.analytics_chatbot_effectiveness AS
SELECT
  a.organization_id,
  COUNT(DISTINCT a.client_id) as unique_clients_engaged,
  COUNT(*) as total_chatbot_interactions,
  COUNT(DISTINCT CASE WHEN a.status = 'completed' THEN a.client_id END) as successful_interactions,
  AVG(EXTRACT(EPOCH FROM (a.completed_at - a.created_at)) / 60) as avg_interaction_duration_minutes,
  DATE_TRUNC('day', a.created_at) as period_day
FROM public.crm_activities a
WHERE a.activity_type = 'chatbot_interaction'
GROUP BY a.organization_id, DATE_TRUNC('day', a.created_at);

CREATE UNIQUE INDEX idx_analytics_chatbot_effectiveness ON public.analytics_chatbot_effectiveness(organization_id, period_day);
```

### 3.2 Analytical Functions

#### Function: Calculate Customer Lifetime Value (CLV)

```sql
CREATE OR REPLACE FUNCTION public.calculate_client_ltv(client_uuid UUID)
RETURNS NUMERIC AS $$
DECLARE
  ltv NUMERIC;
BEGIN
  SELECT
    COALESCE(SUM(total), 0) as lifetime_value
  INTO ltv
  FROM public.crm_orders
  WHERE client_id = client_uuid
    AND status NOT IN ('cancelled', 'refunded');

  RETURN ltv;
END;
$$ LANGUAGE plpgsql STABLE;
```

#### Function: Calculate Win Rate

```sql
CREATE OR REPLACE FUNCTION public.calculate_win_rate(org_id UUID, start_date TIMESTAMPTZ DEFAULT NULL, end_date TIMESTAMPTZ DEFAULT NULL)
RETURNS NUMERIC AS $$
DECLARE
  win_rate NUMERIC;
BEGIN
  SELECT
    CASE
      WHEN COUNT(*) = 0 THEN 0
      ELSE (COUNT(*) FILTER (WHERE stage = 'closed_won')::NUMERIC / COUNT(*)::NUMERIC) * 100
    END
  INTO win_rate
  FROM public.crm_deals
  WHERE organization_id = org_id
    AND stage IN ('closed_won', 'closed_lost')
    AND (start_date IS NULL OR created_at >= start_date)
    AND (end_date IS NULL OR created_at <= end_date);

  RETURN ROUND(win_rate, 2);
END;
$$ LANGUAGE plpgsql STABLE;
```

#### Function: Refresh All Analytics Views

```sql
CREATE OR REPLACE FUNCTION public.refresh_all_analytics()
RETURNS void AS $$
BEGIN
  REFRESH MATERIALIZED VIEW CONCURRENTLY public.analytics_deal_metrics;
  REFRESH MATERIALIZED VIEW CONCURRENTLY public.analytics_client_metrics;
  REFRESH MATERIALIZED VIEW CONCURRENTLY public.analytics_revenue_metrics;
  REFRESH MATERIALIZED VIEW CONCURRENTLY public.analytics_channel_performance;
  REFRESH MATERIALIZED VIEW CONCURRENTLY public.analytics_chatbot_effectiveness;
END;
$$ LANGUAGE plpgsql;
```

---

## 4. Triggers & Automation

### 4.1 Auto-update Client Revenue

```sql
CREATE OR REPLACE FUNCTION public.update_client_revenue()
RETURNS TRIGGER AS $$
BEGIN
  UPDATE public.crm_clients
  SET
    total_orders = (
      SELECT COUNT(*)
      FROM public.crm_orders
      WHERE client_id = NEW.client_id
        AND status NOT IN ('cancelled', 'refunded')
    ),
    total_revenue = (
      SELECT COALESCE(SUM(total), 0)
      FROM public.crm_orders
      WHERE client_id = NEW.client_id
        AND status NOT IN ('cancelled', 'refunded')
    ),
    average_order_value = (
      SELECT COALESCE(AVG(total), 0)
      FROM public.crm_orders
      WHERE client_id = NEW.client_id
        AND status NOT IN ('cancelled', 'refunded')
    ),
    last_contact_date = NOW(),
    updated_at = NOW()
  WHERE id = NEW.client_id;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_client_revenue
AFTER INSERT OR UPDATE ON public.crm_orders
FOR EACH ROW
EXECUTE FUNCTION public.update_client_revenue();
```

### 4.2 Track Deal Stage Changes

```sql
CREATE OR REPLACE FUNCTION public.track_deal_stage_change()
RETURNS TRIGGER AS $$
BEGIN
  IF OLD.stage IS DISTINCT FROM NEW.stage THEN
    INSERT INTO public.crm_deal_stages_history (
      organization_id, deal_id, from_stage, to_stage, changed_by
    ) VALUES (
      NEW.organization_id, NEW.id, OLD.stage, NEW.stage, auth.uid()
    );

    NEW.stage_changed_at = NOW();
  END IF;

  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_track_deal_stage_change
BEFORE UPDATE ON public.crm_deals
FOR EACH ROW
EXECUTE FUNCTION public.track_deal_stage_change();
```

### 4.3 Auto-create Activity from Messages

```sql
CREATE OR REPLACE FUNCTION public.create_activity_from_message()
RETURNS TRIGGER AS $$
DECLARE
  client_record UUID;
BEGIN
  -- Find related CRM client from contact
  SELECT id INTO client_record
  FROM public.crm_clients
  WHERE contact_id = NEW.contact_id
  LIMIT 1;

  IF client_record IS NOT NULL THEN
    INSERT INTO public.crm_activities (
      organization_id,
      client_id,
      message_id,
      activity_type,
      subject,
      description,
      status,
      created_by
    ) VALUES (
      NEW.organization_id,
      client_record,
      NEW.id,
      CASE
        WHEN NEW.sender_type = 'ai' THEN 'chatbot_interaction'
        ELSE 'email'
      END,
      'Message from ' || (SELECT platform FROM public.channels WHERE id = NEW.channel_id),
      LEFT(NEW.text_content, 500),
      'completed',
      auth.uid()
    );
  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_create_activity_from_message
AFTER INSERT ON public.messages
FOR EACH ROW
WHEN (NEW.sender_type IN ('user', 'ai'))
EXECUTE FUNCTION public.create_activity_from_message();
```

### 4.4 Update Last Contact Date

```sql
CREATE OR REPLACE FUNCTION public.update_last_contact()
RETURNS TRIGGER AS $$
BEGIN
  UPDATE public.crm_clients
  SET last_contact_date = NEW.created_at
  WHERE id = NEW.client_id;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_last_contact
AFTER INSERT ON public.crm_activities
FOR EACH ROW
EXECUTE FUNCTION public.update_last_contact();
```

---

## 5. Row-Level Security (RLS) Policies

```sql
-- Enable RLS on all CRM tables
ALTER TABLE public.crm_clients ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.crm_deals ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.crm_deal_stages_history ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.crm_products ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.crm_orders ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.crm_activities ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.crm_notes ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.crm_tags ENABLE ROW LEVEL SECURITY;

-- Apply organization-level policies
CREATE POLICY "Users can manage CRM clients in their organization"
  ON public.crm_clients FOR ALL
  USING (organization_id = get_my_organization_id())
  WITH CHECK (organization_id = get_my_organization_id());

CREATE POLICY "Users can manage deals in their organization"
  ON public.crm_deals FOR ALL
  USING (organization_id = get_my_organization_id())
  WITH CHECK (organization_id = get_my_organization_id());

CREATE POLICY "Users can view deal history in their organization"
  ON public.crm_deal_stages_history FOR ALL
  USING (organization_id = get_my_organization_id())
  WITH CHECK (organization_id = get_my_organization_id());

CREATE POLICY "Users can manage products in their organization"
  ON public.crm_products FOR ALL
  USING (organization_id = get_my_organization_id())
  WITH CHECK (organization_id = get_my_organization_id());

CREATE POLICY "Users can manage orders in their organization"
  ON public.crm_orders FOR ALL
  USING (organization_id = get_my_organization_id())
  WITH CHECK (organization_id = get_my_organization_id());

CREATE POLICY "Users can manage activities in their organization"
  ON public.crm_activities FOR ALL
  USING (organization_id = get_my_organization_id())
  WITH CHECK (organization_id = get_my_organization_id());

CREATE POLICY "Users can manage notes in their organization"
  ON public.crm_notes FOR ALL
  USING (organization_id = get_my_organization_id())
  WITH CHECK (organization_id = get_my_organization_id());

CREATE POLICY "Users can manage tags in their organization"
  ON public.crm_tags FOR ALL
  USING (organization_id = get_my_organization_id())
  WITH CHECK (organization_id = get_my_organization_id());
```

---

## 6. Integration Points

### 6.1 N8N Chatbot Integration

**Webhook Endpoints to Create:**

1. **New Lead from Chatbot**
   - Endpoint: `POST /api/crm/leads/from-chatbot`
   - Creates `crm_clients` record with source = 'chatbot'
   - Links to existing `contact` if available
   - Creates activity record

2. **Update Lead Score**
   - Endpoint: `PUT /api/crm/leads/:id/score`
   - N8N can update lead score based on engagement

3. **Create Activity**
   - Endpoint: `POST /api/crm/activities`
   - Log chatbot interactions automatically

### 6.2 E-commerce Platform Integration

**Webhooks to Handle:**

1. **New Order**
   - Creates/updates `crm_clients`
   - Creates `crm_orders` record
   - Triggers revenue calculation
   - May auto-convert deal to closed_won

2. **Order Status Update**
   - Updates `crm_orders.status`
   - Triggers analytics refresh

3. **Product Sync**
   - Syncs `crm_products` with e-commerce catalog

### 6.3 Frontend Integration Points

**API Endpoints Needed:**

```
GET    /api/crm/clients                 - List clients with filters
GET    /api/crm/clients/:id             - Get client details
POST   /api/crm/clients                 - Create new client
PUT    /api/crm/clients/:id             - Update client
DELETE /api/crm/clients/:id             - Delete client

GET    /api/crm/deals                   - List deals (pipeline view)
GET    /api/crm/deals/:id               - Get deal details
POST   /api/crm/deals                   - Create new deal
PUT    /api/crm/deals/:id               - Update deal
PUT    /api/crm/deals/:id/stage         - Move deal to new stage

GET    /api/crm/activities              - List activities
POST   /api/crm/activities              - Create activity
PUT    /api/crm/activities/:id/complete - Mark complete

GET    /api/analytics/dashboard         - Dashboard summary
GET    /api/analytics/revenue           - Revenue metrics
GET    /api/analytics/pipeline          - Pipeline metrics
GET    /api/analytics/conversion        - Conversion funnel
GET    /api/analytics/channels          - Channel performance
```

---

## 7. Analytics Dashboard KPIs

### 7.1 Sales Metrics
- **Monthly Recurring Revenue (MRR)**: Sum of active subscriptions
- **Total Revenue**: Sum of all order totals
- **Win Rate**: % of deals won vs lost
- **Average Deal Size**: Mean deal value
- **Sales Cycle Length**: Average days from lead to close
- **Pipeline Value**: Total value of open deals
- **Conversion Rate**: Leads → Customers %

### 7.2 Customer Metrics
- **Total Customers**: Count by type
- **Customer Lifetime Value (CLV)**: Average revenue per customer
- **Customer Acquisition Cost (CAC)**: Marketing spend / new customers
- **Churn Rate**: % of customers lost
- **Repeat Purchase Rate**: % of customers with 2+ orders
- **Average Order Value (AOV)**: Mean order total

### 7.3 Activity Metrics
- **Response Time**: Average time to respond to messages
- **Activities per Day**: Count of logged activities
- **Tasks Completion Rate**: % of tasks completed on time
- **Chatbot Engagement**: Messages handled by AI vs agents
- **Channel Performance**: Messages and conversions by channel

### 7.4 Lead Metrics
- **Lead Sources**: Breakdown by acquisition channel
- **Lead Quality**: Distribution of hot/warm/cold
- **Lead Velocity**: New leads per time period
- **Lead to Customer Conversion**: % and timeline
- **Lead Score Distribution**: Average scores by source

---

## 8. Implementation Roadmap

### Phase 1: Core CRM (Week 1-2)
- [ ] Create core tables: `crm_clients`, `crm_deals`, `crm_products`
- [ ] Set up RLS policies
- [ ] Create basic triggers
- [ ] Link contacts to CRM clients
- [ ] Test data integrity

### Phase 2: Activity & Notes (Week 2-3)
- [ ] Create `crm_activities`, `crm_notes`, `crm_tags`
- [ ] Set up message-to-activity automation
- [ ] Build activity tracking UI

### Phase 3: Orders & Revenue (Week 3-4)
- [ ] Create `crm_orders` table
- [ ] Build e-commerce webhook handlers
- [ ] Set up revenue calculation triggers
- [ ] Test order sync

### Phase 4: Analytics Foundation (Week 4-5)
- [ ] Create materialized views
- [ ] Build analytical functions
- [ ] Set up scheduled refresh (cron job)
- [ ] Create analytics API endpoints

### Phase 5: Dashboard & Visualization (Week 5-6)
- [ ] Build analytics dashboard UI
- [ ] Create charts and graphs
- [ ] Add filters and date ranges
- [ ] Real-time metrics

### Phase 6: N8N Integration (Week 6-7)
- [ ] Build chatbot webhook endpoints
- [ ] Create N8N workflows for lead capture
- [ ] Set up automated lead scoring
- [ ] Test chatbot → CRM flow

### Phase 7: Advanced Features (Week 7-8)
- [ ] Custom fields management
- [ ] Advanced reporting
- [ ] Email templates
- [ ] Automation rules
- [ ] Export functionality

---

## 9. N8N Workflow Examples

### Workflow 1: Chatbot Lead Capture
```
Webhook (Chat Message)
  → Extract User Info
  → Check if Contact Exists
  → Create/Update CRM Client
  → Update Lead Score
  → Create Activity
  → Send to Supabase
```

### Workflow 2: Order to CRM Sync
```
E-commerce Webhook (New Order)
  → Parse Order Data
  → Find/Create Client
  → Create Order Record
  → Update Client Revenue
  → Check for Open Deal
  → Close Deal if Exists
  → Trigger Analytics Refresh
```

### Workflow 3: Automated Follow-up
```
Schedule Trigger (Daily)
  → Query Clients (next_follow_up_date = today)
  → For Each Client
  → Send Message via Channel
  → Create Activity Record
  → Update Follow-up Date
```

---

## 10. Performance Optimization

### Indexing Strategy
✅ All foreign keys indexed
✅ Frequently filtered columns (status, stage, dates)
✅ Organization ID on all tables
✅ Composite indexes on materialized views

### Caching Strategy
- Materialized views refresh: Every 15 minutes (adjustable)
- API response caching: 5 minutes for list endpoints
- Real-time data: Use Supabase Realtime for live updates

### Query Optimization
- Use materialized views for complex aggregations
- Implement pagination (limit/offset or cursor-based)
- Filter by organization_id first (RLS optimization)
- Use `EXPLAIN ANALYZE` to optimize slow queries

---

## 11. Sample Queries

### Get Pipeline Overview
```sql
SELECT
  stage,
  COUNT(*) as deal_count,
  SUM(deal_value) as total_value,
  AVG(probability) as avg_probability
FROM crm_deals
WHERE organization_id = get_my_organization_id()
  AND stage NOT IN ('closed_won', 'closed_lost')
GROUP BY stage
ORDER BY
  CASE stage
    WHEN 'prospecting' THEN 1
    WHEN 'qualification' THEN 2
    WHEN 'proposal' THEN 3
    WHEN 'negotiation' THEN 4
  END;
```

### Get Top Customers by Revenue
```sql
SELECT
  c.id,
  c.company_name,
  c.total_revenue,
  c.total_orders,
  c.average_order_value,
  calculate_client_ltv(c.id) as lifetime_value
FROM crm_clients c
WHERE c.organization_id = get_my_organization_id()
  AND c.client_type = 'customer'
ORDER BY c.total_revenue DESC
LIMIT 10;
```

### Get Monthly Revenue Trend
```sql
SELECT
  period_month,
  total_revenue,
  order_count,
  unique_customers,
  avg_order_value
FROM analytics_revenue_metrics
WHERE organization_id = get_my_organization_id()
  AND period_month >= NOW() - INTERVAL '12 months'
ORDER BY period_month DESC;
```

### Get Conversion Funnel
```sql
SELECT
  lifecycle_stage,
  COUNT(*) as count,
  ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER (), 2) as percentage
FROM crm_clients
WHERE organization_id = get_my_organization_id()
GROUP BY lifecycle_stage
ORDER BY
  CASE lifecycle_stage
    WHEN 'lead' THEN 1
    WHEN 'mql' THEN 2
    WHEN 'sql' THEN 3
    WHEN 'opportunity' THEN 4
    WHEN 'customer' THEN 5
    WHEN 'evangelist' THEN 6
    WHEN 'churned' THEN 7
  END;
```

---

## 12. Next Steps

1. **Review this plan** and adjust based on your specific needs
2. **Set up Supabase project** (if not already done)
3. **Run the SQL scripts** in order:
   - Core CRM tables
   - Triggers and functions
   - Analytics views
   - RLS policies
4. **Build API layer** for frontend integration
5. **Create N8N workflows** for automation
6. **Develop dashboard UI** for analytics
7. **Test thoroughly** with sample data
8. **Deploy and monitor**

---

## 13. Maintenance & Scaling

### Regular Tasks
- Refresh materialized views (every 15 min via cron)
- Archive old activities (> 2 years)
- Clean up orphaned records
- Monitor query performance
- Backup database daily

### Scaling Considerations
- Partition large tables by date (orders, activities, messages)
- Consider read replicas for analytics
- Use connection pooling
- Implement Redis cache layer
- Archive historical data to cold storage

---

## Resources & Documentation

- Supabase Docs: https://supabase.com/docs
- PostgreSQL Functions: https://www.postgresql.org/docs/
- N8N Integration: https://docs.n8n.io/
- Row Level Security: https://supabase.com/docs/guides/auth/row-level-security

---

**Questions or need clarification on any section?** Let me know and I'll provide more detailed examples or modifications.
