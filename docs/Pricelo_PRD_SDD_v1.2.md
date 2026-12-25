# PRICELO.IN

## Product Requirements Document (PRD) & Software Design Document (SDD)

**Version:** 1.2\
**Status:** Draft for product and engineering review\
**Product:** Pricelo.in\
**Product type:** AI-powered local reverse-commerce marketplace\
**Initial market:** India; pilot in one city\
**Initial category:** Electronics

------------------------------------------------------------------------

# PART 1 --- OVERVIEW

# 1. Executive Summary

Pricelo.in is an AI-powered local buying and price-discovery
marketplace. A customer describes the product they want in natural
language or uploads a reference image. Pricelo uses AI to understand the
requirement, identifies eligible registered sellers within a
configurable radius (initially 10 km), and sends those sellers an
anonymous purchase request.

Sellers respond with private quotations through the Pricelo Seller
mobile app. Pricelo validates and ranks the quotations using product
match, price competitiveness, seller rating/reliability, and
availability. The customer receives up to three best overall offers and
can select one.

Pricelo is a reverse marketplace: customers do not have to search shop
by shop. One customer request creates an opportunity for multiple nearby
sellers to compete for the business.

**Product promise:** Tell us what you want. Let shops compete.

## 1.1 Confirmed Product Decisions

  -----------------------------------------------------------------------
  Area                                Decision
  ----------------------------------- -----------------------------------
  Business model                      AI-powered local reverse
                                      marketplace

  Initial product category            Electronics

  Initial electronics focus           Mobiles/tablets, computers/laptops,
                                      TVs and audio

  Seller channel                      Dedicated Pricelo Seller mobile app

  Customer channel for MVP            Responsive web app / PWA
                                      recommended

  Admin channel                       Web dashboard

  Initial seller search radius        10 km, configurable

  Seller response model               Private quotations; sellers cannot
                                      see competitors' offers

  Customer results                    Up to three best overall offers

  Ranking factors                     Price, product match, seller
                                      rating/reliability, availability

  Privacy                             Buyer and seller contact details
                                      are not automatically disclosed

  Communication                       Mediated through Pricelo

  AI interaction                      Conversational text; image
                                      understanding included in planned
                                      scope
  -----------------------------------------------------------------------

The customer PWA-first approach is a recommendation, not yet a confirmed
product-owner decision.

------------------------------------------------------------------------

# PART 2 --- PRODUCT REQUIREMENTS DOCUMENT (PRD)

# 2. Product Vision and Problem

## 2.1 Vision

Make local product purchasing easier by allowing customers to express
what they need once and receive competitive offers from relevant nearby
retailers.

## 2.2 Customer Problems

-   Customers spend time visiting or contacting multiple shops.
-   Local retailers may have competitive prices but are difficult to
    discover.
-   Product specifications and variants are difficult to compare.
-   Customers may not know the exact model or technical specifications
    they need.
-   Negotiating with multiple sellers is inconvenient.
-   Customers may be reluctant to share personal contact information
    widely.

## 2.3 Seller Problems

-   Local retailers have limited reach beyond walk-in customers.
-   Sellers may not know which nearby customers are actively looking to
    buy.
-   Advertising can be expensive and may not generate purchase-ready
    leads.
-   Responding to enquiries across multiple channels is inefficient.

## 2.4 Proposed Solution

1.  Customer describes a product requirement to the Pricelo AI
    assistant.
2.  AI extracts product category, brand, model, specifications, budget,
    condition and quantity where provided.
3.  Customer reviews and confirms the structured request.
4.  Pricelo finds eligible sellers within the configured radius.
5.  The request is delivered to those sellers through the Seller app.
6.  Sellers submit private quotations.
7.  Pricelo validates and ranks quotations.
8.  Customer receives up to three best overall offers.
9.  Customer selects an offer and communicates with the seller through
    Pricelo.
10. The transaction outcome can be recorded and reviewed.

# 3. Goals, Non-Goals and Success Measures

## 3.1 Product Goals

-   Reduce customer effort in finding and comparing local prices.
-   Generate qualified purchase enquiries for local electronics sellers.
-   Correctly understand natural-language product requirements.
-   Match sellers based on location and relevant product categories.
-   Present trustworthy, comparable quotations.
-   Protect buyer and seller personal information.
-   Build a repeatable marketplace model that can expand to more
    categories and cities.

## 3.2 MVP Non-Goals

Unless separately approved, the first release will not require:

-   Pricelo-owned inventory or warehousing.
-   A full logistics or delivery fleet.
-   Mandatory online payment processing.
-   Nationwide seller distribution.
-   Public live auctions or sellers viewing competitor bids.
-   Every retail category at launch.
-   Guaranteed lowest market price.
-   Automated verification of every seller claim or physical product.

## 3.3 Key Performance Indicators

-   Percentage of requests receiving at least one valid quotation.
-   Percentage of requests receiving three valid quotations.
-   Average number of eligible sellers reached per request.
-   Median time to first quotation.
-   Average valid quotations per request.
-   Offer acceptance rate.
-   Completed transaction rate (where outcome is known).
-   Customer repeat request rate.
-   Active seller rate and seller retention.
-   Seller quotation response rate.
-   Customer satisfaction and complaint rate.

The primary early validation metric is the percentage of submitted
requests that receive at least one valid, relevant quotation within the
response window.

## 3.4 Pilot Targets (Proposed)

Review after four weeks of live pilot data.

| KPI | Proposed target |
|---|---|
| Requests with at least one valid quotation | 70% or more |
| Requests with three valid quotations | 40% or more |
| Median time to first quotation (during shop hours) | 60 minutes or less |
| Seller quotation response rate | 30% or more |
| Offer acceptance rate | 15% or more |
| Complaint rate per accepted offer | 5% or less |

# 4. User Roles

## 4.1 Customer

A person looking to purchase an electronics product.

