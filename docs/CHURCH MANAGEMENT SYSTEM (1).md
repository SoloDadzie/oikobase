

# 

# 

# 

# 

# **CHURCH MANAGEMENT SYSTEM: OIKOBASE**

## **Complete Product Documentation**

### **Tailored for Ghana & West Africa – Expandable to Any Country**

**Document Date:** April 17, 2026

**Version:** 2.0 (Multi-Tenant SaaS Edition)

## 

## **Table of Contents**

1. Product Overview  
   * 1.1 Executive Summary  
   * 1.2 Problem Statement – Global & Local  
   * 1.3 What the Product Does  
   * 1.4 Delivery Model  
   * 1.5 Target Market  
   * 1.6 Market Opportunity – Global Perspective  
   * 1.7 Goals, Non-Goals & Success Metrics  
2. User Roles & Permissions Model  
   * 2.1 Role Definitions  
   * 2.2 Permission Approach  
3. Core Modules — Functional Specification  
   * Module A – People & Households  
   * Module B – Attendance  
   * Module C – Giving & Finance (Multi-Gateway)  
   * Module D – Events & Registrations  
   * Module E – Small Groups & Cell Group Management  
   * Module F – Communications Hub  
   * Module G – Pastoral Care & Follow-Up  
   * Module H – Multi-Branch & Denomination Management  
   * Module I – Volunteer Management  
   * Module J – Children's Ministry & Safe Check-in  
   * Module K – Reporting & Dashboards  
   * Module L – Admin & Security  
   * Module M – Data Import & Migration Tools  
4. Mobile App — React Native  
   * 4.1 Design Philosophy  
   * 4.2 Member-Facing Features  
   * 4.3 Leader & Admin Mobile Features  
   * 4.4 Authentication  
   * 4.5 Push Notifications  
   * 4.6 Offline-First Capabilities  
5. System Architecture  
   * 5.1 Technology Stack  
   * 5.2 High-Level Architecture  
   * 5.3 Platform Deployment Architecture (Stage 1 & Stage 2\)  
   * 5.4 Resilience & Error Handling Strategy  
6. Data Model  
   * 6.1 People Domain  
   * 6.2 Attendance Domain  
   * 6.3 Giving Domain (Multi-Gateway)  
   * 6.4 Events & Registrations  
   * 6.5 Groups & Cells  
   * 6.6 Messaging  
   * 6.7 Pastoral Care  
   * 6.8 Multi-Branch  
   * 6.9 Church Configuration  
   * 6.10 Platform & Tenant Management  
7. API Design (NestJS)  
   * 7.1 API Principles  
   * 7.2 Key Endpoint Groups  
   * 7.3 Tenant Resolution & Context  
   * 7.4 Webhook Endpoints  
8. Security & Compliance  
   * 8.1 Sensitive Data Classification  
   * 8.2 Technical Controls  
   * 8.3 Multi-Tenancy Security: Defence in Depth  
   * 8.4 Regulatory Compliance – Multi-Country  
   * 8.5 Financial Integrity  
9. Platform Operations Runbooks  
   * 9.1 CI/CD Pipeline & Deployment Strategy  
   * 9.2 Database Migrations (Expand/Contract Pattern)  
   * 9.3 Backup & Disaster Recovery  
   * 9.4 Monitoring, Alerting & Observability  
   * 9.5 Tenant Lifecycle Operations  
10. Release Management  
    * 10.1 Versioning  
    * 10.2 Upgrade Strategy (Single Deploy, Feature Flags)  
    * 10.3 Church Calendar Alignment  
    * 10.4 Customisation Strategy — Avoiding Code Forks  
11. Monitoring, Logging & Support  
    * 11.1 Logging (Minimum Requirements)  
    * 11.2 Health Check Endpoint  
    * 11.3 Support Tiers  
    * 11.4 Support Playbooks  
12. Monetisation Strategy  
    * 12.1 Pricing Model – Multi-Currency  
    * 12.2 Subscription Plans & Server-Side Enforcement  
    * 12.3 Transaction Fees  
    * 12.4 Additional Revenue Streams  
    * 12.5 Revenue Projection (Year 1, Ghana-only)  
13. Go-to-Market Strategy  
    * 13.1 Acquisition Channels  
    * 13.2 Free Tier as Acquisition Engine  
    * 13.3 Denomination White-Label Strategy  
    * 13.4 International Expansion Roadmap  
14. Competitive Analysis  
    * 14.1 Key Differentiators  
15. Implementation Roadmap  
    * 15.1 Key Milestones  
16. Internationalisation & Multi-Country Adaptability  
    * 16.1 Configurable Per-Church Parameters  
    * 16.2 Multi-Currency Display & Reconciliation  
    * 16.3 Adapting to Local Regulations  
    * 16.4 Technical Implementation of Adaptability

Appendix A — Platform Infrastructure Quick Reference

Appendix B — Payment Gateway Integration Reference

Appendix C — Ghana Market Statistics (Initial Focus)

---

## **1\. Product Overview**

### **1.1 Executive Summary**

The Church Management System (ChMS): **OikoBase** \- Meaning**:** The central database and foundation for the church household, is a cloud-based, mobile-first, multi-tenant SaaS platform purpose-built for churches. Initially designed for Ghana and West Africa, it is designed to be adaptable for any country – supporting multiple currencies, payment gateways, tax regimes, and language preferences.

The system brings together member management, attendance tracking, digital giving (via configurable card/bank methods), event coordination, pastoral care, group management, and financial reporting into a single, locally-priced platform.

Ghana is home to an estimated 71,000 churches with Christianity accounting for approximately 71% of the population. The vast majority of these organisations still manage their operations with manual tools — paper member registers, cash-based tithing, and no centralised record system. This platform transforms that reality by meeting churches where they are: on their smartphones, with the payment methods they trust.

### **1.2 Problem Statement – Global & Local**

While originally focused on Ghanaian churches, the same operational problems exist worldwide:

* Member records kept in physical registers — no way to track attendance or reach specific groups.  
* Tithe and offering records maintained in handwritten ledgers — no transparency or analytics.  
* Foreign ChMS platforms (Planning Center, Breeze, Church Community Builder) lack local payment methods (e.g., Paystack for Nigeria, M-Pesa for East Africa, or even regional card preferences).  
* No multi-gateway support – churches want to offer members their preferred way to give (PayPal, Stripe, local cards, etc.).  
* Multi-branch denominations have no centralised view across campuses.  
* Youth lifecycle tracking differs by region – Western platforms don't adapt.  
* Financial reporting for church leadership is either unavailable or requires manual compilation.

**Our solution:** A configurable, multi-tenant SaaS platform that works anywhere, with pluggable payment providers and country-specific adaptations.

### **1.3 What the Product Does**

A comprehensive Church Management System that helps a church manage:

