# Nikhil Bhaviyavar

**0-to-1 Product Builder · Full-Stack & Ops** · Bengaluru, India  
`nikhilbhaviyavar@gmail.com` · `+91 9740615639` · [LinkedIn](https://linkedin.com/in/nikhilbhaviyavar)

I ideate, choose the right infrastructure stack per problem, design clean non-generic interfaces, and ship complete production software solo at high speed — combining full-stack engineering with **19 months of B2B sales & operations at Snapfind** and a **BBA in Logistics & Supply Chain**.

[![SimForge](https://img.shields.io/badge/SimForge-simforge.anvillabs.in-111827?style=flat-square)](https://simforge.anvillabs.in)
[![UniOS](https://img.shields.io/badge/UniOS-unios--erp.vercel.app-111827?style=flat-square)](https://unios-erp.vercel.app)
[![Tadka Kitchen OS](https://img.shields.io/badge/Open_Source-Tadka_Kitchen_OS-111827?style=flat-square&logo=github)](https://github.com/Spartanik117/tadka-kitchen)

---

### Shipped Systems

#### 1. [SimForge](https://simforge.anvillabs.in) — Browser 3D B-Rep CAD & 117-Model Physics Platform
*Solo end-to-end architecture, WebGL2 CAD engine, numerical solvers, auth, and billing.*
- **3D B-Rep CAD (`/cad`):** Parametric sketching, solid modeling, sheet metal, and `STEP / IGES / STL / DXF / 3MF / OBJ / glTF` export directly in the browser.
- **117 Coupled Systems (`/dyno`):** `110` coupled physics lessons (Mech/Aero, ECE/BMS, Civil) + `7` block circuits running deterministically via **Pyodide SciPy (`RK45 / BDF`)** + FastAPI at `₹0.00` marginal server compute.
- **STL Inertia Bridge & HIL:** `< 5 ms` signed-tetrahedron mesh extraction (`Mass`, `CG`, `Ixx / Iyy / Izz`) synced live into 2D controls, deterministic JSON netlists (`sf_sandbox_v1`), WebSerial MCU telemetry, and C++ (`.ino`) firmware export.
- **Production Stack:** `Next.js`, `React`, `TypeScript`, `Three.js / WebGL2`, `Python FastAPI`, `Google OAuth`, `Neon PostgreSQL (Drizzle ORM)`, single-session token revocation, `Razorpay`.

#### 2. [UniOS](https://unios-erp.vercel.app) — Headless Institutional ERP & Governed Remote MCP
- **21-Tool Remote MCP:** Built with `OAuth 2.1 PKCE`, `RFC 7591` dynamic client registration, Two-Phase Human Confirmations for mutations, and an immutable `SHA-256` audit ledger.
- **Edge Workflows:** `O(1)` edge state snapshots and `15-second` rotating classroom QR attendance.

#### 3. [Tadka Kitchen OS](https://github.com/Spartanik117/tadka-kitchen) *(Public Repo)* — Smart Recipe-to-Instamart MCP PWA
Live App: **[tadka-kitchen.vercel.app](https://tadka-kitchen.vercel.app)**
- Mobile-first PWA converting Indian recipes into exact shortfall Instamart carts via `@modelcontextprotocol/sdk` (`OAuth 2.0 + PKCE`), pack/waste SKU scoring, home pantry reconciliation, and hands-free timer Stove Mode (`Next.js 15`, `React 19`, `Neon PostgreSQL`).

#### 4. Bespoke UI/UX & Retail Operations Craft *(Private)*
- Designed editorial non-template web UIs, interactive ROI calculators, and **Store OS UI** retail floor concepts (Counter POS, Mobile Queue-Buster, Phone Scanner PWA, and Live Digital Twin workflows) backed by **Cloudflare Workers**, **D1 SQLite**, and integer-paise GST math (`24–72 hr` concept-to-edge turnarounds).

---

### Engineering Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend & 3D Graphics** | `Next.js 14–16 (App Router, RSC)`, `React 18/19`, `TypeScript`, `Tailwind CSS v4`, `Three.js / WebGL2`, `Recharts` |
| **Backend, Edge & Auth** | `Cloudflare Workers (D1, Durable Objects, R2)`, `Remote MCP`, `OAuth 2.1 PKCE`, `Python FastAPI`, `Razorpay` |
| **Data & Compute** | `Neon Serverless PostgreSQL`, `Drizzle ORM`, `NumPy / SciPy / Pyodide WASM`, `Gemini SDK` |

---

### Experience & Education

- **Business Development & Operations Executive — Snapfind (Delhi)** *(Feb 2024 – Oct 2025 · 19 mo)*  
  Closed `3+` B2B clients/month (`Plixlife`, `Meragi`, `Awfis`, `Perfora`, `Bluecopa`), managed Mailgun/Apollo/ClickUp pipelines, and built AI automation scripts for operational reporting.
- **Business Development Intern — Arbhu Enterprises (Bengaluru)** *(Nov 2022 – Jul 2023)*  
  Closed `3` international B2B distributor accounts across US & EU markets.
- **BBA in Logistics & Supply Chain Management** — Jain University, Bengaluru *(Aug 2025)* · Cambridge English B2 · English, Hindi, Kannada.
