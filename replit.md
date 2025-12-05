# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. It offers an integrated suite of tools including an executive dashboard, advanced workspace features, and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, biometric authentication, Google Calendar synchronization, banking integration, PWA support with push notifications, and a professional Canva-style label designer with thermal printer support. The platform is built with a multi-tenant architecture, ensuring secure and efficient operation for multiple organizations. Its business vision is to provide a comprehensive, automated solution for modern businesses, enhancing efficiency and market competitiveness.

## User Preferences
Language preference: Portuguese (Brazilian) for UI messages and console logs

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend, built for multi-tenancy and high isolation.

### UI/UX Decisions
-   **Frontend Frameworks:** React 18 with TypeScript and Vite.
-   **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern, responsive, and professional user interface.
-   **User Experience:** Supports PWA installation, push notifications, and biometric authentication. UI adapts for mobile and desktop.
-   **Label Designer:** A Canva-style interface using Fabric.js for creating labels with text, images, barcodes, and QR codes. Supports multiple label sizes, templates, PDF generation, and universal browser-based printing.

### Technical Implementations
-   **Backend Framework:** Express.js with TypeScript.
-   **Database:** Supabase PostgreSQL, managed with Drizzle ORM.
-   **Authentication:** JWT and session-based, designed for multi-tenant isolation.
-   **Multi-Tenant Isolation:** Complete data and configuration separation between tenants with explicit `tenantId` filtering.
-   **Form System:** Multi-page wizard for public forms with page-level validation and progress tracking. Supports professional slug-based URLs (e.g., `/minha-empresa/form/cadastro-clientes`) with automatic slug generation and backward compatibility for UUID-based URLs.
-   **CPF Compliance Consultant System:** Utilizes a dual Supabase setup for workspace data and a global, multi-tenant CPF compliance cache, with intelligent cache reuse for BigDataCorp API, LGPD-compliant encryption, and automatic cost tracking. Includes PDF download functionality for compliance reports with secure tenant isolation.
-   **CPF Compliance → WhatsApp Label Sync:** Automatic polling system monitors CPF compliance status changes in Supabase Master and updates WhatsApp lead labels (e.g., "CPF aprovado", "CPF reprovado").
-   **Core Features:** Robust authentication, database connectivity, background job queues, rate limiting, and file upload support.
-   **Printing System:** 100% browser-based printing for any printer via PDFKit + bwip-js for server-side PDF generation with embedded barcodes/QR codes.
-   **Revendedora Feature Export System:** Comprehensive export configuration for the revendedora feature module, including all admin, reseller, and public pages, hooks, components, services, contexts, and layouts.

### System Design Choices
-   **Deployment Environment:** Node.js 20 on Replit.
-   **Development Workflow:** `npm run dev` for development, `npm run build` for production, `npm start` to run the production server.
-   **Database Management:** Drizzle ORM for schema synchronization (`npm run db:push`).
-   **State Management & Routing:** React Query (TanStack) for data fetching, React Router DOM for primary routes, and Wouter for sub-application routing.
-   **Configuration Storage:** Supabase credentials can be stored in the database, a local file (`data/supabase-config.json`), or environment variables, with a defined priority for retrieval.

## External Dependencies
-   **Supabase PostgreSQL:** Main database and authentication service.
-   **Evolution API:** For WhatsApp Business integration.
-   **BigDataCorp API:** For Brazilian CPF compliance and judicial process queries (optional, configurable via UI).
-   **Google Calendar API:** For synchronizing calendar events (optional, configurable via UI).
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks (optional, configurable via UI).
-   **Redis (e.g., Upstash):** Recommended for caching (currently using in-memory cache, optional, configurable via UI).
-   **Sentry:** For error monitoring and reporting (optional, configurable via UI).
-   **Resend:** For email delivery services (optional, configurable via UI).
-   **Fabric.js:** Used for the Canva-style label designer.
-   **PDFKit + bwip-js:** For server-side PDF generation with barcodes/QR codes for printing.
-   **Tailwind CSS, Radix UI, Shadcn/ui:** Frontend styling and UI components.
-   **React Query (TanStack), React Router DOM, Wouter:** Frontend state management and routing.

## Recent Changes (December 2025)

### Replit Environment Setup (December 3, 2025 - Fresh GitHub Import)
-   **Status:** ✅ Successfully configured for Replit environment
-   **Node.js Version:** Installed and active (nodejs-20)
-   **Dependencies:** All npm packages installed (992 packages)
-   **Environment Variables:** 
    - JWT_SECRET: ✅ Configured in Replit Secrets
    - SESSION_SECRET: ✅ Auto-configured by Replit
    - DATABASE_URL: ✅ Auto-configured by Replit PostgreSQL
