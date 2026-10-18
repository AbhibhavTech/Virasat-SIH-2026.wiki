# 🏛️ Virasat (2026) — Project Wiki
Welcome to the official documentation and knowledge base for **Virasat**, an intelligent, map-driven Indian heritage and cultural discovery platform built for the **Smart India Hackathon (SIH) 2026** under the theme **Tourism / Heritage & Culture**.
---
## 🌟 Project Vision & Problem Statement
India possesses one of the world's richest cultural landscapes, spanning thousands of years of living heritage, architectural marvels, and diverse indigenous traditions. However, travelers and researchers frequently face:
1. **Scattered & Unverified Information**: Inconsistent opening hours, entry rules, and authentic history across multiple sources.
2. **Transit & Routing Gaps**: Lack of integrated guidance connecting national heritage sites with multimodal transport (rail, metro, regional transit).
3. **Language Barriers**: Limited native-language discovery across India's constitutional languages.
**Virasat** solves this by unifying verified ASI/UNESCO datasets, interactive GIS mapping, multimodal transit estimation, 3D digital preservation, and an AI-powered conversational concierge into a single high-performance platform.
---
## 🚀 Key Modules & Capabilities
### 1. 🏛️ Authoritative Heritage Database
- **45 Verified High-Value Sites**: Built with strict authenticity checks, verified UNESCO status (`inscribed`, `part_of_inscribed`, `tentative`, `not_listed`), and ASI protection tags.
- **Sectioned Deep-Dive**: 4 structured info cards (*Origins & History*, *Beauty & Atmosphere*, *Architecture & Highlights*, *Famous For*) with expandable views.
- **5-Point Quick Facts**: Instant glance at Location, Era, Builder, Site Type, and UNESCO classification.
- **Visitor Guidance**: Practical visitor rules, photography tips, and vertical chronological timelines.
### 2. 🗺️ Interactive Geospatial Map (GIS)
- Leaflet-powered responsive India map with state borders, monument pins, and regional tourism clusters.
- Filter by category: Forts, Caves, Temples, Living Heritage, Natural Parks, and Hidden Gems.
### 3. 🚆 Multimodal Transit & Corridor Engine
- Mapped Indian Railways track corridors, airport hubs, and local transit.
- Direct redirection to official booking portals (IRCTC) and verified fare/duration estimates.
### 4. 🤖 Grounded AI Concierge (Virasat AI / Astra)
- Context-aware travel assistant grounded in real tourism datasets without open-domain hallucinations.
- 8-turn verified dialogue capabilities for custom multi-day itinerary generation, budget re-optimization, and hidden gem recommendations.
### 5. 🌐 23 Languages with RTL Support
- Complete UI and content localization support across English and 22 Eighth Schedule Indian languages.
- Native Right-to-Left (RTL) layout switching for Urdu, Kashmiri, and Sindhi.
### 6. 🦺 Safety, 24x7 SOS & Living Heritage Marketplace
- Tourist emergency safety guidelines and one-tap emergency helpline directory.
- Promotion of regional GI-tagged crafts and traditional artisan communities.
---
## 🛠️ Tech Stack Overview
| Layer | Technologies & Tools |
| :--- | :--- |
| **Frontend** | React 18, TypeScript, Tailwind CSS, Vite, Lucide Icons |
| **Mapping & 3D** | Leaflet, Three.js (WebGL rendering) |
| **Backend & APIs** | Node.js, Express, TypeScript, RESTful Services |
| **Data & Storage** | PostgreSQL with relational schema, SQLite / JSON fallback store |
| **AI Engine** | Local intent engine, semantic knowledge retrieval, tool safety policies |