Capabilities: - Register and authenticate. - Start an AI conversation. -
Describe a product or upload a reference image. - Answer clarification
questions. - Review and edit structured requirements. - Submit, view and
cancel eligible requests. - Receive and compare offers. - Accept or
decline an offer. - Communicate through Pricelo. - View request/order
history. - Rate and review a seller after a completed interaction.

## 4.2 Seller

A retailer, dealer or distributor registered on Pricelo.

Capabilities: - Register through the Pricelo Seller mobile app. - Submit
shop and business information. - Complete applicable verification. - Set
shop location and service area. - Select product categories and brands
handled. - Receive relevant purchase requests. - View anonymous product
requirements and approximate area. - Submit, update or withdraw
quotations subject to rules. - Manage accepted offers and order
status. - Communicate through Pricelo. - View quotation history, ratings
and performance.

## 4.3 Administrator / Operations

Capabilities: - Manage customers and sellers. - Review seller
verification. - Manage categories, brands and product attributes. -
Configure search radius and request expiry. - Monitor requests and
quotations. - Handle complaints and disputes. - Suspend or reinstate
accounts. - Configure ranking parameters within approved limits. -
Review analytics and audit logs.

## 4.4 AI Services

AI services assist with: - Intent understanding. - Product and category
identification. - Attribute extraction. - Clarification questions. -
Image-based product understanding. - Product normalization and candidate
matching. - Explanation of differences between offers.

AI must not independently bypass authorization, privacy controls,
quotation validation or deterministic eligibility rules.

# 5. Product Scope and Category Strategy

## 5.1 Initial Launch Categories

Launch with a focused electronics range:

1.  **Mobile phones and tablets**
    -   Smartphones, tablets, iPads and relevant accessories where
        structured matching is practical.
2.  **Computers and laptops**
    -   Laptops, desktops, monitors, RAM, SSDs, graphics cards and
        selected components.
3.  **Televisions and audio**
    -   Smart TVs, OLED/QLED TVs, soundbars, speakers, headphones and
        home theatre systems.

## 5.2 Recommended Expansion Order

After the initial marketplace is operating reliably, consider:

4.  Cameras and photography equipment.\
5.  Gaming consoles and gaming accessories.\
6.  Home appliances: refrigerators, washing machines, air conditioners
    and microwaves.\
7.  Smartwatches and wearables.\
8.  Printers, office and networking equipment.\
9.  CCTV, security and smart-home equipment.

Groceries, fashion, furniture and automobile parts should be deferred
because they require materially different catalogues, matching rules,
fulfilment expectations and seller workflows.

## 5.3 Category Configuration

Categories, brands, attributes and supported product types must be
configurable by administrators. Do not hard-code the platform to the
initial categories.

# 6. Customer Functional Requirements

## 6.1 Registration and Authentication

-   Support mobile number verification by OTP.
-   Email login or social login may be added as approved.
-   Maintain secure sessions and account recovery.
-   Apply rate limits to OTP and authentication endpoints.
-   Collect only information needed for the service.

## 6.2 AI Conversational Request Creation

The customer can write naturally, for example:

> I need a new Samsung 55-inch 4K Smart TV, preferably under ₹45,000,
> with manufacturer warranty.

The AI should identify, where available:

-   Product category and type.
-   Brand.
-   Model or model family.
-   Screen size or capacity.
-   Technical specifications.
-   Condition.
-   Warranty requirements.
-   Budget and currency.
-   Quantity.
-   Delivery or pickup preference.
-   Customer's selected search area.

The AI should ask only useful clarification questions. The customer must
be able to inspect and edit the extracted requirements before
submission.

### Structured Request Example

  Attribute       Example
  --------------- --------------------------------
  Category        Television
  Brand           Samsung
  Screen size     55 inch
  Resolution      4K
  Product type    Smart TV
  Condition       New
  Budget          ₹45,000 maximum
  Warranty        Manufacturer warranty required
  Quantity        1
  Search radius   10 km

Missing information must remain unknown; the system must not invent
specifications.

## 6.3 Image-Based Request

-   Allow customers to upload a product photo, screenshot or reference
    image.
-   AI may identify visible brand/model clues and product attributes.
-   AI must indicate uncertainty and ask for clarification where needed.
-   Preserve the original image securely.
-   Remove or avoid exposing image metadata that could reveal customer
    identity or precise location.
-   Do not treat visual similarity as proof of exact model or condition.

## 6.4 Budget and Product Guidance

If the customer does not know which model to buy, the assistant may ask
about intended use, preferences and budget, then suggest suitable
product specifications or candidate models.

The customer must approve the resulting requirement before seller
distribution. Suggestions must be clearly distinguished from confirmed
customer requirements.

## 6.5 Request Confirmation and Tracking

Before submission, show: - Product summary. - Confirmed and unspecified
attributes. - Budget, if provided. - Quantity. - Search area and
radius. - Request expiry or response window.

After submission, show: - Public Request ID. - Request status. - Number
of sellers reached, where disclosure is appropriate. - Number of
quotations received. - Offers when available.

## 6.6 Customer Offer Comparison

Show up to three eligible offers. Each offer should include, where
available: - Shop name or approved seller display identity. - Product
brand, model and variant. - Product condition. - Quoted price and
included charges. - Warranty details. - Availability. - Delivery or
pickup terms. - Seller rating and review count. - Offer validity. -
Important differences from the requested specifications.

Do not imply that a seller is verified, an item is in stock, or a price
is final unless the platform has a valid basis for that claim.

## 6.7 Offer Acceptance

-   Customer can select one offer.
-   The system must revalidate that the quotation is still valid.
-   The selected offer is locked or marked selected according to
    transaction rules.
-   Other offers are marked not selected or remain available only
    according to the defined policy.
-   Create an order or accepted-offer record.
-   Notify the seller.
-   Enable platform-mediated communication.

## 6.8 Fulfilment and Disclosure After Acceptance (Proposed)