* People (members, visitors, households, custom lifecycle tracking)  
* Attendance (service check-in, QR code scanning, group attendance)  
* Giving – multiple payment gateways (Paystack, Stripe, PayPal, plus extensible to others)  
* Events and registrations (calendar, RSVP, paid registrations via any enabled gateway)  
* Small groups and cell groups (zonal structure, leader tools)  
* Communications (RESEND email, Africa's Talking SMS – replaceable with local SMS providers, push notifications, WhatsApp Business API)  
* Pastoral care and follow-up workflows (welfare, bereavement, visitor pipeline)  
* Volunteer management and scheduling  
* Children's ministry with safe check-in and safeguarding compliance  
* Multi-branch / denomination management  
* Admin, security, reporting, and audit logs

# **Section 1.4 — Delivery Model**

## **Multi-Tenant SaaS Architecture**

---

### **1.4.1 Delivery Model Overview**

The platform is delivered as a **multi-tenant Software-as-a-Service (SaaS)** product. Every church that signs up receives its own fully isolated workspace — its own data, its own configuration, its own branding, its own users — all running on a single shared platform infrastructure.

This model is the architectural foundation that makes it possible to:

* Onboard a new church in minutes via self-serve signup — with no operator intervention  
* Deploy platform updates once and have every church on the latest version instantly  
* Monitor, support, and manage all church tenants from a single operator dashboard  
* Scale from 10 churches to 10,000 churches without changing the architecture  
* Offer a free tier with zero friction — no credit card, no manual provisioning, no waiting

Each church is referred to throughout this documentation as a **tenant**. The terms *church*, *tenant*, and *church tenant* are used interchangeably.

---

### **1.4.2 Why Multi-Tenant SaaS**

The table below captures the core operational and business reasoning behind this delivery model:

| Dimension | Multi-Tenant SaaS |
| :---- | :---- |
| **Onboarding a new church** | Automated: sign up → provision tenant → live in minutes |
| **Deploying a platform update** | Deploy once → all churches updated instantly |
| **Operational cost at 500 churches** | One platform to manage, horizontally scaled |
| **Customisation** | Feature flags and configuration — no code divergence |
| **Monitoring and alerting** | Centralised observability across all tenants |
| **Self-serve signup** | Fully supported — 24/7, no operator bottleneck |
| **Revenue** | Unlimited, continuous — not gated by manual provisioning capacity |

### **1.4.3 Multi-Tenancy Data Model: Pool Architecture with Row-Level Security**

#### **The Three Standard Tenancy Patterns**

Three architectural patterns exist for isolating tenant data in a shared platform:

* **Silo** — a separate database instance per tenant. Provides the strongest physical isolation but carries the highest infrastructure cost and the most complex provisioning overhead — a new database instance must be created and managed for every church that joins.  
* **Bridge** — a shared database instance but a separate schema per tenant. Reduces cost through resource sharing, but schema proliferation at scale creates significant maintenance complexity.  
* **Pool** — a shared database instance and shared schema. All tenant data exists in the same tables, with each row tagged by a tenant identifier. This model provides the lowest operational cost, the simplest provisioning, and the least infrastructure overhead. It is the most widely adopted pattern for SaaS platforms at scale.

#### **Our Architecture: Pool Model with PostgreSQL Row-Level Security**

The platform uses the **Pool model** — a shared PostgreSQL database instance and shared schema — with **Row-Level Security (RLS)** enforced at the database engine level.

RLS moves the responsibility for tenant isolation from the application layer into the database itself. In traditional approaches, every application query must manually include a WHERE church\_id \= ? filter — a practice vulnerable to developer error, which can result in accidental data leakage between tenants. With RLS enabled, PostgreSQL automatically and silently appends the tenant filter to every query, regardless of how the application constructs its SQL. Even a buggy or incomplete application query cannot reach another tenant's data — the database enforces the boundary absolutely.

This is a defence-in-depth strategy: isolation is enforced at the application layer *and* independently at the database layer.

#### **Every Tenant Table Carries church\_id**

Every data table in the system that holds church-specific data carries a church\_id column (UUID). This is the tenancy key. All church data — members, attendance, giving, events, groups, messages, pastoral care records — is tagged to a church\_id at the row level.

This policy means: no matter what SQL the application sends, PostgreSQL will automatically filter every query to the current tenant's rows. A developer cannot forget it. A runtime bug cannot bypass it. The database enforces the boundary.

#### **The Session Context Pattern**

Each incoming API request carries a verified JWT containing the authenticated user's church\_id. A middleware layer reads this value and pushes it into the PostgreSQL session as a configuration variable before any query executes. RLS policies read this session variable to determine which rows are visible for the duration of that request.

#### **JWT Structure**

Every JWT issued by the platform encodes the church\_id, userId, role, and active plan:

The middleware reads churchId from the verified JWT and sets the PostgreSQL session context. The database enforces tenant isolation from that point forward for every query in the request lifecycle.

#### **Non-Superuser Application Role**

The application database connection role (app\_user) carries only the privileges the application requires — read, write, update, and delete on tenant tables. It holds no superuser privileges. In PostgreSQL, superuser roles bypass all permission checks including RLS, so the application role must never be a superuser. Superuser access is reserved exclusively for the database migrations service account, which is used only during controlled migration windows.

#### **Tables Requiring RLS Policies**

RLS policies are applied to every table that holds tenant data without exception:

person, household, household\_member, note, custom\_field\_value,

service\_occurrence, attendance\_record, qr\_code,

fund, donation, pledge, expense, gateway\_configuration,

payment\_webhook\_log, exchange\_rate,

event, registration,

group, group\_member, group\_meeting, group\_attendance,

message, template, prayer\_request, sms\_provider\_configuration,

follow\_up\_task, welfare\_case,

branch, member\_transfer,

church\_setting, audit\_log,

volunteer, volunteer\_shift, background\_check,

child\_profile, guardian\_link, incident\_report,

campaign, pledge\_payment, recurring\_gift,

facility, resource\_booking,

service\_plan, song, team\_position,

form, form\_submission, engagement\_score

Platform-level tables — church, subscription\_plan, billing, platform\_audit\_log — are not tenant-scoped. They are accessible only to the system service account and the Platform Super Admin role.

#### **Scaling Path**

| Growth Stage | Model | Trigger |
| :---- | :---- | :---- |
| **Launch → 500 churches** | Pool \+ RLS (shared schema, single DB instance) | Default from day one |
| **500 → 2,000 churches** | Hybrid: Pool for standard plans, dedicated schema for Mega/Diocese tenants | Large denomination contracts with contractual isolation requirements |
| **2,000+ churches** | Cell-based architecture (regional database clusters) | International expansion at scale |

The Pool \+ RLS model handles the launch phase entirely. The hybrid and cell-based paths require no architectural rewrites — they extend the same foundation.

---

### **1.4.4 Tenant Resolution — Identifying Which Church Is Making Each Request**

Every HTTP request is resolved to a specific church tenant before authentication is checked, using one of three resolution methods:

#### **Method A: Subdomain Resolution (Standard for All Plans)**

Every church is assigned a unique subdomain at signup:

gracecity.yoursystem.com         →  church\_id: abc-123

mountzion.yoursystem.com         →  church\_id: def-456

assembliesgh.yoursystem.com      →  church\_id: ghi-789

The API reads the Host header from the incoming request, extracts the subdomain, and resolves it to a church\_id via the church table before the request proceeds. The resolved church\_id is then validated against the church\_id embedded in the JWT as a secondary check.

#### **Method B: Custom Domain (Mega and Diocese Plans)**

Large churches and denominations may map their own domain to the platform:

admin.gracecitychurch.org   →   CNAME   →   yoursystem.com

A domain\_mapping table links custom domains to their church\_id. The system reads the Host header, looks up the custom domain, and resolves the tenant identically to Method A.

#### **Method C: Mobile App (API Key \+ JWT)**

The React Native mobile app sends an X-Church-ID header alongside the Authorization: Bearer \<token\> header. The TenantMiddleware verifies that the header value and the churchId embedded in the JWT match before setting the session context. A mismatch results in an immediate 401 response.

---

### **1.4.5 Self-Serve Church Onboarding**

Any church anywhere in the world can sign up, configure, and begin using the platform without any manual operator involvement.

#### **The Signup Flow**

1\.  Church admin visits:  app.yoursystem.com/register

2\.  Completes the signup form:

    \- Church name

    \- Country (ISO 3166-1 alpha-2 selector)

    \- Primary currency

    \- Admin full name

    \- Admin email address

    \- Password

3\.  The platform automatically:

    a.  Generates a unique church\_id (UUID)

    b.  Creates the Church record

    c.  Creates the admin User record linked to that church

    d.  Applies default ChurchSettings based on selected country

        (currency, date format, language, SMS provider defaults,

         lifecycle stages, enabled modules)

    e.  Provisions a subdomain:  \[church-slug\].yoursystem.com

    f.  Starts a 30-day free trial on the selected plan

    g.  Sends a welcome email with login link and setup checklist

4\.  Admin is redirected to the admin dashboard and begins

    the in-app onboarding wizard immediately.

No credit card is required to start a trial. The free plan has no trial expiry — it continues indefinitely within its plan limits.

#### **The In-App Onboarding Wizard**

First-time admins are guided through a step-by-step setup wizard on their first login. Progress is saved after every step and the wizard can be paused and resumed at any time. A completion percentage is displayed in the dashboard header until the wizard reaches 100%.

| Step | Action | Estimated Time |
| :---- | :---- | :---- |
| **1** | Upload church logo and set primary brand colour | 2 min |
| **2** | Confirm country, currency, date format, and language | 1 min |
| **3** | Configure payment gateway(s) — enter API keys for Paystack, Stripe, or PayPal | 5 min |
| **4** | Set up SMS provider credentials (Africa's Talking or other) | 3 min |
| **5** | Configure outbound email (RESEND credentials) | 3 min |
| **6** | Define member lifecycle stages (or accept the regional defaults) | 2 min |
| **7** | Import existing member records via CSV or Excel | 10 min |
| **8** | Create the first service and record first attendance | 5 min |
| **Total** | **Fully operational** | **\~31 min** |

---

### **1.4.6 Platform Infrastructure Architecture**

The platform infrastructure is defined in two stages aligned to growth. The architecture is designed so that Stage 2 is a horizontal extension of Stage 1 — no rewrites, no data migrations, no service disruption.

#### **Stage 1 — Launch Infrastructure (Up to \~300 Churches)**

A lean, cost-efficient deployment on a single managed cloud environment. Estimated infrastructure cost: **$40–$80/month total**, shared across all tenants.

┌──────────────────────────────────────────────────────────┐

│              Reverse Proxy — Nginx / Caddy                │

│    Subdomain routing \+ SSL termination (wildcard cert)    │

│         \*.yoursystem.com  →  NestJS API server            │

└────────────────────────┬─────────────────────────────────┘

                         │

               ┌─────────▼──────────┐

               │   NestJS API Server │

               │   PM2, 4 workers    │

               │   TenantMiddleware  │

               │   RLS Context Setter│

               └───┬─────────────┬──┘

                   │             │

        ┌──────────▼──┐   ┌──────▼──────────┐

        │  PostgreSQL  │   │      Redis       │

        │  Single DB   │   │  Job Queues      │

        │  All Tenants │   │  Session Cache   │

        │  RLS Active  │   │  Rate Limiting   │

        └─────────────┘   └─────────────────┘

                   │

        ┌──────────▼──────────────┐

        │   S3-Compatible          │

        │   Object Storage         │

        │   Member photos          │

        │   Sermon audio/video     │

        │   Report PDFs            │

        │   Event banners          │

        └─────────────────────────┘

#### **Stage 2 — Growth Infrastructure (300 to 5,000+ Churches)**

Horizontal scaling is introduced at this stage. All NestJS API nodes are stateless — any node can serve any tenant's request. Session state lives in Redis. PostgreSQL read replicas serve all reporting and analytics queries, keeping write throughput consistently fast. The worker pool scales independently of the API nodes, ensuring that Sunday morning SMS and push notification spikes do not affect API response times for other users.

┌──────────────────────────────────────────────────────────────┐

│              CDN \+ WAF \+ DDoS Protection                      │

│        Cloudflare — wildcard cert \*.yoursystem.com            │

│        Custom domain routing via domain\_mapping table         │

└────────────────────────────┬─────────────────────────────────┘

                             │

              ┌──────────────▼──────────────┐

              │          Load Balancer        │

              └───┬───────────┬───────────┬──┘

                  │           │           │

          ┌───────▼──┐ ┌──────▼──┐ ┌─────▼────┐

          │ API Node │ │ API Node│ │ API Node  │

          │    1     │ │    2    │ │    3      │

          └──────────┘ └─────────┘ └───────────┘

                  │           │           │

          ┌───────▼───────────▼───────────▼───────┐

          │           PostgreSQL Cluster            │

          │   Primary (writes)                      │

          │   Read Replicas (reads, reporting)      │

          │   All tenants — RLS enforced            │

          └─────────────────────────────────────────┘

                  │

          ┌───────▼────────────────────┐

          │       Redis Cluster         │

          │   BullMQ job queues         │

          │   Session cache             │

          │   Rate limiting per tenant  │

          │   Pub/sub for real-time     │

          └─────────────────────────────┘

                  │

          ┌───────▼────────────────────────┐

          │     Background Worker Pool      │

          │   Email delivery                │

          │   SMS and WhatsApp delivery     │

          │   Recurring giving processor    │

          │   Follow-up automation engine  │

          │   Scheduled reports             │

          │   Webhook retry engine          │

          └─────────────────────────────────┘

                  │

          ┌───────▼──────────────────────┐

          │    S3-Compatible Storage      │

          │    Member photos              │

          │    Sermon audio/video files   │

          │    Annual report PDFs         │

          │    Event banners              │

          │    Form attachments           │

          └──────────────────────────────┘

---

### **1.4.7 Subscription Plan Enforcement**

Plan limits are enforced at the **API middleware layer** on every request — not only in the user interface. This ensures that no client-side manipulation or direct API call can bypass plan boundaries.

**Plan limits enforced server-side:**

| Limit | Free | Community | Growth | Mega | Diocese |
| :---- | :---- | :---- | :---- | :---- | :---- |
| **Members** | 50 | 300 | 1,000 | 5,000 | Unlimited |
| **Admin users** | 1 | 3 | 10 | Unlimited | Unlimited |
| **Payment gateways** | 0 (cash logging only) | 1 | 3 | All | All |
| **SMS sends / month** | 0 | 500 | 2,000 | 10,000 | Custom |
| **Object storage** | 500 MB | 2 GB | 10 GB | 50 GB | Custom |
| **Branches** | 1 | 1 | 1 | 10 | Unlimited |
| **API rate limit** | 100 req/min | 300 req/min | 500 req/min | 1,000 req/min | Custom |
| **Denomination dashboard** | ❌ | ❌ | ❌ | ❌ | ✅ |
| **White-label mobile app** | ❌ | ❌ | ❌ | Optional add-on | ✅ |

---

### **1.4.8 Tenant Lifecycle**

Every church tenant passes through a defined lifecycle. Each state carries specific access rules and data retention obligations.

┌──────────┐    ┌──────────┐    ┌────────────┐    ┌──────────┐    ┌──────────┐

│  TRIAL   │───▶│  ACTIVE  │───▶│ SUSPENDED  │───▶│ CHURNED  │───▶│ DELETED  │

│ 30 days  │    │  (paid)  │    │ (overdue   │    │(cancelled│    │(30 days  │

│ free     │    │          │    │  7+ days)  │    │          │    │after     │

│          │    │          │    │            │    │          │    │churn)    │

└──────────┘    └──────────┘    └────────────┘    └──────────┘    └──────────┘

* **Trial:** Full access to all features on the selected plan for 30 days. No credit card required at signup. At the end of 30 days, the church transitions to the Free plan automatically unless a paid subscription is activated.  
* **Active:** Subscription is current. All plan features and limits apply.  
* **Suspended:** Payment is overdue by more than 7 days. The church transitions to read-only mode — admins can view all data but cannot add, edit, or delete records. Members can continue to access the mobile app for content viewing. SMS and email sends are paused.  
* **Churned:** The church has cancelled its subscription. All data is retained in read-only state for 30 days. During this period, the church admin can export their complete data at any time.  
* **Deleted:** 30 days after transitioning to Churned status, all church data is permanently and irreversibly purged from the platform. The church admin receives an automated notification 7 days before deletion with a final reminder to export data.

---

### **1.4.9 Data Portability — A Church's Right to Leave**

Any church tenant may request a **full data export** at any time during an active or churned state. The export is generated automatically and delivered as a ZIP archive to the church admin's verified email address within 24 hours of request.

The export package contains:

| Contents | Format |
| :---- | :---- |
| **All member and household records** | CSV |
| **Complete giving history** | CSV \+ individual PDF statements |
| **All attendance records** | CSV |
| **Event and registration history** | CSV |
| **Group rosters and meeting records** | CSV |
| **Pastoral care and welfare case records** | CSV |
| **Message and communication logs** | CSV |
| **Church settings and configuration** | JSON |

No data is withheld. No additional fee is charged for the export. Churches are never locked in.

---

### **1.4.10 Platform Super Admin Console**

The platform operator has access to a centralised Super Admin Console — a secure internal dashboard providing full visibility and control across all church tenants. No individual church admin has access to this console.

| Feature | Description |
| :---- | :---- |
| **Church Directory** | All tenants listed with name, plan, country, member count, last activity, and account status |
| **Subscription Management** | View, upgrade, downgrade, or apply discounts to any church's plan. Mark accounts as churned |
| **Usage Monitoring** | Real-time usage per tenant: member count, SMS volume, storage consumed, API call rate |
| **Platform Health Dashboard** | Aggregated health across all tenants — database, queues, worker processes, error rates |
| **Billing Overview** | MRR, ARR, trial conversion rate, churn rate, and revenue by plan |
| **Impersonation** | Securely enter any church's admin panel for support purposes. Every impersonation session is audit-logged: who accessed which church, at what time, and every action taken during the session |
| **Feature Flag Control** | Enable or disable any module for any specific church without a code deployment |
| **Platform Announcements** | Broadcast maintenance notices, release notes, and platform alerts to all church admins |

---

### **1.4.11 Security Architecture for Multi-Tenancy**

Tenant data isolation is a fundamental platform obligation. A breach of one tenant's data into another tenant's view is a critical failure — of trust, of compliance, and potentially of the business itself. The platform enforces isolation at four independent layers simultaneously. Each layer operates independently of the others, so a failure at any one layer is caught and blocked by the layers below it.

| Layer | Mechanism | What It Prevents |
| :---- | :---- | :---- |
| **Layer 1 — Transport** | TLS everywhere. Cloudflare WAF at the edge. HTTPS enforced on all endpoints | Network-level interception and injection |
| **Layer 2 — Authentication** | JWT verification on every request. church\_id embedded in and validated from the JWT | Unauthenticated requests and identity spoofing |
| **Layer 3 — Application** | TenantMiddleware sets DB session context. PlanGuard enforces plan limits. All NestJS service methods include churchId as a mandatory query parameter | Application-level cross-tenant query errors |
| **Layer 4 — Database** | PostgreSQL RLS policies on every tenant table. Non-superuser app\_user role | Cross-tenant data reads even from application bugs |

**Additional multi-tenancy security rules:**

* The app\_user database role carries no superuser privileges under any circumstances  
* Migration scripts run under a separate migrations\_user role that is activated only during controlled migration windows  
* Platform Super Admin impersonation sessions are time-limited to 1 hour and every action is attributed to the operator's account in the audit log, not to the church admin  
* No church admin can query, access, or infer any data belonging to another church — including from error messages, which are scrubbed of cross-tenant information  
* Rate limiting is enforced **per church tenant**, not per IP address. A high-volume church cannot degrade platform performance for other tenants (the noisy-neighbour problem)  
* Anomaly detection flags unusual patterns within a tenant: bulk data exports outside business hours, abnormal giving record edits, rapid successive failed logins

---

### **1.4.12 Why This Model Supports the Ghana and West Africa Strategy**

The multi-tenant SaaS model directly strengthens the go-to-market approach for the primary target market:

**Free tier accessibility.** The self-serve free plan requires no credit card, no manual provisioning, and no waiting. A church administrator in Accra can find the platform, sign up, and have their first members imported within the same hour — at zero cost. This removes every barrier to the first point of contact.

**Denomination white-labelling at scale.** A single denomination headquarters deal — for example, with the Assemblies of God Ghana — results in dozens or hundreds of branch churches being provisioned as individual tenants under a white-labelled denomination instance. The multi-tenant model makes this operationally trivial: one denomination-level tenant configuration propagates to all branches, each with full data isolation.

**Growth from free to paid without friction.** As a small church grows beyond 50 members, the system automatically surfaces an upgrade prompt. The church upgrades their own plan instantly, with no operator involvement. Subscription revenue scales with the church's own growth.

**Offline resilience is maintained.** The mobile app's offline-first capabilities (SQLite \+ SQLCipher local database, background sync) are fully compatible with the multi-tenant model. The mobile app identifies its tenant via the X-Church-ID header and cached JWT — no persistent connection required.

**Local payment methods are fully supported.** The multi-tenant model imposes no constraints on the payment gateway architecture. Each church tenant configures its own gateway credentials — Paystack for Ghana and Nigeria, Stripe for diaspora churches, PayPal for international donors — all managed within the tenant's own settings and isolated from every other tenant.

### **1.5 Target Market**

| Segment | Description | Membership |
| :---- | :---- | :---- |
| **Small Community Churches** | Neighbourhood and independent churches | 50–300 members |
| **Mid-Sized Assemblies** | Growing congregations with multiple departments | 300–1,500 members |
| **Large Churches** | Established mega-churches with multiple services | 1,500–5,000 members |
| **Multi-Branch Denominations** | Multiple campuses (national or international) | Variable |
| **Diaspora Churches** | Ghanaian/Nigerian/etc. churches abroad | Variable |

### **1.6 Market Opportunity – Global Perspective**

* Ghana: 71,000+ churches – primary beachhead.  
* Nigeria: estimated 200,000+ churches.  
* Kenya, South Africa, Uganda, and diaspora churches in the UK, US, Canada.  
* The global Church Management Software market is projected to grow from USD 398 million in 2025 to USD 1.60 billion by 2032 (CAGR of 22%).  
* Churches that use financial management software experience a 25% improvement in financial reporting accuracy — a compelling sales argument.

### **1.7 Goals, Non-Goals & Success Metrics**

#### **1.7.1 Goals**

* Provide a reliable operational system for churches with Africa-first payments and global adaptability.  
* Make onboarding new churches repeatable and self-serve (sign up → configure → go live in \<31 minutes).  
* Enable a church in any country to configure their own payment methods, currency, and tax rules within 1 hour.  
* Enable controlled updates across all tenants via single deploy and feature flags.  
* Achieve tenant data isolation via PostgreSQL RLS with zero cross-tenant data leakage incidents.

#### **1.7.2 Non-Goals (Explicitly Out of Scope)**

* Full church accounting or payroll (can be Phase 2+).  
* Marketplace or app store model.  
* On-premise deployment option.

#### **1.7.3 Success Metrics**

* Onboarding time for a new church: \< 31 minutes end-to-end via self-serve wizard.  
* Payment reliability: \> 99.5% of successful charges reflected as 'Paid' within 1 minute of webhook receipt.  
* Messaging reliability: queued email/SMS jobs with retries; failure rate tracked per tenant.  
* Upgrade reliability: ability to roll out releases with feature flag canary and rollback without data loss.  
* Security: zero cross-tenant data access incidents (validated via automated RLS penetration tests).

---

## **2\. User Roles & Permissions Model**

### **2.1 Role Definitions**

| Role | Access Scope |
| :---- | :---- |
| **Super Admin / Church Owner / IT** | Full access — all modules, settings, exports, user management. |
| **Senior Pastor / Lead Pastor** | People, attendance, groups, follow-up, pastoral care, reports. No finance exports by default. |
| **Associate Pastor / Elder** | Pastoral care, follow-up tasks, group oversight, attendance. |
| **Finance Admin** | Giving, funds, statements, exports, payment logs, expense tracking. |
| **Department Head** | Their department's members, attendance, events, and group messaging. |
| **Cell / Group Leader** | Limited to their group roster, group messaging, group attendance. |
| **Usher / Attendance Volunteer** | Attendance capture only — check-in and QR scanning. |
| **Children's Admin** | Check-in, child profiles, youth lifecycle tracking, pickup rules. |
| **Comms Admin** | Email/SMS campaigns, templates, segments. |
| **Administrative Secretary** | Member directory, event admin, general admin tasks. |
| **Member (Mobile)** | Own profile, events, giving, prayer requests, sermon archive. |
| **Platform Super Admin** | Access to Operator Dashboard; can impersonate any church admin (audit-logged). |

### **2.2 Permission Approach**

* RBAC (Role-Based Access Control) with optional per-module permission overrides.  
* Audit logging on all sensitive operations: giving edits, exports, role changes, financial record modifications.  
* Role separation for financial integrity: offering collectors cannot edit financial records — data entry and approval are separate roles.  
* Children's data requires elevated permissions and parental consent to access.  
* All permissions are evaluated server-side; UI hiding is secondary to API enforcement.

---

## **3\. Core Modules — Functional Specification**

### **Module A — People & Households (System of Record)**

**Purpose:** Maintain the canonical member and visitor data repository for the church.

#### **A.1 Person Profile**

* Full name, phone numbers (E.164 normalised), email, date of birth, gender (optional), marital status, occupation, home address, country (ISO 3166-1 alpha-2), preferred language.  
* Member photo upload and directory with photo display.  
* Spiritual milestones: date of salvation, water baptism, Holy Spirit baptism, membership class completion, ordination.  
* Ministry/department assignments: choir, ushers, youth, women's fellowship, men's fellowship, technical team, and custom departments.  
* Member status tracking: Visitor / Regular Attender / Member / Staff / Transferred / Deceased.  
* Tags, segments, and custom fields (configurable per church without code changes).  
* Notes and activity timeline: attendance history, giving records, messages sent, tasks assigned.  
* Privacy and consent flags: email opt-in, SMS opt-in.  
* Birthday and wedding anniversary tracking with automated SMS greetings.  
* Tax identification number (for donation receipts in countries that require it).

#### **A.2 Configurable Lifecycle Tracking**

Instead of hard-coding Ghana-specific stages, the church can define its own lifecycle stages (e.g., "Crèche → Nursery → Primary → JHS → SHS → Tertiary → Young Adults → Full Members" or "Nursery → Primary → Youth → Adult"). This drives department assignment, communication targeting, and pastoral care assignments.

#### **A.3 Households**

* Household entity linking: spouses, children, guardians, extended family members.  
* Household-level address and communication preferences.  
* Children's data handled with additional care — parental consent recorded for members under 18\.

#### **A.4 Outputs**

* Admin-only member directory (member-facing directory optional in mobile app).  
* Segmented lists for communications and follow-up workflows.  
* Export to Excel and PDF.

#### **A.5 Membership Application Workflow**

* **Online application form:** Accessible via the member app and public church URL.  
* **Configurable application fields:** Tailor fields per church (e.g., testimony, references, previous church history).  
* **Multi-step approval workflow:** Application Submitted → Under Review → Interview Scheduled → Approved / Deferred.  
* **Automated notifications:** Alerts triggered at each stage via email, SMS, and push notification.  
* **Automated record updating:** Approved applications automatically create or update person records and transition the status to "Member".  
* **Application history:** Retained on the member profile along with internal reviewer notes.

#### **A.6 Member Self-Service Web Portal**

* **Web access:** Members access a web-based portal (in addition to the mobile app) at \[church-slug\].yoursystem.com/member.  
* **Portal features:** Update personal details, view giving history, download giving statements, RSVP to events, view group assignments, submit prayer requests, and access the sermon archive.  
* **Security & routing:** All changes made via the portal go through the same API layer and are subject to identical PostgreSQL Row-Level Security (RLS) enforcement.  
* **Consent management:** Members can securely update their email/SMS opt-in preferences and request data export or deletion directly from the portal.

#### **A.7 Engagement Scoring (Functional Specification)**

*Note: The engagement\_score table exists in the data model but previously had no functional specification. This section completes it.*

The Engagement Score is a numeric value (0–100) calculated per member based on weighted activity signals to help leadership gauge church health and member connection.

**Score components (configurable weights per church):**

| Signal | Default Weight |
| :---- | :---- |
| **Service attendance** (last 30 days) | 30% |
| **Giving activity** (last 90 days) | 20% |
| **Group/cell attendance** | 15% |
| **Event participation** | 10% |
| **App logins** (last 30 days) | 10% |
| **Completed follow-up tasks** | 10% |
| **Prayer request submissions** | 5% |

*   
  **Score tiers:** Highly Engaged (80–100), Engaged (60–79), At Risk (30–59), Inactive (0–29).  
* **Dashboard widget:** Visualises tier distribution across the entire congregation.  
* **Automated pastoral care alerts:** Automatically generated for members dropping into the "At Risk" or "Inactive" tiers.  
* **Calculation:** Scores are recalculated nightly via a background worker job to ensure performance is not impacted during peak hours.

#### **A.8 Referral Tracking**

* **Referral logging:** Each member profile records who brought them to the church (referred\_by\_person\_id).  
* **Capture points:** Data is captured during initial visitor registration or via the membership application.  
* **Referral chain report:** Analytics to identify the most influential connectors and inviters within the congregation.  
* **Recognition feature:** Top referrers can be acknowledged via automated certificates or in-app badges.

#### **A.9 Alumni & Former Member Tracking**

* **Extended member statuses:** Member status includes **Alumni** (moved away but remain connected) and **Former Member** (officially left the church).  
* **Alumni engagement:** Profiles remain searchable and can continue to receive targeted communications, provided consent is maintained.  
* **Exit interviews/tracking:** Reason for leaving can be recorded for pastoral use only (e.g., relocation, transfer, personal reasons).  
* **Re-engagement workflow:** If an alumni member returns or checks in, they are automatically flagged for a pastoral welcome and follow-up.

### **Module B — Attendance**

**Purpose:** Track engagement across all services, ministries, groups, and events.

#### **B.1 Service Attendance**

* Sunday service attendance with multiple capture methods: headcount (manual batch entry), individual check-in via admin, one-tap mobile check-in via the member app, and QR code scanning at the door.  
* QR code check-in: each member profile has a unique QR code — scan at entry for instant check-in with no manual search.  
* Ministry attendance: classes, groups, prayer meetings, Bible study, midweek services.

#### **B.2 Visitor Management**

* First-time visitor registration captured at the door or self-service via mobile app.  
* Automatic follow-up assignment to a welcome team member upon new visitor registration.  
* Visitor-to-member conversion tracking.

#### **B.3 Reporting**

* Attendance dashboard: weekly trends, first-timers, drop-off alerts.  
* Pastoral care alert: identify members who have stopped attending and flag for follow-up.  
* Weekly, monthly, and annual attendance summary reports.  
* Service type comparison and campus-level breakdown (multi-branch).

#### **B.4 Offline SMS Check-In**

* **SMS-based check-in:** Members without mobile data or a smartphone can check in by sending a pre-defined SMS keyword to the church's registered short code or long number.  
* **Message format:** CHECKIN \[member code\] sent to the church SMS number.  
* **Background processing:** The attendance record is created in the background worker queue and synced to the main database within seconds of network availability.  
* **Admin verification:** Admins can view SMS-based check-ins separately for auditing and verification purposes.

#### **B.5 Marriage Counselling & Appointment Attendance**

* **Appointment tracking:** Pastoral appointments (e.g., marriage counselling, individual counselling, pre-membership interviews) are logged as a separate attendance category.  
* **Scheduling workflow:** Appointment scheduling is managed entirely within the system: request → assign pastor → confirm time → attend → outcome recorded.  
* **Module integration:** Appointment attendance records are linked directly to the pastoral care module to maintain a complete and centralized relationship history.

### **Module C — Giving & Finance**

**Purpose:** Handle online donations via multiple configurable payment gateways. Each church can enable one or more gateways from a supported list (Paystack, Stripe, PayPal) and add others via a standard adapter interface.

#### **C.1 Giving Channels – Pluggable Gateways**

| Gateway | Primary Region | Features |
| :---- | :---- | :---- |
| **Paystack (subaccounts)** | Nigeria, Ghana, Kenya, South Africa | Cards, bank transfers, mobile money (where available) |
| **Stripe (subaccounts)** | Global (US, Europe, etc.) | Cards, Apple Pay, Google Pay, bank debits |
| **PayPal** | Global | PayPal balance, credit cards |

**Transaction Flow & Charges (Ghana Context):**

* The Ghana e-Levy has been cancelled; transactions are 100% face value.  
* **Network Charges:** The sender (member) pays the standard network sending charges (e.g., MTN MoMo charges).  
* **Platform Fee Split:** The platform deducts a configurable percentage (e.g., 1%) plus Paystack's base fee (e.g., 1.5%) before settling the remainder to the church's Subaccount.  
* **Database Schema Update:** The donation table must include pledged\_amount (what the user clicked) and settled\_amount (what actually hit the gateway after fees) to ensure church financial reports reconcile perfectly with bank settlements.

**Church configuration:**

* Admin goes to Settings → Payment Gateways  
* Enables desired gateways, enters API keys (test/live)  
* Sets default gateway for the giving form  
* Members see available gateways at checkout

#### **C.2 Funds & Designations**

* Configurable giving categories: Tithe, Sunday Offering, Missions, Building Fund, Welfare, Special Appeals, and custom funds.  
* Pledge management: members pledge to a campaign and track fulfilment over time.

#### **C.3 Donor Records & Statements**

* Full giving history per member: transaction log with date, amount, category, gateway used, and gateway transaction ID.  
* Annual giving statement per member: auto-generated PDF for total giving per year.  
* Giving receipts sent automatically after gateway confirmation via push notification, email, and SMS.

#### **C.4 Financial Dashboard & Reporting**

* Real-time church giving dashboard: total offerings, per-category breakdown, breakdown by gateway, trends.  
* Expense tracking: record church expenses by category (salaries, utilities, programmes, missions, welfare).  
* Monthly financial report: income vs expenditure for church leadership.  
* Annual financial report (auto-generated PDF, structured to support local tax filing requirements – configurable per country).

#### **C.5 Reconciliation & Compliance**

* Pending / failed / successful payment views per gateway.  
* Webhook event log for full payment audit trail.  
* All gateway transactions have immutable records linked to the gateway's transaction ID.

#### **C.6 Technical Requirements for Pluggable Gateways**

**Common interface for all gateways:**

* Idempotency: Each gateway's unique transaction ID must map to exactly one Donation record.  
* Currency handling:  
  * Church sets its primary currency (e.g., GHS, NGN, USD, GBP, EUR).  
  * Gateway must support that currency – if not, the gateway is disabled for that church (admin warned).  
  * Member sees amounts in church's primary currency. If gateway processes in a different currency, the system converts using daily exchange rate (configurable source).

#### **C.7 Stewardship & Capital Campaign Management**

* Campaign creation with visual thermometer progress.  
* Pledge tracking and automated reminders.  
* Public shareable campaign pages (no login required for donors).  
* Matching gifts and multi-year pledge support.  
* Campaign reports and donor acknowledgments.

#### **C.8 Physical Offering Collection Workflow**

* **Sunday offering counting workflow:** A designated Finance Admin records physical cash and cheque collections per service occurrence.  
* **Offering count sheet:** Includes a denomination breakdown (e.g., GHS 1, GHS 5, GHS 10, GHS 20, GHS 50, GHS 100, cheques).  
* **Dual-entry verification:** Two Finance Admins must independently enter totals; the system automatically flags discrepancies for resolution.  
* **Unified reporting:** Physical offering records are integrated into the same giving dashboard alongside digital giving.  
* **Deposit confirmation:** Bank deposit details and dates are recorded for physical offerings to maintain a clear audit trail.

#### **C.9 Mobile Money Direct Integration (Ghana & West Africa)**

* Members without smartphones can dial a USSD short code mapped to the platform's Paystack master account.  
* The system routes the payment to the specific church's subaccount based on the member's registered phone number.

#### **C.10 Budget Planning & Management**

* **Annual budget creation:** Finance Admins can define budget lines per fund or category (e.g., Salaries, Utilities, Programmes, Missions, Welfare, Building).  
* **Monthly allocation:** The total annual budget can be distributed across 12 months (via an even split or manual allocation).  
* **Budget vs. Actual dashboard:** Provides a real-time comparison of budgeted versus actual income and expenditure per category.  
* **Variance alerts:** Automated notifications trigger when actual expenditure exceeds a budget line by a configurable threshold (default: 10% over budget).  
* **Approval workflow:** Proposed budget submitted by Finance Admin → reviewed by Senior Pastor → approved by Church Board/Elders → locked for the financial year.  
* **Historical tracking:** Multi-year budget history is stored for trend and comparative analysis.

#### **C.11 Bank Account Reconciliation**

* **Bank account registry:** Church bank accounts are registered in the system (account name, bank, account number — encrypted at rest).  
* **Monthly statement import:** Supports CSV/Excel upload or direct bank API integration (where available).  
* **Automated matching:** The system matches imported bank transactions against internal donation and expense records.  
* **Exception handling:** Unmatched transactions are flagged for manual review and resolution.  
* **Reconciliation report:** Details matched vs. unmatched items, and compares the reconciled balance vs. the actual bank balance.  
* **Formal sign-off:** The Finance Admin approves the completed reconciliation; the record is then locked and fully audit-logged.

#### **C.12 Petty Cash Management**

* **Fund creation:** Petty cash funds are created with an initial opening balance.  
* **Disbursement tracking:** Individual petty cash disbursements are recorded with the amount, purpose, recipient, and approver.  
* **Replenishment workflow:** When the petty cash balance drops below a configurable threshold, a request is automatically generated for a top-up.  
* **Reporting:** A dedicated petty cash reconciliation report is generated for leadership review.

#### **C.13 Financial Audit Export**

* **On-demand generation:** A structured, audit-ready export package can be generated on demand by the Finance Admin or Senior Pastor.  
* **Export contents:** Includes the trial balance, income statement, fund-by-fund breakdown, full transaction ledger (all donations and expenses), reconciliation summaries, and gateway webhook logs.  
* **Export format:** Delivered as an Excel workbook with separate worksheets per report type, plus a signed PDF summary.  
* **Immutability:** Once generated, the export is immutable. It is stored securely in S3 with the generation timestamp and generating user recorded.  
* **Compliance:** Designed to meet the requirements of Ghana's Financial Reporting standards, while remaining adaptable for international equivalents.

#### **C.14 Capital Campaign Management (Full Specification)**

*Note: Stewardship & Capital Campaign was listed briefly in Module C.7 in the original document. This section expands it fully.*

* **Campaign creation:** Configure the name, goal amount, currency, start/end dates, associated fund, description, and campaign image.  
* **Visual progress:** Generates a publicly shareable campaign page featuring a visual thermometer/progress bar (no login required for donors).  
* **Pledge management:** Members can pledge a total amount tied to a payment schedule (weekly, monthly, lump sum).  
* **Fulfilment tracking:** Automated reminders are sent via SMS/Email when a pledge payment is due.  
* **Matching gifts:** Configure a matching donor profile (e.g., a donor matches every pledge up to a defined cap).  
* **Multi-year pledges:** Pledges spanning more than one financial year are tracked accurately across periods.  
* **Campaign dashboard:** Tracks total pledged, total received, the gap to the goal, top donors (with an anonymised option), and the overall pledge fulfilment rate.  
* **Donor acknowledgment:** Auto-generates thank-you PDF letters for each donor upon campaign completion.

### **Module D — Events & Registrations**

**Purpose:** Create and manage church events, track signups, and support paid registrations.

* Event creation: title, description, venue, start/end time, service type.  
* Event registration with RSVP tracking and capacity management.  
* Capacity limits with optional waitlist.  
* Registration form builder (basic custom fields).  
* Paid registrations via any enabled payment gateway (re-uses the payment module).  
* Church events calendar with public and internal events.  
* Attendance tie-in: registered vs attended reconciliation.  
* Event announcements pushed to members via SMS, push notification, and email.  
* Sermon archive: upload and distribute audio/video sermon recordings via the member app.

### **Module E — Small Groups & Cell Group Management**

**Purpose:** Structure community and pastoral coverage through cell groups, ministries, and departments.

#### **E.1 Group Setup**

* Create groups: ministry teams, small groups / home fellowships, departments.  
* Group attributes: name, category, description, meeting schedule, assigned leader.  
* Member roster with roles: leader, assistant leader, member.  
* Public or private group designation.

#### **E.2 Cell Group Structure (Zonal)**

* Cell groups organised into Zones; Zones organised into Districts for large churches and multi-campus denominations.  
* Cell leader performance metrics for pastoral oversight (attendance rates, reporting compliance).  
* Cross-cell transfer tracking when members move between groups.

#### **E.3 Group Features**

* Group meeting schedule and group attendance tracking.  
* Group messaging: permission-limited broadcast to group members (SMS, email, push).  
* Cell leader mobile app tools: take attendance, send prayer requests, report on group health.  
* Group-level reporting: attendance trends, active vs inactive members per group.

### **Module F — Communications Hub**

**Purpose:** Send pastoral, operational, and broadcast communication via Email, SMS, WhatsApp, and Push.

#### **F.1 Email (RESEND)**

* **Frictionless Default:** By default, all churches send emails via the platform's master RESEND account using the subdomain format \[church-slug\]@mail.yoursystem.com. This requires zero DNS setup and works instantly upon signup.  
* **Custom Domain (Growth Plan+):** Churches wanting emails to come from noreply@gracecity.org can add their own RESEND API keys and configure DNS DKIM/SPF records in the settings.  
* All emails are queued via Redis/BullMQ with retry logic.

#### **F.2 SMS – Pluggable Provider**

* **Frictionless Default:** The platform uses a single Africa's Talking (AT) master account with a shared Sender ID (e.g., "CHURCHSYS"). SMS costs are deducted from the church's platform wallet/subscription balance.  
* **Custom Sender ID (Mega Plan+):** Churches can register their own custom Sender ID (e.g., "GRACECITY") via the AT adapter by submitting their own API credentials.  
* All phone numbers are normalized to E.164. Opt-in/Opt-out flags are strictly enforced at the database query level.

#### **F.3 Communication Design Rules**

* All phone numbers normalised to E.164 before sending.  
* Enforce opt-in/opt-out flags from the People module — no sends to members who have opted out.  
* All channels use a job queue with retries; log all provider responses.  
* Prayer request submission: members submit prayer requests via the app — assigned to the pastoral team.

#### **F.4 Push Notifications (Firebase Cloud Messaging)**

Real-time member engagement via push notifications:

* Event reminders (configurable advance notice — e.g., 24 hours before).  
* Follow-up task push for pastoral staff.  
* Giving confirmation and digital receipt.  
* Birthday and anniversary greetings.  
* Service reminders (e.g., Saturday evening for Sunday service).  
* Urgent church announcements.

#### **F.5 WhatsApp Business API (Core Channel for Ghana & West Africa)**

* Official WhatsApp Business API integration (via approved providers).  
* Approved template messages for announcements, reminders, receipts, and interactive buttons.  
* Two-way communication support.  
* Broadcasts with proper opt-in management.  
* Primary channel for service reminders, prayer requests, and event RSVPs.

#### **F.6 Telegram Bot Integration**

* **Official integration:** Official Telegram Bot API integration via the standard communication adapter pattern.  
* **Channel linking:** The church can create a Telegram channel or group and link it directly to the platform.  
* **Automated posts:** Supports automated posts for service announcements, event reminders, giving receipts, and prayer request notifications.  
* **Two-way support:** Members can submit prayer requests or RSVP to events directly via Telegram commands.  
* **Secure credentials:** Credentials are stored encrypted in the sms\_provider\_configuration equivalent for messaging platforms.

#### **F.8 Digital Weekly Bulletin**

* **Bulletin builder:** Drag-and-drop sections to easily build out content (announcements, sermon title, events this week, giving update, prayer points).  
* **Publishing formats:** Published as an in-app bulletin (member app), PDF download, and optionally as a web page at \[church-slug\].yoursystem.com/bulletin.  
* **Scheduled publishing:** Bulletins can be prepared in advance and auto-published on Sunday morning.  
* **Bulletin archive:** Past bulletins are archived and permanently accessible to members in the app.

#### **F.9 Member Polls & Surveys**

* **Survey builder:** Create surveys with multiple question types (multiple choice, rating, open text, yes/no).  
* **Distribution:** Send survey links directly via push notification, SMS, email, or WhatsApp.  
* **Anonymous responses:** An anonymous response option is configurable per survey to encourage honest feedback.  
* **Analytics:** Features a real-time results dashboard with response rate tracking.  
* **Contextual surveys:** Surveys can be logically attached to events (post-event feedback) or services (sermon feedback).  
* **Data retention:** Survey history is stored per church tenant.

#### **F.10 Anonymous Feedback System**

* **Dedicated channel:** A dedicated anonymous feedback channel accessible directly from the member app (no name attached to the submission).  
* **Feedback categories:** Includes tags for pastoral concern, service quality, facility issue, general suggestion, and safeguarding concern.  
* **Escalation rules:** Safeguarding concerns are automatically escalated to the Children's Admin and Senior Pastor roles, regardless of the category selected.  
* **Access control:** The feedback inbox is highly restricted and visible only to the Senior Pastor and Super Admin roles.  
* **Response capability:** Pastoral staff can respond anonymously back to the submitter via a tokenised reply link delivered securely to the member's registered email.

### **Module G — Pastoral Care & Follow-Up**

**Purpose:** Turn first-time visitors into connected members, and support ongoing pastoral care for all members.

#### **G.1 Visitor Assimilation Pipeline**

* New visitor pipeline triggered from attendance capture or event registration.  
* Task assignment: call / text / email follow-up tasks assigned to pastoral staff.  
* Optional automated follow-up sequences:  
  * Day 0: Welcome SMS message.  
  * Day 2: Invite to next service.  
  * Day 7: Invite to a cell group.  
  * Day 14: Invite to membership class.

#### **G.2 Ongoing Pastoral Care**

* Pastoral care assignment: pastor or elder assigned to a group of members for regular check-ins.  
* Follow-up task system: create and track tasks for inactive members, bereaved members, and welfare cases.  
* Attendance-based alerts: auto-flag members who miss 3+ consecutive services for pastoral follow-up.

#### **G.3 Welfare Case Management**

* Welfare case tracking: church welfare support (food parcels, hospital visits, funeral assistance, financial support).  
* Hospital and bereavement visit log with assigned elder/pastor and outcome notes.  
* Welfare fund accounting separation from general giving funds.

#### **G.4 Marriage Counselling Tracking**

* **Pre-marital programme:** Manage pre-marital counselling programmes by scheduling sessions, tracking topics covered, and logging attendance.  
* **Confidential session notes:** Capture structured notes per session with visibility strictly restricted to the assigned pastor.  
* **Certification:** Automatically generate a counselling completion certificate upon finishing the programme.  
* **Ongoing counselling:** Support ongoing marriage counselling as a separate case type with strict confidentiality controls.

#### **G.5 Structured Bereavement Support Workflow**

* **Case creation:** A bereavement case is created immediately upon notification of a member's death or a family bereavement.  
* **Automated workflow:** Triggers a structured, day-by-day support timeline to ensure no family falls through the cracks:  
  * **Day 0:** Condolence message sent automatically via WhatsApp/SMS.  
  * **Day 1:** Task generated to assign an elder/pastor for a family visit.  
  * **Day 3:** Funeral support assessment task triggered (evaluating food, transport, and venue support needs).  
  * **Day 7:** Post-funeral follow-up task assigned to the pastoral team.  
  * **Day 30:** One-month grief check-in task assigned.  
* **Financial integration:** Welfare fund disbursements are linked directly to the bereavement case record for transparent tracking and accounting.  
* **Case closure:** The bereavement case is officially closed by the assigned pastor, requiring a final outcome summary.

### **Module H — Multi-Branch & Denomination Management**

**Purpose:** Support multi-campus churches and denominations managing multiple branches from a central office. (Available on Mega and Diocese plans.)

* Centralised denomination dashboard: view all branches' membership, attendance, and giving in one place.  
* Branch-specific data isolation: each campus sees only their own data; head office sees all.  
* Cross-branch member transfer: record and track when members move between branches.  
* Consolidated financial reporting across all branches for the national executive.  
* Multi-branch cron jobs and scheduled reports delivered per campus.

### **Module I — Volunteer Management**

**Purpose:** Manage the operational workforce of the church (ushers, technical team, children's teachers, parking, welcome team, etc.).

**Key Features:**

* Volunteer profile with skills, availability, and service history.  
* Role/skill tagging and rota scheduling.  
* Weekly automated shift assignments and reminders (WhatsApp, SMS, Push).  
* Volunteer check-in for shifts.  
* Hours tracking and appreciation reports.  
* Integration with the Children's Ministry for background checks.

#### **I.7 Background Check Integration**

* **Provider integration:** Integrates with third-party background check providers using an adapter pattern.  
  * Default: Sterling Volunteers (international).  
  * Includes an adapter for local providers (configurable per country).  
* **Automated workflow:** Children's Admin initiates a background check request → volunteer receives an email with a secure link → completes the check directly with the provider → result is returned via webhook → stored as a status (pass/fail/pending) on the volunteer profile.  
* **Expiry tracking:** Automatically tracks background check expiry and generates alerts when checks are due for renewal (default: 2 years).  
* **Data privacy & security:** No raw background check data is stored on the platform — only the pass/fail status and expiry date. Full raw reports are held securely by the background check provider.  
* **Assignment blocking:** Volunteers with expired or failed background checks are automatically barred by the system from being scheduled for Children's Ministry assignments.

**Note:** Only users with "Children's Ministry Leader" role can access sensitive child data. RLS policies ensure child data is never visible to non-authorized roles, even via direct database query.

### **Module J — Children's Ministry & Safe Check-in**

**Purpose:** Provide secure, compliant management of children's programs while protecting minors and meeting safeguarding standards.

**Key Features:**

* Guardian check-in / check-out using matching QR codes or PIN.  
* Real-time teacher dashboard showing allergies, medical alerts, and pickup rules.  
* Automatic age-based class/room assignment.  
* Teacher-to-child ratio enforcement and alerts.  
* Digital parental consent management.  
* Incident reporting and safeguarding records.  
* Volunteer background check tracking for children's workers.

#### **J.7 Youth Group Management (Ages 13–25)**

*Note: A dedicated Module T (Youth Ministry) provides full specification. Module J covers the bridge between children's ministry and youth ministry.*

* **Age-based automatic transition:** Children reaching a configured age threshold (default: 13\) are automatically flagged for transition from Children's Ministry to Youth Ministry.  
* **Transition workflow:** Triggers a structured process: parent notification → youth leader introduction → profile transferred to the Youth module with children's historical data securely archived.  
* **Guardian permissions:** Parental/guardian viewing permissions are maintained on youth profiles until a configurable age of majority (default: 18).

#### **J.8 Parent Communication Portal**

* **Parent-facing app section:** A dedicated section within the member mobile app displaying only information relevant to their linked children.  
* **Real-time notifications:** Parents receive instant push notifications for their child's check-in and check-out events.  
* **Class assignment visibility:** Parents can view class and room assignments prior to arriving at the church.  
* **Moderated teacher communication:** Parents can send messages to their child's class teacher. All communication is moderated—no direct, unmonitored parent-teacher chat is permitted, strictly enforcing safeguarding protocols.  
* **Digital consent forms:** Parents can digitally complete and sign consent forms for off-site activities, medical treatments, and photography.  
* **Immutable consent records:** All submitted consent records are stored immutably alongside a timestamp and the verified parent identity.

#### **J.9 Child Medical Records Dashboard**

* **Detailed medical profiles:** Captures allergies (including severity levels), current medications, medical conditions, emergency contacts, and GP details for each child.  
* **Teacher dashboard alerts:** Medical alerts are displayed prominently on the teacher's check-in dashboard, colour-coded by severity.  
* **Active allergy alerts:** The system triggers warnings if any snack or food item is distributed in class (the teacher logs food distribution → the system cross-checks the class roster for allergies → alerts immediately).  
* **Incident reporting:** A structured incident report form capturing the exact time, nature of the incident, witnesses, actions taken, and parent notification status.  
* **Restricted access:** Incident reports are highly sensitive; they are stored securely with access restricted exclusively to the Children's Admin and Senior Pastor.

#### **J.10 Camp & Retreat Management**

* **Event creation:** Supports retreat and camp creation with separate, elevated safeguarding requirements compared to standard events.  
* **Participant rosters:** Enforces mandatory parental consent per event directly on the participant roster.  
* **Ratio enforcement:** Automatically monitors volunteer-to-participant ratios (configurable, default: 1:6 for under-12s) and alerts leadership if the event is understaffed.  
* **Medical form collection:** Requires specific, up-to-date medical forms to be collected per participant before attendance can be confirmed.  
* **Emergency contact verification:** Mandates emergency contact verification before a participant is marked as confirmed to attend.  
* **Post-retreat debrief:** Requires a structured post-retreat safeguarding debrief form to be completed by the lead volunteer before the event can be closed out.

### **Module K — Reporting & Dashboards**

* Attendance dashboard: trends, first-timers, drop-off rates, service comparison.  
* Giving dashboard: totals by fund, time period, gateway split, donor statement status.  
* Communications dashboard: messages sent by channel, delivery rates, failures.  
* Cell group dashboard: group health, leader performance, attendance rates.  
* Welfare and pastoral care summary reports.  
* All exports (CSV and PDF) are permission-gated by role and tenant-scoped via RLS.

#### **K.6 Custom Report Builder**

* **Drag-and-drop builder:** Allows admins to easily create custom reports without requiring any code changes.  
* **Selectable data sources:** Choose from core domains including People, Attendance, Giving, Groups, Events, and Pastoral Care.  
* **Filter builder:** Add granular filters based on any field (e.g., date range, member status, fund, branch).  
* **Column selection:** Customise exactly which fields and data points to display in the report.  
* **Aggregations:** Apply mathematical functions such as sum, count, average, min, and max per numeric field.  
* **Visualisations:** Select from multiple chart types, including bar, line, pie, and data tables.  
* **Saved & scheduled reports:** Name and save report configurations, and schedule them for automatic delivery (e.g., emailing a PDF on a configurable schedule).  
* **Shared reports:** The Finance Admin (or other creators) can share saved report configurations with other authorised roles.

#### **K.7 Advanced Analytics**

| Report | Description |
| :---- | :---- |
| **Year-on-Year Growth** | Membership, attendance, and giving metrics compared across calendar years. |
| **Demographic Breakdown** | Distribution analysis by age bands, gender, occupation, and marital status. |
| **Tithe Compliance Report** | Compares members giving ≥10% of estimated income against irregular givers (opt-in, highly configurable per church). |
| **Retention & Churn Analysis** | Identifies members who have not attended in 30/60/90 days and tracks retention trends over time. |
| **Giving Capacity Scoring** | Estimates giving potential tiers based on historical patterns (High/Medium/Low — strictly anonymised). |
| **Referral Source Report** | Tracks how members found the church and provides referral chain analysis. |
| **Engagement Score Distribution** | Displays the congregation-wide engagement tier breakdown over time. |

### **Module L — Admin & Security**

* Role management (RBAC) — assign and adjust roles per user.  
* Audit logs — who did what, and when, with before/after values for sensitive fields. All logs include church\_id for tenant isolation.  
* System settings: church branding (logo, colours, church name), country, primary currency, date format, language, tax regime.  
* Integration settings: Payment gateways (Paystack, Stripe, PayPal keys), RESEND config, SMS provider config.  
* Custom fields: add church-specific data fields to member profiles without code changes.  
* Feature flags: enable or disable modules per church install via configuration, not code forks.

#### **L.5 Two-Factor Authentication (2FA) for All Users**

* **Availability:** 2FA is available to all user roles (previously only specified for the Platform Super Admin).  
* **Supported methods:** TOTP authenticator app (e.g., Google Authenticator, Authy), SMS OTP, and email OTP.  
* **Enforcement levels:**  
  * **Optional:** Member is prompted but not required to set it up.  
  * **Recommended:** Prompts on first login but can be dismissed.  
  * **Mandatory:** Enforced by default for Finance Admin, Children's Admin, and Super Admin roles; configurable per church.  
* **Per-church policy:** The Church Super Admin can set the minimum 2FA requirement for their entire church.  
* **Recovery codes:** 8 single-use codes are generated upon 2FA enrollment and stored securely as hashes.

#### **L.6 Single Sign-On (SSO)**

* **Standard protocol:** SSO support is provided via the OAuth 2.0 / OIDC standard.  
* **Supported providers:** Google Workspace and Microsoft Entra ID (Azure AD).  
* **Primary use case:** Ideal for large denominations managing staff access via their existing corporate IT identity provider.  
* **Configuration:** Available on Mega and Diocese plans. The admin enters the OIDC discovery URL and client credentials per church.  
* **JIT (Just-in-Time) provisioning:** New users logging in via SSO are automatically created with a default role; an admin must then approve and assign their full role.  
* **Authentication constraint:** SSO users cannot set a local password; their authentication is handled exclusively via the SSO provider.

#### **L.7 Data Residency & Infrastructure Agnostics**

The platform is containerized using Docker, meaning it can be deployed on any cloud provider (AWS, DigitalOcean, Hetzner, GCP, Azure) or even on-premise bare metal.

* **Multi-Region Routing:** The church table contains a region column (e.g., eu-west, us-east, af-south).  
* **Dynamic Data Source Routing:** The NestJS API dynamically routes database connections based on the tenant's region. If a church selects EU residency during signup, the API connects to the European PostgreSQL cluster.  
* **Object Storage:** S3-compatible APIs are used for file storage, allowing deployment with MinIO (self-hosted), Cloudflare R2, AWS S3, or DigitalOcean Spaces without changing code.


#### **L.8 ISO 27001 Compliance Roadmap Controls**

The following controls are implemented in preparation for ISO 27001 certification:

* **Information security policy:** Fully documented and version-controlled.  
* **Asset management:** A comprehensive asset register is maintained for all platform components.  
* **Risk management:** A risk assessment and treatment plan is in place and reviewed annually.  
* **Vulnerability management:** Automated dependency scanning (e.g., Snyk/Dependabot) is integrated directly into the CI/CD pipeline.  
* **Penetration testing:** An annual third-party penetration test of the full platform is conducted (beyond standard RLS testing).  
* **Incident response:** The security incident response procedure is thoroughly documented in the operator runbooks.  
* **Supplier assessments:** Security assessments are conducted for all third-party integrations, including payment gateways and SMS providers.  
* **BC/DR testing:** The business continuity and disaster recovery plans are tested bi-annually.

### **Module M — Data Import & Migration Tools**

* Excel/CSV import with intelligent column mapping.  
* Duplicate detection and merging.  
* Historical giving and attendance import.  
* Validation report and error handling.  
* Goal: Complete church onboarding (including data) in under 31 minutes.

Here is the properly formatted document. The content has been organized for clarity and scannability using Markdown, and LaTeX has been applied strictly for the SQL database schema definitions as instructed. You can highlight the text below, copy it, and paste it directly into Microsoft Word.

---

## **Module O — Worship & Service Planning**

**Purpose:** Enable worship teams, pastors, and technical staff to collaboratively plan, schedule, and execute church services with full visibility into responsibilities, song selections, and service order.

### **O.1 Service Plan Builder**

* **Service linkage:** Each service plan is created and linked directly to a specific service\_occurrence.  
* **Drag-and-drop builder:** Easily construct the service order using predefined item types:  
  * Song  
  * Scripture reading  
  * Prayer  
  * Sermon  
  * Announcements  
  * Offering  
  * Custom item (free text)  
* **Item details:** Each item can be assigned to a specific person (responsibility), given an estimated duration, annotated with notes, and linked to media attachments.  
* **Automated timing:** The total service duration is calculated automatically by aggregating individual item durations.  
* **Team distribution:** The completed service plan is shared instantly with all assigned team members via push notification and email.  
* **Versioning:** Drafts can be saved iteratively. The finalised version is automatically locked 24 hours before the service begins.  
* **Post-service review:** Allows the team to record post-service notes comparing what actually happened against the original plan.

### **O.2 Song & Hymn Library**

* **Comprehensive database:** Stores song title, artist/composer, CCLI number (if applicable), key, tempo, and tags (e.g., contemporary, traditional, hymn, gospel).  
* **Resources:** Securely stores chord charts and lyrics associated with each song.  
* **Categorisation:** Songs are logically categorised (e.g., worship, praise, offering, communion, closing, custom).  
* **Usage tracking:** The system automatically logs every instance a song is scheduled within a service plan.  
* **Analytics:** Generates setlist history reports detailing song frequency, last used date, and "team favourite" rankings.  
* **Search capabilities:** Quickly find songs by title, keyword within lyrics, CCLI number, key, or tag.

### **O.3 CCLI Licence Management**

* **Configuration:** The church's official CCLI licence number is stored securely in System Settings.  
* **Automated reporting:** A song usage report is automatically compiled from historical service plans to align with the CCLI reporting period (typically a 2-year cycle).  
* **Export format:** Generates a formatted report detailing song title, CCLI number, and usage count, ready for direct submission to CCLI.  
* **Renewal alerts:** Sends an automated notification to leadership 60 days prior to the CCLI licence renewal date.

### **O.4 Music & Technical Team Scheduling**

* **Role specific scheduling:** Manages separate schedules for distinct worship team roles: Worship Leader, Vocalist, Guitarist, Bassist, Drummer, Keyboardist, Sound Technician, Lighting Operator, Projection Operator, and Livestream Operator.  
* **Rota creation:** Easily create weekly rotas and assign specific team members to roles for each service plan.  
* **Availability management:** Team members can proactively block out unavailable dates via the mobile app; the system automatically excludes them from scheduling suggestions.  
* **Automated reminders:** Sends shift reminders via WhatsApp, SMS, or push notification 48 hours before the service.  
* **Replacement workflow:** If a scheduled member declines their assignment, an automatic notification is sent to a predefined backup list, and the admin is alerted.  
* **Integration:** Fully integrated with Module I (Volunteer Management) for accurate volunteer hours tracking.

### **O.5 Sermon Preparation & Notes**

* **Sermon records:** Links a detailed sermon record directly to the service plan, including title, scripture references, outline, and full notes.  
* **Rich text editor:** Features a rich text editor for drafting sermon notes, complete with scripture auto-lookup via a Bible API integration.  
* **Series grouping:** Organises individual sermons into thematic series, complete with series banner images.  
* **Collaboration:** Notes can be shared securely with associate pastors for collaborative preparation (controlled via specific permissions).  
* **Archive linking:** Post-service, the system links the sermon recording, presentation slides, and notes together within the permanent sermon archive.  
* **Distribution:** Sermon notes are easily exportable as a PDF for distribution to the congregation.

### **O.6 Presentation Software Integration**

* **Seamless export:** Allows for the export of the service order and song lyrics in formats directly compatible with industry-standard presentation software:  
  * ProPresenter (XML export)  
  * EasyWorship (XML export)  
  * OpenLP (XML export)  
  * Google Slides (basic export)  
* **One-click delivery:** From the finalised service plan, the admin can generate and download the presentation file with a single click, ready for the projection operator.

---

## **Module P — Discipleship & Learning Management**

**Purpose:** Provide a robust framework for structured discipleship pathways, membership classes, Bible study programmes, and certification tracking to support spiritual development.

### **P.1 Course & Programme Builder**

* **Course creation:** Define the course title, description, category (e.g., membership class, discipleship, leadership training, Bible study), and upload a cover image.  
* **Hierarchical structure:** Courses are organised into modules, and modules are broken down into individual lessons.  
* **Rich lesson types:** Supports diverse content delivery including text/articles, embedded video, audio messages, PDF documents, interactive quizzes, and assignments.  
* **Prerequisite enforcement:** Allows admins to mandate the completion of a specific course or module before a member can unlock the next stage.  
* **Flexible enrolment:** Admins can manually enrol specific members, or members can self-enrol if the course is flagged as publicly available.  
* **Progress tracking:** Granular progress tracking is visible to both the course administrator and the individual member.

### **P.2 Quiz & Assessment Engine**

* **Quiz builder:** Create assessments using multiple choice, true/false, and short answer question formats.  
* **Configurable thresholds:** Set a custom pass mark configuration (default is 70%).  
* **Attempt limits:** Define whether members have unlimited attempts or a restricted number of retries per quiz.  
* **Immediate feedback:** Optionally display the correct answers immediately after the member submits the quiz.  
* **Result tracking:** Quiz results are stored permanently against the member's enrolment record.  
* **Retake management:** If a member fails, they can be forced to wait for a configurable period before attempting a retake.

### **P.3 Certificate Generation**

* **Customisable templates:** Design certificates featuring the church logo, church name, course title, member name, completion date, and an uploaded signature image of the pastor.  
* **Automated generation:** The system automatically generates a PDF certificate the moment a course is successfully completed.  
* **Delivery:** Certificates are delivered instantly via push notification and email containing a secure download link.  
* **Central registry:** Maintains a central, searchable log of all certificates issued by the church.  
* **External verification:** Generates a unique verification URL for each certificate, allowing external bodies to confirm its authenticity.

### **P.4 Bible Reading Plans**

* **Built-in library:** Includes common, pre-configured reading plans (e.g., Chronological, Old & New Testament, New Testament only, Psalms & Proverbs).  
* **Custom builder:** Allows the church to create entirely custom reading plans (defining the title, daily readings, and linking to specific sermon series).  
* **Daily reminders:** Enrolled members receive automated daily push notifications reminding them of their reading.  
* **Progress tracking:** Members simply mark each day's reading as complete within the mobile app to track their progress.  
* **Group reading:** Supports enrolling an entire cell group together, allowing the group leader to monitor collective reading progress.

### **P.5 Digital Resource Library**

* **File management:** A centralised library for distributing church-produced resources such as e-books, devotionals, Bible study guides, sermon notes PDFs, and vision documents.  
* **Discovery:** Resources are easily searchable using categories and tags.  
* **Access control:** Define visibility rules per resource: public (no login required), members only, or restricted to specific groups.  
* **Analytics:** Tracks download metrics to determine how many members accessed each resource.  
* **Secure storage:** Files are stored securely in S3-compatible object storage and undergo automatic virus scanning upon upload.

---

## **Module R — Facilities & Resource Management**

**Purpose:** Comprehensively manage church buildings, rooms, equipment, and vehicles — handling complex bookings, scheduling maintenance, and tracking critical assets.

*Note: The facility and resource\_booking tables were defined in the original data model but lacked functional specification. This module provides that complete specification.*

### **R.1 Facility & Room Register**

* **Comprehensive register:** Maintains a detailed register of all church-managed facilities, including the main auditorium, halls, classrooms, specific offices, and external properties.  
* **Detailed attributes:** Captures room name, maximum capacity, floor level, building location, and specific amenities (e.g., projector, audio system, whiteboard, air conditioning), alongside reference photos.  
* **Visual availability:** Provides an availability calendar per room, displaying confirmed bookings at a glance to prevent scheduling conflicts.

### **R.2 Room Booking Workflow**

* **Request submission:** Any authorised admin user can submit a request to book a specific room for an event or internal activity.  
* **Conflict prevention:** The system's logic automatically detects and prevents double-booking of any facility.  
* **Approval routing:** Booking requests are routed directly to the designated Facilities Manager role for final approval.  
* **Recurring schedules:** Supports complex weekly or monthly recurring room bookings (e.g., securing the main hall for Sunday service and Wednesday prayer meetings indefinitely).  
* **Buffer times:** Automatically applies a configurable setup/teardown buffer time before and after each booking (e.g., blocking out 30 minutes on either side) to ensure smooth transitions.  
* **Confirmation delivery:** Approved booking confirmations are sent to the requester immediately via push notification and email.  
* **Calendar integration:** Room bookings are seamlessly integrated with the public church events calendar to ensure alignment.

### **R.3 Equipment Inventory & Management**

* **Equipment database:** Maintains a detailed register of valuable items such as microphones, projectors, cameras, chairs, tables, musical instruments, IT equipment, and vehicles.  
* **Item tracking:** Records the item name, description, serial number, purchase date, current condition, designated storage location, and the specific person responsible for the item.  
* **Booking system:** Equipment can be requested and booked alongside a room booking or booked completely independently for off-site use.  
* **Return auditing:** Requires confirmation upon the return of loaned equipment, with the current condition explicitly noted during the return process.  
* **Maintenance history:** Maintains a permanent log recording all repairs, routine servicing events, and periodic condition assessments.

### **R.4 Vehicle & Transport Management**

* **Vehicle registry:** Registers all church-owned vehicles (e.g., buses, minivans, cars) along with their registration numbers, passenger capacity, and primary assigned driver.  
* **Transport requests:** Allows ministry leaders to formally request transport for an upcoming event or ministry trip.  
* **Logistics management:** Facilitates driver assignment and comprehensive schedule management.  
* **Fuel tracking:** Logs fuel purchases per vehicle, correlating them with current mileage for efficiency tracking.  
* **Service alerts:** Generates automated service due reminders based on accumulated mileage thresholds or calendar dates.  
* **Trip auditing:** Logs detailed trip data including departure time, destination, passenger manifest, and return time.

### **R.5 Maintenance Request Tracking**

* **Issue reporting:** Any staff member can quickly submit a maintenance request via the admin web dashboard or mobile app.  
* **Structured requests:** Captures the specific location, a detailed description of the issue, a priority level (urgent, normal, low), and allows for photo attachments.  
* **Task assignment:** Requests are assigned directly to internal maintenance staff or flagged for an external contractor.  
* **Status tracking:** Follows a clear workflow: Submitted → Assigned → In Progress → Completed.  
* **Resolution logging:** Requires completion confirmation and logs the final repair cost.  
* **Preventative maintenance:** Allows for scheduling recurring maintenance tasks (e.g., HVAC servicing every 6 months, fire extinguisher inspections annually).  
* **Financial integration:** Completed maintenance costs are automatically tracked and logged within the expense module.

---

## **Module S — Member Engagement & Social**

**Purpose:** Actively build community within the church through digital social features, interactive bulletin boards, and secure peer-to-peer connection tools hosted safely within the platform environment.

### **S.2 Member Directory (Enhanced)**

* **Opt-in directory:** A secure member directory displaying photos, names, and approved church contact details.  
* **Granular privacy:** Members maintain absolute control over their visibility settings: visible to all members, visible only to their assigned groups, or completely hidden.  
* **Advanced search:** Easily find members by name, assigned department, or cell group affiliation.  
* **Secure connection:** Members can initiate a conversation using the in-app direct messaging system without ever needing to expose their personal phone numbers or email addresses.  
* **Privacy by default:** The directory is strictly opt-in; a member's profile remains completely hidden by default unless they explicitly choose to enable visibility.

### **S.3 In-App Direct Messaging**

* **Group-Only for Youth:** Direct messaging is strictly disabled for anyone under 18\. Youth members can only communicate in group chats where at least two vetted adult leaders are present.  
* **Adult DMs:** Adult members can opt-in to direct messaging. Messages are retained for 2 years for audit purposes.  
* **Automated Moderation:** All messages pass through a profanity and grooming-detection filter. Flagged messages trigger an immediate alert to the Children's Admin / Safeguarding Officer.  
* **Reporting:** Any user can report a message. Reported messages are hidden from the recipient and escalated to the Super Admin for review.

### **S.4 Live Chat with Pastoral Team**

* **Availability Routing:** Pastoral staff toggle their availability. Chats are routed to available staff.  
* **Escalation:** Chats can be escalated to a Senior Pastor.  
* **Audit Trail:** All live chat transcripts are permanently attached to the member's pastoral care profile for continuity.

---

## **Module T — Youth Ministry**

**Purpose:** Deliver a dedicated youth and young adults ministry management suite featuring age-appropriate tools, robust parent oversight, and uncompromising safeguarding compliance.

### **T.1 Youth Group Management**

* **Age banding:** Youth groups are created and configured with specific age bands (e.g., 13–17, 18–25).  
* **Dedicated leadership:** Facilitates youth leader assignment distinct and separate from children's ministry leadership.  
* **Enhanced profiles:** Utilises an extended youth profile that builds upon the standard person profile, incorporating youth-specific fields (e.g., school name, school year, hobbies, spiritual goals).  
* **Parental links:** Strict parent/guardian linkage is maintained on all profiles for members under the age of 18\.  
* **Automated transitions:** Tracks birthday milestones and triggers an automated transition workflow to the next age group, simultaneously notifying parents and the new youth leader.

### **T.2 Youth Attendance & Engagement**

* **Isolated tracking:** Provides separate, distinct attendance tracking specifically for youth services and events.  
* **Tailored engagement score:** Adapts the standard engagement score (Module A.7) to utilise youth-relevant signals (e.g., youth service attendance, youth group participation, youth discipleship course progress).  
* **Proactive alerts:** Generates "At-risk" alerts, automatically flagging youth for pastoral attention when their engagement score drops significantly.  
* **Contextual awareness:** Supports configurable "School exam periods" where anticipated attendance dips are understood and not erroneously flagged as a pastoral concern.

### **T.3 Youth Events & Retreats**

* **Specialised events:** Utilises a youth-specific event type incorporating mandatory, additional safeguarding data fields.  
* **Consent enforcement:** Strict enforcement of mandatory parental consent for any youth event involving travel or an overnight stay.  
* **Dynamic medical data:** Medical information is collected specifically per event (distinct from the main profile) to capture any recent changes in health status or medication.  
* **Ratio monitoring:** Automatically enforces volunteer-to-youth ratios (configurable by specific age band) for all youth events.  
* **Emergency verification:** Requires positive emergency contact confirmation before a youth participant is marked as confirmed for an event.  
* **Safeguarding debrief:** Mandates a comprehensive post-event retreat debrief report to be submitted by the lead youth leader.

### **T.4 Youth Discipleship Tracks**

* **Targeted curriculum:** Discipleship courses within Module P can be specifically tagged and tailored for a youth audience.  
* **Age-appropriate reading:** Provides specific youth Bible reading plans utilizing age-appropriate language versions and themes.  
* **Mentorship matching:** Facilitates the pairing of youth members with vetted adult mentors from the wider congregation.  
* **Mentorship auditing:** Maintains a mentorship log detailing meeting records, topics discussed, and developmental goals set.  
* **Oversight reporting:** Generates a comprehensive mentorship progress report for high-level youth pastor oversight.

### **T.5 Parent Communication for Youth**

* **Weekly digests:** Automates the delivery of a weekly youth ministry update to parents, detailing what was taught, upcoming events, and current prayer points.  
* **Meeting scheduling:** Allows the youth leader to formally request and schedule a parent meeting directly from within the system.  
* **Feedback portal:** Provides a dedicated parent feedback portal where parents can submit concerns or feedback directly to youth leadership (Note: this is not anonymous — identity verification is required to process the feedback).

---

## **Module U — Missions, Outreach & Partnerships**

**Purpose:** Centrally manage church mission trips, local community outreach projects, external ministry partnerships, and visiting guest speakers.

### **U.1 Mission Trip Management**

* **Trip planning:** Create comprehensive mission trips detailing destination, precise dates, core purpose, team size limits, and the total required budget.  
* **Application workflow:** Manage team recruitment by opening applications to members; the designated leader then reviews and approves participants.  
* **Compliance checklists:** Enforces pre-trip requirements via a detailed checklist per participant (e.g., valid passport, required vaccinations, mandatory training sessions, fundraising targets).  
* **Integrated fundraising:** Each participant can manage a personal fundraising goal; supporters donate through the standard giving module, designating their gift specifically to that participant's mission fund.  
* **Training linkage:** Link directly to required preparatory courses hosted in Module P.  
* **Financial oversight:** Track the mission trip's budget versus actual expenses transparently via integration with Module N.  
* **Post-trip reporting:** Requires a structured debrief form to be submitted by the team leader upon return, which can then be shared with the congregation via the sermon archive or social feed.

### **U.2 Community Outreach Projects**

* **Project registry:** Maintain an active register of outreach projects such as food distribution, school support initiatives, hospital visitation, and community clean-ups.  
* **Project parameters:** Define project details including name, type, target community, responsible leader, schedule, and allocated budget.  
* **Volunteer mobilisation:** Members can seamlessly sign up to volunteer for specific outreach events directly through the mobile app.  
* **Impact metrics:** Track tangible impact metrics including the total number of people served, items distributed, and total volunteer hours invested.  
* **Visual documentation:** Event photos can be uploaded and permanently linked to the project record.  
* **Reporting:** Automatically generate an annual community impact summary designed for leadership review and denominational reporting requirements.

### **U.3 Partner Church & Organisation Directory**

* **External directory:** Maintain a structured directory of sister churches, affiliated ministries, and external partner organisations.  
* **Categorisation:** Classify partners by type: sister church, mission organisation, NGO/charity, educational institution, or denominational body.  
* **Relationship tracking:** Centralise contact details, log relationship history, and track collaboratively hosted events.  
* **Joint events:** Events co-hosted with partner organisations can be explicitly flagged and co-promoted within the platform.

### **U.4 Guest Speaker Management**

* **Speaker profiles:** Build detailed profiles for guest speakers including name, ministry affiliation, contact details, biography, headshot, typical sermon topics, and a log of previous visits.  
* **Service integration:** Schedule a visit by directly linking the guest speaker to a specific, upcoming service plan.  
* **Logistics management:** Track critical logistics such as travel arrangements, accommodation bookings, and process honorarium payments (linked directly to the Module N expense/payroll system).  
* **Content archive:** Maintain a speaker archive linking all past visits with their corresponding sermon recordings.  
* **Formal invitations:** Generate formal invitation letters from customisable templates and dispatch them via email directly through the platform workflow.

### **U.5 Grant & External Funding Tracking**

* **Grant registry:** Maintain a register of all grants detailing the funding body, awarded amount, intended purpose, application date, award date, and specific reporting requirements.  
* **Fund segregation:** Automatically create a dedicated fund within Module C to track all grant income strictly separated from general funds.  
* **Milestone management:** Track critical grant reporting deadlines utilizing automated system reminders.  
* **Expenditure auditing:** Ensure expenses are accurately tagged against the specific grant fund to facilitate precise funder reporting.  
* **Audit export:** Generate a financial summary export specifically formatted to meet standard grant funder submission requirements.

---

## **4\. Mobile App — React Native (TypeScript)**

### **4.1 Design Philosophy**

The mobile app is the PRIMARY interface for church members — not the web app. Most church members will never access the system via a web browser; they live on their smartphones. The app must be lightweight and performant on low-end Android smartphones, which are the dominant device in many markets. Every core member action must be achievable on-device without needing to visit the admin web panel.

### **4.2 Member-Facing Features**

| Feature | User Type | Priority |
| :---- | :---- | :---- |
| **Sunday service check-in (QR or one-tap)** | Member | Critical |
| **Tithe and offering via any enabled gateway** | Member | Critical |
| **Church event calendar and RSVP** | Member | Critical |
| **Push notification announcements** | Member | Critical |
| **Prayer request submission** | Member | High |
| **Sermon recordings / archive access** | Member | High |
| **Own profile update (phone, address)** | Member | High |
| **Giving history and digital receipt view** | Member | High |
| **Group messaging (if assigned)** | Member | Medium |
| **Member directory (optional, permissions-gated)** | Member | Medium |

### **4.3 Leader & Admin Mobile Features**

| Feature | User Type | Priority |
| :---- | :---- | :---- |
| **Attendance dashboard and reports** | Pastor / Admin | High |
| **Giving analytics and reports** | Pastor / Admin | High |
| **Cell group attendance taking** | Cell Leader | High |
| **Follow-up task management** | Pastoral Staff | High |
| **Member birthday notifications / greetings** | Admin | Medium |

### **4.4 Authentication**

* Mobile uses the same authentication as the API: email/password with optional OTP.  
* Token-based authentication: JWT with churchId, userId, role claims.  
* Biometric unlock (device-level) recommended for quick re-access.

### **4.5 Push Notifications**

Real-time member engagement is delivered via push notifications rather than always-on sockets:

* Event reminders (configurable advance notice — e.g., 24 hours before).  
* Follow-up task push for pastoral staff.  
* Giving confirmation and digital receipt.  
* Birthday and anniversary greetings.  
* Service reminders (e.g., Saturday evening for Sunday service).  
* Urgent church announcements.

### **4.6 Offline-First Capabilities**

* Full offline support for Sunday service check-in, prayer requests, RSVPs, and giving intent.  
* Local database (SQLite \+ SQLCipher) with automatic background sync.  
* Clear offline mode indicators and queued actions.  
* Designed for frequent power outages and unstable networks common in Ghana.

### **4.7 Additional Member-Facing Features**

| Feature | Module | Priority |
| :---- | :---- | :---- |
| **Access discipleship courses (LMS)** | Module P | High |
| **Bible reading plan daily tracking** | Module P | High |
| **Church social feed** | Module S | High |
| **Digital bulletin access** | Module F | High |
| **Direct messaging (member-to-member)** | Module S | Medium |
| **Youth ministry features (age-gated)** | Module T | High |
| **Certificate downloads** | Module P | Medium |
| **Mission trip fundraising status** | Module U | Low |
| **Resource library downloads** | Module P | Medium |
| **Poll/survey participation** | Module F | Medium |
| **Anonymous feedback submission** | Module F | Medium |

### **4.8 Additional Leader & Admin Mobile Features**

| Feature | Module | Priority |
| :---- | :---- | :---- |
| **Service plan view and approval** | Module O | High |
| **Worship team availability management** | Module O | High |
| **Youth group management tools** | Module T | High |
| **Room booking requests** | Module R | Medium |
| **Mission trip team management** | Module U | Medium |
| **Maintenance request submission** | Module R | Medium |
| **Payroll approval (Finance Admin)** | Module N | High |

---

## **5\. System Architecture**

### **5.1 Technology Stack**

| Layer | Technology | Justification |
| :---- | :---- | :---- |
| **API / Backend** | NestJS (TypeScript) | Modular architecture, decorator-based, strong TypeScript support, enterprise-grade. |
| **Admin Web** | React SPA (TypeScript) | Dynamic dashboards, giving analytics, event management, real-time updates. |
| **Mobile App** | React Native (TypeScript) | Cross-platform iOS and Android, shared codebase, performant on low-end Android. |
| **Database** | PostgreSQL 15+ | Row-Level Security (RLS) for multi-tenancy, JSONB support, rich reporting. |
| **Cache / Queue** | Redis | Background job queues for email, SMS; caching for reports; session storage. |
| **Payments** | Paystack, Stripe, PayPal SDKs | Dynamically loaded based on church config – adapter pattern. |
| **SMS** | Africa's Talking (default) \+ adapter | Can be replaced with Twilio, MessageBird, etc. |
| **Email** | RESEND  | Transactional and broadcast email via in-app RESEND configuration. |
| **Push Notifications** | Firebase Cloud Messaging (FCM) | In-app push alerts for events, announcements, and task reminders. |
| **Object Storage** | S3-compatible (MinIO, AWS S3, Cloudflare R2) | Sermon recordings, event photos, financial report PDFs. |
| **Reverse Proxy** | Nginx / Caddy | Subdomain routing, SSL termination, rate limiting. |
| **CDN / WAF** | Cloudflare | DDoS protection, wildcard SSL, custom domain routing. |

### **5.2 High-Level Architecture**

┌─────────────────────────────────────────────────────┐  
│                   REVERSE PROXY                      │  
│         (Nginx/Caddy \+ Cloudflare WAF)              │  
│    Subdomain routing \+ SSL termination \+ Rate limit │  
└───────────────────────┬─────────────────────────────┘  
                        │  
              ┌─────────▼──────────┐  
              │  NestJS API Server  │  
              │  (Stateless, PM2)   │  
              │  Tenant Middleware  │  
              │  PlanGuard          │  
              │  RLS Context Setter │  
              └────┬──────────┬────┘  
                   │          │  
        ┌──────────▼─┐  ┌─────▼──────────┐  
        │ PostgreSQL  │  │     Redis       │  
        │ (RLS Active)│  │ (BullMQ Jobs,  │  
        │ All Tenants │  │  Cache, Rate   │  
        │ church\_id   │  │  Limiting)     │  
        └─────────────┘  └────────────────┘  
                   │  
        ┌──────────▼──────────┐  
        │  S3-Compatible       │  
        │  Object Storage      │  
        │  (Photos, PDFs,      │  
        │   Sermon Files)      │  
        └─────────────────────┘

### **5.3 Platform Deployment Architecture (Stage 1 & Stage 2\)**

**Stage 1: Launch Architecture (Months 1–9, up to \~300 churches)**

Designed to be lean, affordable, and deployable on a single managed cloud provider (e.g., Railway, Render, DigitalOcean App Platform, or a single well-provisioned VPS with Docker Compose):

┌─────────────────────────────────────────────────────┐  
│                   REVERSE PROXY (Nginx/Caddy)       │  
│         Subdomain routing \+ SSL termination         │  
│         (\*.yoursystem.com → single API server)       │  
└───────────────────────┬─────────────────────────────┘  
                        │  
              ┌─────────▼──────────┐  
              │  NestJS API Server  │  
              │  (PM2, 4 workers)   │  
              │  Tenant Middleware  │  
              │  RLS Context Setter │  
              └────┬──────────┬────┘  
                   │          │  
        ┌──────────▼─┐  ┌─────▼──────────┐  
        │ PostgreSQL  │  │     Redis       │  
        │ (Single DB  │  │  (Job Queues,   │  
        │  All Tenants│  │   Cache, Rate   │  
        │  RLS Active)│  │   Limiting)     │  
        └─────────────┘  └────────────────┘  
                   │  
        ┌──────────▼──────────┐  
        │  S3-Compatible       │  
        │  Object Storage      │  
        │  (Photos, PDFs,      │  
        │   Sermon Files)      │  
        └─────────────────────┘

**Estimated infrastructure cost at Stage 1:** $40–$80/month total. Shared across all tenants. Dramatically lower than 300 individual Cloudways apps.

**Stage 2: Growth Architecture (Months 10+, 300–5,000+ churches)**

As the church base grows, the architecture scales horizontally with minimal refactoring:

┌────────────────────────────────────────────────────────────┐  
│              CDN \+ WAF \+ DDoS Protection                   │  
│          (Cloudflare — subdomain/custom domain routing)     │  
└───────────────────────────┬────────────────────────────────┘  
                            │  
              ┌─────────────▼────────────┐  
              │    Load Balancer           │  
              └──┬──────────┬──────────┬──┘  
                 │          │          │  
         ┌───────▼──┐ ┌─────▼───┐ ┌───▼──────┐  
         │ API Node │ │ API Node│ │ API Node  │  
         │    1     │ │    2    │ │    3      │  
         └──────────┘ └─────────┘ └──────────┘  
                 │          │          │  
         ┌───────▼──────────▼──────────▼───────┐  
         │         PostgreSQL Cluster            │  
         │   Primary (writes) \+ Read Replicas   │  
         │   (reads, reporting queries)         │  
         │   All tenants — RLS enforced          │  
         └──────────────────────────────────────┘  
                 │  
         ┌───────▼───────────────┐  
         │   Redis Cluster        │  
         │ (BullMQ job queues,    │  
         │  session cache,        │  
         │  rate limiting,        │  
         │  pub/sub for realtime) │  
         └───────────────────────┘  
                 │  
         ┌───────▼────────────────────┐  
         │   Background Worker Pool   │  
         │  (Email, SMS, WhatsApp,    │  
         │   Follow-up sequences,     │  
         │   Scheduled reports,       │  
         │   Webhook retry engine)    │  
         └────────────────────────────┘  
                 │  
         ┌───────▼─────────────────┐  
         │  S3-Compatible Storage   │  
         │  (Member photos, sermon  │  
         │   files, report PDFs,    │  
         │   event banners)         │  
         └─────────────────────────┘

**Key characteristics of Stage 2:**

* NestJS API nodes are **stateless** — any node can serve any tenant's request  
* Session state lives in Redis, not in server memory  
* PostgreSQL read replicas serve all reporting queries, keeping writes fast  
* Cloudflare handles SSL termination, WAF rules, and DDoS protection for all subdomains via a wildcard certificate (\*.yoursystem.com)  
* Worker pool scales independently of the API nodes — SMS/email spikes on Sunday morning don't affect API response times

### **5.4 Resilience & Error Handling Strategy**

* Circuit breakers and fallback mechanisms for payment gateways, SMS/WhatsApp, and push notifications.  
* Retry policies with exponential backoff for transient failures.  
* Graceful degradation during network/power issues (offline-first mobile design).  
* Comprehensive testing: unit tests, integration tests, RLS penetration tests, load testing for Sunday peaks.  
* Health checks at API, database, Redis, and worker levels with automatic alerting.

### **5.5 Technical Nuances & Engineering Watch-outs (Stack-Specific)**

The chosen technology stack (NestJS, PostgreSQL, React Native) is highly optimized for this platform. However, multi-tenant SaaS architectures and offline-first mobile apps carry hidden technical risks. The engineering team must strictly adhere to the following architectural rules to prevent data leaks, performance degradation, and sync failures.

#### **A. PostgreSQL RLS & Connection Pooling (Critical Security)**

* **The Risk:** RLS relies on PostgreSQL session variables (set\_config('app.current\_church\_id', ...)). Standard connection poolers (like PgBouncer in "Transaction Mode") reuse connections across different requests. If Church A sets the session variable, and Church B's query picks up that same connection, Church B could see Church A's data.  
* **The Rule:** The NestJS DataSource must **never** rely on persistent session variables. For every API request, the application must acquire a client, begin a transaction, explicitly execute SET LOCAL app.current\_church\_id \= $1, execute the queries, and release the client. SET LOCAL ensures the tenant context is destroyed the moment the transaction ends, making it safe for connection pooling.  
* **The Indexing Standard:** Because every query filters by church\_id (via RLS), **every composite index in the database must begin with** church\_id.  
  * *Bad:* CREATE INDEX idx\_person\_email ON person (email); (Postgres will scan the whole table).  
  * *Good:* CREATE INDEX idx\_person\_email ON person (church\_id, email);

#### **B. React Native Offline-First Sync Conflicts**

* **The Risk:** If a church admin updates a member's phone number on the web, and simultaneously that member checks in offline on the mobile app, the mobile app will try to sync the old record and overwrite the new data.  
* **The Rule:** The API must implement strict **"Last-Write-Wins" (LWW)** based on a updated\_at timestamp, OR utilize soft state reconciliation. Financial records (Donations) and Attendance records must be append-only. If an offline donation sync fails due to a conflict, it must create a new record rather than overwriting an existing one. Mobile clients must pull server deltas (using a ?updated\_since=timestamp API parameter) before pushing local changes.

#### **C. NestJS ORM Performance (Avoiding N+1 Queries)**

* **The Risk:** NestJS heavily uses ORMs like TypeORM. In a multi-tenant system with complex relationships (e.g., a member's household, giving history, and group attendance), ORMs can easily generate "N+1" queries, causing the API to execute hundreds of database calls for a single dashboard load.  
* **The Rule:** Developers must use query builders or raw SQL with JOIN clauses for complex reporting dashboards (Giving, Attendance, Pastoral Care). ORM relations (eager: true) should be strictly prohibited on tables with high row counts.

#### **D. Sunday Morning Traffic Spikes (Redis Queue Management)**

* **The Risk:** Sunday morning is the peak traffic window. Hundreds of churches will simultaneously take attendance, send SMS receipts, and push notifications. If the API handles these tasks synchronously, the system will crash.  
* **The Rule:** The API must **never** call third-party APIs (Paystack, Africa's Talking, Resend) synchronously during a user request. All external communications must be pushed to a Redis/BullMQ background queue. The worker pool must be configured to scale independently of the API nodes to handle Sunday morning SMS/email spikes without slowing down API response times.

#### **E. React Native Bundle Size (Low-End Android Target)**

* **The Risk:** The target market predominantly uses low-end Android devices with limited storage and slow 3G/4G connections. A bloated React Native JavaScript bundle (over 50MB) will result in abandoned installations.  
* **The Rule:** The mobile engineering team must enforce strict bundle size budgets. Use Proguard/R8 for Android, split APKs by architecture (arm64-v8a, armeabi-v7a) to reduce download size, and avoid importing massive libraries (like full charting libraries) into the mobile app. Use lightweight alternatives or render charts via webviews.

---

## **6\. Data Model**

### **6.1 People Domain**

SQL

\-- All tenant-scoped tables include church\_id and have RLS enabled

CREATE TABLE person (  
  id                  UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id           UUID NOT NULL REFERENCES church(id),  
  first\_name          TEXT NOT NULL,  
  last\_name           TEXT NOT NULL,  
  phones              TEXT\[\], \-- E.164 normalised  
  email               TEXT,  
  dob                 DATE,  
  gender              TEXT, \-- optional  
  marital\_status      TEXT,  
  occupation          TEXT,  
  address             TEXT,  
  country             CHAR(2), \-- ISO 3166-1 alpha-2  
  preferred\_language  TEXT DEFAULT 'en',  
  lifecycle\_stage     TEXT,  
  member\_status       TEXT CHECK (member\_status IN ('visitor','attender','member','staff','transferred','deceased')),  
  spiritual\_milestones JSONB, \-- { salvation\_date, baptism\_date, ... }  
  ministry\_assignments TEXT\[\],  
  photo\_url           TEXT,  
  consent\_email       BOOLEAN DEFAULT false,  
  consent\_sms         BOOLEAN DEFAULT false,  
  anniversary\_date    DATE,  
  tax\_id              TEXT,  
  created\_at          TIMESTAMPTZ DEFAULT now(),  
  updated\_at          TIMESTAMPTZ DEFAULT now()  
);

ALTER TABLE person ENABLE ROW LEVEL SECURITY;  
ALTER TABLE person FORCE ROW LEVEL SECURITY;  
CREATE POLICY church\_isolation\_person ON person  
  FOR ALL USING (church\_id \= current\_setting('app.current\_church\_id')::uuid);

\-- Related tables (all with church\_id \+ RLS)  
CREATE TABLE household (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL REFERENCES church(id),  
  name TEXT,  
  address TEXT,  
  created\_at TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE household\_member (  
  household\_id UUID REFERENCES household(id),  
  person\_id UUID REFERENCES person(id),  
  role TEXT, \-- 'spouse','child','guardian',etc.  
  PRIMARY KEY (household\_id, person\_id)  
);

CREATE TABLE note (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  person\_id UUID REFERENCES person(id),  
  visibility TEXT CHECK (visibility IN ('admin','pastoral','public')),  
  body TEXT,  
  created\_by UUID,  
  created\_at TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE custom\_field (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  entity\_type TEXT, \-- 'person','household',etc.  
  field\_name TEXT,  
  field\_type TEXT, \-- 'text','number','date','select'  
  options JSONB,  
  is\_required BOOLEAN DEFAULT false  
);

CREATE TABLE custom\_field\_value (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  custom\_field\_id UUID REFERENCES custom\_field(id),  
  entity\_id UUID, \-- person\_id or household\_id  
  value TEXT  
);

### **6.2 Attendance Domain**

SQL

CREATE TABLE service (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  name TEXT,  
  campus TEXT,  
  schedule\_rule TEXT \-- e.g., 'weekly:sunday:09:00'  
);

CREATE TABLE service\_occurrence (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  service\_id UUID REFERENCES service(id),  
  start\_at TIMESTAMPTZ,  
  end\_at TIMESTAMPTZ  
);

CREATE TABLE attendance\_record (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  occurrence\_id UUID REFERENCES service\_occurrence(id),  
  person\_id UUID REFERENCES person(id), \-- nullable for headcount  
  count INTEGER, \-- for manual headcount entries  
  source TEXT CHECK (source IN ('qr','tap','manual','admin')),  
  created\_at TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE qr\_code (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  person\_id UUID REFERENCES person(id),  
  code TEXT UNIQUE,  
  created\_at TIMESTAMPTZ DEFAULT now()  
);  
\-- RLS policies enabled on all tables above

### **6.3 Giving Domain (Multi-Gateway)**

SQL

CREATE TABLE fund (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  name TEXT,  
  code TEXT,  
  category TEXT CHECK (category IN ('tithe','offering','building','welfare','missions','special')),  
  is\_active BOOLEAN DEFAULT true  
);

CREATE TABLE donation (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  person\_id UUID REFERENCES person(id),  
  fund\_id UUID REFERENCES fund(id),  
  amount NUMERIC(12,2) NOT NULL,  
  currency CHAR(3) NOT NULL, \-- ISO 4217  
  gateway TEXT CHECK (gateway IN ('paystack','stripe','paypal','custom')),  
  gateway\_transaction\_id TEXT,  
  status TEXT CHECK (status IN ('pending','paid','failed','refunded')),  
  created\_at TIMESTAMPTZ DEFAULT now(),  
  paid\_at TIMESTAMPTZ  
);

CREATE TABLE gateway\_configuration (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  gateway\_name TEXT,  
  is\_enabled BOOLEAN DEFAULT false,  
  api\_keys\_encrypted BYTEA, \-- encrypted at rest  
  supported\_currencies TEXT\[\],  
  webhook\_secret\_encrypted BYTEA,  
  created\_at TIMESTAMPTZ DEFAULT now(),  
  updated\_at TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE payment\_webhook\_log (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  gateway TEXT,  
  raw\_payload JSONB,  
  signature\_valid BOOLEAN,  
  processed\_at TIMESTAMPTZ,  
  donation\_id UUID REFERENCES donation(id)  
);

CREATE TABLE pledge (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  person\_id UUID REFERENCES person(id),  
  fund\_id UUID REFERENCES fund(id),  
  target\_amount NUMERIC(12,2),  
  fulfilled\_amount NUMERIC(12,2) DEFAULT 0,  
  due\_date DATE,  
  status TEXT DEFAULT 'active'  
);

CREATE TABLE expense (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  category TEXT,  
  amount NUMERIC(12,2),  
  description TEXT,  
  recorded\_by UUID,  
  occurred\_at TIMESTAMPTZ,  
  created\_at TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE exchange\_rate (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  base\_currency CHAR(3),  
  target\_currency CHAR(3),  
  rate NUMERIC(12,6),  
  source TEXT,  
  date DATE,  
  UNIQUE(church\_id, base\_currency, target\_currency, date)  
);  
\-- RLS policies enabled on all tables above

### **6.4 Events & Registrations**

SQL

CREATE TABLE event (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  title TEXT,  
  description TEXT,  
  start\_at TIMESTAMPTZ,  
  end\_at TIMESTAMPTZ,  
  location TEXT,  
  capacity INTEGER,  
  waitlist\_enabled BOOLEAN DEFAULT false,  
  is\_paid BOOLEAN DEFAULT false,  
  fee\_amount NUMERIC(12,2),  
  is\_public BOOLEAN DEFAULT true,  
  sermon\_url TEXT  
);

CREATE TABLE registration (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  event\_id UUID REFERENCES event(id),  
  person\_id UUID REFERENCES person(id),  
  status TEXT CHECK (status IN ('registered','waitlisted','attended','cancelled')),  
  paid\_donation\_id UUID REFERENCES donation(id)  
);  
\-- RLS policies enabled

### **6.5 Groups & Cells**

SQL

CREATE TABLE district (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  name TEXT  
);

CREATE TABLE zone (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  name TEXT,  
  district\_id UUID REFERENCES district(id)  
);

CREATE TABLE group\_table ( \-- "group" is reserved in PostgreSQL  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  name TEXT,  
  description TEXT,  
  category TEXT,  
  zone\_id UUID REFERENCES zone(id),  
  district\_id UUID REFERENCES district(id),  
  is\_public BOOLEAN DEFAULT true,  
  meeting\_schedule TEXT  
);

CREATE TABLE group\_member (  
  group\_id UUID REFERENCES group\_table(id),  
  person\_id UUID REFERENCES person(id),  
  role TEXT CHECK (role IN ('leader','assistant','member')),  
  PRIMARY KEY (group\_id, person\_id)  
);

CREATE TABLE group\_meeting (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  group\_id UUID REFERENCES group\_table(id),  
  start\_at TIMESTAMPTZ  
);

CREATE TABLE group\_attendance (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  meeting\_id UUID REFERENCES group\_meeting(id),  
  person\_id UUID REFERENCES person(id),  
  present BOOLEAN  
);  
\-- RLS policies enabled on all tables above

### **6.6 Messaging**

SQL

CREATE TABLE message (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  channel TEXT CHECK (channel IN ('email','sms','push','whatsapp')),  
  to\_address TEXT, \-- E.164 for SMS, email for email  
  subject TEXT,  
  body TEXT,  
  template\_id UUID,  
  status TEXT,  
  provider\_message\_id TEXT,  
  error TEXT,  
  created\_at TIMESTAMPTZ DEFAULT now(),  
  sent\_at TIMESTAMPTZ  
);

CREATE TABLE template (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  type TEXT,  
  name TEXT,  
  subject TEXT,  
  body TEXT,  
  variables\_schema JSONB,  
  channel TEXT  
);

CREATE TABLE prayer\_request (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  person\_id UUID REFERENCES person(id),  
  body TEXT,  
  assigned\_to\_id UUID,  
  status TEXT CHECK (status IN ('open','praying','closed')),  
  created\_at TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE sms\_provider\_configuration (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  provider TEXT CHECK (provider IN ('africastalking','twilio','messagebird','custom')),  
  credentials\_encrypted BYTEA,  
  is\_default BOOLEAN DEFAULT false  
);  
\-- RLS policies enabled on all tables above

### **6.7 Pastoral Care**

SQL

CREATE TABLE follow\_up\_task (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  person\_id UUID REFERENCES person(id),  
  assigned\_to\_id UUID,  
  type TEXT CHECK (type IN ('call','visit','sms','email')),  
  notes TEXT,  
  due\_at TIMESTAMPTZ,  
  completed\_at TIMESTAMPTZ,  
  status TEXT DEFAULT 'pending'  
);

CREATE TABLE welfare\_case (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  person\_id UUID REFERENCES person(id),  
  type TEXT CHECK (type IN ('hospital','bereavement','food','financial','other')),  
  description TEXT,  
  assigned\_to\_id UUID,  
  support JSONB, \-- array of support actions  
  status TEXT DEFAULT 'open',  
  closed\_at TIMESTAMPTZ  
);  
\-- RLS policies enabled

### **6.8 Multi-Branch**

SQL

CREATE TABLE branch (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL, \-- the denomination/parent church  
  name TEXT,  
  address TEXT,  
  pastor\_id UUID,  
  timezone TEXT,  
  currency CHAR(3)  
);

CREATE TABLE member\_transfer (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  person\_id UUID REFERENCES person(id),  
  from\_branch\_id UUID REFERENCES branch(id),  
  to\_branch\_id UUID REFERENCES branch(id),  
  transferred\_at TIMESTAMPTZ,  
  reason TEXT  
);  
\-- RLS policies enabled

### **6.9 Church Configuration**

SQL

CREATE TABLE church\_setting (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL,  
  key TEXT,  
  value JSONB, \-- flexible storage for any config  
  UNIQUE(church\_id, key)  
);

\-- Example keys:  
\-- 'country' \=\> 'GH'  
\-- 'primary\_currency' \=\> 'GHS'  
\-- 'date\_format' \=\> 'DD/MM/YYYY'  
\-- 'language' \=\> 'en'  
\-- 'tax\_regime' \=\> 'ghana\_vat'  
\-- 'allowed\_gateways' \=\> \['paystack','stripe'\]  
\-- 'lifecycle\_stages' \=\> \['Crèche','Nursery','Primary',...\]

### **6.10 Platform & Tenant Management**

SQL

\-- Platform-level tables (NOT tenant-scoped, no RLS)  
CREATE TABLE church (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  name TEXT NOT NULL,  
  slug TEXT UNIQUE, \-- for subdomain: slug.yoursystem.com  
  country CHAR(2),  
  primary\_currency CHAR(3),  
  plan TEXT CHECK (plan IN ('FREE','COMMUNITY','GROWTH','MEGA','DIOCESE')),  
  status TEXT CHECK (status IN ('trial','active','suspended','churned','deleted')),  
  trial\_ends\_at TIMESTAMPTZ,  
  created\_at TIMESTAMPTZ DEFAULT now(),  
  updated\_at TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE domain\_mapping (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL REFERENCES church(id),  
  domain TEXT UNIQUE, \-- e.g., admin.gracecitychurch.org  
  verified BOOLEAN DEFAULT false,  
  created\_at TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE subscription (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id UUID NOT NULL REFERENCES church(id),  
  plan TEXT,  
  billing\_cycle TEXT, \-- 'monthly','annual'  
  current\_period\_start TIMESTAMPTZ,  
  current\_period\_end TIMESTAMPTZ,  
  cancel\_at\_period\_end BOOLEAN DEFAULT false,  
  created\_at TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE platform\_audit (  
  id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  actor\_user\_id UUID, \-- platform admin  
  action TEXT,  
  church\_id UUID, \-- affected church (nullable for platform actions)  
  before JSONB,  
  after JSONB,  
  created\_at TIMESTAMPTZ DEFAULT now()  
);

### **6.12 Worship & Service Planning Domain**

SQL  
CREATE TABLE service\_plan (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  occurrence\_id   UUID REFERENCES service\_occurrence(id),  
  title           TEXT,  
  status          TEXT CHECK (status IN ('draft','finalised','completed')),  
  created\_by      UUID REFERENCES person(id),  
  created\_at      TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE service\_plan\_item (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  plan\_id         UUID REFERENCES service\_plan(id),  
  item\_type       TEXT CHECK (item\_type IN ('song','scripture','prayer','sermon','announcement','offering','custom')),  
  title           TEXT,  
  sequence\_order  INTEGER,  
  duration\_mins   INTEGER,  
  assigned\_to\_id  UUID REFERENCES person(id),  
  notes           TEXT,  
  song\_id         UUID REFERENCES song(id),  
  media\_url       TEXT  
);

CREATE TABLE song (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  title           TEXT NOT NULL,  
  artist          TEXT,  
  ccli\_number     TEXT,  
  key\_signature   TEXT,  
  tempo           TEXT,  
  tags            TEXT\[\],  
  lyrics          TEXT,  
  chord\_chart\_url TEXT,  
  created\_at      TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE song\_usage (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  song\_id         UUID REFERENCES song(id),  
  plan\_id         UUID REFERENCES service\_plan(id),  
  used\_at         TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE sermon (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  plan\_item\_id    UUID REFERENCES service\_plan\_item(id),  
  title           TEXT NOT NULL,  
  series\_id       UUID,  
  speaker\_id      UUID REFERENCES person(id),  
  scripture\_refs  TEXT\[\],  
  outline         TEXT,  
  full\_notes      TEXT,  
  audio\_url       TEXT,  
  video\_url       TEXT,  
  transcript      TEXT,  
  published\_at    TIMESTAMPTZ,  
  is\_public       BOOLEAN DEFAULT true,  
  view\_count      INTEGER DEFAULT 0,  
  created\_at      TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE sermon\_series (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  title           TEXT NOT NULL,  
  description     TEXT,  
  cover\_image\_url TEXT,  
  start\_date      DATE,  
  end\_date        DATE  
);

\-- RLS enabled on all tables above

### **6.13 Discipleship & LMS Domain**

SQL  
CREATE TABLE course (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  title           TEXT NOT NULL,  
  description     TEXT,  
  category        TEXT,  
  audience        TEXT CHECK (audience IN ('all','youth','adults','leaders')),  
  is\_public       BOOLEAN DEFAULT false,  
  cover\_image\_url TEXT,  
  pass\_mark\_pct   INTEGER DEFAULT 70,  
  certificate\_template\_id UUID,  
  created\_at      TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE course\_module (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  course\_id       UUID REFERENCES course(id),  
  title           TEXT,  
  sequence\_order  INTEGER  
);

CREATE TABLE lesson (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  module\_id       UUID REFERENCES course\_module(id),  
  title           TEXT,  
  lesson\_type     TEXT CHECK (lesson\_type IN ('text','video','audio','pdf','quiz','assignment')),  
  content\_url     TEXT,  
  content\_body    TEXT,  
  sequence\_order  INTEGER,  
  duration\_mins   INTEGER  
);

CREATE TABLE quiz\_question (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  lesson\_id       UUID REFERENCES lesson(id),  
  question\_text   TEXT,  
  question\_type   TEXT CHECK (question\_type IN ('multiple\_choice','true\_false','short\_answer')),  
  options         JSONB, \-- \[{text, is\_correct}\]  
  sequence\_order  INTEGER  
);

CREATE TABLE enrolment (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  course\_id       UUID REFERENCES course(id),  
  person\_id       UUID REFERENCES person(id),  
  enrolled\_at     TIMESTAMPTZ DEFAULT now(),  
  completed\_at    TIMESTAMPTZ,  
  progress\_pct    INTEGER DEFAULT 0,  
  certificate\_issued BOOLEAN DEFAULT false  
);

CREATE TABLE lesson\_completion (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  enrolment\_id    UUID REFERENCES enrolment(id),  
  lesson\_id       UUID REFERENCES lesson(id),  
  completed\_at    TIMESTAMPTZ DEFAULT now(),  
  score           INTEGER,  
  attempts        INTEGER DEFAULT 1  
);

CREATE TABLE certificate (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  enrolment\_id    UUID REFERENCES enrolment(id),  
  person\_id       UUID REFERENCES person(id),  
  course\_id       UUID REFERENCES course(id),  
  issued\_at       TIMESTAMPTZ DEFAULT now(),  
  pdf\_url         TEXT,  
  verify\_token    TEXT UNIQUE,  
  UNIQUE(church\_id, enrolment\_id)  
);

CREATE TABLE bible\_reading\_plan (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  title           TEXT,  
  description     TEXT,  
  total\_days      INTEGER,  
  readings        JSONB \-- \[{day, title, passages\[\]}\]  
);

CREATE TABLE reading\_plan\_enrolment (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  plan\_id         UUID REFERENCES bible\_reading\_plan(id),  
  person\_id       UUID REFERENCES person(id),  
  start\_date      DATE,  
  current\_day     INTEGER DEFAULT 1,  
  completed       BOOLEAN DEFAULT false  
);

CREATE TABLE mentorship (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  mentor\_id       UUID REFERENCES person(id),  
  mentee\_id       UUID REFERENCES person(id),  
  start\_date      DATE,  
  end\_date        DATE,  
  status          TEXT CHECK (status IN ('active','completed','paused'))  
);

CREATE TABLE mentorship\_session (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  mentorship\_id   UUID REFERENCES mentorship(id),  
  session\_date    DATE,  
  topics          TEXT,  
  goals\_set       TEXT,  
  next\_steps      TEXT,  
  created\_at      TIMESTAMPTZ DEFAULT now()  
);

\-- RLS enabled on all tables above

### **6.14 Media & Content Domain**

SQL  
CREATE TABLE media\_item (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  type            TEXT CHECK (type IN ('video','audio','document','image')),  
  title           TEXT,  
  description     TEXT,  
  file\_url        TEXT,  
  thumbnail\_url   TEXT,  
  duration\_secs   INTEGER,  
  file\_size\_bytes BIGINT,  
  access\_level    TEXT CHECK (access\_level IN ('public','members','admin')),  
  published\_at    TIMESTAMPTZ,  
  view\_count      INTEGER DEFAULT 0,  
  created\_at      TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE media\_album (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  title           TEXT,  
  description     TEXT,  
  cover\_image\_url TEXT,  
  album\_date      DATE,  
  access\_level    TEXT DEFAULT 'members'  
);

CREATE TABLE media\_album\_item (  
  album\_id        UUID REFERENCES media\_album(id),  
  media\_item\_id   UUID REFERENCES media\_item(id),  
  PRIMARY KEY (album\_id, media\_item\_id)  
);

CREATE TABLE livestream (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  platform        TEXT CHECK (platform IN ('youtube','facebook','rtmp')),  
  external\_stream\_id TEXT,  
  title           TEXT,  
  scheduled\_at    TIMESTAMPTZ,  
  ended\_at        TIMESTAMPTZ,  
  peak\_viewers    INTEGER,  
  recording\_url   TEXT,  
  occurrence\_id   UUID REFERENCES service\_occurrence(id),  
  created\_at      TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE social\_post (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  platform        TEXT CHECK (platform IN ('facebook','instagram','twitter')),  
  content         TEXT,  
  media\_url       TEXT,  
  scheduled\_at    TIMESTAMPTZ,  
  published\_at    TIMESTAMPTZ,  
  status          TEXT CHECK (status IN ('draft','scheduled','published','failed')),  
  external\_post\_id TEXT,  
  created\_by      UUID REFERENCES person(id)  
);

\-- RLS enabled on all tables above

### **6.15 Facilities Domain (Full Specification)**

SQL  
\-- (Extends existing facility and resource\_booking tables from original document)  
CREATE TABLE equipment (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  name            TEXT NOT NULL,  
  category        TEXT,  
  serial\_number   TEXT,  
  purchase\_date   DATE,  
  condition       TEXT CHECK (condition IN ('excellent','good','fair','poor')),  
  storage\_location TEXT,  
  is\_bookable     BOOLEAN DEFAULT true,  
  created\_at      TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE equipment\_booking (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  equipment\_id    UUID REFERENCES equipment(id),  
  booked\_by       UUID REFERENCES person(id),  
  start\_at        TIMESTAMPTZ,  
  end\_at          TIMESTAMPTZ,  
  purpose         TEXT,  
  returned\_at     TIMESTAMPTZ,  
  return\_condition TEXT,  
  status          TEXT CHECK (status IN ('booked','returned','overdue'))  
);

CREATE TABLE vehicle (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  name            TEXT,  
  registration    TEXT,  
  capacity        INTEGER,  
  type            TEXT,  
  assigned\_driver UUID REFERENCES person(id),  
  service\_due\_date DATE,  
  service\_due\_mileage INTEGER  
);

CREATE TABLE vehicle\_trip (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  vehicle\_id      UUID REFERENCES vehicle(id),  
  driver\_id       UUID REFERENCES person(id),  
  purpose         TEXT,  
  departure\_at    TIMESTAMPTZ,  
  return\_at       TIMESTAMPTZ,  
  destination     TEXT,  
  mileage\_start   INTEGER,  
  mileage\_end     INTEGER,  
  passenger\_count INTEGER  
);

CREATE TABLE maintenance\_request (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  facility\_id     UUID REFERENCES facility(id),  
  reported\_by     UUID REFERENCES person(id),  
  description     TEXT NOT NULL,  
  priority        TEXT CHECK (priority IN ('urgent','normal','low')),  
  photo\_url       TEXT,  
  assigned\_to     UUID REFERENCES person(id),  
  status          TEXT CHECK (status IN ('submitted','assigned','in\_progress','completed')),  
  cost            NUMERIC(12,2),  
  completed\_at    TIMESTAMPTZ,  
  created\_at      TIMESTAMPTZ DEFAULT now()  
);

\-- RLS enabled on all tables above

### **6.16 Engagement & Social Domain**

SQL  
CREATE TABLE social\_post\_feed (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  posted\_by       UUID REFERENCES person(id),  
  post\_type       TEXT CHECK (post\_type IN ('announcement','photo','event\_share','sermon\_highlight','prayer\_request','praise\_report')),  
  content         TEXT,  
  media\_url       TEXT,  
  status          TEXT CHECK (status IN ('pending\_review','published','rejected')),  
  published\_at    TIMESTAMPTZ,  
  created\_at      TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE post\_reaction (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  post\_id         UUID REFERENCES social\_post\_feed(id),  
  person\_id       UUID REFERENCES person(id),  
  reaction\_type   TEXT CHECK (reaction\_type IN ('like','amen','pray')),  
  created\_at      TIMESTAMPTZ DEFAULT now(),  
  UNIQUE(post\_id, person\_id)  
);

CREATE TABLE post\_comment (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  post\_id         UUID REFERENCES social\_post\_feed(id),  
  person\_id       UUID REFERENCES person(id),  
  body            TEXT,  
  is\_deleted      BOOLEAN DEFAULT false,  
  created\_at      TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE direct\_message (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  sender\_id       UUID REFERENCES person(id),  
  recipient\_id    UUID REFERENCES person(id),  
  body            TEXT,  
  is\_read         BOOLEAN DEFAULT false,  
  created\_at      TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE anonymous\_feedback (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  category        TEXT CHECK (category IN ('pastoral','service\_quality','facility','suggestion','safeguarding')),  
  body            TEXT,  
  reply\_token     TEXT UNIQUE,  
  is\_escalated    BOOLEAN DEFAULT false,  
  created\_at      TIMESTAMPTZ DEFAULT now()  
);

\-- Engagement scoring (completing original schema spec)  
CREATE TABLE engagement\_score (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  person\_id       UUID REFERENCES person(id),  
  score           INTEGER,  
  tier            TEXT CHECK (tier IN ('highly\_engaged','engaged','at\_risk','inactive')),  
  attendance\_score INTEGER,  
  giving\_score     INTEGER,  
  group\_score      INTEGER,  
  event\_score      INTEGER,  
  app\_score        INTEGER,  
  calculated\_at    TIMESTAMPTZ DEFAULT now(),  
  UNIQUE(church\_id, person\_id)  
);

\-- RLS enabled on all tables above

### **6.17 Missions & Outreach Domain**

SQL  
CREATE TABLE mission\_trip (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  title           TEXT NOT NULL,  
  destination     TEXT,  
  start\_date      DATE,  
  end\_date        DATE,  
  team\_capacity   INTEGER,  
  budget\_amount   NUMERIC(12,2),  
  fund\_id         UUID REFERENCES fund(id),  
  status          TEXT CHECK (status IN ('planning','recruiting','active','completed','cancelled')),  
  debrief\_notes   TEXT,  
  created\_at      TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE mission\_participant (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  trip\_id         UUID REFERENCES mission\_trip(id),  
  person\_id       UUID REFERENCES person(id),  
  status          TEXT CHECK (status IN ('applied','approved','rejected','withdrawn')),  
  fundraising\_target NUMERIC(12,2),  
  requirements    JSONB  
);

CREATE TABLE outreach\_project (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  name            TEXT NOT NULL,  
  type            TEXT,  
  target\_community TEXT,  
  leader\_id       UUID REFERENCES person(id),  
  start\_date      DATE,  
  end\_date        DATE,  
  budget          NUMERIC(12,2),  
  people\_served   INTEGER,  
  status          TEXT CHECK (status IN ('planned','active','completed'))  
);

CREATE TABLE partner\_organisation (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  name            TEXT NOT NULL,  
  type            TEXT CHECK (type IN ('sister\_church','mission\_org','ngo','education','denominational','other')),  
  contact\_name    TEXT,  
  contact\_email   TEXT,  
  contact\_phone   TEXT,  
  country         CHAR(2),  
  notes           TEXT,  
  created\_at      TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE guest\_speaker (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  name            TEXT NOT NULL,  
  ministry        TEXT,  
  bio             TEXT,  
  photo\_url       TEXT,  
  contact\_email   TEXT,  
  topics          TEXT\[\],  
  honorarium\_amount NUMERIC(12,2),  
  created\_at      TIMESTAMPTZ DEFAULT now()  
);

CREATE TABLE grant (  
  id              UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),  
  church\_id       UUID NOT NULL,  
  funding\_body    TEXT,  
  amount          NUMERIC(12,2),  
  currency        CHAR(3),  
  purpose         TEXT,  
  application\_date DATE,  
  award\_date      DATE,  
  reporting\_deadline DATE,  
  fund\_id         UUID REFERENCES fund(id),  
  status          TEXT CHECK (status IN ('applied','awarded','active','completed','rejected'))  
);

\-- RLS enabled on all tables above

---

## **7\. API Design (NestJS)**

### **7.1 API Principles**

* Versioned API: /api/v1/...  
* All write operations require authentication via JWT.  
* Consistent pagination (cursor-based preferred) and filtering.  
* Idempotent webhook endpoints with replay protection.  
* Rate limiting on authentication and write endpoints, enforced per-church.  
* All responses include X-Church-Id header for client-side tenant validation.

### **7.2 Key Endpoint Groups**

| Domain | Key Endpoints |
| :---- | :---- |
| **Auth** | /auth/login, /auth/logout, /auth/refresh, /auth/otp, /auth/register (self-serve signup) |
| **Tenant Resolution** | /tenants/resolve (internal), Host header parsing, X-Church-ID for mobile |
| **People** | /people, /households, /tags, /people/:id/qrcode, /people/import |
| **Attendance** | /services, /occurrences, /attendance, /attendance/checkin-qr |
| **Giving** | /funds, /donations, /pledges, /expenses, /statements/:personId, /gateways |
| **Payments** | /payments/initiate, /payments/callback/:gateway, /webhooks/:gateway |
| **Events** | /events, /events/:id/registrations, /events/:id/attendance |
| **Groups** | /groups, /groups/:id/members, /groups/:id/meetings, /groups/:id/attendance |
| **Messaging** | /messages/send, /templates, /prayer-requests, /whatsapp/send |
| **Pastoral** | /follow-up-tasks, /welfare-cases |
| **Reports** | /reports/attendance, /reports/giving, /reports/comms, /reports/groups |
| **Branches** | /branches, /branches/:id/summary, /member-transfers |
| **Admin** | /users, /roles, /audit-logs, /system-settings, /integrations |
| **Platform (Super Admin)** | /platform/churches, /platform/impersonate/:churchId, /platform/feature-flags |
| **Service Planning** | /service-plans, /service-plans/:id/items, /songs, /songs/:id/usage, /sermons, /sermon-series |
| **Discipleship/LMS** | /courses, /courses/:id/enrol, /courses/:id/progress, /lessons, /quizzes, /certificates/:token/verify |
| **Media** | /media, /livestreams, /livestreams/:id/schedule, /social-posts/schedule, /podcast/feed.xml |
| **Facilities** | /facilities, /facilities/:id/bookings, /equipment, /equipment/:id/bookings, /vehicles, /maintenance-requests |
| **Social** | /feed, /feed/:id/reactions, /feed/:id/comments, /direct-messages, /anonymous-feedback |
| **Youth** | /youth/groups, /youth/events, /youth/mentorships |
| **Missions** | /mission-trips, /mission-trips/:id/participants, /outreach-projects, /partner-organisations, /guest-speakers, /grants |

### 

### **7.3 Tenant Resolution & Context**

TypeScript

// TenantMiddleware.ts — runs on every API request  
@Injectable()  
export class TenantMiddleware implements NestMiddleware {  
  constructor(  
    private readonly dataSource: DataSource,  
    private readonly churchService: ChurchService  
  ) {}

  async use(req: Request, res: Response, next: NextFunction) {  
    // 1\. Resolve church\_id from request  
    let churchId: string;  
      
    if (req.headers\['x-church-id'\]) {  
      // Mobile app or internal service call  
      churchId \= req.headers\['x-church-id'\] as string;  
    } else {  
      // Web: extract from Host header (subdomain or custom domain)  
      const host \= req.headers.host;  
      churchId \= await this.churchService.resolveFromHost(host);  
    }

    // 2\. Verify JWT contains matching church\_id  
    const jwtChurchId \= req.user?.churchId;  
    if (jwtChurchId && churchId \!== jwtChurchId) {  
      throw new ForbiddenException('Church ID mismatch');  
    }

    // 3\. Set PostgreSQL session variable for RLS  
    await this.dataSource.query(  
      \`SELECT set\_config('app.current\_church\_id', $1, true)\`,  
      \[churchId\]  
    );

    // 4\. Attach church context to request for service layer  
    req.churchId \= churchId;  
    next();  
  }  
}

### **7.4 Webhook Endpoints**

* **Paystack:** POST /api/v1/webhooks/paystack – verify HMAC-SHA512 signature.  
* **Stripe:** POST /api/v1/webhooks/stripe – verify Stripe signature.  
* **PayPal:** POST /api/v1/webhooks/paypal – verify PayPal signature.  
* **All webhooks:**  
  * Log raw payload (encrypted)  
  * Validate signature  
  * Update donation status idempotently  
  * Trigger receipt notifications (email/SMS/push)  
  * All webhook processing is tenant-scoped via church\_id in payload or lookup

---

## **8\. Security & Compliance**

### **8.1 Sensitive Data Classification**

| Sensitivity | Data Types |
| :---- | :---- |
| **High** | Giving history, children's data, care notes, welfare case details, spiritual counselling notes, API keys, webhook secrets |
| **Medium** | Phone numbers, addresses, marital status, family relationships, employment |
| **Low** | Public event info, general announcements, sermon archive |

### **8.2 Technical Controls**

* Strong RBAC with least-privilege defaults.  
* Audit logging on all critical actions: giving edits, financial record modifications, exports, role changes, admin user actions. All audit logs include church\_id.  
* Encrypted secrets management: API keys, SMS credentials, RESEND passwords encrypted at rest using AES-256; keys managed via environment variables or cloud KMS.  
* Rate limiting on authentication and webhook endpoints, enforced per-church to prevent noisy neighbour issues.  
* Webhook signature verification and replay protection for all payment providers.  
* TLS everywhere via Let's Encrypt with auto-renewal; HSTS enabled.  
* Children's data: additional access controls, parental consent required, restricted to Children's Admin role; RLS policies prevent unauthorized access even at database level.  
* Regular security audits and RLS penetration testing: automated tests attempt cross-tenant queries to verify isolation.

### **8.3 Multi-Tenancy Security: Defence in Depth**

| Layer | Mechanism | What It Prevents |
| :---- | :---- | :---- |
| **Layer 1: API** | TenantMiddleware sets church\_id session var from verified JWT | Unauthenticated requests reaching the DB; JWT tampering |
| **Layer 2: Service** | All NestJS service methods include churchId in query parameters; PlanGuard enforces limits | Application-level cross-tenant queries; plan limit bypass |
| **Layer 3: Database** | PostgreSQL RLS policies on every tenant table; FORCE RLS enabled | Even if layers 1–2 fail, DB rejects cross-tenant reads/writes |
| **Layer 4: Audit** | Every sensitive action logged with church\_id, user\_id, before/after values; platform\_audit for admin actions | Detection and forensics after any anomaly; accountability |

**Additional multi-tenancy security rules:**

* The application database role (app\_user) has no superuser privileges — ever. Superuser access reserved for migrations\_user role with BYPASSRLS, used only during deploy.  
* Platform Super Admin impersonation is time-limited (1-hour sessions), requires MFA, and is fully audit-logged.  
* No church admin can query, see, or infer any data from another church — including error messages (errors never reveal cross-tenant information).  
* Rate limiting is enforced **per church**, not per IP — preventing a high-volume church from degrading service for others.  
* All backups are encrypted and tenant-scoped; restore operations require platform admin approval.

**Critical RLS Implementation Rule (Connection Pooling):**Because PostgreSQL session variables (set\_config) are used for RLS, standard connection poolers (like PgBouncer in transaction mode) will cause tenant data leakage.

* **Solution:** The NestJS application uses a custom DataSource provider. For every single API request, the application acquires a dedicated client from the pool, explicitly executes SET LOCAL app.current\_church\_id \= $1 within a transaction block, executes the queries, and releases the client.  
* **Indexing Standard:** Database indexes MUST be composite and prefixed with church\_id (e.g., CREATE INDEX idx\_person\_email ON person (church\_id, email)). A developer failing to do this will cause performance degradation on large tenants.

### **8.4 Regulatory Compliance – Multi-Country**

| Region | Requirements | Implementation |
| :---- | :---- | :---- |
| **Ghana** | Data Protection Act, 2012; welfare fund separation; tax-exempt status tracking | Configurable tax regime; fund accounting separation; consent flags |
| **EU (GDPR)** | Right to be forgotten, data portability, consent management | Export/delete workflows; consent logging; DPA addendum available |
| **US (501(c)(3))** | Configurable tax receipt format, annual statement compliance | Template engine for donation statements; IRS-compliant PDF generation |
| **Nigeria** | NIBSS, local tax laws | Paystack integration; configurable receipt format |
| **General** | Members can request deletion of their data upon leaving a church | Self-serve data export; admin-triggered deletion with 30-day grace period |

### **8.5 Financial Integrity**

* Role separation: offering collectors cannot edit financial records — data entry and approval are separate roles.  
* All gateway transactions produce immutable records linked to gateway transaction IDs.  
* All financial record edits are audit-logged with user, timestamp, and previous value.  
* Reconciliation reports compare gateway totals vs. internal donation totals; discrepancies flagged for review.  
* Welfare funds are accounted separately from general giving; configurable per church.

#### **8.6 COPPA Compliance (US Expansion)**

* **Parental consent:** For children under 13 in US-configured churches, explicit parental consent is required before any data is collected.  
* **Data minimisation:** For under-13 profiles, only data fields strictly necessary for children's ministry operations are collected.  
* **Communication block:** No marketing or general broadcast communications are sent to under-13 profiles under any circumstances.  
* **Parental request workflow:** Parents can formally request access to, correction of, or deletion of their child's data at any time.  
* **Automated enforcement:** COPPA compliance mode is enabled automatically whenever a church's operating country is set to the United States.

#### **8.7 Two-Factor Authentication Technical Implementation**

TypeScript

// 2FA Enrollment Flow

@Post('auth/2fa/enrol')

async enrol2FA(@Request() req) {

  const secret \= this.totpService.generateSecret();

  const qrCodeUrl \= this.totpService.generateQRCode(

    req.user.email,

    secret,

    'ChurchManagementSystem'

  );


  // Store secret temporarily (not confirmed until verified)

  await this.authService.storePending2FASecret(req.user.id, secret);


  return { qrCodeUrl, backupCodes: this.authService.generateBackupCodes() };

}

// 2FA Verification at Login

@Post('auth/2fa/verify')

async verify2FA(@Body() dto: Verify2FADto, @Request() req) {

  const isValid \= this.totpService.verify(dto.token, req.user.pending2FASecret);

  if (\!isValid) throw new UnauthorizedException('Invalid 2FA token');


  await this.authService.confirm2FAEnrolment(req.user.id);

  return { message: '2FA enabled successfully' };

}

#### **8.8 Financial Controls & Segregation of Duties**

| Control | Implementation |
| :---- | :---- |
| **Dual authorisation for large transactions** | Donations and expenses above a configurable threshold require explicit approval from a second Finance Admin. |
| **Offering count dual-entry** | Physical offering counts require two independent entries; the system blocks progression if discrepancies exist until resolved. |
| **Journal entry approval** | Manual journal entries above a specified threshold require Senior Pastor or Board approval. |
| **Payroll dual approval** | Payroll runs mandate Finance Admin preparation followed by Senior Pastor approval before any payment is authorised. |
| **Bank reconciliation sign-off** | Completed reconciliations are permanently locked and signed off by the Finance Admin; they cannot be altered retroactively. |
| **Immutable financial records** | Posted journal entries and confirmed donations absolutely cannot be deleted; corrections must be made via proper reversing entries. |
| **Audit log for all financial actions** | Every create, edit, or approve action on financial records is permanently logged with the specific user, timestamp, and before/after values. |

### **8.9 Free Tier Abuse Mitigation**

Because the Free Tier requires no credit card, the platform is vulnerable to abuse. The following controls are enforced:

* **Identity Verification:** New signups require email verification and reCAPTCHA v3 to prevent bot signups.  
* **Storage Scanning:** Any file uploaded to S3 (member photos, sermon notes) is passed through an open-source malware scanner (e.g., ClamAV) in a background worker queue.  
* **Strict Rate Limiting:** Free tier accounts are limited to 50 API requests per minute and a maximum of 10 outbound emails per day to prevent spamming.  
* **Content Moderation:** Public-facing content (like public campaign pages) is scanned for malicious URLs using an API like Google Safe Browsing.  
* **Automated Suspension:** Anomaly detection automatically suspends tenants that exhibit spam behavior (e.g., mass uploading contacts and attempting to send hundreds of emails within an hour).

---

## **9\. Platform Operations Runbooks**

### **9.1 CI/CD Pipeline & Deployment Strategy**

Developer Workflow:  
1\. Feature branch → PR → automated tests (unit, integration, RLS security tests)  
2\. PR merged to main → GitHub Actions builds Docker image  
3\. Image pushed to registry → staging environment deployed automatically  
4\. Staging validation (automated \+ manual) → production deploy via feature flag

Production Deployment:  
\- Blue-green deployment: new version deployed to "green" environment  
\- Health checks pass → traffic switched from "blue" to "green" via reverse proxy  
\- If issues detected: instant rollback by switching traffic back to "blue"  
\- Database migrations run in expand/contract pattern (see 9.2)

Feature Flags:  
\- LaunchDarkly or open-source alternative (Unleash)  
\- Flags control module availability per church or globally  
\- Canary releases: enable new feature for 5% of churches → monitor → expand

### **9.2 Database Migrations (Expand/Contract Pattern)**

For schema changes that affect tenant data:

Phase 1 (Expand — backward compatible):  
\- Add new column with default value  
\- Deploy code that writes to both old and new columns  
\- Backfill data in background job

Phase 2 (Transition):  
\- Deploy code that reads from new column only  
\- Monitor for errors

Phase 3 (Contract — remove old):  
\- Remove old column after confirming no code references it  
\- Document migration in release notes

Example: Adding church\_id to existing table (if migrating from single-tenant):  
1\. Add church\_id column (nullable)  
2\. Backfill: UPDATE person SET church\_id \= 'default-church-uuid' WHERE church\_id IS NULL  
3\. Add NOT NULL constraint and foreign key  
4\. Enable RLS policy

### **9.3 Backup & Disaster Recovery**

Backup Strategy:  
\- PostgreSQL: daily full backup \+ WAL archiving for point-in-time recovery  
\- S3 storage: versioning enabled; cross-region replication for critical data  
\- Redis: RDB snapshots every 6 hours; AOF for durability

Retention:  
\- Daily backups: 7 days  
\- Weekly backups: 4 weeks  
\- Monthly backups: 12 months

Restore Procedures:  
1\. Tenant-level restore: restore specific church's data to a point in time (for data corruption)  
2\. Full platform restore: restore entire database cluster (for catastrophic failure)  
3\. Test restores monthly in isolated environment

Disaster Recovery:  
\- RTO (Recovery Time Objective): \< 4 hours for critical services  
\- RPO (Recovery Point Objective): \< 15 minutes of data loss  
\- Multi-region deployment (Stage 2\) for geographic redundancy

### **9.4 Monitoring, Alerting & Observability**

Metrics Collected:  
\- API: request rate, error rate, latency (p50, p95, p99) per endpoint and per church  
\- Database: connection pool usage, query latency, RLS policy hit rate  
\- Redis: queue depth, job success/failure rate, memory usage  
\- Business: new signups, active churches, payment success rate, SMS delivery rate

Alerting Rules:  
\- Critical: API error rate \> 5% for 5 minutes; database connection pool \> 90%  
\- Warning: SMS delivery failure rate \> 10%; payment webhook processing delay \> 2 minutes  
\- Business: new church signup spike (potential abuse); plan limit breaches

Tools:  
\- Prometheus \+ Grafana for metrics  
\- Loki for log aggregation  
\- Sentry for error tracking  
\- Custom dashboard for platform health (Section 1.4.6)

### **9.5 Tenant Lifecycle Operations**

Automated Processes:  
\- Trial expiry: 3 days before end, send reminder email; on expiry, downgrade to read-only  
\- Payment failure: retry 3 times over 7 days; on final failure, suspend account  
\- Churned data retention: 30-day countdown; send export reminder at day 15 and day 28  
\- Deletion: automated purge after 30 days; log deletion in platform\_audit

Manual Operations (Platform Admin):  
\- Impersonate church admin for support (audit-logged, 1-hour limit)  
\- Override plan limits for exceptional cases (requires approval workflow)  
\- Force-enable feature flags for specific churches (beta testing)  
\- Trigger manual data export for GDPR requests

Data Export Format:  
\- ZIP archive containing:  
  \- people.csv, households.csv, attendance.csv, donations.csv, events.csv  
  \- PDF statements for giving history  
  \- README with field definitions and export timestamp  
\- Delivered via secure, time-limited download link

---

## **10\. Release Management**

### **10.1 Versioning**

* Semantic versioning for the core platform: MAJOR.MINOR.PATCH  
* Each church record stores: current\_platform\_version, last\_updated\_at  
* Breaking changes require MAJOR version bump and explicit migration guide

### **10.2 Upgrade Strategy (Single Deploy, Feature Flags)**

Since all tenants share the same codebase:

1\. Deploy new version to staging → run automated tests \+ RLS security tests  
2\. Deploy to production with feature flags DISABLED for new features  
3\. Enable feature for internal test churches (canary group)  
4\. Monitor metrics for 24 hours: error rates, performance, business KPIs  
5\. Gradually expand to 10% → 50% → 100% of churches via feature flag targeting  
6\. If issues: disable flag instantly (no rollback needed); fix and redeploy

Database migrations follow expand/contract pattern (Section 9.2) to ensure zero downtime.

### **10.3 Church Calendar Alignment**

* System maintenance is NEVER scheduled on Sundays — the primary service day.  
* Feature freeze during November–December (peak giving season) — no major releases.  
* Annual platform update in January to align with new church year programmes.  
* Maintenance windows: Tuesday 2AM–4AM local time (configurable per church timezone).

### **10.4 Customisation Strategy — Avoiding Code Forks**

Configurable Without Code Changes:  
\- Branding: logo, colours, church name  
\- Enabled modules via feature flags  
\- Funds list and giving categories  
\- Message templates (email, SMS, WhatsApp)  
\- Role and permission presets  
\- Custom fields on member profiles  
\- Lifecycle stage labels  
\- Payment gateways enabled  
\- Country and currency settings  
\- Tax regime and receipt format

What Requires Code (Rare — Avoid):  
\- Custom workflows that alter core business logic  
\- Church-specific reports with special calculation requirements  
\- Adding a completely new payment gateway (though adapter pattern makes this a one-time addition)

Rule: Treat configuration as data. Avoid per-church code forks. Every customisation request should be evaluated as a configuration feature first.

#### **10.5 New Module Rollout Strategy**

New modules (N through V) are rolled out in phases using feature flags:

* **Phase A — Module flag OFF by default for all churches:**  
  * The module exists in the codebase but is not visible to users.  
  * Internal testing is conducted strictly on designated test church tenants.  
* **Phase B — Module flag available for opt-in:**  
  * Churches on a qualifying plan see a "New: \[Module Name\]" banner in their admin dashboard.  
  * Admins can enable the module manually via Settings → Modules.  
  * Early adopter feedback is actively collected via an in-app survey.  
* **Phase C — Module enabled by default for new signups:**  
  * Existing churches are prompted to enable the new module.  
  * Full documentation and interactive in-app tutorials are activated.  
* **Phase D — Module fully integrated:**  
  * The module is included in the standard onboarding wizard steps.  
  * The feature is officially highlighted in marketing materials and the public plan comparison table.

This strategy ensures zero disruption to existing churches during new module releases and allows for the gradual validation of each module's stability before a broad, platform-wide rollout.

---

## **11\. Monitoring, Logging & Support**

### **11.1 Logging (Minimum Requirements)**

API Request Logs:  
\- Method, path, status code, response time, church\_id (masked in public logs)  
\- PII-safe redaction: no phone numbers or giving amounts in raw logs

Webhook Logs:  
\- Raw payload stored encrypted; signature validation result; processing outcome  
\- Idempotency key logged to detect replay attempts

Message Send Logs:  
\- Channel, recipient (masked), status, provider response, retry count  
\- Opt-out compliance: log when send is blocked due to consent flag

Payment Lifecycle Logs:  
\- Created → pending → paid/failed for every transaction  
\- Gateway reference, amount, currency, church\_id

Audit Logs:  
\- All RBAC changes, financial edits, exports, impersonation sessions  
\- Before/after values for sensitive fields (encrypted if containing PII)

Log Retention:  
\- Debug logs: 7 days  
\- Info/warn logs: 30 days  
\- Audit logs: 7 years (compliance requirement)

### **11.2 Health Check Endpoint**

JSON

GET /health

// Response includes:  
{  
  "status": "ok",  
  "checks": {  
    "database": { "status": "ok", "latency\_ms": 12 },  
    "redis": { "status": "ok", "queue\_depth": 5 },  
    "workers": { "status": "ok", "active\_jobs": 3 },  
    "storage": { "status": "ok", "available\_gb": 150 }  
  },  
  "version": "2.1.0",  
  "church\_context": "not-applicable" // health endpoint is platform-level  
}

// For tenant-scoped health: GET /health?church\_id=xxx (requires platform admin auth)

### **11.3 Support Tiers**

| Plan | Response Time | Channels | Features |
| :---- | :---- | :---- | :---- |
| **Free** | Self-serve only | Online documentation, community forum | Basic troubleshooting guides |
| **Community** | 48 hours | Email | Email support, bug fixes |
| **Growth** | 24 hours | Email, in-app chat | Priority bug fixes, feature requests |
| **Mega** | 4 hours | Email, Phone, Slack | Dedicated support engineer, SLA |
| **Diocese / Network** | 1 hour | All channels \+ on-site training | Account manager, custom onboarding, white-label support |

### **11.4 Support Playbooks**

Payment Issues:  
1\. Verify transaction with gateway's API using the stored transaction ID  
2\. Check webhook signature validation logs for failed verifications  
3\. For Paystack: GET /transaction/verify/:reference  
4\. For Stripe: retrieve Checkout Session  
5\. For PayPal: retrieve Order  
6\. If webhook failed: manually trigger donation status update (audit-logged)

SMS Issues:  
1\. Check Message logs and SMS provider API responses  
2\. Verify opt-in flag on member profile  
3\. Verify E.164 phone number normalisation  
4\. Check SMS provider account balance/limits

Rollback Procedure:  
1\. For data corruption: DB-only restore to point-in-time (using WAL)  
2\. For deployment failure: switch traffic back to previous blue/green environment  
3\. For feature bug: disable feature flag instantly; no code rollback needed  
4\. Always notify affected churches via in-app banner and email

Impersonation Support:  
1\. Platform admin requests impersonation (requires MFA)  
2\. System logs: "Admin X impersonated Church Y at \[timestamp\]"  
3\. Session limited to 1 hour; all actions during session attributed to original admin  
4\. After session: automatic logout and audit log entry

---

## **12\. Monetisation Strategy**

### **12.1 Pricing Model – Multi-Currency**

* Prices shown in local currency (GHS for Ghana, NGN for Nigeria, etc.) but can be invoiced in USD/GBP/EUR for international churches.  
* The Free tier serves as the primary acquisition engine.  
* Annual billing discount: 2 months free (10% discount) for all paid plans.

### **12.2 Subscription Plans & Server-Side Enforcement**

| Plan | Price (local equivalent) | Members | Admins | Key Features | Server-Side Enforcement |
| :---- | :---- | :---- | :---- | :---- | :---- |
| **Free Forever** | 0 | Up to 50 | 1 | Member directory, basic attendance, 1 admin — no payment gateways (cash only) | PlanGuard blocks gateway config, member count \>50 |
| **Community** | $10/mo or GHS 100 | 51–300 | 3 | Free \+ giving tracking, events, email alerts, cell groups, one gateway | PlanGuard enforces member limit, gateway count |
| **Growth** | $25/mo or GHS 250 | 301–1,000 | 10 | Community \+ up to three gateways, mobile app, pastoral care, SMS, advanced reports | PlanGuard enforces SMS quota, report access |
| **Mega** | $50/mo or GHS 500 | 1,001–5,000 | Unlimited | Growth \+ multi-branch, full financials, sermon archive, priority support | PlanGuard enforces branch limit, support SLA |
| **Diocese / Network** | $200+/mo | Unlimited | Unlimited | Full suite \+ white-labelling, denomination dashboard, dedicated account manager | Custom contract; platform\_admin flags |

**PlanGuard middleware** (Section 1.4.8) enforces all limits at the API layer — UI hiding is secondary.

#### **Updated Subscription Plans**

| Plan | Price | Members | Key Additions vs. Original |
| :---- | :---- | :---- | :---- |
| **Free** | 0 | Up to 50 | Church website, podcast feed, basic social feed |
| **Community** | $10/mo | 51–300 | LMS (5 courses), media library, facility booking |
| **Growth** | $25/mo | 301–1,000 | Full LMS, service planning, full accounting (budget only), YouTube Live embed |
| **Mega** | $50/mo | 1,001–5,000 | Full accounting \+ payroll, social media scheduling, missions module |
| **Diocese** | $200+/mo | Unlimited | All modules \+ white-label \+ dedicated account manager \+ SLA |

#### **Additional Revenue Streams (Updated)**

| Stream | Amount | Notes |
| :---- | :---- | :---- |
| **Payroll Module Add-on** | $20/mo | For churches on Community or Growth wanting payroll |
| **White-Label Website** | $10/mo | Custom domain church website (all plans) |

### **12.3 Transaction Fees**

* No additional fee on top of the gateway's own fee (Paystack \~1.5% \+ fixed, Stripe \~2.9% \+ $0.30, PayPal similar).  
* Platform revenue comes from subscription plans.  
* Optional alternative: For churches that prefer zero monthly fee, offer a per-transaction model (e.g., 1% of donation) – configurable per church (requires custom contract).

### **12.4 Additional Revenue Streams**

| Revenue Stream | Amount (GHS) | Notes |
| :---- | :---- | :---- |
| **Setup & Onboarding Fee** | GHS 300 – GHS 800 | One-time per church; waived for self-serve signups |
| **SMS Credit Bundles** | GHS 50 \= 500 SMSes | Top-up as needed (if using Africa's Talking) |
| **White-Label for Denominations** | GHS 5,000 – 20,000/year | Full platform branded for denomination; includes custom domain |
| **Annual Financial Report PDF** | GHS 200 per church | Automated annual report — sold every December |
| **On-site Staff Training** | GHS 300 per session | Per training event; virtual option available |
| **Custom Member App Branding** | GHS 500 one-time | Church name and logo on mobile app (Diocese plan includes) |

### **12.5 Revenue Projection (Year 1, Ghana-only)**

| Metric | Value |
| :---- | :---- |
| **Free tier churches** | 200 churches (brand awareness, pipeline) |
| **Paying churches (Year 1\)** | 80 churches |
| **Average plan revenue** | GHS 200/month (mix of Community and Growth) |
| **Monthly Subscription Revenue** | GHS 16,000 |
| **SMS credit top-ups (est.)** | GHS 2,000/month |
| **Total Monthly Revenue (est.)** | GHS 18,000 |
| **Annual Revenue (est.)** | GHS 216,000 |

---

## **13\. Go-to-Market Strategy**

### **13.1 Acquisition Channels**

* Direct outreach to church administrators and pastors in Accra, Kumasi, Cape Coast, and Takoradi (Ghana).  
* Denomination partnerships: approach denominational headquarters (Assemblies of God Ghana, Methodist Church Ghana, Presbyterian Church of Ghana) to endorse the platform across all branches.  
* Church administrator groups: targeted outreach in large WhatsApp groups for church administrators.  
* Church conferences and conventions: demonstration booth at major church events.  
* Christian media: Joy FM, Adom FM, and Christian television stations.  
* Pastoral training seminars: free training sessions to pastors on church administration, introducing the platform.  
* Referral programme: church administrators earn GHS 150 credit per new church they refer that activates a paid plan.

### **13.2 Free Tier as Acquisition Engine**

The Free Forever plan (up to 50 members) serves as an organic growth engine. Small churches adopt it at zero cost via self-serve signup, get operational value, and naturally grow into paid plans as their congregation expands beyond 50 members. Word-of-mouth within tightly-knit church communities is an extremely powerful growth channel.

### **13.3 Denomination White-Label Strategy**

The highest-value clients are denominations with multiple branches. One sales conversation with a national denomination executive — offering a white-label proposal with the denomination's branding — converts to hundreds of church installs through a single annual fee. This is the primary enterprise growth lever.

### **13.4 International Expansion Roadmap**

* **Phase 1 (months 1–6):** Ghana only – perfect product-market fit; refine self-serve onboarding.  
* **Phase 2 (months 7–12):** Nigeria, Kenya – add Paystack (already there), integrate local SMS providers, support NGN and KES; localise onboarding wizard.  
* **Phase 3 (months 13–18):** Diaspora churches in UK, US – enable Stripe, PayPal, GDPR compliance, 501(c)(3) receipts; add multi-currency invoicing.

---

## **14\. Competitive Analysis**

| Competitor | Origin | Payment Flexibility | International Ready | Ghana Focus |
| :---- | :---- | :---- | :---- | :---- |
| **Planning Center** | USA | Stripe only | Poor | No |
| **Breeze ChMS** | USA | Stripe only | Poor | No |
| **Church Community Builder** | USA | Stripe only | Poor | No |
| **Tithe.ly** | USA | Many gateways (US-centric) | Moderate | No |
| **Generic spreadsheets** | N/A | None | N/A | N/A |
| **This System** | **Ghana** | **Pluggable – Paystack, Stripe, PayPal \+ custom** | **Yes – configurable per country** | **Yes – purpose-built, expandable** |

### **14.1 Key Differentiators**

* The only ChMS with pluggable payment gateways – churches choose Paystack, Stripe, PayPal, or others.  
* SMS-first communication strategy (Africa's Talking with adapter for other providers) – reliable reach.  
* Configurable youth lifecycle tracking – adapts to any region.  
* Designed and tested for performance on low-end Android smartphones.  
* Free tier for small churches – zero barrier to adoption via self-serve signup.  
* Denomination white-label capability – scale to hundreds of branches through one deal.  
* Multi-country ready – currency, tax, language, and compliance settings per church.  
* **True multi-tenant SaaS** – one deploy, all churches updated instantly; PostgreSQL RLS ensures ironclad data isolation.

---

## **15\. Implementation Roadmap**

### **Phase 1 — Core Multi-Tenant Platform (Months 1–3)**

| Deliverables | Success Criteria |
| :---- | :---- |
| NestJS API with TenantMiddleware, PlanGuard, RLS context setter | All API endpoints enforce church\_id; RLS policies tested |
| PostgreSQL schema with church\_id on all tenant tables \+ RLS enabled | Automated test: cross-tenant query returns zero rows |
| React Admin Web with self-serve signup wizard | New church can sign up and configure in \<31 minutes |
| Paystack integration (primary for Ghana) | Payment flow: initiate → webhook → receipt |
| Basic RBAC and audit logging | Role changes and financial edits logged with before/after |
| Cloud deployment (Stage 1 architecture) | Single server handles 50 test churches with \<200ms API latency |

### **Phase 2 — Multi-Gateway & Communications (Months 4–5)**

| Deliverables | Success Criteria |
| :---- | :---- |
| Stripe & PayPal integration via adapter pattern | Church can enable multiple gateways; member sees options at checkout |
| Africa's Talking SMS integration \+ adapter interface | SMS sends logged; retry logic working; opt-out respected |
| Digital giving receipts (email/SMS/push) | Receipt sent within 1 minute of payment confirmation |
| Giving analytics dashboard | Real-time totals by fund, gateway, time period |
| WhatsApp Business API integration | Template messages approved; two-way communication working |

### **Phase 3 — Mobile App (Months 6–7)**

| Deliverables | Success Criteria |
| :---- | :---- |
| React Native app: member check-in (QR \+ tap) | Offline check-in queues sync when online |
| Multi-gateway giving in mobile app | Member can donate via any enabled gateway from phone |
| Event RSVP, push notifications, prayer requests | Push delivered within 5 seconds; prayer requests assigned |
| Sermon recordings access | Audio streams on low-bandwidth connections |
| App store submission (Google Play) | 200+ downloads in first month; 4.5+ star rating |

### **Phase 4 — Cell Groups & Pastoral (Month 8–9)**

| Deliverables | Success Criteria |
| :---- | :---- |
| Cell group management (zonal structure) | Groups can be nested in Zones/Districts; leader tools working |
| Pastoral care tracking, visitor follow-up automation | Automated sequences trigger based on attendance |
| Welfare case management | Cases tracked separately from general giving |
| Pledge management | Members can pledge and track fulfilment |
| 300 churches onboarded (target) | 80+ converted to paid plans |

### **Phase 5 — Multi-Branch & International (Months 10–12)**

| Deliverables | Success Criteria |
| :---- | :---- |
| Multi-campus support, denomination dashboard | Head office sees consolidated view; branches isolated |
| White-label capability, cross-branch member transfer | Custom domain mapping; transfer workflow audited |
| Country/currency/language configuration | Church in Nigeria sees NGN, en-NG locale |
| GDPR/501(c)(3) compliance options | Export/delete workflows; tax receipt templates |
| First denomination white-label deal signed | Contract for 50+ churches at Diocese plan |

### **15.1 Key Milestones**

| Month | Milestone | Success Metric |
| :---- | :---- | :---- |
| **Month 3** | Web platform MVP launch | 5 pilot churches in Accra on Free tier; 100% uptime |
| **Month 5** | Stripe & PayPal live | Convert 20 pilot churches to Community/Growth plans |
| **Month 7** | React Native mobile app on Google Play Store | 200 church downloads in first month; 4.5+ rating |
| **Month 9** | First denomination white-label deal (Ghana) | Contract signed for 50+ churches |
| **Month 12** | 80+ paying churches; begin expansion to Nigeria/Kenya | MRR \> GHS 15,000; \<2% churn |
| **Month 18** | First international church (UK or US diaspora) onboarded | GDPR-compliant setup; multi-currency invoicing working |

---

## **16\. Internationalisation & Multi-Country Adaptability**

### **16.1 Configurable Per-Church Parameters**

| Setting | Options | Default (Ghana) |
| :---- | :---- | :---- |
| **Country** | ISO 3166-1 alpha-2 | GH |
| **Primary currency** | GHS, NGN, USD, GBP, EUR, etc. | GHS |
| **Date format** | DD/MM/YYYY, MM/DD/YYYY, YYYY-MM-DD | DD/MM/YYYY |
| **Language** | English  | English |
| **Tax regime** | Ghana VAT, US tax-exempt, EU VAT, none | Ghana |
| **SMS provider** | Africa's Talking, Twilio, custom | Africa's Talking |
| **Payment gateways** | Enabled list (Paystack, Stripe, PayPal, custom) | Paystack only |
| **Lifecycle stages** | JSON array of labels | \["Crèche","Nursery","Primary","JHS","SHS","Tertiary","Young Adults","Full Members"\] |

### **16.2 Multi-Currency Display & Reconciliation**

* Member sees donation amount in church's primary currency.  
* If gateway processes in a different currency (e.g., Stripe in USD for a Ghana church), the system converts using daily exchange rate (configurable source: OpenExchangeRates or manual entry).  
* Reports show both original currency and primary currency equivalent.  
* Exchange rates cached daily; manual override available for Finance Admins.

### **16.3 Adapting to Local Regulations**

| Region | Adaptation | Implementation |
| :---- | :---- | :---- |
| **EU churches** | GDPR consent checkboxes, right to deletion workflow | Configurable consent fields; automated export/delete jobs |
| **US churches** | Generate Form 8283-compliant donation statements, support 501(c)(3) language | Template engine with region-specific variables |
| **Nigerian churches** | Support Naira and optional integration with Flutterwave | Gateway adapter pattern; currency config |
| **South Africa** | Support ZAR and Paystack (already), local tax laws | Tax regime config; receipt format templates |

### **16.4 Technical Implementation of Adaptability**

* All country-specific logic is encapsulated in service classes loaded by the country setting.  
* New country support \= add a configuration file (currencies, tax rules, date format, gateway preferences, compliance templates).  
* No code forks – all churches run the same codebase.  
* Translation files (i18n) stored as JSON; loaded per user's preferred\_language.  
* Feature flags can enable region-specific modules (e.g., GDPR tools only for EU churches).

---

## 

## **Appendix A — Platform Infrastructure Quick Reference**

### **Hosting & Deployment**

| Component | Technology | Notes |
| :---- | :---- | :---- |
| **Compute** | Docker containers on Railway/Render/DigitalOcean | Stateless API nodes; PM2 for process management |
| **Reverse Proxy** | Nginx or Caddy | Subdomain routing; SSL termination; rate limiting |
| **CDN/WAF** | Cloudflare | Wildcard SSL (\*.yoursystem.com); DDoS protection; custom domain routing |
| **Database** | PostgreSQL 15+ with RLS | Row-Level Security on all tenant tables; read replicas in Stage 2 |
| **Cache/Queue** | Redis | BullMQ for job queues; session cache; rate limiting |
| **Storage** | S3-compatible (MinIO, AWS S3, Cloudflare R2) | Versioning enabled; encryption at rest |
| **Monitoring** | Prometheus \+ Grafana \+ Loki \+ Sentry | Metrics, logs, errors; custom platform health dashboard |

### **Security Essentials**

Bash

\# PostgreSQL RLS checklist:  
\- \[ \] ALTER TABLE \<table\> ENABLE ROW LEVEL SECURITY;  
\- \[ \] ALTER TABLE \<table\> FORCE ROW LEVEL SECURITY;  
\- \[ \] CREATE POLICY church\_isolation\_\<table\> ON \<table\>  
      FOR ALL USING (church\_id \= current\_setting('app.current\_church\_id')::uuid);  
\- \[ \] Grant app\_user role WITHOUT superuser privileges  
\- \[ \] Create migrations\_user role WITH BYPASSRLS (revoked after migration)

\# Application security:  
\- \[ \] TenantMiddleware sets session context from verified JWT  
\- \[ \] PlanGuard enforces subscription limits at API layer  
\- \[ \] All secrets encrypted at rest (AES-256) and in transit (TLS 1.3)  
\- \[ \] Webhook endpoints verify signatures and enforce idempotency  
\- \[ \] Audit logs capture all sensitive actions with before/after values

### **Operational Commands**

Bash

\# Deploy new version (GitHub Actions)  
gh workflow run deploy.yml \-f environment=production

\# Run database migrations  
npm run migrate:up  \# expand phase  
\# ... deploy code ...  
npm run migrate:contract  \# contract phase after validation

\# Check tenant isolation (automated test)  
npm run test:rls \-- \--churchId=abc-123 \--targetChurchId=def-456

\# Trigger data export for GDPR request  
curl \-X POST https://api.yoursystem.com/platform/export \\  
  \-H "Authorization: Bearer \<platform\_admin\_token\>" \\  
  \-d '{"churchId":"abc-123","reason":"gdpr\_request"}'

\# Impersonate church admin for support (audit-logged)  
curl \-X POST https://api.yoursystem.com/platform/impersonate/abc-123 \\  
  \-H "Authorization: Bearer \<platform\_admin\_token\>" \\  
  \-H "X-MFA-Token: \<mfa\_code\>"

### **Troubleshooting Guide**

| Symptom | Likely Cause | Resolution |
| :---- | :---- | :---- |
| **API returns 403 for valid church** | JWT church\_id mismatch or PlanGuard limit | Verify JWT claims; check church plan limits in DB |
| **Cross-tenant data visible in logs** | RLS policy missing or not FORCE'd | Run RLS audit script; add missing policies |
| **Webhook not updating donation** | Signature verification failed | Check webhook secret rotation; verify HMAC validation |
| **SMS not sending** | Provider credentials expired or opt-out flag | Refresh encrypted credentials; check consent flags |
| **Slow reports on large church** | Query not using read replica | Ensure reporting queries route to read replica; add indexes |

---

## 

## **Appendix B — Payment Gateway Integration Reference**

### **B.1 Adding a New Payment Gateway (Developer)**

// 1\. Implement PaymentGateway interface  
interface PaymentGateway {  
  name: string;  
  initializePayment(amount: number, currency: string, metadata: any):   
    Promise\<{ redirectUrl?: string; clientSecret?: string }\>;  
  verifyPayment(reference: string):   
    Promise\<{ status: 'paid'|'pending'|'failed'; gatewayReference: string; amountPaid: number }\>;  
  handleWebhook(req: Request): Promise\<WebhookResult\>;  
}

// 2\. Add to GatewayRegistry  
const registry \= new GatewayRegistry();  
registry.register('flutterwave', new FlutterwaveGateway());

// 3\. Admin UI automatically shows gateway as available  
// 4\. Church enters API keys in Settings → Payment Gateways  
// 5\. Keys encrypted and stored in gateway\_configuration table

### **B.2 Sample Gateway Adapter – Stripe**

class StripeGateway implements PaymentGateway {  
  async initializePayment(amount, currency, metadata) {  
    const session \= await stripe.checkout.sessions.create({  
      payment\_method\_types: \['card'\],  
      line\_items: \[{  
        price\_data: {  
          currency,  
          unit\_amount: amount, // in smallest currency unit  
          product\_data: { name: 'Church Donation' }  
        },  
        quantity: 1  
      }\],  
      mode: 'payment',  
      success\_url: \`${baseUrl}/donations/success?session\_id={CHECKOUT\_SESSION\_ID}\`,  
      metadata: { churchId: metadata.churchId, donationId: metadata.donationId }  
    });  
    return { redirectUrl: session.url };  
  }  
    
  async verifyPayment(reference) {  
    const session \= await stripe.checkout.sessions.retrieve(reference);  
    return {   
      status: session.payment\_status \=== 'paid' ? 'paid' : 'pending',   
      gatewayReference: session.id,  
      amountPaid: session.amount\_total   
    };  
  }  
    
  async handleWebhook(req) {  
    // Verify Stripe signature  
    const sig \= req.headers\['stripe-signature'\];  
    const event \= stripe.webhooks.constructEvent(req.body, sig, process.env.STRIPE\_WEBHOOK\_SECRET);  
      
    // Handle relevant events  
    if (event.type \=== 'checkout.session.completed') {  
      const session \= event.data.object;  
      // Update donation status idempotently  
      await this.donationService.markPaid(session.metadata.donationId, session.id);  
    }  
    return { processed: true };  
  }  
}

### **B.3 Donation Flow (Any Gateway)**

1\. Member selects fund and amount, chooses gateway (e.g., Stripe)  
2\. System creates Donation(church\_id, status=pending, gateway=stripe, ...)  
3\. Calls gateway.initializePayment() → returns redirect URL or client secret  
4\. Member completes payment on gateway's hosted page  
5\. Gateway sends webhook → system:  
   a. Verifies signature  
   b. Extracts church\_id from metadata or lookup  
   c. Sets RLS context via TenantMiddleware  
   d. Updates donation to paid (idempotent check on gateway\_transaction\_id)  
6\. System sends receipt via email, SMS, push notification (queued jobs)  
7\. Audit log: "Donation \#123 marked paid by webhook from Stripe"

---

## 

## **Appendix C — Ghana Market Statistics (Initial Focus)**

| Statistic | Value | Source |
| :---- | :---- | :---- |
| **Estimated number of churches in Ghana** | 71,000+ | Ghana Statistical Service, 2021 |
| **Christian population share** | 71% of Ghana's population | Pew Research Center |
| **Smartphone penetration in Ghana** | 68% of internet users | DataReportal, 2025 |
| **Mobile money adoption** | 74% of adults use mobile money | World Bank Findex |
| **Global ChMS market size (2025)** | USD 398 million | Grand View Research |
| **Global ChMS CAGR (2025–2032)** | 22% | Grand View Research |
| **Projected global ChMS market (2032)** | USD 1.6 billion | Grand View Research |
| **Financial reporting improvement (ChMS users)** | \+25% accuracy vs. manual ledgers | Industry benchmark study |

