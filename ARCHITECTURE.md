---
**Document Version:** 1.0  
**Date:** 2023-10-27  
**Author:** Senior AI Systems Architect / Full-Stack Engineer / SEO Strategist / UX/UI Designer / DevOps Specialist / GitHub Engineer  
**Project:** Journey of Life - Pan-European Digital Ecosystem for Faith & Community Services  
**Repository:** `github journey-of-life-master-website`

---

## 1. Introduction

### 1.1 Purpose
This document defines the high-level architecture for the `journey-of-life-master-website` repository. It serves as the authoritative blueprint for the front-facing, multilingual marketing and user portal website. The architecture prioritizes **robustness**, **scalability**, **maintainability**, **GDPR compliance**, **SEO excellence**, and **seamless integration** with the core platform built on 1C-Bitrix CMS and Bitrix24 CRM.

### 1.2 Scope
This architecture details the frontend codebase structure, technology stack, development workflow, and integration points for the website. It specifically covers the 14 core pages (Home, About, Services, etc.) and ensures the frontend functions correctly within the 1C-Bitrix/Bitrix24 hosting and content management environment.

### 1.3 Context
The "Journey of Life" platform addresses the fragmented digital presence of 250k Catholic churches, 150k funeral homes, and 50k cemetery services across the EU. This website is the primary digital gateway, requiring a technically sound, compliant, and high-performing frontend to effectively communicate the platform's value and facilitate user engagement.

---

## 2. Architectural Overview

### 2.1 High-Level Design
The website architecture is **hybrid**, designed to work within the 1C-Bitrix/Bitrix24 ecosystem:

*   **Static Content Rendering:** Marketing pages (Home, About, Services, Blog) are primarily static HTML/CSS/JS, optimized for SEO and performance. Dynamic content (e.g., news from CMS) is integrated server-side or via client-side API calls where appropriate.
*   **Dynamic Interaction Layer:** Pages requiring user interaction (My Account, Booking Form, Donate) interface directly with the Bitrix24 CRM/API for authentication, data submission, and real-time updates.
*   **CMS Integration Hub:** The website consumes content (news, articles, static text translations) from the 1C-Bitrix CMS. This is primarily managed server-side within the Bitrix24 environment but may involve client-side API calls for specific dynamic data.
*   **CRM Interface Layer:** Handles user authentication, lead generation (Booking Form), and user portal functionality via Bitrix24 CRM integration.

### 2.2 Architectural Style
*   **Component-Based Architecture:** UI is broken down into reusable, encapsulated components (e.g., `Header`, `Hero`, `FeatureCard`, `FormSection`, `Footer`). This promotes maintainability and scalability.
*   **Progressive Enhancement:** Core content is accessible without JavaScript. JavaScript enhances the experience for interactive features.
*   **Separation of Concerns:** Clear separation between HTML structure, CSS styling (using BEM), and JavaScript behavior.

---

## 3. Technology Stack Rationale

| Layer          | Technology Choice       | Rationale                                                                 | Compliance/Security Note |
| :------------- | :---------------------- | :------------------------------------------------------------------------ | :----------------------- |
| **Frontend**   | HTML5, CSS3, ES2022     | Universal compatibility, performance, modern language features.           | Standard, secure baseline. |
| **CSS Methodology** | BEM (Block Element Modifier) | Ensures maintainable, scalable, and reusable CSS components.              | Prevents CSS cascade issues, improves consistency. |
| **Build Tool** | Vite                      | Fast, modern build tool with excellent HMR.                               | Secure dependency handling via npm. |
| **Icons**      | SVG Sprites / Icon Fonts | Scalable, accessible, customizable.                                       | SVGs are secure if source is trusted. |
| **Images**     | WebP (w/ fallbacks)       | Optimized format for performance.                                         | Standard, performant. |
| **Responsive** | Mobile-First CSS Grid/Flexbox | Ensures optimal experience across all devices.                            | Standard responsive practice. |
| **API Client** | Fetch API                 | Native browser API, standard for requests.                                | Secure when used with HTTPS (enforced). |
| **State Management** | Vanilla JS / Simple State Lib | Start simple, add complexity only when necessary.                        | Minimizes attack surface. |
| **Testing**    | Jest, Playwright          | Jest for units, Playwright for E2E testing.                               | Ensures code quality and functionality. |
| **Linter/Formatter** | ESLint, Prettier       | Ensures code quality, consistency, and reduces errors.                    | Improves maintainability. |
| **Deployment** | Integrated with Bitrix24 Hosting | Static assets deployed within the main platform environment.             | Critical for seamless integration and security posture. |

**Rationale for Vanilla JS Focus:** Given the tight integration with 1C-Bitrix/Bitrix24, a simpler, more predictable vanilla JS approach is chosen initially to avoid potential conflicts with the underlying CMS framework and to ensure maximum compatibility and control over integration points. Complexity will be added only as needed.

