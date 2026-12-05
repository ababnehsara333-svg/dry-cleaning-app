# Dry Cleaning Pickup & Delivery Platform: PRD

## Problem
People are busy and don't have time to take clothes to a dry cleaner and pick them up again.

## Solution
A web app where customers order dry cleaning and ironing, schedule a pickup from their home, track the order, and get the clothes delivered back.

## Users
- **Customer:** places and tracks orders.
- **Admin:** manages incoming orders and updates their status.

## MVP Scope

### Customer user stories
1. As a customer, I can sign up and log in.
2. As a customer, I can choose a service and items, set quantities, and see the total price.
3. As a customer, I can enter my address and choose a pickup time.
4. As a customer, I can review my order before confirming it.
5. As a customer, I can see all my orders and the status of each.
6. As a customer, I can cancel an order before it is picked up.

### Admin user stories
1. As an admin, I can see all new orders.
2. As an admin, I can change an order's status.
3. As an admin, I can see order details (items, address, pickup time).

## Order statuses
`pending` > `picked_up` > `cleaning` > `ready` > `out_for_delivery` > `delivered`
(`cancelled` is allowed only from `pending`)

## Out of scope (for now)
- Online payment (cash on delivery only)
- Driver app
- Live map tracking
- Multi-language support
- Machine learning features

## Success criteria
- A customer can place a full order, from signup to confirmation.
- An admin can update that order's status through the lifecycle.
- The app is deployed and reachable through a public link.

## Planned stack
Figma (design), Next.js, TypeScript, Tailwind CSS, Supabase, Vercel.
