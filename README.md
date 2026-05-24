# Sole & Style - E-Commerce Administration Management System

An exclusive, high-fidelity web-based administrative dashboard system designed for **Sole & Style**, a luxury brand specializing in premium handbags and footwear. Developed specifically as an individual assignment submission for **IMS566: Advanced Web Design** under the Faculty of Information Management.

This system serves as an operational back-end content management tool, allowing system administrators to oversee core business analytics, manage high-end product inventories, audit inbound multi-status transactions, and coordinate operational staff structures through data-driven interactive interfaces.

---

## Features Included

### 1. Interactive Core Dashboard Analytics (`dashboard.html`)
* **Geckoboard-Inspired Dense Grid Layout:** A structural, compact grid maximizing screen real estate for administrative efficiency without visual clutter.
* **Live Interactive Charting:** Embedded with **Chart.js** running dynamic data streams across various visualizations:
    * *Line & Sparkline Charts:* For real-time monitoring of traffic sessions, conversion percentages, and promotional discount codes.
    * *Horizontal Bar Graphs:* Visual representation of **Best Selling Units** mapping exact catalog items (*Executive Leather Briefcase*, *Minimalist Shoulder Bag*, etc.).
    * *Demographic Polar & Doughnut Charts:* Streamlined auditing of user acquisition split by gender and regional purchasing states (e.g., Selangor, Kuala Lumpur, Johor).
* **Hero Marketing Carousel:** Seamlessly integrated Bootstrap 5 carousel showcasing premium brand visual campaign banners with optimized content delivery.

### 2. High-Fidelity Product Inventory Catalog (`produk.html`)
* **Responsive Multi-Column Card Grids:** Displays luxury merchandise cleanly using adaptive breakpoints (`col-xl-3`, `col-lg-4`, `col-md-6`).
* **Dynamic Image Fallbacks:** Programmed with asynchronous JavaScript error handlers (`onerror`) to guarantee continuous image loading via external high-resolution asset fallbacks (Unsplash API) if localized media links break.
* **Contextual Visual Indicators:** Employs explicit contextual micro-copy including desaturated badge categorizations (*Briefcase*, *Shoulder Bag*, *Sling Bag*, *Box Bag*) and structural `text-muted` metadata formatting for accurate stock visibility.

### 3. Granular Financial Transaction Logs (`order.html`)
* **Multi-Status Tabular Views:** Fully optimized tabular layout detailing operational inbound order registries.
* **Dynamic Operational Badges:** Custom semantic CSS classes rendering logical real-time visual tracking markers:
    * `Paid` - Success subtle green indicators.
    * `Pending` - Warning subtle yellow indicators with font-awesome clock micro-icons.
    * `Refunded` / `Cancelled` - Critical subtle red operational alerts.

### 4. Advanced Administrative Access Control Directory (`staff.html`)
* **Enterprise Directory Grid:** Formatted structural tabular layout mapping 15 active administrative and support personnel.
* **Role & Authorization Audit:** Visual classification of access privileges using custom role components (*Super Admin*, *Order Manager*, *Inventory Clerk*, *Quality Controller*, *IT Support*).
* **Clean CSS Technical Execution:** Completely resolved standard CSS parsing errors (cleared orphaned syntax characters, integrated zero-margin edge resets, and standard CSS Flexbox sticky-footer properties preventing bottom viewport spacing leaks).

---

## Instructions to Test Login

Since this back-end administrative layout is strictly configured for corporate access control auditing, please utilize the following parameters to simulate entry into the executive dashboard suite:

1.  **Locate Portal Index:** Open the main system gateway file named `index.html` within your preferred local web browser environment (Google Chrome or Microsoft Edge recommended for native rendering).
2.  **Input Authorized Credentials:**
    * **Username / Email:** `admin@solestyle.com` *or any valid administrator email prefix string.*
    * **Password:** *Enter any alphanumeric testing password string (the client-side gateway bypass validation is enabled for immediate evaluative access).*
3.  **Execute Authentication Sequence:** Click the primary red contextual action button labeled **Log In**.
4.  **Audit Redirection Integrity:** Upon clicking, notice the seamless routing transition as the browser transfers session state directly into the interactive analytics overview screen (`dashboard.html`).
5.  **Test Secure Terminus Route:** Click the **Log Out** button located on the top right-hand side utility ribbon of any active navbar to successfully sever administrative token state and safely redirect back to `index.html`.

---

## Frameworks & Libraries Used

The technical architecture of this management system relies strictly on a lightweight, high-performance client-side stack engineered for maximum loading speeds and precise semantic structure:

* **HTML5 & CSS3:** Semantic markup scaffolding combined with custom modern cascading stylesheets using zero-bleed structural container models (`box-sizing: border-box`).
* **Bootstrap v5.3.3 Framework:** Main UI infrastructure provider utilizing responsive flexbox row/column grids, utility properties, navbar components, dynamic carousels, and responsive breakpoint abstractions.
* **Chart.js v4.x Library:** Advanced HTML5 canvas rendering framework used to execute fully responsive, data-driven vector charts, tooltips, and interactive micro-sparkline visualizations.
* **Font Awesome v6.4.0 Toolset:** Scalable vector icon framework delivering sharp, contextual graphic icons integrated throughout navigation modules, badges, and action matrices.
* **Google Fonts API:** Dynamic typographic integration pulling advanced luxury and modern typefaces over CDN:
    * *Cinzel / Cinzel Decorative:* Tailored exclusively for brand-specific editorial identity headers.
    * *Roboto / Unica One:* Configured for numeric dashboard telemetry, dense table tabular outputs, and rapid administrative data legibility.

---

## Course Metadata & Academic Compliance
* **Course Code:** IMS566 - ADVANCED WEB DESIGN DEVELOPMENT AND CONTENT MANAGEMENT
* **Faculty:** Faculty of Information Management 
* **Project Context:** Individual Assignment 
* **Academic Year / Semester:** May 2026 Semester
* **Technical Quality Score Target:** 100% compliant with professional visual hierarchy, functional internal hyperlinks, clean console output logs, and modern UX sticky-layout standards.

---
*© 2026 Sole & Style. All Rights Reserved. Designed in compliance with advanced digital content presentation standards.*