- **Pickup:** on acceptance, the customer sees the shop's name, address and map location.
- **Delivery:** the seller receives the delivery address and recipient name only after the customer gives explicit consent for that order.
- Phone numbers stay hidden in both cases.
- Payment is made directly to the seller in the MVP.
- If the order is cancelled, the seller loses access to the delivery address.

# 7. Seller Functional Requirements --- Pricelo Seller Mobile App

## 7.1 Seller Registration and Verification

Collect relevant information: - Shop/business name. - Owner or
authorized contact. - Mobile number and email. - Shop address and map
location. - Product categories and brands. - Business registration
details where applicable. - GSTIN where applicable. - Verification
documents as required by policy.

Support an admin review process. Clearly distinguish registered,
submitted, verified, suspended and rejected seller states.

## 7.2 Seller Profile and Service Area

Sellers can: - Set or update shop coordinates. - Confirm address. -
Select categories, brands and product types. - Set delivery or pickup
availability. - Set operating hours and request notification
preferences. - Configure service radius if permitted by platform policy.

## 7.3 Incoming Requests

The app should provide: - Push notification for eligible new requests. -
Request list with relevant category and deadline. - Anonymous request
details. - Product attributes and customer-provided budget only if the
customer has consented to share it. - Approximate area, not the
customer's exact location or address. - Accept/decline or dismiss
controls.

A seller must only access requests assigned to that seller or otherwise
authorized by the platform.

## 7.4 Quotation Submission

Quotation fields: - Offered brand, model and variant. - Product
specifications. - Condition: new, used or refurbished. - Final quoted
price. - Taxes and additional charges, clearly stated. - Availability:
in stock, limited stock or orderable. - Warranty type and duration. -
Delivery or pickup terms. - Offer validity. - Notes and supporting
product image, if permitted.

The app should make a straightforward quotation possible in under a
minute for common products. This is a usability target, not a guaranteed
service level.

## 7.5 Seller Dashboard

Show: - New requests. - Requests awaiting response. - Submitted
quotations. - Accepted quotations. - Expired or withdrawn quotations. -
Orders and status. - Rating and reviews. - Response rate and performance
indicators.

## 7.6 Seller Privacy

-   Sellers must not see competing quotations.
-   Sellers must not receive customer phone, email, full name or exact
    address before an explicit, policy-compliant consent flow.
-   Seller APIs must not expose customer identifiers unnecessarily.
-   Seller phone numbers must not be exposed to customers by default.

# 8. Request Distribution and Lifecycle

## 8.1 Seller Eligibility

A seller is eligible when: - Seller account is active and meets required
verification status. - Seller category/brand/product coverage is
relevant. - Seller location or configured service area qualifies. -
Seller is not blocked or suspended. - Seller has not exceeded applicable
request or abuse limits. - Seller notification preferences allow the
request.

The system should use location and category filtering before dispatch.
Distance alone is insufficient.

## 8.2 Radius

Initial default radius: 10 km.

Admin-configurable future options may include 5 km, 15 km, 25 km and
broader service areas. Any change should be explicit and visible to the
customer when material.

## 8.3 Request States

-   Draft
-   Awaiting Customer Confirmation
-   Submitted
-   Matching Sellers
-   Dispatched
-   Receiving Quotations
-   Offers Ready
-   Offer Selected
-   Order In Progress
-   Completed
-   Cancelled
-   Expired
-   No Eligible Sellers
-   No Quotations Received

## 8.4 Quotation States

-   Received
-   Viewed by Seller
-   Submitted
-   Updated
-   Selected
-   Not Selected
-   Expired
-   Withdrawn
-   Invalidated

## 8.5 Request Expiry and Reminders

-   Each request has a configurable response deadline.
-   Sellers receive reminders according to notification policy.
-   Expired quotations cannot be accepted without seller reconfirmation.
-   Customers are notified when no offers are received or fewer than
    three offers are available.
-   Do not fabricate missing offers.

## 8.6 State Transitions (Proposed)

| From | Event | To |
|---|---|---|
| Draft | AI extraction has the mandatory fields | Awaiting Customer Confirmation |
| Awaiting Customer Confirmation | Customer confirms | Submitted |
| Submitted | Matching job starts | Matching Sellers |
| Matching Sellers | No seller qualifies | No Eligible Sellers |
| Matching Sellers | Request sent to sellers | Dispatched |
| Dispatched | First valid quotation arrives | Receiving Quotations |
| Receiving Quotations | Deadline passes or three valid quotations arrive | Offers Ready |
| Dispatched | Deadline passes with no valid quotation | No Quotations Received |
| Receiving Quotations, Offers Ready | Customer accepts a valid offer | Offer Selected |
| Offers Ready | All offers expire | Expired |
| Offer Selected | Seller confirms the order | Order In Progress |
| Order In Progress | Completion is confirmed | Completed |
| Any state before Completed | Customer or admin cancels under policy | Cancelled |

Quotations may still arrive in Offers Ready until the deadline.

Quotation states begin at Submitted. "Received" and "Viewed by Seller" in 8.4 describe the seller's request-target record: Received, Viewed, Declined, Quoted.

## 8.7 Offer Timing (Proposed)

- Default response window: 24 hours, configurable per category.
- Valid offers are shown as they arrive; the customer need not wait for the deadline.
- The best three are recalculated on each new, changed or withdrawn quotation.
- Sellers are reminded once, halfway through the window.
- A material edit to a submitted request creates a new request version and invalidates earlier quotations.

# 9. Offer Validation and Ranking

## 9.1 Ranking Objective

Select the three best overall eligible offers, not simply the three
lowest prices.

Recommended initial scoring weights:

  Factor                            Initial Weight
  ------------------------------- ----------------
  Product match                                35%
  Price competitiveness                        30%
  Seller rating and reliability                20%
  Availability                                 15%
  **Total**                               **100%**

These are initial product assumptions and must be calibrated using pilot
data.

## 9.2 Hard Eligibility Checks

