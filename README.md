
# VELMORA

**Bilingual Fashion E-Commerce Mobile Application & Admin Dashboard**

[Türkçe](README_TR.md) | **English**

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Showcase](https://img.shields.io/badge/Repository-Showcase-7C3AED?style=flat-square)

## Overview

VELMORA is a bilingual fashion e-commerce portfolio project combining a Flutter-based Android storefront with a Next.js administration dashboard.

The project brings together modern mobile application development, relational database design, secure backend architecture, localization, and e-commerce business logic.

Its visual identity combines editorial product photography, elegant typography, ivory surfaces, and a minimal fashion-oriented interface.

<p align="center">
  <img src="media/android-onboarding.png" width="30%" alt="VELMORA Onboarding">
  <img src="media/android-home.png" width="30%" alt="VELMORA Home">
  <img src="media/android-product.png" width="30%" alt="VELMORA Product Details">
</p>

## Key Features

### Mobile Storefront

- Editorial onboarding and product discovery
- Product search and category filtering
- Detailed product pages with image galleries and zoom
- Product variants, size selection, and availability
- Saved products and favorites
- Variant-based shopping bag
- Address-based checkout simulation
- Order confirmation and persistent demo order history
- Turkish and English localization
- TRY and USD currency support
- Offline portfolio demonstration

### Administration Dashboard

- Responsive desktop and mobile interfaces
- Role-based staff access
- Catalog and category management
- Product and inventory management
- Private media draft management
- Protected collection previews
- Demo order and fulfillment management
- Dashboard reporting with separate TRY and USD totals
- Turkish and English localization
- Staff authentication with TOTP-based MFA

## Technical Stack

| Category | Technologies |
| --- | --- |
| Mobile Development | Flutter, Dart |
| State Management | Riverpod |
| Navigation | GoRouter |
| Admin Dashboard | Next.js, React, TypeScript |
| UI Components | Tailwind CSS, shadcn/ui, Lucide |
| Data Visualization | Recharts |
| Backend | Supabase |
| Database | PostgreSQL |
| Authentication | Supabase Auth, TOTP MFA |
| Storage | Supabase Storage |
| Database Security | Row-Level Security, Restricted RPCs |
| Localization | Turkish, English |
| Version Control | Git, GitHub |

## System Architecture

VELMORA includes two independently demonstrable clients: an offline Android storefront and a local administration dashboard.

```mermaid
flowchart TD
    A[Offline Android Demo] --> B[Bundled Product Catalog]
    A --> C[Local Favorites, Bag and Demo Orders]

    D[Configured Flutter Storefront] --> E[Supabase Auth and API]

    F[Next.js Admin Dashboard] --> G[Staff Authentication and MFA]
    G --> H[Permission-Scoped RPCs]

    E --> I[(PostgreSQL)]
    H --> I
    H --> J[Private Supabase Storage]
```

The configured storefront and administration dashboard use a shared backend architecture.

The standalone Android portfolio demo operates independently and stores its simulated orders locally on the device.

## Mobile Application Screenshots

### Onboarding, Home & Product Details

<p align="center">
  <img src="media/android-onboarding.png" width="30%" alt="Onboarding">
  <img src="media/android-home.png" width="30%" alt="Home Screen">
  <img src="media/android-product.png" width="30%" alt="Product Details">
</p>

### Shopping Bag & Bilingual Checkout

<p align="center">
  <img src="media/android-bag.png" width="30%" alt="Shopping Bag">
  <img src="media/android-checkout-en.png" width="30%" alt="English Checkout">
  <img src="media/android-checkout-tr.png" width="30%" alt="Turkish Checkout">
</p>

### Order Confirmation & Order History

<p align="center">
  <img src="media/android-confirmation.png" width="30%" alt="Order Confirmation">
  <img src="media/android-order-history.png" width="30%" alt="Order History">
</p>

## Administration Dashboard Screenshots

### English Dashboard — Desktop

![English Admin Dashboard](media/admin-overview-en-desktop.png)

### Turkish Dashboard — Desktop

![Turkish Admin Dashboard](media/admin-overview-tr-desktop.png)

### Responsive Mobile Dashboard

<p align="center">
  <img src="media/admin-overview-en-mobile.png" width="40%" alt="English Mobile Dashboard">
  <img src="media/admin-overview-tr-mobile.png" width="40%" alt="Turkish Mobile Dashboard">
</p>

### Demo Order Management

![Demo Order Management](media/admin-demo-order.png)

### Collection Preview

![Collection Preview](media/admin-collection-preview.png)

## Engineering Highlights

### Localization & Currency Management

- Independent language and settlement currency selection
- Turkish and English interface localization
- Separate TRY and USD catalog prices
- Destination-based checkout calculations
- Currency-aware formatting and reporting

### Checkout & Inventory

- Variant-based product selection
- Transactional inventory updates in the configured backend
- Request identifiers supporting safe checkout retries
- Historical order snapshots preserving product and pricing information
- Inventory validation and audited staff adjustments

### Security & Authorization

- Supabase authentication
- PostgreSQL Row-Level Security (RLS)
- Role-based access control
- TOTP-based multi-factor authentication for staff
- Permission-scoped database operations
- Private media storage
- Protected audit records

### Offline Demonstration

The Android portfolio build includes bundled catalog data and local persistence, allowing the shopping experience to be demonstrated without a live backend connection.

Favorites, shopping bag contents, and simulated order receipts are stored locally on the device.

## Development Focus

VELMORA demonstrates practical experience in:

- Cross-platform mobile application development
- Full-stack web development
- Responsive administration dashboard design
- Relational database architecture
- Secure authentication and authorization
- E-commerce business logic
- State management and repository-based architecture
- Internationalization and multi-currency handling
- Offline application workflows
- Automated testing and technical documentation

## Project Status

**Portfolio Version — Local & Offline Demonstration**

The Android storefront and local administration workflows have documented verification.

| Component | Status |
| --- | --- |
| Android Portfolio Demo | Implemented |
| Turkish & English Localization | Implemented |
| Offline Shopping Experience | Implemented |
| Local Admin Dashboard | Implemented and locally verified |
| Staff Authentication & MFA | Locally verified |
| Checkout & Fulfillment | Simulated |
| Hosted Staging | Pending |
| Live Payment Integration | Outside current scope |
| Production Deployment | Not validated |
| iOS Release | Not validated |

The portfolio demonstration does not process real payments or initiate commercial shipments.

The offline Android application and local admin dashboard are independent demonstrations. Orders created in the offline application are not synchronized with the admin sandbox.

## Source Code & Availability

VELMORA is a personal software engineering portfolio project.

This public repository is dedicated to showcasing the application's features, technical architecture, interface designs, and selected development details.

The complete application source code and Android APK are not publicly distributed through this repository.

## Developer

**Sude Güngör**

Software Developer | Backend, Web & Mobile Development

[![Portfolio](https://img.shields.io/badge/Portfolio-7C3AED?style=for-the-badge&logo=netlify&logoColor=white)](https://sudegungor.netlify.app/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sudenurgungor)

---

Designed and developed by Sude Güngör.
