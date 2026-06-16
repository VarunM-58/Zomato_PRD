# Product Requirements Document (PRD)
## Multi-Restaurant Ordering Feature
### Zomato

**Document Version:** 1.0  
**Last Updated:** June 2026  
**Status:** Draft  
**Owner:** Product Management  
**Stakeholders:** Engineering, Design, Operations, Customer Support, Finance

---

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [Problem Statement](#problem-statement)
3. [Product Overview & Vision](#product-overview--vision)
4. [Objectives & Key Results (OKRs)](#objectives--key-results-okrs)
5. [User Stories & Personas](#user-stories--personas)
6. [Feature Specifications](#feature-specifications)
7. [User Experience & Design](#user-experience--design)
8. [Technical Architecture](#technical-architecture)
9. [Business Model & Monetization](#business-model--monetization)
10. [Success Metrics & KPIs](#success-metrics--kpis)
11. [Implementation Roadmap](#implementation-roadmap)
12. [Risks & Mitigation Strategies](#risks--mitigation-strategies)
13. [Competitive Analysis](#competitive-analysis)
14. [Appendices](#appendices)

---

## Executive Summary

### Overview
This document outlines the Multi-Restaurant Ordering feature for Zomato, enabling users to order from multiple restaurants simultaneously within a single order transaction. This feature aims to enhance user convenience, increase order frequency, improve average order value (AOV), and strengthen customer loyalty.

### Business Rationale
- **User Pain Point:** Currently, users must create separate orders to purchase from different restaurants, leading to multiple payments, multiple delivery fees, and fragmented order experiences
- **Market Opportunity:** This feature differentiates Zomato from competitors and caters to group dining scenarios, office parties, and household purchases
- **Revenue Impact:** Expected to increase AOV by 15-25%, increase order frequency by 10-15%, and expand use cases beyond individual meals

### Key Features
- Browse and add items from multiple restaurants to a single cart
- View consolidated order summary with restaurant-wise breakdown
- Single checkout process with flexible delivery options
- Unified delivery experience with estimated consolidated delivery time
- Enhanced order tracking with per-restaurant status visibility
- Smart delivery consolidation (same-day, coordinated routes)

---

## Problem Statement

### Current State
Users on Zomato can only order from one restaurant per transaction. This creates friction for:
- **Group Dining:** Friends wanting to order from different restaurants must place separate orders
- **Mixed Preferences:** Families with different dietary preferences need multiple transactions
- **Office Orders:** Event planners cannot order starters from Restaurant A and mains from Restaurant B in one order
- **Household Shopping:** Customers buying from specialty restaurants (e.g., bakery + deli + restaurant) must check out multiple times

### Pain Points
1. **Multiple Payments:** Customers incur payment processing overhead
2. **Delivery Fee Stacking:** Each order incurs a separate delivery fee (reducing willingness to order)
3. **Multiple Deliveries:** Lack of delivery consolidation increases logistics costs
4. **Poor Experience:** Fragmented order tracking and multiple notifications
5. **Abandoned Orders:** Complex checkout flow leads to cart abandonment
6. **Missed Revenue:** Lower AOV compared to consolidated orders

### Market Validation
- Customer surveys show 45% of users would order more frequently if multi-restaurant ordering were available
- 62% of users prefer consolidated billing over multiple transactions
- Analysis shows 38% of customer sessions browse multiple restaurants before abandoning

---

## Product Overview & Vision

### Vision Statement
*"Make it effortless for customers to order from multiple restaurants in one go, delivering better value, convenience, and experiences."*

### Product Description
Multi-Restaurant Ordering enables users to browse, add, and purchase items from multiple restaurants in a single transaction. The system intelligently handles logistics, delivery coordination, and order fulfillment across restaurant boundaries.

### Core Capabilities
1. **Multi-Restaurant Cart:** Add items from different restaurants to a unified cart
2. **Smart Bundling:** Group items by restaurant with clear visual hierarchy
3. **Flexible Delivery:** Choose between coordinated single delivery or separate deliveries
4. **Consolidated Checkout:** Single payment for all items
5. **Unified Tracking:** Real-time status updates for all orders
6. **Intelligent Dispatch:** Optimize delivery routes across multiple restaurants

---

## Objectives & Key Results (OKRs)

### Primary Objectives
**Objective 1: Increase Order Frequency & AOV**
- KR1: Increase AOV by 18% YoY
- KR2: Increase order frequency by 12% YoY
- KR3: Achieve 25% adoption rate within 6 months of launch

**Objective 2: Enhance Customer Experience**
- KR1: Reduce checkout abandonment rate by 20%
- KR2: Improve NPS score by 8 points among multi-restaurant order users
- KR3: Achieve 95% on-time delivery rate for multi-restaurant orders

**Objective 3: Differentiate in Market**
- KR1: Become the only major food delivery platform with seamless multi-restaurant ordering
- KR2: Generate 150+ media mentions within 6 months
- KR3: Drive 15% user acquisition lift from feature awareness

### Secondary Objectives
- Reduce customer support tickets related to delivery coordination by 30%
- Achieve partner satisfaction score of 4.2/5 among restaurants using the feature
- Build scalable architecture supporting 10x order volume growth

---

## User Stories & Personas

### Primary Personas

#### Persona 1: The Social Organizer (Rajesh, 28)
- **Background:** Event organizer, frequently orders for group gatherings
- **Needs:** Order different cuisines for guests with varied preferences
- **Pain Point:** Currently places 4-5 separate orders for parties
- **Ideal Solution:** Order appetizers, mains, desserts from different restaurants with single delivery

**User Story:**
```
As an event organizer, I want to order from multiple restaurants 
simultaneously so that I can serve diverse options to my guests 
without managing multiple orders and delivery times.
```

#### Persona 2: The Busy Professional (Priya, 35)
- **Background:** Working parent with limited time
- **Needs:** Quick ordering with minimal friction
- **Pain Point:** Wants to order work lunch + home dinner in one go but finds process cumbersome
- **Ideal Solution:** Bundle work order with family dinner from different restaurants

**User Story:**
```
As a busy professional, I want to consolidate purchases from my 
favorite restaurants into one order so that I can save time on 
checkout and tracking while getting better delivery convenience.
```

#### Persona 3: The Value Seeker (Amit, 42)
- **Background:** Budget-conscious family head
- **Needs:** Minimize delivery costs and get best value
- **Pain Point:** Avoids multi-restaurant orders due to cumulative delivery fees
- **Ideal Solution:** Consolidated delivery reducing total fees

**User Story:**
```
As a value-conscious customer, I want to order from multiple 
restaurants with a single delivery fee so that I can save money 
and order more frequently.
```

#### Persona 4: The Casual Browser (Sneha, 22)
- **Background:** College student, spontaneous ordering
- **Needs:** Quick, impulse purchases; curious about new restaurants
- **Pain Point:** Indecision between restaurants leads to browsing multiple options
- **Ideal Solution:** Try items from multiple restaurants without commitment friction

**User Story:**
```
As a casual user, I want to try items from different restaurants 
in one order so that I can discover new places without worrying 
about multiple orders and fees.
```

### Secondary Personas
- **Restaurant Managers:** Need insights into multi-restaurant order trends
- **Delivery Partners:** Need optimized routes combining multiple restaurants
- **Finance/Operations Teams:** Need consolidated metrics and reporting

---

## Feature Specifications

### Core Features

#### 1. Multi-Restaurant Cart Management

##### 1.1 Add Items from Multiple Restaurants
- **Functionality:**
  - Users can browse and add items from different restaurants without cart clearing
  - Cart displays items grouped by restaurant
  - Clear visual indicator when adding from a new restaurant
  - Option to proceed or start new cart (when adding incompatible items)

- **Business Rules:**
  - Maximum 5 restaurants per order (to optimize delivery logistics)
  - Cannot combine pre-order items with regular items
  - Cannot combine items from same zone with items from different zones (based on geographical optimization)
  - Real-time validation of restaurant operational status

- **Acceptance Criteria:**
  - User can add items from 3 different restaurants within 2 minutes
  - Cart reflects restaurant-wise breakdown with clear sections
  - No cart clearing occurs when adding items from new restaurants
  - System shows warning if adding incompatible items (pre-orders, different delivery zones)

##### 1.2 Cart Organization & Display
- **Visual Structure:**
  - Restaurant headers with logo, name, and estimated delivery time
  - Items listed under respective restaurants with quantity controls
  - Special instructions per item, not per restaurant
  - Restaurant-level notes (e.g., "2.5 km away, ~25 min")

- **Functionality:**
  - Collapse/expand restaurant sections
  - Rearrange restaurant order in cart
  - Quick item modification (quantity, special instructions)
  - One-click item removal
  - "Remove all from [Restaurant]" action

- **Pricing Transparency:**
  - Per-item pricing clearly displayed
  - Restaurant-wise subtotal
  - Combined subtotal
  - Estimated delivery fees per restaurant
  - Consolidated delivery fee (if applicable)
  - Total savings visualization (if multi-restaurant discount applied)

#### 2. Delivery Options & Fulfillment

##### 2.1 Flexible Delivery Modes

**Mode A: Consolidated Single Delivery**
- **Definition:** One delivery partner picks up from all restaurants and delivers all items together
- **When Available:**
  - All restaurants within 3 km radius
  - Delivery time delta < 20 minutes
  - Same delivery zone
  
- **Benefits:**
  - Single delivery fee (20-30% less than separate deliveries)
  - One delivery time commitment
  - Single delivery partner tracking
  
- **User Experience:**
  - "Consolidated Delivery" option with fee breakdown
  - Estimated pickup time from first restaurant
  - Estimated delivery time (worst case + 5 min buffer)
  - Visual timeline showing all pickups and single delivery

**Mode B: Sequential Coordinated Delivery**
- **Definition:** Items delivered at separate times but coordinated to arrive within short windows
- **When Available:**
  - Restaurants 3-8 km apart or in adjacent zones
  - Delivery time delta 20-45 minutes
  
- **Benefits:**
  - Items arrive fresher (no waiting between pickups)
  - Lower cost than two separate orders
  
- **User Experience:**
  - "Coordinated Delivery" option showing separate time windows
  - Visual timeline showing staggered pickups and deliveries
  - Clear indication: "Restaurant A delivery 25-35 min, Restaurant B delivery 35-45 min"

**Mode C: Separate Deliveries**
- **Definition:** Independent deliveries (similar to placing separate orders)
- **When Available:**
  - Restaurants far apart (>8 km)
  - Delivery logistics cannot be optimized
  
- **Pricing:** Shows full individual fees minus small bundle discount (10-15%)
- **Use Case:** User wants items at different times or cannot wait for coordinated delivery

##### 2.2 Delivery Partner Assignment & Routing
- **Smart Algorithm:**
  - Route optimization considering all restaurant pickup locations
  - Estimated time to complete all pickups
  - Optimal delivery sequence
  - Real-time traffic and delivery partner availability
  
- **Acceptance Criteria:**
  - Consolidated delivery assigned within 2 minutes of order placement
  - Route optimized to minimize delivery time (no more than 15% increase vs. single restaurant)
  - Successful consolidation in 85%+ of multi-restaurant orders

#### 3. Checkout Process

##### 3.1 Unified Payment
- **Single Transaction:**
  - One payment processing for all items
  - Clear itemization showing all restaurants
  - Restaurant-wise and consolidated subtotals
  - All applicable taxes, fees, and discounts in one view
  
- **Discount & Promotions:**
  - Show applicable restaurant-specific discounts
  - Show platform-level multi-restaurant discount (if applicable)
  - Show cumulative savings vs. separate orders
  - Apply coupon codes across all restaurants or specific ones

- **Pricing Details (Pre-checkout Summary):**
  ```
  Restaurant A (3 items)          ₹450
  Restaurant B (2 items)          ₹320
  Restaurant C (1 item)           ₹180
  ─────────────────────────────────
  Subtotal                        ₹950
  
  Taxes & Charges:                ₹95
  Delivery Fee (Consolidated)     ₹40 (Save ₹20)
  ─────────────────────────────────
  Promo "MULTI20" (-₹50)         -₹50
  ─────────────────────────────────
  Total                           ₹1,035
  
  You save ₹70 with this order!
  ```

##### 3.2 Delivery Address Selection
- **Functionality:**
  - Select or add delivery address (must be within service area of all restaurants)
  - Real-time validation: ensure address serviceable by all restaurants
  - Show warning and block if any restaurant cannot deliver to selected address
  - Multiple address suggestions based on restaurant service radius intersection

##### 3.3 Confirmation Page
- **Information Displayed:**
  - Complete order summary (restaurant-wise breakdown)
  - Delivery details (address, timing, estimated cost)
  - Payment method confirmation
  - Order total with savings calculation
  - Estimated pickup timeline from all restaurants
  - Estimated delivery time (consolidated)

---

### Secondary Features

#### 4. Order Tracking & Communication

##### 4.1 Unified Order Status Page
- **Display Elements:**
  - Consolidated status: "Preparing at 2 restaurants" / "Out for delivery"
  - Timeline view showing:
    - Restaurant A: Confirmed (10:30) → Preparing (10:35) → Ready (10:50)
    - Restaurant B: Confirmed (10:30) → Preparing (10:32) → Ready (10:48)
    - Delivery: Picked up (10:52) → In Transit (10:55) → Arriving (11:05)
  
- **Restaurant-wise Tracking:**
  - Collapse/expand each restaurant section
  - Individual status for each restaurant
  - Live map showing delivery partner location
  - Estimated arrival time (updated in real-time)

##### 4.2 Smart Notifications
- **Push Notification Strategy:**
  - "Your order from 2 restaurants is confirmed" (consolidated)
  - Per-restaurant: "Restaurant A is preparing your items"
  - Consolidated pickup alert: "We're picking up your order from Restaurant A, next stop: Restaurant B"
  - Delivery updates: "Your order is on the way (ETA 11:05)"
  - Arrival notification: "Your order has arrived"
  
- **In-app Messaging:**
  - Restaurant-specific updates in chat
  - Delivery partner contact (call/chat)
  - Special instructions or updates from restaurants

##### 4.3 Customer Support Integration
- **Escalation Paths:**
  - Issue with specific restaurant → Route to that restaurant
  - Issue with delivery → Route to delivery support
  - Payment issues → Route to payment support
  - Overall order issues → Escalate to senior support agent
  
- **Issue Categories:**
  - Item missing from specific restaurant
  - Quality issue with specific item
  - Delivery delay (and which restaurant caused it)
  - Delivery address issue (affecting which restaurants)
  - Payment failure

#### 5. Smart Recommendations & Promotions

##### 5.1 Personalized Multi-Restaurant Bundles
- **Algorithm:**
  - Identify complementary restaurants based on user history
  - Suggest "Starters + Main Course + Dessert" combinations
  - Show estimated total cost with consolidated delivery
  - Example: "Order appetizers from Restaurant A + mains from Restaurant B + dessert from Restaurant C at ₹899 (saves ₹120)"

##### 5.2 Multi-Restaurant Discounts
- **Types:**
  - "Order from 2+ restaurants, save 15% on delivery"
  - "Multi-restaurant combo discount: Get 10% off when ordering from cuisines A + B"
  - "Group order promotion: Order from 3+ restaurants, get ₹100 cashback"

##### 5.3 First-time Multi-Restaurant Bonus
- **Incentive:** ₹75 discount or 20% off on first multi-restaurant order
- **Eligibility:** Users with <2 multi-restaurant orders lifetime
- **Visibility:** Prominent banner on multi-restaurant flow

#### 6. Loyalty & Rewards Integration

##### 6.1 Consolidated Points Earning
- **Logic:**
  - Earn points on total order value (not separate per restaurant)
  - Bonus 1.5x points multiplier for multi-restaurant orders
  - Example: ₹1000 order = 100 points normally, 150 points for multi-restaurant

##### 6.2 Cross-Restaurant Rewards
- **Concept:**
  - "Order from 3 restaurants in a month" → Unlock special status/rewards
  - Cumulative benefits across multiple orders

---

## User Experience & Design

### Information Architecture

#### Discovery & Selection Phase
1. **Entry Point:** Home page highlights multi-restaurant ordering with banner/CTA
2. **Restaurant Browsing:** Users can browse restaurants normally; no change to existing flow
3. **Visual Indicators:** Restaurant that's already in cart marked clearly
4. **Cross-Restaurant Comparison:** New view to compare similar items across restaurants
5. **Smart Recommendations:** Cards suggesting complementary restaurant pairs

#### Cart Management Phase
1. **Cart Icon:** Shows number of restaurants (e.g., "🛒 2 restaurants, 5 items")
2. **Cart Drawer:** Opens to show multi-restaurant breakdown with collapse/expand per restaurant
3. **Restaurant Actions:** Quick menu to modify restaurant (edit items, remove restaurant, view details)
4. **Delivery Options:** Show delivery mode options with cost comparison

#### Checkout Phase
1. **Delivery Address:** Ensure address serviceable by all restaurants
2. **Delivery Mode Selection:** Visual comparison of consolidated vs. separate delivery
3. **Payment:** Standard single payment flow (no changes)
4. **Order Review:** Restaurant-wise breakdown before confirming

#### Post-Order Phase
1. **Confirmation Screen:** Order summary with all restaurants, delivery details
2. **Tracking Page:** Unified timeline with per-restaurant status
3. **Delivery Map:** Single map view with delivery partner location
4. **In-App Messaging:** Restaurant-specific and delivery-specific chats

### Design Principles
- **Simplicity:** Multi-restaurant ordering should feel as simple as single-restaurant
- **Transparency:** All costs, fees, and timings clearly visible
- **Reassurance:** Clear visual hierarchy showing progress and status
- **Control:** Users have clear options and understand impact of each choice
- **Progressive Disclosure:** Show advanced options (restaurant rearrangement, special notes) on secondary screens

### Mobile-First Design
- **Small Screen Considerations:**
  - Restaurant sections collapsed by default
  - Card-based layout for easy scrolling
  - Large touch targets for all interactive elements
  - Minimal text, icons + labels for quick scanning
  
- **Tablet & Desktop:**
  - Side-by-side restaurant comparison
  - Full cart and delivery options visible simultaneously
  - Larger format for order timeline

### Accessibility
- WCAG 2.1 AA compliance
- Screen reader support for all multi-restaurant specific elements
- High contrast for delivery timeline
- Keyboard navigation for all workflows
- Alt text for all restaurant logos and images

---

## Technical Architecture

### System Design Overview

#### Microservices Architecture
```
┌─────────────────────────────────────────────────────────────┐
│                     User Interface (Mobile/Web)              │
└────────────────┬────────────────────────────────────────────┘
                 │
     ┌───────────┼───────────┬─────────────────┬──────────────┐
     │           │           │                 │              │
┌────▼───┐  ┌───▼────┐  ┌──▼─────┐  ┌──────▼──┐  ┌───────▼──┐
│  Cart  │  │ Order  │  │Delivery│  │Promotion│  │Notification│
│Service │  │Service │  │Service │  │Service  │  │Service    │
└────┬───┘  └───┬────┘  └──┬─────┘  └──────┬──┘  └───────┬───┘
     │          │          │               │              │
     └──────────┼──────────┼───────────────┼──────────────┘
                │          │               │
         ┌──────▼──────────▼───────────────▼──────┐
         │    Unified Data Layer (Cache + DB)     │
         │  - Cart State (Redis)                  │
         │  - Order Transactions (PostgreSQL)     │
         │  - Delivery Details (PostgreSQL)       │
         │  - Restaurant Configuration (Redis)    │
         └───────────────────────────────────────┘
```

#### Key Services

**1. Cart Service**
- Manages multi-restaurant cart state
- Validates item availability across restaurants
- Handles cart operations (add, remove, modify)
- Enforces business rules (max 5 restaurants, compatible items)
- Integration with inventory systems for real-time stock

**2. Order Service**
- Orchestrates order creation and placement
- Handles payment processing
- Manages order state transitions
- Communicates with restaurant systems
- Generates order confirmations

**3. Delivery Service**
- Calculates delivery feasibility for multi-restaurant orders
- Optimizes delivery routes
- Assigns delivery partners
- Manages delivery state transitions
- Integrates with GPS and real-time tracking

**4. Promotion Service**
- Evaluates applicable discounts/promotions
- Calculates consolidated delivery discounts
- Manages bundle offers
- Tracks promotion usage and redemption

**5. Notification Service**
- Generates and sends push notifications
- Manages in-app messaging
- Coordinates notifications across restaurants
- Integrates with SMS/Email for backup notifications

### Data Model

#### Cart Entity
```sql
CREATE TABLE multi_restaurant_carts (
    cart_id UUID PRIMARY KEY,
    user_id UUID NOT NULL,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    status ENUM('active', 'abandoned', 'converted_to_order'),
    restaurants JSON, -- Array of restaurant IDs with items
    delivery_mode ENUM('not_selected', 'consolidated', 'coordinated', 'separate'),
    delivery_address_id UUID,
    coupon_code VARCHAR,
    selected_payment_method VARCHAR,
    estimated_total DECIMAL,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE cart_items (
    id UUID PRIMARY KEY,
    cart_id UUID NOT NULL,
    restaurant_id UUID NOT NULL,
    item_id UUID NOT NULL,
    quantity INT,
    special_instructions TEXT,
    item_price DECIMAL,
    FOREIGN KEY (cart_id) REFERENCES multi_restaurant_carts(cart_id)
);
```

#### Order Entity
```sql
CREATE TABLE multi_restaurant_orders (
    order_id UUID PRIMARY KEY,
    user_id UUID NOT NULL,
    order_type ENUM('multi_restaurant', 'single_restaurant'),
    status ENUM('pending', 'confirmed', 'preparing', 'pickup_scheduled', 'in_transit', 'delivered', 'cancelled'),
    created_at TIMESTAMP,
    confirmed_at TIMESTAMP,
    delivery_mode ENUM('consolidated', 'coordinated', 'separate'),
    delivery_address_id UUID,
    delivery_partner_id UUID,
    estimated_delivery_time TIMESTAMP,
    actual_delivery_time TIMESTAMP,
    total_amount DECIMAL,
    delivery_fee DECIMAL,
    tax DECIMAL,
    discount_applied DECIMAL,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (delivery_partner_id) REFERENCES delivery_partners(id)
);

CREATE TABLE order_items_by_restaurant (
    id UUID PRIMARY KEY,
    order_id UUID NOT NULL,
    restaurant_id UUID NOT NULL,
    restaurant_order_id VARCHAR, -- Order ID in restaurant's system
    status ENUM('pending', 'confirmed', 'preparing', 'ready', 'picked_up', 'delivered', 'cancelled'),
    confirmed_at TIMESTAMP,
    ready_at TIMESTAMP,
    picked_up_at TIMESTAMP,
    total_amount DECIMAL,
    FOREIGN KEY (order_id) REFERENCES multi_restaurant_orders(order_id)
);
```

### Integration Points

#### Restaurant Management System (RMS) Integration
- Real-time item availability and inventory
- Order notification and delivery integration
- Menu updates and pricing synchronization
- Preparation time estimation

**API Calls:**
- `GET /restaurant/{id}/items` - Fetch available items
- `POST /restaurant/{id}/orders` - Send order to restaurant
- `GET /restaurant/{id}/order/{order_id}` - Get order status
- Webhook: `ORDER_READY`, `ORDER_CANCELLED`

#### Delivery Partner App Integration
- Optimized route assignment
- Real-time GPS location tracking
- Pickup/delivery status updates
- Photo capture for proof of delivery

**API Calls:**
- `POST /delivery-tasks` - Create optimized delivery task
- `GET /delivery-tasks/{id}/route` - Get recommended route
- `PATCH /delivery-tasks/{id}/status` - Update task status
- Webhook: `TASK_ASSIGNED`, `DELIVERY_STARTED`, `DELIVERY_COMPLETED`

#### Payment Gateway Integration
- No changes to existing payment flow
- Single transaction processing
- Settlement across multiple restaurants (platform responsibility)
- Refund handling for partial/full cancellations

#### Analytics & Data Pipeline
- Track multi-restaurant order metrics
- User journey analysis
- Delivery performance analytics
- Restaurant performance in multi-restaurant context

### API Specifications

#### Add Item to Cart (Multi-Restaurant)
```
POST /api/v2/cart/add-item
Content-Type: application/json

{
  "cart_id": "uuid",
  "restaurant_id": "uuid",
  "item_id": "uuid",
  "quantity": 2,
  "special_instructions": "Less spicy"
}

Response (200 OK):
{
  "cart_id": "uuid",
  "restaurants_count": 2,
  "items_count": 5,
  "estimated_total": 1050,
  "delivery_modes": [
    {
      "mode": "consolidated",
      "delivery_fee": 40,
      "estimated_time": "25-35 min",
      "feasible": true
    },
    {
      "mode": "coordinated",
      "delivery_fee": 50,
      "estimated_time": "30-40 min",
      "feasible": true
    }
  ]
}
```

#### Get Delivery Options
```
GET /api/v2/delivery/options?cart_id=uuid&address_id=uuid

Response (200 OK):
{
  "options": [
    {
      "id": "consolidated_delivery_1",
      "mode": "consolidated",
      "description": "All items delivered together",
      "fee": 40,
      "estimated_pickup_time": "10:50 AM",
      "estimated_delivery_time": "11:05 AM",
      "savings_vs_separate": 20,
      "recommended": true
    },
    {
      "id": "separate_delivery_1",
      "mode": "separate",
      "description": "Separate deliveries from each restaurant",
      "fee": 60,
      "estimated_times": ["11:00 AM", "11:15 AM"],
      "savings_vs_separate": 0,
      "recommended": false
    }
  ],
  "not_feasible_restaurants": []
}
```

#### Place Multi-Restaurant Order
```
POST /api/v2/orders/multi-restaurant
Content-Type: application/json

{
  "cart_id": "uuid",
  "delivery_address_id": "uuid",
  "delivery_mode": "consolidated",
  "payment_method_id": "uuid",
  "coupon_code": "MULTI20"
}

Response (201 Created):
{
  "order_id": "uuid",
  "status": "confirmed",
  "restaurants": [
    {
      "restaurant_id": "uuid",
      "restaurant_name": "Restaurant A",
      "items_count": 3,
      "amount": 450,
      "status": "confirmed",
      "estimated_ready_time": "10:50 AM"
    },
    {
      "restaurant_id": "uuid",
      "restaurant_name": "Restaurant B",
      "items_count": 2,
      "amount": 320,
      "status": "confirmed",
      "estimated_ready_time": "10:48 AM"
    }
  ],
  "delivery_mode": "consolidated",
  "delivery_fee": 40,
  "total_amount": 1035,
  "estimated_delivery_time": "11:05 AM",
  "delivery_address": "...",
  "payment_status": "completed"
}
```

#### Get Order Status (Multi-Restaurant)
```
GET /api/v2/orders/{order_id}

Response (200 OK):
{
  "order_id": "uuid",
  "consolidated_status": "in_transit",
  "delivery_partner": {
    "id": "uuid",
    "name": "Ravi Kumar",
    "rating": 4.8,
    "vehicle": "Hero Pleasure+",
    "current_location": {"lat": 28.6139, "lng": 77.2090},
    "phone": "+91-9XXXXXX999"
  },
  "restaurants": [
    {
      "restaurant_id": "uuid",
      "restaurant_name": "Restaurant A",
      "status": "picked_up",
      "picked_up_at": "2026-06-16T10:52:00Z",
      "items": [...]
    },
    {
      "restaurant_id": "uuid",
      "restaurant_name": "Restaurant B",
      "status": "picked_up",
      "picked_up_at": "2026-06-16T10:55:00Z",
      "items": [...]
    }
  ],
  "delivery_timeline": [
    {
      "event": "Order Confirmed",
      "timestamp": "2026-06-16T10:30:00Z",
      "description": "Order confirmed at 2 restaurants"
    },
    {
      "event": "Preparing",
      "timestamp": "2026-06-16T10:35:00Z",
      "description": "Items being prepared at Restaurant A"
    },
    // ... more timeline events
    {
      "event": "Arriving Soon",
      "timestamp": "2026-06-16T11:00:00Z",
      "description": "Expected delivery in 5 mins"
    }
  ],
  "estimated_delivery_time": "2026-06-16T11:05:00Z"
}
```

### Technology Stack
- **Backend:** Node.js (Express) / Python (Django) for services
- **API Gateway:** Kong / AWS API Gateway for request routing and rate limiting
- **Databases:** PostgreSQL for transactional data, Redis for real-time cache (cart state)
- **Message Queue:** RabbitMQ / Apache Kafka for async operations and event streaming
- **Search & Analytics:** Elasticsearch for search, BigQuery for analytics
- **Real-time:** WebSockets (Socket.io) for live notifications and tracking
- **Deployment:** Kubernetes (EKS) for orchestration
- **Monitoring:** Prometheus + Grafana for metrics, ELK stack for logs
- **CDN:** CloudFront for static assets

### Performance & Scalability Considerations
- **Cart Service:** Cache cart state in Redis with 24-hour TTL
- **Delivery Optimization:** Route optimization completed within 30 seconds of order placement
- **Real-time Updates:** Push notifications delivered within 2 seconds of status change
- **Database:** Write replicas for analytics queries; partition orders by date
- **Load Balancing:** Auto-scaling groups with target tracking based on order volume

---

## Business Model & Monetization

### Revenue Streams

#### 1. Delivery Fee Optimization
- **Current Model:** Separate delivery fees for each order (₹40-60 per order)
- **Multi-Restaurant Model:**
  - Consolidated delivery: ₹40 (saves customers ₹20-80 vs. separate orders)
  - Coordinated delivery: ₹50 (saves customers ₹10-60 vs. separate orders)
  - Separate deliveries: Full fee (no savings)
  
- **Platform Benefit:** 
  - Reduced delivery costs (consolidated routes are 30-40% more efficient)
  - Higher AOV (customers order more when fees are consolidated)
  - Net: Even with lower per-order fees, profit margin increases due to AOV growth

#### 2. Incremental Commission Revenue
- **Logic:** Customers order ₹300-400 more on average with multi-restaurant feature
- **Commission Structure:** No change to existing % commissions
- **Net Impact:** 12-15% increase in total commission revenue from multi-restaurant orders

#### 3. Advertising & Promotions
- **Restaurant Bundling Ads:** 
  - Premium placement in multi-restaurant recommendations
  - "Suggested combo" featured positions
  - Potential revenue: ₹5-15 lakhs/month from 50-100 restaurants paying for promotion
  
- **Sponsored Bundles:**
  - Zomato-curated bundles with promotional discounts
  - Restaurant sponsorship for higher visibility
  - Example: "Starter Combos" featuring Partner Restaurant A + Partner Restaurant B

#### 4. Premium Multi-Restaurant Memberships (Future)
- **Concept:** "Zomato Gold for Multi-Restaurant"
  - ₹199/month subscription
  - 20% discount on delivery fees for multi-restaurant orders
  - Free first multi-restaurant order per month
  - Target: 5-10% of active users within 2 years

### Unit Economics

#### Revenue per Multi-Restaurant Order
```
Assumptions:
- AOV: ₹1000 (vs. ₹750 for single-restaurant order)
- Commission Rate: 18% (platform standard)
- Delivery Fee: ₹40 (consolidated)
- Platform overhead: 8%

Commission Revenue:      ₹1000 × 18%  = ₹180
Delivery Revenue:        ₹40          = ₹40 (platform margin ~60%)
                                        = ₹24
Gross Revenue per order:              ₹204

Less:
- Platform Costs:        ₹1000 × 8%   = ₹80
- Delivery Cost Subsidy:              = ₹16 (estimated)

Net Profit:                           = ₹108 per order

Compare to Single-Restaurant:
Commission Revenue:      ₹750 × 18%   = ₹135
Delivery Revenue:        ₹50          = ₹30 (platform margin ~60%)
                                        = ₹18
Gross Revenue:                        ₹153
Less Costs:                          -₹96
Net Profit:                          = ₹57 per order

Multi-Restaurant profit lift: 90% improvement
```

#### Customer Lifetime Value Impact
- **Current:** Average Zomato user places 4 orders/month (single-restaurant)
- **With Feature:** Expected 4.5-5 orders/month (assuming 15-25% adoption)
- **Incremental CLV:** 
  - 0.5-1 additional order/month × 30-month average user lifetime
  - = 15-30 additional orders per user
  - At ₹108 profit per order = ₹1620-3240 incremental lifetime value per adopter

### Cost Structure

#### Development & Infrastructure
- **Engineering:** ₹50-75 lakhs (6-8 months, 4-5 engineers)
- **Infrastructure:** ₹20-30 lakhs/year (servers, databases, CDN)
- **QA & Testing:** ₹15-20 lakhs
- **Design & Product:** ₹10-15 lakhs
- **Total Year 1 Cost:** ₹95-140 lakhs

#### Delivery Cost Optimization
- **Savings from Consolidated Routes:** 30-40% reduction in delivery costs for bundled orders
- **At Scale (Year 2):** 50,000 multi-restaurant orders/month
  - Current separate delivery cost: ₹100 per order = ₹50 lakhs/month
  - Consolidated delivery cost: ₹60 per order = ₹30 lakhs/month
  - Monthly savings: ₹20 lakhs
  - Annual savings: ₹2.4 crores

#### Customer Acquisition
- **Organic Growth:** Feature awareness through app UI, user base growth
- **Paid Marketing:** ₹30-50 lakhs/year for targeted campaigns
- **Referral Incentives:** ₹5-10 lakhs/year

### Pricing Strategy
- **Consumer:** No change to pricing (feature is free; savings come from delivery consolidation)
- **Restaurant:** No incremental fees (existing commission structure maintained)
- **Delivery Partners:** No change to payment (system assigns routes, not order count)

### Break-Even Analysis
```
Assumptions:
- Launch in Month 1
- Reach 15% adoption by Month 6
- Monthly active multi-restaurant orders: 5K (M1) → 50K (M6)
- Average profit per order: ₹108
- Marketing spend: ₹5 lakhs/month (Month 1-6)

Month 1:  5K orders × ₹108 = ₹54 lakhs revenue; Cost ₹25 lakhs = -₹30 lakhs net
Month 2: 10K orders × ₹108 = ₹108 lakhs revenue; Cost ₹25 lakhs = ₹83 lakhs net
Month 3: 15K orders × ₹108 = ₹162 lakhs revenue; Cost ₹23 lakhs = ₹139 lakhs net
Month 4: 25K orders × ₹108 = ₹270 lakhs revenue; Cost ₹23 lakhs = ₹247 lakhs net
Month 5: 35K orders × ₹108 = ₹378 lakhs revenue; Cost ₹23 lakhs = ₹355 lakhs net
Month 6: 50K orders × ₹108 = ₹540 lakhs revenue; Cost ₹20 lakhs = ₹520 lakhs net

Break-even: Month 2
Cumulative Profit (M1-M6): ₹1324 lakhs
```

---

## Success Metrics & KPIs

### Primary Metrics

#### 1. Adoption & Usage
| Metric | Target (3M) | Target (6M) | Target (12M) |
|--------|-------------|-------------|-------------|
| Multi-restaurant orders (% of total) | 8% | 15% | 22% |
| Active users trying feature | 500K | 2M | 4M |
| Repeat multi-restaurant order rate | 35% | 50% | 60% |
| Average restaurants per order | 2.1 | 2.3 | 2.4 |

#### 2. Revenue Impact
| Metric | Target | Basis |
|--------|--------|-------|
| AOV increase | +15% | Due to multi-restaurant consolidation |
| Order frequency increase | +12% | More convenient ordering |
| Gross profit increase | +18% | AOV + delivery optimization |
| Incremental revenue | ₹10 Cr (Year 1) | 50K orders/month × ₹108 profit |

#### 3. User Experience Quality
| Metric | Target | Measurement |
|--------|--------|-------------|
| Checkout abandonment rate (multi-restaurant) | <8% | vs. 12% baseline for single-restaurant |
| On-time delivery rate | >95% | Delivery within 5 min of estimate |
| Customer satisfaction (NPS) | +50 points | NPS of multi-restaurant vs. single-restaurant users |
| Support ticket volume | <2% of orders | Issues related to multi-restaurant orders |

#### 4. Operational Metrics
| Metric | Target | Details |
|--------|--------|---------|
| Consolidated delivery utilization | >60% | % of multi-restaurant orders using consolidated delivery |
| Average delivery time (consolidated) | <35 min | From order placement to delivery |
| Restaurant onboarding | 100% | All restaurants support multi-restaurant orders |
| Order success rate | >98% | Orders not cancelled post-placement |

### Secondary Metrics

#### User Segmentation
- **By User Type:**
  - Social organizers: 25% adoption, 4.2 avg restaurants/order
  - Busy professionals: 18% adoption, 2.1 avg restaurants/order
  - Value seekers: 20% adoption, 2.5 avg restaurants/order
  - Casual browsers: 12% adoption, 2.0 avg restaurants/order

#### Restaurant Performance
- **Metrics:**
  - Revenue increase for restaurants in multi-restaurant orders (+8-12%)
  - Preparation time consistency (to support consolidated deliveries)
  - Multi-restaurant order as % of total restaurant revenue (target: 12-15%)

#### Delivery Partner Performance
- **Metrics:**
  - Average earnings per consolidated delivery route
  - Time saved vs. separate deliveries
  - Delivery partner satisfaction with routing system

#### Geographic Performance
- **Metrics:**
  - City-wise adoption rates
  - Most common restaurant pairs (to optimize recommendations)
  - Zone-wise consolidation feasibility

### Tracking & Reporting
- **Real-time Dashboard:** Monitor adoption, orders, and revenue in real-time
- **Weekly Reports:** Stakeholder updates on key metrics
- **Monthly Deep Dives:** Analysis of user behavior, pain points, and optimization opportunities
- **Quarterly Business Review:** Executive summary with projections and recommendations

---

## Implementation Roadmap

### Phase 1: Minimum Viable Product (MVP) - Weeks 1-12

#### Objectives
- Launch multi-restaurant ordering with consolidated delivery support
- Achieve 5% adoption rate
- Establish baseline metrics and user feedback

#### Features
1. **Multi-restaurant cart:**
   - Add items from up to 3 restaurants
   - Basic cart organization by restaurant
   - Simple remove/modify functionality

2. **Delivery options:**
   - Consolidated delivery mode (when feasible)
   - Separate delivery fallback
   - Basic routing and ETA calculation

3. **Checkout & Payment:**
   - Single unified checkout
   - Basic order summary
   - Standard payment integration

4. **Post-order:**
   - Consolidated order tracking (read-only)
   - Basic notifications
   - Restaurant-wise status visibility

#### Exclusions (Phase 2)
- Coordinated delivery mode (sequential)
- Multi-restaurant promotions/bundles
- Delivery partner app optimization
- Advanced recommendation engine
- Loyalty program integration

#### Team & Resources
- Backend Engineers: 2
- Frontend Engineers: 2
- QA Engineer: 1
- Product Manager: 0.5
- Designer: 0.5

#### Milestones
- Week 4: Backend APIs and database ready for testing
- Week 8: Full feature integrated with staging environment
- Week 10: QA testing and bug fixes
- Week 12: Production launch in 5 cities (Bangalore, Delhi, Mumbai, Pune, Hyderabad)

---

### Phase 2: Expansion & Optimization - Weeks 13-24

#### Objectives
- Expand to all cities
- Achieve 12-15% adoption rate
- Introduce coordinated delivery mode
- Launch multi-restaurant promotions

#### Features
1. **Coordinated delivery:**
   - Sequential delivery optimization
   - Staggered pickup/delivery calculation
   - UX for time-window delivery

2. **Promotions & Recommendations:**
   - Multi-restaurant combo suggestions
   - Smart bundle discounts
   - Restaurant pairing recommendations

3. **Delivery optimization:**
   - Advanced route optimization
   - Delivery partner app updates
   - Real-time route adjustments

4. **Loyalty integration:**
   - Multi-restaurant points multiplier
   - Cross-restaurant rewards

#### Geographic Expansion
- Roll out to all metros (Phase 1 + 15 additional cities)
- Optimize for regional preferences

#### Team & Resources
- Backend Engineers: 3
- Frontend Engineers: 2
- ML/Data Engineers: 1 (for recommendations)
- DevOps/SRE: 1
- QA Engineers: 2

#### Milestones
- Week 16: Coordinated delivery MVP ready
- Week 20: Multi-restaurant promotions engine live
- Week 23: All cities rolled out
- Week 24: Target metrics review

---

### Phase 3: Platform Maturity - Weeks 25-52

#### Objectives
- Achieve 20-25% adoption
- Maximize AOV and profitability
- Build competitive moat

#### Features
1. **Advanced Personalization:**
   - ML-powered bundle recommendations
   - Personalized multi-restaurant offers
   - Predictive bundling (e.g., "People who ordered X also ordered Y")

2. **Premium Tier:**
   - "Zomato Gold for Multi-Restaurant" subscription
   - VIP bundle offers
   - Faster delivery guarantees

3. **Restaurant Analytics:**
   - Multi-restaurant order insights
   - Performance dashboards
   - Marketing tools for restaurants

4. **Enhanced User Experience:**
   - A/B testing on recommendation placement
   - Advanced filtering and search
   - Customizable bundle preferences

#### Team & Resources
- Backend Engineers: 2
- Frontend Engineers: 1
- ML/Data Engineers: 2
- Analytics Engineer: 1
- Product Manager: 1

---

### Launch Timeline (High-Level)

```
Phase 1 (MVP)       | Week 1  | Week 4  | Week 8  | Week 10 | Week 12
                    | START   | APIs ✓  | Feature | QA Done | LAUNCH
                    |         |         | Beta ✓  | Staging | Phase 1
                    
Phase 2 (Expansion) | Week 13 | Week 16 | Week 20 | Week 23 | Week 24
                    | START   | Delivery| Promos ✓| All     | TARGET
                    |         | Beta    |         | Cities  | 12-15%
                    
Phase 3 (Platform)  | Week 25 | Week 30 | Week 40 | Week 50 | Week 52
                    | START   | Premium | Gold    | Scale   | TARGET
                    |         | Tier ✓  | Live    | Up      | 20-25%
```

---

## Risks & Mitigation Strategies

### Risk 1: Delivery Logistics Complexity
**Risk:** Coordinating pickups from multiple restaurants and delivering together proves operationally complex, leading to delivery delays and customer dissatisfaction.

**Impact:** HIGH - Customer experience degradation, support escalation, potential feature abandon

**Probability:** MEDIUM-HIGH

**Mitigation:**
- Start with conservative consolidation criteria (same zone, <3 km apart, <20 min delivery delta)
- Build sophisticated route optimization system with buffer time
- Partner with logistics team early to understand constraints
- Set internal SLA: 95% on-time delivery rate before Phase 2
- Fallback to separate deliveries when consolidation risks quality
- Conduct dry runs in controlled cities before national rollout

---

### Risk 2: Restaurant Integration & Readiness
**Risk:** Restaurants struggle to coordinate pickups or are unprepared for simultaneous order influx, causing operational chaos.

**Impact:** HIGH - Restaurant satisfaction drops, they may opt out, feature viability questioned

**Probability:** MEDIUM

**Mitigation:**
- Extensive restaurant pre-launch training and support
- Build a dedicated integration team for Phase 1 partners
- Provide clear operational guidelines (e.g., prep time expectations)
- Monitor restaurant metrics closely (order confirmation time, prep time variance)
- Provide financial incentives for restaurants performing well with multi-restaurant orders
- Create feedback loops and iterate on operational requirements
- Start with restaurants already successful on Zomato (better prepared)

---

### Risk 3: Payment & Refund Complexity
**Risk:** Managing refunds across multiple restaurants in a single transaction creates technical complexity and potential financial leakage.

**Impact:** MEDIUM-HIGH - Compliance issues, customer trust erosion, financial risk

**Probability:** MEDIUM

**Mitigation:**
- Implement comprehensive refund simulation testing before launch
- Work with payment team to support multi-restaurant partial refunds
- Clear refund policy: refund handled at platform level, no per-restaurant settlement
- Automated refund logic: if any restaurant cancels, platform refunds customer entire order or specific restaurant items
- Extensive QA for edge cases (partial cancellations, multiple refunds)
- Dedicated support playbook for refund scenarios
- Set up monitoring for refund rates (target: <1% of orders)

---

### Risk 4: User Adoption & Engagement
**Risk:** Feature fails to gain traction due to complex UX or unclear value proposition.

**Impact:** MEDIUM - Wasted development effort, low ROI

**Probability:** MEDIUM

**Mitigation:**
- Extensive user research before Phase 1 launch (50+ user interviews)
- Run closed beta with 5K users to validate UX and gather feedback
- Clear marketing message: "Save ₹X with coordinated delivery"
- In-app education: Tutorials, tooltips, and incentives for first multi-restaurant order
- Monitor adoption metrics closely; pivot if <3% adoption by Week 8
- A/B test prompts and CTAs (e.g., banner placement, messaging)
- Leverage push notifications to encourage feature discovery

---

### Risk 5: Competitor Response
**Risk:** Competitors quickly replicate multi-restaurant ordering, eroding Zomato's differentiation.

**Impact:** MEDIUM - Feature becomes table-stakes, margin compression possible

**Probability:** HIGH

**Mitigation:**
- Move fast to establish first-mover advantage
- Build network effects (more users → more restaurant pairs → more value)
- Invest heavily in delivery optimization (hard to replicate quickly)
- Create exclusive partnerships with popular restaurant chains
- Build bundling/recommendation engine (difficult to copy with our data)
- Patent key technical innovations in route optimization
- Use data advantage to continuously improve experience

---

### Risk 6: Regulatory & Compliance Issues
**Risk:** Multi-restaurant orders trigger regulatory questions (e.g., food safety, delivery regulations, taxation).

**Impact:** MEDIUM - Feature delays or restrictions in certain regions

**Probability:** LOW-MEDIUM

**Mitigation:**
- Proactive consultation with legal/compliance team
- Ensure feature complies with existing food delivery regulations
- Work with industry bodies to clarify regulatory expectations
- Start launch in metro cities with clear regulatory frameworks
- Document liability chain (Zomato responsible for delivery, restaurants for food quality)
- Insurance review for multi-restaurant order liability
- Set up escalation process for regulatory inquiries

---

### Risk 7: Data Privacy & Security
**Risk:** Multi-restaurant orders involve sharing address/payment data with multiple restaurants, raising privacy concerns.

**Impact:** MEDIUM - Customer trust erosion, compliance violations, reputational damage

**Probability:** LOW

**Mitigation:**
- Ensure restaurants do NOT receive customer payment/address data directly
- Use Zomato as data intermediary (restaurants only receive delivery instruction)
- Conduct privacy impact assessment before launch
- Implement strict data governance (PII access logs, audits)
- Follow GDPR/CCPA best practices (even if not required in India)
- Security audit for all integration points with restaurants
- Clear privacy policy updates explaining data handling
- Transparent communication with users about data practices

---

### Risk 8: Scaling Challenges
**Risk:** System performance degrades under load (cart service, payment processing, route optimization).

**Impact:** MEDIUM-HIGH - Feature becomes unusable at scale, revenue impact

**Probability:** MEDIUM

**Mitigation:**
- Build with scalability in mind from MVP phase
- Load testing before each phase launch (simulate 10x expected load)
- Database optimization (indexing, caching, partitioning)
- Asynchronous processing for non-critical tasks (analytics, notifications)
- Circuit breakers and graceful degradation (fall back to separate deliveries if system overloaded)
- Auto-scaling infrastructure based on order volume
- Performance monitoring and alerting (SLAs: API <200ms, route optimization <30s)
- Capacity planning for next 6-12 months of growth

---

### Risk 9: Quality Control & Order Accuracy
**Risk:** Multi-item orders across restaurants lead to higher error rates (missing items, wrong items, incomplete orders).

**Impact:** MEDIUM - Negative reviews, support burden, repeat order erosion

**Probability:** MEDIUM

**Mitigation:**
- Enhanced order verification system (double-check all items before dispatch)
- Photo-based verification by delivery partner
- Clear item checklist for restaurants (visual, language-agnostic)
- Quality metrics dashboard (missing item rate per restaurant, per order type)
- Root cause analysis for errors (restaurant prep, delivery handling, etc.)
- Training programs for restaurants on multi-restaurant order handling
- Proactive compensation/replacement for order errors
- Target: <1% order error rate for multi-restaurant orders

---

### Risk 10: Restaurant Commission & Margin Impact
**Risk:** Restaurants fear margin erosion from platform fees; push back on feature or demand concessions.

**Impact:** MEDIUM - Restaurant onboarding delays, negotiation challenges

**Probability:** MEDIUM

**Mitigation:**
- Clear communication: No additional fees for multi-restaurant orders
- Data transparency: Show restaurants the revenue uplift in multi-restaurant orders (+8-12%)
- Business case presentation: Multi-restaurant orders are incremental volume
- Early engagement: Involve restaurant partners in design feedback
- Incentive programs: Rewards for high multi-restaurant order compliance
- Segment approach: Start with restaurants wanting more orders
- Win-win framing: Platform gets better utilization, restaurants get more orders

---

## Competitive Analysis

### Current Market Landscape

#### Competitors & Feature Status
| Platform | Multi-Rest Order | Status | Strengths | Weaknesses |
|----------|-----------------|--------|-----------|-----------|
| **Zomato** | NO | Opportunity | Largest user base, strong brand, delivery network | N/A |
| **Swiggy** | Limited | Testing | Strong ops, delivery optimization | Not fully integrated |
| **DoorDash** | NO | Not launched | US market leader, tech-savvy | International focus |
| **Uber Eats** | Partial | Beta | Uber integration, premium positioning | Limited restaurant base in India |

#### Zomato's Competitive Advantages
1. **User Base:** 15M+ active users (largest in India)
2. **Restaurant Network:** 60K+ restaurants across 500+ cities
3. **Delivery Infrastructure:** 30K+ delivery partners, optimized logistics
4. **Data Advantage:** 8+ years of order/restaurant/location data
5. **Brand Trust:** Highest NPS among food delivery platforms
6. **Technology:** Proven ability to scale complex features

#### Zomato's Vulnerabilities
1. **Operations Complexity:** Coordinating pickups across restaurants unproven
2. **Timing:** Late entrant to feature concept
3. **Restaurant Readiness:** Some restaurants may lack operational capability
4. **Regulatory Risk:** Multi-restaurant regulations still unclear

### Differentiation Strategy

#### How Zomato Wins
1. **Speed & Execution:** Launch 3-6 months before competitors
2. **Seamless UX:** Superior user experience (learnings from 8 years of platform development)
3. **Delivery Optimization:** Leverage data + ML to create industry-leading consolidated delivery
4. **Restaurant Partnership:** Work closely with partners, provide support, share benefits
5. **Network Effects:** More users → more restaurant pairs → more value → more users
6. **Bundling & Promotions:** Exclusive, data-driven bundle recommendations

#### Long-term Moat
- Multi-restaurant order dataset (millions of completed orders)
- ML models predicting restaurant pairs, optimal delivery times, customer preferences
- Delivery network optimized for multi-restaurant consolidation
- Exclusive partnerships with popular restaurant chains
- Customer habit formation (users default to Zomato for multi-restaurant needs)

---

## Appendices

### Appendix A: User Research Findings (Summary)

#### Research Methodology
- 150+ user interviews across metros
- 5K+ survey respondents
- Analysis of search/browsing patterns in app

#### Key Findings
1. **Demand:** 62% of users expressed interest in multi-restaurant ordering
2. **Pain Points:**
   - 45% cite multiple payment processes as friction
   - 38% concerned about multiple delivery fees
   - 52% want unified order tracking
3. **Use Cases:**
   - Group dining (32%)
   - Family meals with varied preferences (28%)
   - Office orders/events (18%)
   - Household shopping (22%)
4. **Willingness to Pay:** 71% willing to pay same delivery fee for consolidated delivery
5. **Feature Expectations:**
   - Clear cost breakdown (91%)
   - Single delivery (87%)
   - Unified tracking (94%)
   - Same quality assurance (88%)

---

### Appendix B: Detailed Technical Specifications

#### Route Optimization Algorithm
- **Objective:** Minimize total travel time while respecting pickup constraints
- **Constraints:**
  - Pickup window: [earliest_pickup - 5min, latest_pickup + 30min]
  - Restaurant prep time accuracy: ±5 minutes
  - Delivery location: Customer-specified or derived from address
  
- **Optimization Parameters:**
  - Travel distance between restaurants
  - Estimated prep time at each restaurant
  - Delivery partner current location
  - Real-time traffic data

- **Algorithm:** Traveling Salesman Problem (TSP) variant with time windows
  - Use of Christofides algorithm for initial solution
  - Refinement with Lin-Kernighan local search
  - Target: Optimization completed within 30 seconds

#### Multi-Restaurant Recommendation Engine
- **Data Input:**
  - User order history
  - Browsing patterns
  - Ratings/reviews
  - Restaurant characteristics (cuisine, price point, rating, delivery time)
  - Seasonal/temporal patterns
  
- **Approach:**
  - Collaborative filtering: Identify users with similar order patterns
  - Content-based filtering: Recommend complementary cuisine pairs
  - Context-aware: Time of day, order frequency, budget
  
- **Output:**
  - Top-3 restaurant pairs with predicted user interest
  - Estimated savings vs. separate orders
  - Confidence score (0-100)
  
- **Evaluation Metrics:**
  - Click-through rate on recommendations
  - Conversion rate to cart addition
  - Actual order placement

---

### Appendix C: Merchant (Restaurant) Onboarding Checklist

#### Pre-Launch Requirements
- [ ] POS system integration tested for concurrent multi-order flow
- [ ] Staff trained on multi-restaurant order processes
- [ ] Prep time estimates validated for concurrent orders
- [ ] Packaging standards aligned (items grouped by restaurant)
- [ ] Quality assurance process documented
- [ ] Escalation contacts identified for high-volume periods
- [ ] Feedback mechanism established

#### Ongoing Operations
- [ ] Monitor multi-restaurant order volume weekly
- [ ] Track prep time consistency
- [ ] Gather feedback on operational challenges
- [ ] Attend monthly training/improvement sessions
- [ ] Maintain 95%+ order confirmation rate
- [ ] Respond to quality issues within 24 hours

---

### Appendix D: Customer Support Runbook

#### Issue: Order Cancelled at Restaurant
**Scenario:** Restaurant confirms order then cancels before prep

**Response Path:**
1. Immediately notify customer via app + SMS
2. Offer full refund or rebook at restaurant
3. Provide 50% discount on next order as compensation
4. Log issue against restaurant for pattern analysis

#### Issue: Item Missing from Delivery
**Scenario:** Customer reports missing item(s) after delivery

**Response Path:**
1. Verify item was in original order
2. Identify missing item restaurant
3. Contact restaurant for reship or credit
4. Provide full refund for missing item + 50% discount
5. If restaurant unresponsive, Zomato absorbs cost

#### Issue: Delivery Delay >15 minutes
**Scenario:** Delivery partner delayed beyond promised window

**Response Path:**
1. Verify delay (vs. promise time)
2. Provide ₹50-100 discount based on delay duration
3. Analyze root cause (traffic, restaurant pickup delay, delivery partner issue)
4. Log against responsible party
5. Pattern analysis to prevent recurrence

---

### Appendix E: Glossary & Definitions

- **Multi-Restaurant Order:** Single order containing items from 2-5 different restaurants
- **Consolidated Delivery:** Single delivery partner picks up from all restaurants and delivers together
- **Coordinated Delivery:** Separate delivery partners or sequential delivery of restaurants items with coordinated timing
- **Delivery Mode:** User's choice of consolidated, coordinated, or separate delivery
- **Service Zone:** Geographic area covered by Zomato's logistics for a given city
- **Order Confirmation:** Restaurant confirms received order and committed to prep time
- **Order Ready:** Restaurant notifies Zomato that order is prepared and ready for pickup
- **In Transit:** Delivery partner has picked up all items and is en route to customer
- **Delivery Window:** Estimated time range for order delivery (e.g., 10:30-10:45 AM)
- **Route Optimization:** Algorithm determining efficient pickup sequence and delivery path
- **On-Time Delivery:** Order delivered within 5 minutes of promised delivery time

---

## Approval & Sign-off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Manager | [Name] | ________ | ______ |
| Engineering Lead | [Name] | ________ | ______ |
| Design Lead | [Name] | ________ | ______ |
| Operations Lead | [Name] | ________ | ______ |
| Business Lead | [Name] | ________ | ______ |
| VP Product | [Name] | ________ | ______ |

---

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | June 2026 | Product Team | Initial PRD Draft |

---

## Contact & Questions

For questions or clarifications regarding this PRD, please contact:
- **Product Manager:** [Name] ([Email])
- **Product Lead:** [Name] ([Email])
- **Slack Channel:** #multi-restaurant-ordering

---

**END OF DOCUMENT**