-   **Workflow:** "Start application" running on port 5000 with Vite HMR
-   **Frontend:** ✅ React app successfully loading with Vite dev server
-   **Backend:** ✅ Express server running with Vite middleware integration on port 5000
-   **Deployment:** ✅ Configured for VM deployment (build + start scripts)
-   **Import Status:** ✅ Complete - ready for use with default configuration

### Database Configuration
-   **Status:** ✅ PostgreSQL database configured via Replit
-   **DATABASE_URL:** Set and active
-   **Migrations:** ✅ Drizzle schema pushed successfully (all tables created)
-   **Multi-tenant:** System ready for multi-tenant operation
-   **Supabase (External):** Not configured - optional integration (configure via /configuracoes UI)

### Vite Configuration
-   **Host:** 0.0.0.0 (configured for Replit)
-   **Port:** 5000 (mapped to webview)
-   **Allowed Hosts:** all (enables Replit proxy/iframe)
-   **HMR:** Configured with Replit domain support via REPLIT_DEV_DOMAIN
-   **Status:** ✅ Working correctly with live reload

### Deployment Configuration
-   **Type:** VM (persistent server for stateful application)
-   **Build Command:** npm run build
-   **Run Command:** npm start
-   **Port:** 5000
-   **Status:** ✅ Ready for deployment

### Optional Integrations (Configurable Later)
-   **Supabase:** Not configured (optional - configure via UI at /configuracoes)
-   **Redis:** Not configured (using in-memory cache as fallback)
-   **WhatsApp/Evolution API:** Not configured (optional)
-   **Google Calendar:** Not configured (optional)
-   **Pluggy Banking:** Not configured (optional)
-   **Sentry:** Not configured (optional)
-   **Resend:** Not configured (optional)

### Slug-Based URL System for Forms (December 3, 2025)
-   **Status:** ✅ Implemented and working
-   **URLs:** Professional format like `/formulario/elena/form/cadastro-clientes`
-   **Slug Generation:** Automatic from form title with collision handling (adds numeric suffix)
-   **Backward Compatibility:** ✅ Old UUID-based URLs continue to work
-   **API Endpoints:**
    -   `GET /api/forms/public/by-slug/:companySlug/:formSlug` - Fetch form by slug
    -   `GET /api/company-slug` - Fetch company name/slug from Supabase
    -   Standard UUID endpoints still available as fallback
-   **Database Fields:** Added `slug` to `forms` and `formTenantMapping` tables

### Company Settings in Supabase (December 3, 2025)
-   **Status:** ✅ Implemented and working
-   **Table:** `company_settings` in Supabase (not local PostgreSQL)
-   **Purpose:** Store company name and slug to persist across Replit exports/imports
-   **Current Config:** Company name "Elena", slug "elena"
-   **Data Flow:**
    1. `/api/company-slug` reads from `supabase_config` table to get tenant credentials
    2. Decrypts credentials and connects to Supabase
    3. Fetches from `company_settings` table
    4. Falls back to local `app_settings` if Supabase unavailable
-   **SQL to Update Company Name in Supabase:**
    ```sql
    UPDATE company_settings SET 
      company_name = 'YourCompanyName',
      company_slug = 'yourcompanyslug',
      updated_at = NOW();
    ```

### Mobile Responsiveness Improvements (December 3, 2025)
-   **Status:** ✅ Implemented and architect-reviewed
-   **Goal:** Improve mobile experience 100% while preserving 100% desktop experience

#### BottomNav Redesign
-   Added Drawer-based "Mais" (More) menu with 5 organized sections:
    - Formulários: Form builder, view forms, completion pages
    - Ferramentas: WhatsApp, Kanban, Label Designer
    - Compliance: CPF Consultation, Query History
    - Administração: Workspace Settings, Billing, Notifications
    - Revendedora: Admin dashboard, Products, Resellers
-   4 main nav items at bottom + "Mais" button for organized access

#### SimplifiedFormWizard (Form Builder)
-   Desktop: PanelGroup horizontal with resizable panels (unchanged)
-   Mobile: Vertical stack with floating "Pré-visualizar" button
-   Preview opens in full-screen Dialog on mobile
-   Responsive heights, grids, touch targets (min-h-[44px])

#### Admin Pages (Products, Orders, Resellers)
-   Headers stack vertically on mobile
-   Tables wrapped in horizontal scroll container
-   Hidden less important columns on mobile (sm/md breakpoints)
-   Touch-friendly inputs with min-h-[44px]
-   Stats grids: 2 columns on mobile, 4 columns on desktop

#### Routes Added to MobileApp
-   `/export` - Data export page
-   `/notifications/test` - Notification testing
-   12 product admin routes (`/produto/admin/*`)

### Default Login Credentials
-   **Email:** admin@example.com
-   **Password:** Will be auto-generated on first startup (check server logs)
-   **Note:** Change these in production via environment variables or Replit Secrets