Before scoring, exclude or flag offers that: - Do not satisfy mandatory
product requirements. - Conflict on model or variant in a material
way. - Misrepresent condition. - Are expired or withdrawn. - Have
missing mandatory price information. - Come from suspended or ineligible
sellers. - Contain suspicious or invalid data.

A cheaper incompatible product must not outrank a valid exact match.
Used or refurbished products must never be presented as new.

## 9.3 Product Match

The matching engine should compare: - Category and product type. -
Brand. - Model and model number. - Variant. - Capacity, size or
dimensions. - Key technical specifications. - Condition. - Warranty
requirement.

Exact model matches should be distinguished from equivalent or
alternative products. The customer must be told when an offer is an
alternative rather than an exact match.

## 9.4 Price Competitiveness

Compare like-for-like prices: - Include taxes and mandatory charges
where known. - Distinguish delivery charges. - Distinguish discounts
with conditions. - Do not compare different variants as if they were
identical. - Do not claim a market-wide lowest price without reliable
market-wide evidence.

## 9.5 Seller Reliability

Potential signals: - Verified business status. - Completed transaction
history. - Customer ratings and review count. - Cancellation and
complaint rates. - Quotation accuracy. - Response reliability.

Avoid over-rewarding sellers with very few ratings. Use confidence
adjustment or minimum evidence thresholds.

## 9.6 Ranking Transparency

Show concise reasons such as: - Exact model match. - Lower total
price. - In stock. - Strong seller rating.

Ranking weights should be configurable and changes auditable. Paid
placement must not silently alter organic ranking. Any sponsored
placement must be clearly labelled and must not displace mandatory
product compatibility checks.

## 9.7 Scoring Formulas (Proposed)

Each factor is scored from 0 to 100 and combined with the weights in 9.1.