---

## 4. Core Architectural Decisions

### 4.1 Integration Strategy: Tight Coupling with Bitrix24
*   **Decision:** The website frontend is designed to operate within the 1C-Bitrix/Bitrix24 hosting and application environment.
*   **Rationale:** This ensures seamless access to CMS content, user authentication, CRM data, and existing workflows without complex external API dependencies or potential data synchronization issues. It leverages the robustness and features of the Bitrix24 platform directly.
*   **Impact:** The deployment process is tied to the Bitrix24 hosting infrastructure. Frontend code must be structured to work within the Bitrix24 framework (e.g., potentially using Bitrix24 components for dynamic content inclusion).

### 4.2 SEO Strategy: Hybrid Approach
*   **Decision:** Combine static HTML generation for marketing pages (potentially server-rendered within Bitrix24) with dynamic data fetching for real-time content (e.g., event listings).
*   **Rationale:** Static HTML provides excellent SEO performance for content-heavy pages. Dynamic data fetching allows for fresh, relevant content without rebuilding the entire site. This aligns with the need for high search visibility in the religious/community sector.
*   **Implementation:** Ensure server-side rendering or static site generation capabilities are leveraged where possible within the Bitrix24 environment for initial HTML output. Use JavaScript sparingly for enhancing static content.

### 4.3 Multilingual Implementation: URL Prefixes + CMS
*   **Decision:** Use language-specific URL prefixes (`/en/`, `/lt/`, `/ru/`) combined with content pulled from the 1C-Bitrix CMS for each language.
*   **Rationale:** URL prefixes are SEO-friendly and provide clear language indication. Leveraging the CMS for translated content ensures consistency and centralized management of translatable material.
*   **Compliance Note:** Ensures users can easily identify and access content in their preferred language, supporting accessibility and user choice, which aligns with GDPR principles of transparency and user control.

### 4.4 Security Posture: Defense in Depth
*   **Decision:** Implement security best practices at multiple layers (code, build, deployment, network).
*   **Rationale:** Handling data related to religious institutions and potentially donations requires a robust security posture. This includes preventing XSS, ensuring secure communication (HTTPS), and maintaining a clean, auditable codebase.
*   **Implementation:** Use Content Security Policy (CSP) headers, validate/sanitize all inputs, enforce HTTPS, keep dependencies updated, and rely on Bitrix24's security features for backend interactions.

### 4.5 Performance Optimization: Critical Path Focus
*   **Decision:** Prioritize optimization of the critical rendering path and minimize resource loading times.
*   **Rationale:** Performance directly impacts user experience and SEO rankings. A fast website is crucial for engaging the target audience effectively.
*   **Implementation:** Optimize images, minimize CSS/JS bundle sizes, leverage Vite's build optimizations, implement lazy loading, and ensure efficient hosting.

---

## 5. Compliance & Risk Management

### 5.1 GDPR Compliance
*   **Architecture Focus:** The architecture is designed to facilitate GDPR compliance by minimizing frontend data collection and storage, ensuring secure transmission (HTTPS), and enabling integration with a GDPR-compliant backend (Bitrix24 CRM/CMS).
*   **Key Points:**
    *   **Data Minimization:** The frontend collects only essential data via forms, passing it securely to the backend for processing.
    *   **Secure Transmission:** HTTPS is enforced for all communication.
    *   **Integration Trust:** The architecture assumes the backend (Bitrix24) handles sensitive data (user details, donations) according to GDPR. The frontend's role is secure interaction.
    *   **Consent Mechanism:** While primarily a backend concern, the architecture supports the potential integration of cookie consent mechanisms managed by Bitrix24 or a compliant frontend script.

### 5.2 Risk Mitigation
*   **Risk:** Dependency on 1C-Bitrix/Bitrix24 for core functionality.
    *   **Mitigation:** Thoroughly document integration points. Maintain close alignment with Bitrix24 updates and best practices.
*   **Risk:** Complex multilingual content management.
    *   **Mitigation:** Rely on Bitrix24's robust multilingual features. Implement clear content governance processes.
*   **Risk:** Security vulnerabilities in dependencies or code.
    *   **Mitigation:** Regular dependency audits (`npm audit`), code reviews, automated security scanning (if available), and adherence to secure coding practices.

---

## 6. Conclusion

This architecture provides a technically sound, compliant, and scalable foundation for the Journey of Life website. It balances modern frontend practices with the specific requirements and constraints of the 1C-Bitrix/Bitrix24 backend, ensuring a robust, high-performing, and user-centric digital gateway for the platform. The decisions made prioritize long-term maintainability, security, and seamless integration with the core ecosystem.