| Factor | Calculation |
|---|---|
| Product match | 100 when every requested attribute is confirmed; subtract 10 for each unconfirmed optional attribute |
| Price | 100 x (lowest eligible total price / this offer's total price), comparing like with like |
| Seller rating | 20 x (n x r + 5 x 3.5) / (n + 5), where r is the average rating and n the review count |
| Availability | In stock 100, limited stock 70, orderable 40 |

A new seller with no reviews therefore scores 70 on rating.

## 9.8 Match and Budget Rules (Proposed)

- Exact matches always rank above alternatives, whatever the price.
- Offers over budget are not excluded. They are labelled "Above budget" and rank below offers within budget in the same match group.
- A conflict on a mandatory requirement excludes the offer.

# 10. Privacy, Trust and Safety Requirements

Privacy is a core product promise.

## 10.1 Data Visible to Sellers

Sellers may see: - Public Request ID. - Product requirements. -
Quantity. - Approximate area or delivery zone. - Response deadline. -
Budget only where customer has agreed to share it. - Other
non-identifying information required to quote.

Sellers must not see by default: - Customer full name. - Customer phone
number. - Customer email. - Exact home address. - Precise customer
coordinates. - Customer account identifiers.

## 10.2 Data Visible to Customers

Customers may see: - Seller's approved display name/shop identity. -
Quotation details. - Seller rating and verification status. - Relevant
delivery or pickup information.

Customers must not see seller private phone numbers or personal contact
details by default.

## 10.3 Mediated Communication

-   Use in-app messaging as the default.
-   Consider masked calling through a suitable provider in a later
    phase.
-   Do not reveal phone numbers in API responses, push notifications,
    logs or analytics.
-   Any voluntary disclosure must be explicit, purpose-specific and
    consent-based.
-   Provide reporting and blocking mechanisms.

## 10.4 Security Controls

-   Encryption in transit and at rest.
-   Role-based access control.
-   Object-level authorization for every request and quotation.
-   Secure OTP and session management.
-   Rate limiting and abuse detection.
-   Secure image upload and malware checks.
-   Audit logging for sensitive access.
-   Secrets management.
-   Backups and recovery procedures.
-   Data retention and deletion workflows.

## 10.5 India Compliance

Obtain legal review for applicable Indian requirements, including data
protection, consumer protection and e-commerce rules, IT and
cybersecurity obligations, GST/invoicing implications, and
telecom/messaging requirements. Privacy notices, consent, grievance
handling, seller terms and customer terms must be prepared before public
launch.

## 10.6 Contact Masking and AI Data Use (Proposed)

- Detect and mask phone numbers, email addresses and payment handles in quotation notes, request text and messages.
- Strip metadata from all uploaded images. Flag images that show contact details for review.
- Send the AI provider only what the task needs, never account identifiers, phone numbers or exact location.
- State in the privacy notice that request text and images are processed by a third-party AI provider, and record consent.

------------------------------------------------------------------------

# PART 3 --- USER EXPERIENCE REQUIREMENTS

# 11. Customer Web App / PWA

## 11.1 Home Screen

Primary message:

**Tell us what you want. Let shops compete.**

Main elements: - Pricelo branding. - AI chat input. - Upload image
option. - Location selector and radius disclosure. - Popular electronics
categories. - Recent requests for signed-in users.

## 11.2 Chat Experience

Example:

Customer: "I need a Samsung 55-inch 4K Smart TV."

AI: "Do you have a preferred budget?"

Customer: "Below ₹45,000."

AI: "I'll look for new Samsung 55-inch 4K Smart TVs under ₹45,000. Do
you require manufacturer warranty?"

Customer: "Yes."

AI presents a structured summary and asks the customer to confirm before
distribution.

## 11.3 Request Progress Screen

Show: - Request ID. - Confirmed product requirement. - Search area and
radius. - Current status. - Offers received. - Expected response
deadline, if configured.

Avoid misleading live animations or seller counts that do not reflect
actual system events.

## 11.4 Offers Screen

Offer cards should make it easy to compare: - Total quoted price. -
Exact/alternative match. - Brand and model. - Condition. - Warranty. -
Availability. - Seller rating. - Delivery/pickup. - Offer validity.

Provide a comparison view and clear selection action.

## 11.5 Order and Communication Screen

-   Selected offer and terms.
-   Order status.
-   In-app messaging.
-   Cancellation/reporting options.
-   Completion confirmation.
-   Review submission.

# 12. Seller Mobile App

Primary screens: 1. Registration and verification. 2. Shop profile and
location. 3. Category and brand selection. 4. Request inbox. 5. Request
detail. 6. Quotation form. 7. Submitted quotations. 8. Accepted
offers/orders. 9. Messages and notifications. 10. Seller profile,
ratings and analytics.

Design principles: - Mobile-first. - Fast loading on ordinary mobile
networks. - Clear request deadlines. - Minimal steps to submit a
quotation. - Accessible text and controls. - Push notification
preferences. - Clear distinction between new, pending, submitted and
expired requests.

# 13. Admin Web Dashboard

Modules: - Overview and KPIs. - Customer management. - Seller
applications and verification. - Seller status and category
management. - Category, brand and attribute catalogue. - Purchase
request monitoring. - Quotation monitoring. - Complaints and disputes. -
Ranking and radius configuration. - Notification templates. - Audit
logs. - Reports and exports.

Admin actions affecting users, offers or ranking must be
permission-controlled and audited.

------------------------------------------------------------------------

# PART 4 --- SOFTWARE DESIGN DOCUMENT (SDD)

# 14. Proposed Technical Architecture

Use a modular backend with clear service boundaries. A modular monolith
is a sensible MVP starting point; independently deployable services can
be introduced when scale and operational needs justify them.

## 14.1 Logical Architecture

``` text
Customer Web App / PWA       Pricelo Seller Mobile App
           |                           |
           +------------+--------------+
                        |
                 API Gateway / Backend
                        |
       +----------------+--------------------+
       |                |                    |
 Authentication   Customer & Seller     Request Management
       |              Profiles                |
       |                |                    |
       +----------------+--------------------+
                        |
                 AI Conversation Layer
                        |
             Product Understanding Layer
                        |
          Product Normalization / Matching
                        |
            Location & Seller Discovery
                        |
              Request Distribution
                        |
                Quotation Management
                        |
               Offer Validation
                        |
                 Offer Ranking
                        |
             Customer Offers / Orders
                        |
          Messaging & Notification Services

                 Admin Web Dashboard
                        |
                  Admin APIs
```

## 14.2 Suggested Technology Stack

  Layer                     Recommended Technology
  ------------------------- -----------------------------------------------
  Customer web/PWA          Next.js / React
  Seller mobile app         React Native
  Admin dashboard           Next.js / React
  Backend API               Python FastAPI
  Primary database          PostgreSQL
  Geospatial search         PostGIS
  Cache and queue support   Redis
  Background processing     Celery or equivalent
  AI integration            OpenAI API
  Image storage             S3-compatible object storage
  Push notifications        Firebase Cloud Messaging / APNs as applicable
  Maps and geocoding        Google Maps Platform or equivalent
  Hosting                   AWS or Google Cloud
  Monitoring                Sentry and cloud-native monitoring

Technology choices are recommendations and should be validated against
team skills, operating cost, regional availability and expected load.

# 15. Backend Modules

## 15.1 Authentication and Authorization

-   Customer and seller registration.
-   OTP verification.
-   Session and token management.
-   Role-based permissions.
-   Account status and suspension.
-   Rate limiting.

## 15.2 AI Conversation Service

-   Maintain conversation context.
-   Extract product intent.
-   Ask clarification questions.
-   Produce structured product requirements.
-   Analyse customer-uploaded images.
-   Return confidence and uncertainty indicators.
-   Validate output against a strict schema.

AI output is untrusted input. Validate all fields and never allow model
output to directly authorize database access or expose personal
information.

## 15.3 Product Catalogue and Normalization

Maintain configurable: - Categories. - Brands. - Product types. - Models
and model numbers. - Variants. - Technical attributes. - Attribute units
and allowed values.

Normalize customer descriptions and seller quotations into comparable
attributes. Support exact, near-exact and alternative matches.

## 15.4 Geolocation Service

-   Store seller shop coordinates.
-   Resolve customer-selected search area.
-   Perform radius searches using PostGIS.
-   Filter by service area and category.
-   Return only the minimum location information needed by other
    modules.

Do not expose customer precise coordinates to sellers.

## 15.5 Seller Discovery and Request Distribution

-   Identify eligible sellers.
-   Apply radius, category and seller-status filters.
-   Create per-seller request-target records.
-   Dispatch notifications.
-   Track delivery, acknowledgement and response.
-   Retry transient failures safely.
-   Prevent duplicate distribution.

## 15.6 Quotation Service

-   Create and validate quotations.
-   Enforce seller ownership.
-   Maintain quotation versions.
-   Manage expiry and withdrawal.
-   Normalize price and product fields.
-   Prevent sellers from reading competing quotations.

## 15.7 Offer Validation and Ranking

-   Apply hard eligibility checks.
-   Calculate product compatibility.
-   Calculate price competitiveness.
-   Incorporate seller reliability and availability.
-   Produce up to three eligible offers.
-   Store score components and ranking explanation.
-   Record algorithm version for auditability.

## 15.8 Order and Communication Service

-   Accept selected offers.
-   Revalidate price and validity.
-   Create order/accepted-offer record.
-   Manage order status.
-   Support private in-app messaging.
-   Support masked calling in a later phase.
-   Record consent and communication audit events.

## 15.9 Notification Service

Events may include: - New request assigned. - Request deadline
reminder. - Quotation submitted. - Offers ready. - Offer selected. -
Offer expiring. - Order status changed. - New message.

Channels: - Push notifications. - In-app notifications. - Email/SMS
where appropriate and consented. - WhatsApp integration only after
provider, policy and template review.

## 15.10 Admin and Audit Service

-   Seller verification.
-   Account moderation.
-   Request and quotation monitoring.
-   Configuration management.
-   Complaint handling.
-   Audit trail for sensitive actions.

# 16. Database Design

Recommended entities:

  Table                   Purpose
  ----------------------- ----------------------------------------
  users                   Authentication identities and roles
  customer_profiles       Customer profile data
  seller_profiles         Business and shop data
  seller_locations        Shop coordinates and service area
  categories              Product category hierarchy
  brands                  Supported brands
  product_types           Product type definitions
  product_models          Known product models and variants
  product_attributes      Attribute definitions
  seller_categories       Seller category coverage
  seller_brands           Seller brand coverage
  conversations           AI conversation sessions
  conversation_messages   Customer and AI messages
  purchase_requests       Customer requests
  request_items           Structured requested products
  request_targets         Sellers assigned to requests
  quotations              Seller offers
  quotation_items         Offered product details
  quotation_versions      Quotation change history
  offer_rankings          Ranking output and score components
  orders                  Accepted offers and transaction status
  private_messages        Buyer-seller mediated messages
  notifications           Notification records
  reviews                 Seller ratings and feedback
  complaints              Reports and disputes
  audit_logs              Security and administrative events

Additional tables (Proposed):

| Table | Purpose |
|---|---|
| otp_challenges | Hashed OTPs, expiry and attempt count |
| consent_records | What was consented to, by whom and when |
| device_tokens | Push notification targets |
| attachments | Uploaded images and verification documents |
| ranking_configs | Versioned weights and formulas |
| order_status_history | Order status changes |

## 16.1 Database Principles

-   Use internal UUIDs or equivalent non-guessable identifiers.
-   Use separate public Request IDs.
-   Keep private profile data separate from request data.
-   Enforce authorization at the API and data-access layers.
-   Add spatial indexes for seller locations.
-   Add indexes for request status, seller assignment and quotation
    expiry.
-   Preserve quotation history.
-   Define retention and deletion rules.
-   Avoid putting personal information in logs or analytics events.

# 17. API Design

Illustrative REST endpoints. Exact schemas, pagination, error formats
and authorization scopes must be specified during implementation.

## 17.1 Authentication

``` text
POST /api/v1/auth/register
POST /api/v1/auth/send-otp
POST /api/v1/auth/verify-otp
POST /api/v1/auth/login
POST /api/v1/auth/logout
```

## 17.2 Customer

``` text
POST /api/v1/customer/requests
GET  /api/v1/customer/requests
GET  /api/v1/customer/requests/{request_id}
POST /api/v1/customer/requests/{request_id}/confirm
POST /api/v1/customer/requests/{request_id}/cancel
GET  /api/v1/customer/requests/{request_id}/offers
POST /api/v1/customer/offers/{offer_id}/accept
```

## 17.3 AI

``` text
POST /api/v1/ai/chat
POST /api/v1/ai/analyze-image
POST /api/v1/ai/extract-product
POST /api/v1/ai/validate-request
```

## 17.4 Seller

``` text
POST /api/v1/seller/registration
GET  /api/v1/seller/requests
GET  /api/v1/seller/requests/{request_id}
POST /api/v1/seller/requests/{request_id}/decline
POST /api/v1/seller/quotations
PUT  /api/v1/seller/quotations/{quotation_id}
POST /api/v1/seller/quotations/{quotation_id}/withdraw
GET  /api/v1/seller/quotations
GET  /api/v1/seller/orders
```

## 17.5 Messaging

``` text
GET  /api/v1/conversations/{conversation_id}/messages
POST /api/v1/conversations/{conversation_id}/messages
POST /api/v1/calls/masked-call-request
```

## 17.6 Administration

``` text
GET  /api/v1/admin/dashboard
GET  /api/v1/admin/sellers
POST /api/v1/admin/sellers/{seller_id}/approve
POST /api/v1/admin/sellers/{seller_id}/suspend
GET  /api/v1/admin/requests
GET  /api/v1/admin/quotations
PUT  /api/v1/admin/configuration
```

Every endpoint must enforce authentication, object-level authorization,
input validation, rate limits and audit requirements as applicable.

## 17.7 Additional Endpoints (Proposed)

``` text
PUT  /api/v1/customer/requests/{request_id}
POST /api/v1/customer/offers/{offer_id}/decline
POST /api/v1/customer/orders/{order_id}/consent-delivery-address
POST /api/v1/customer/orders/{order_id}/complete
POST /api/v1/customer/orders/{order_id}/review
GET  /api/v1/seller/profile
PUT  /api/v1/seller/profile
PUT  /api/v1/seller/categories
POST /api/v1/seller/orders/{order_id}/status
POST /api/v1/devices
DELETE /api/v1/devices/{device_id}
POST /api/v1/uploads/images
POST /api/v1/complaints
GET  /api/v1/admin/complaints
PUT  /api/v1/admin/complaints/{complaint_id}
POST /api/v1/admin/sellers/{seller_id}/reject
POST /api/v1/admin/sellers/{seller_id}/reinstate
```

# 18. Main Workflow

## 18.1 Request-to-Offer Workflow

1.  Customer opens Pricelo.
2.  Customer starts an AI conversation.
3.  AI identifies the product and missing mandatory details.
4.  AI returns a structured request.
5.  Customer reviews and confirms.
6.  Backend creates a request and public Request ID.
7.  Seller discovery identifies eligible sellers within the configured
    radius.
8.  Request distribution creates seller-specific assignments.
9.  Seller app receives notifications.
10. Sellers submit private quotations.
11. Backend validates quotations.
12. Ranking engine scores eligible offers.
13. Customer receives up to three best overall offers.
14. Customer compares and selects an offer.
15. Backend revalidates the offer and creates an order/accepted-offer
    record.
16. Seller is notified.
17. Buyer and seller communicate through Pricelo.
18. Completion status and review are recorded where possible.

## 18.2 Workflow Diagram

``` mermaid
flowchart TD
    A[Customer describes product] --> B[AI extracts requirements]
    B --> C{Enough information?}
    C -- No --> D[Ask clarification]
    D --> B
    C -- Yes --> E[Customer reviews and confirms]
    E --> F[Create purchase request]
    F --> G[Find eligible sellers within radius]
    G --> H[Send anonymous request to Seller App]
    H --> I[Sellers submit private quotations]
    I --> J[Validate quotations]
    J --> K[Rank eligible offers]
    K --> L[Show up to three best offers]
    L --> M{Customer selects offer?}
    M -- No --> N[Wait, expire or cancel]
    M -- Yes --> O[Revalidate and accept offer]
    O --> P[Create order and enable private communication]
    P --> Q[Complete and review]
```

# 19. Non-Functional Requirements

## 19.1 Performance

Initial targets to validate during pilot: - Common API requests should
generally respond within 500 ms at the 95th percentile, excluding
external AI/provider latency and long-running jobs. - Request
distribution should run asynchronously. - Seller request lists should be
paginated. - Images should be resized and served efficiently. - AI
responses should show progress and handle provider delays gracefully.

## 19.2 Availability and Resilience

-   Use health checks and monitoring.
-   Retry transient notification failures.
-   Make request dispatch and quotation submission idempotent.
-   Use background jobs for non-interactive processing.
-   Back up the database and test restoration.
-   Define operational recovery objectives before public launch.

## 19.3 Scalability

-   Begin with a modular backend.
-   Use queues for distribution, notifications and ranking jobs.
-   Index geospatial and frequently queried fields.
-   Keep AI calls separate from synchronous critical transaction paths.
-   Scale components independently when actual traffic requires it.

## 19.4 Accessibility and Compatibility

-   Responsive customer web/PWA.
-   Android-first seller app may be considered for the initial seller
    pilot, with iOS support based on seller demand.
-   Clear language and readable controls.
-   Graceful handling of poor connectivity.
-   Localization-ready architecture, including English and future Indian
    languages.

# 20. Edge Cases and Failure Handling

The system must handle:

1.  No eligible sellers within the radius.
2.  Eligible sellers exist but none respond.
3.  Only one or two quotations are received.
4.  A seller submits an incompatible model.
5.  A quotation is changed after submission.
6.  A seller withdraws a quotation.
7.  An offer expires before customer acceptance.
8.  Customer edits or cancels a request.
9.  Duplicate customer requests.
10. Seller is suspended while a request is active.
11. AI cannot confidently identify the requested product.
12. Customer changes a mandatory specification.
13. Notification provider is unavailable.
14. Customer or seller loses network connectivity.
15. Seller claims stock that is no longer available.
16. Two customers attempt to accept a limited offer where applicable.

Use explicit status transitions, transactional updates, idempotency and
clear user messages. Never show a failed or expired offer as currently
valid.

------------------------------------------------------------------------

# PART 5 --- BUSINESS AND OPERATIONS

# 21. Potential Revenue Models

Potential models to evaluate after validating marketplace liquidity:

-   Seller subscription.
-   Successful transaction fee.
-   Seller quotation credits.
-   Premium seller tools and analytics.

Recommended pilot approach: free or low-friction seller onboarding.
Avoid charging sellers before Pricelo can consistently deliver relevant
purchase requests. Any paid placement must be clearly disclosed and
separated from organic offer ranking.

# 22. Seller Operations

The operating team should define: - Seller verification policy. -
Product category onboarding. - Seller response expectations. - Rules
against fake or bait quotations. - Price-change and cancellation
policy. - Complaint and dispute process. - Review moderation. - Seller
suspension and appeal process.

# 23. Trust and Quality

-   Clearly label seller verification status.
-   Capture quotation terms and timestamps.
-   Ask customers to confirm whether an accepted offer resulted in a
    purchase.
-   Allow reporting of inaccurate quotations.
-   Monitor cancellation and complaint patterns.
-   Do not present seller ratings without adequate context.
-   Explain that quotations are seller-provided and may require final
    availability confirmation.

------------------------------------------------------------------------

# PART 6 --- IMPLEMENTATION ROADMAP

# 24. Development Phases

## Phase 1 --- MVP Foundation

-   Customer web/PWA.
-   Seller mobile app.
-   Admin web dashboard.
-   Authentication and profiles.
-   Seller verification.
-   Electronics categories and attributes.
-   AI conversational request creation.
-   Customer request confirmation.
-   10 km seller discovery.
-   Anonymous request distribution.
-   Seller quotation submission.
-   Quotation validation.
-   Best-three offer ranking.
-   Customer offer comparison and acceptance.
-   Basic in-app notifications.
-   Privacy and audit controls.

## Phase 2 --- Improve Matching and Engagement

-   Image-based product identification.
-   Improved model/variant catalogue.
-   AI-assisted alternative recommendations.
-   In-app messaging.
-   Seller inventory shortcuts.
-   Automated reminders.
-   Reviews and seller performance.
-   Better analytics and fraud detection.

## Phase 3 --- Transaction Capabilities

-   Masked calling.
-   Online payments, if business and legal model supports them.
-   Delivery integrations.
-   Order tracking.
-   Refund and dispute workflows where applicable.
-   Seller subscription and billing.

## Phase 4 --- Expansion

-   Cameras and gaming.
-   Home appliances.
-   More cities and languages.
-   Price history where reliable data is available.
-   Voice-based product requests.
-   Demand and seller analytics.

# 25. MVP Acceptance Criteria

  -----------------------------------------------------------------------
  ID                      Requirement             Acceptance condition
  ----------------------- ----------------------- -----------------------
  AC-01                   Customer authentication Customer can register
                                                  and securely log in

  AC-02                   AI conversation         AI can understand
                                                  supported electronics
                                                  requests

  AC-03                   Structured request      Extracted fields can be
                                                  reviewed and edited

  AC-04                   Image request           Customer can upload an
                                                  image and receive an
                                                  analysis with
                                                  uncertainty where
                                                  appropriate

  AC-05                   Seller onboarding       Seller can register and
                                                  complete required
                                                  verification

  AC-06                   Seller mobile app       Seller can receive and
                                                  view assigned requests

  AC-07                   Radius search           Eligible sellers within
                                                  configured 10 km radius
                                                  are identified

  AC-08                   Anonymous dispatch      Seller cannot access
                                                  customer contact
                                                  details or exact
                                                  address

  AC-09                   Quotation               Seller can submit a
                                                  valid quotation

  AC-10                   Quotation privacy       Seller cannot view
                                                  competing quotations

  AC-11                   Validation              Incompatible, expired
                                                  or invalid offers are
                                                  excluded or flagged

  AC-12                   Ranking                 Eligible offers are
                                                  ranked using approved
                                                  factors

  AC-13                   Best-three results      Customer sees up to
                                                  three eligible offers,
                                                  or fewer if fewer
                                                  qualify

  AC-14                   Acceptance              Customer can accept a
                                                  still-valid offer

  AC-15                   Private communication   Contact details are not
                                                  automatically exposed

  AC-16                   Admin                   Admin can manage
                                                  sellers, requests and
                                                  configuration

  AC-17                   Audit                   Sensitive actions are
                                                  recorded

  AC-18                   Failure handling        No-seller, no-response
                                                  and expiry states are
                                                  handled clearly
  -----------------------------------------------------------------------

# 26. Open Product Decisions

The following decisions should be finalized before or during detailed
design:

  -----------------------------------------------------------------------
  Topic                   Proposed default        Status
  ----------------------- ----------------------- -----------------------
  Pilot city              One city, selected      To confirm
                          based on seller         
                          acquisition             

  Customer app            Responsive web/PWA for  Recommended, not
                          MVP                     confirmed

  Seller app              Pricelo Seller mobile   Confirmed
                          app                     

  Initial categories      Mobiles, computers,     Recommended
                          TVs/audio               

  Search radius           10 km                   Confirmed initial
                                                  default

  Request response window Configurable; pilot     To define
                          value to be tested      

  Customer budget         Share only with         Recommended
  visibility              customer consent        

  Seller identity on      Show approved shop      To confirm
  offer                   identity and trust      
                          details                 

  Payment                 Offline/direct seller   Recommended
                          payment initially       

  Monetization            Defer until marketplace Recommended
                          validation              

  Masked calling          Later phase             Recommended

  Product catalogue       Curated catalogue plus  To design
  source                  AI extraction           

  Languages               English initially;      Recommended
                          localization-ready      
  -----------------------------------------------------------------------

## 26.1 Scope Conflicts to Resolve

| Conflict | Proposed resolution | Status |
|---|---|---|
| Image requests are in AC-04 but in Phase 2 (24) | Move to Phase 2 and drop AC-04 from MVP | To confirm |
| Messaging is used in 10.3 and 18 but is in Phase 2 | Include basic text messaging in MVP | To confirm |
| Ratings are weighted 20% but reviews are in Phase 2 | Include a simple star rating in MVP | To confirm |
| 8.5 needs reminders but automated reminders are in Phase 2 | Include one deadline reminder in MVP | To confirm |
| Categories are confirmed in 1.1 but "Recommended" in 26 | Treat as confirmed | To confirm |

------------------------------------------------------------------------

# PART 7 --- FINAL PRODUCT DEFINITION

# 27. Pricelo.in Product Definition

Pricelo.in is an AI-powered local reverse-commerce marketplace focused
initially on electronics.

Customers describe what they want to purchase through a conversational
AI assistant or by uploading a reference image. Pricelo understands the
requirement, creates a structured purchase request and identifies
relevant registered sellers within the configured geographical radius.

The request is distributed anonymously through the Pricelo Seller mobile
app. Sellers compete by submitting private quotations. Pricelo validates
and ranks the offers based on product match, price competitiveness,
seller rating/reliability and availability. The customer receives up to
three best overall offers and can select one.

Buyer and seller contact details remain private by default, and
communication is mediated through Pricelo.

## Product Differentiator

Traditional e-commerce asks customers to search through products and
sellers.

Pricelo allows customers to describe what they need once and lets
relevant nearby sellers compete for the purchase.

## Product Philosophy

**One request. Multiple sellers. Three best offers.**

**Pricelo --- Tell us what you want. Let shops compete.**

------------------------------------------------------------------------

# Appendix A --- Key Engineering Principles

1.  AI assists with understanding and matching; deterministic backend
    logic enforces permissions, eligibility, quotation validity and
    privacy.
2.  Never rely on UI hiding to protect personal information. Enforce
    privacy at API and data-access layers.
3.  Do not expose phone numbers or exact customer location through APIs,
    logs, push notifications or analytics.
4.  Keep seller quotations private from competing sellers.
5.  Distinguish exact matches from alternatives.
6.  Never rank an incompatible or materially different product as an
    exact match merely because it is cheaper.
7.  Record ranking score components and algorithm version.
8.  Make request dispatch, quotation submission and offer acceptance
    safe against duplicate operations.
9.  Keep categories and attributes configurable.
10. Design for expansion, but validate marketplace liquidity in the
    initial electronics pilot before broadening scope.

# Appendix B --- Glossary

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  Reverse marketplace                 A marketplace where buyers submit
                                      requirements and sellers respond
                                      with offers

  Purchase request                    Customer's structured request to
                                      buy a product

  Request ID                          Public reference for a purchase
                                      request

  Seller target                       A seller selected to receive a
                                      request

  Quotation                           A seller's offer against a purchase
                                      request

  Exact match                         Offer satisfies the customer's
                                      mandatory product requirements

  Alternative                         A different product that may meet
                                      the customer's broader needs

  Best-three offers                   Up to three highest-ranked eligible
                                      quotations

  PWA                                 Progressive Web App

  Masked calling                      Calling through a service that does
                                      not reveal the parties' actual
                                      phone numbers
  -----------------------------------------------------------------------

------------------------------------------------------------------------

**Document end --- Pricelo.in PRD & SDD, Version 1.2**
