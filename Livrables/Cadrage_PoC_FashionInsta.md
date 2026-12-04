# Fashion-Insta — AI PoC Scoping Document
### Mobile Clothing Recommendation Application
**Audience:** COMEX | **Owner:** Alicia, VP Product | **Cloud:** Microsoft Azure

---

## Slide 1 — Business Context

### Fashion-Insta at a Glance (2024)

| Metric | Value |
|---|---|
| Total Revenue (CA) | **€10.4 M** |
| Physical Stores | **11** |
| Annual E-commerce Visitors | **950,000 unique visitors** |
| Physical Stores Revenue | €5.2 M |
| E-commerce Rev

    Une présentation au format .pptx formalisant le PoC : 
enue | €5.2 M |
| Average Revenue per Store | ~€472,000 / year |

### Product Categories

| Category | Examples | Annual Revenue | Share |
|---|---|---|---|
| Trousers & Jeans | Slim jeans, wide jeans, tailored trousers | €2,800,000 | 27% |
| Shirts & Blouses | Formal shirts, patterned blouses | €2,000,000 | 19% |
| Jackets & Coats | Blazers, trench coats, long coats | €1,600,000 | 15% |
| T-shirts & Tops | Plain, printed, long-sleeve | €1,100,000 | 10.5% |
| Dresses & Skirts | Midi dresses, pleated skirts | €900,000 | 8.5% |
| Suits & Tailoring | Men's suits, women's tailoring | €700,000 | 6.5% |
| Accessories | Bags, belts, jewellery | €600,000 | 5.8% |
| Footwear | Sneakers, ankle boots, sandals | €400,000 | 3.8% |
| Lingerie | Basic sets, bodysuits | €300,000 | 3.9% |

### Style Portfolio
- **Urban Essentials** — versatile city & office pieces
- **Casual Chic** — comfortable yet elegant
- **Modern Professional** — light suits, tailored shirts
- **Streetwear** — graphic tees, oversized pieces
- **Feminine Bohemian** — flowing dresses, soft prints, natural colours

### Available Data
Each product reference has: multiple images (various angles, worn/unworn), a short description, a selling price, and style tags.

> ⚠️ **Data Challenge:** Data is **not centralised** in a single system. The Data Engineering team must cross-reference multiple sources. Extracting the full product data required **~3 Data Engineer days**.

---

## Slide 2 — Business Requirements

> Sourced from the workshop facilitated by Alicia — VP Product

### Feature 1 — Wardrobe-Based Recommendation

- The user must have a **named account** to access the recommendation tool.
- The user must be able to **take a photo** and build a collection of their clothes within the app.
- The algorithm must **propose matching items** from the catalogue based on the user's stored photos.
- The app must display the recommended item **overlaid on the user's photo** (virtual try-on) so they can judge it.
- The user must be able to **change the colour and style** of the recommended item (e.g. short-sleeve vs long-sleeve).

### Feature 2 — Style & Trend-Based Recommendation

- The user must be able to **define their favourite styles** from those offered by the app.
- The user must be able to **select favourite brands** from those sold by Fashion-Insta.
- The user must be able to **reference blogs, influencers, and trend websites**.
- The algorithm must **propose items based on user preferences** (styles, brands, blogs, etc.).
- The user must be able to **rate the relevance** of clothing suggestions.

### Feature 3 — GDPR & Personal Data Management

- Unsubscription from the recommendation service.
- Access to modify and delete personal data.
- Management of personal data retention duration.
- **Automatic data purge** after a maximum period of inactivity.
- User images must **not be used to train third-party LLMs**.

### Estimated Business Impact (Marketing Study)

| Lever | Estimated Gain | Horizon |
|---|---|---|
| E-commerce CA increase (app redirects to website) | **+14%** | 24 months |
| Physical store CA increase (new customer attraction) | **+4%** | 24 months |
| Target active users | **~400,000** users/year | At scale |

---

## Slide 3 — The AI Value Proposition

### Why AI — and Not a Traditional Approach?

| Traditional Approach | AI-Powered Approach |
|---|---|
| Manual filtering by category, colour, size | **Visual similarity** — understands style, cut, fabric from a photo |
| Requires manually tagged catalogue | Model learns from raw images — fewer editorial resources needed |
| Same recommendations for all users | **Personalised** at scale for 400,000 users |
| Cannot support virtual try-on | **Generative AI** (Stable Diffusion, VITON) enables virtual try-on |

### Measurable ROI Levers
- Higher **e-commerce conversion rate** (user sees the item on themselves before buying)
- **Reduced returns** (better visual expectation management)
- **Higher average basket** (cross-sell through styled recommendations)
- **Customer retention** (personalised experience, loyalty through the app)
- **Behavioural data** for marketing campaigns

---

## Slide 4 — PoC Scope

### ✅ In Scope — PoC

- Visual clothing recognition from a user photo (image embedding)
- Recommendation of similar items from the Fashion-Insta catalogue
- Evaluation of model relevance (technical + business metrics)
- Data pipeline: ingestion of product images and metadata
- REST API prototype returning recommendations
- Basic demo interface for business panel validation

### ❌ Out of Scope — PoC

- Mobile application development (frontend / UX)
- Virtual try-on (production phase)
- Blog & influencer-based recommendation
- User account management & authentication
- Full MLOps / production deployment & monitoring
- GDPR data management UI

> **Guiding Principle:** The PoC validates the **central AI/ML functionality** — visual similarity-based recommendation. This is the component without which the rest of the project cannot exist. The objective is to demonstrate technical feasibility quickly, with interpretable results for the COMEX.

---

## Slide 5 — Technical Approach

### Two Options — Compared

#### Option A — Recommended: Vision Embedding + Cosine Similarity

**Approach:**
Use a pre-trained vision model (e.g. **CLIP, ResNet-50, ViT**) to encode both user images and product images into vectors. Find the closest products by cosine similarity in a vector index (Azure AI Search).

| Pros | Cons |
|---|---|
| Pre-trained model available — minimal labelled data needed | Fine-tuning required for the fashion domain |
| Results quickly interpretable | Embedding quality depends on dataset diversity |
| Scales natively to Azure AI Search | — |
| Controlled compute cost | — |

#### Option B — Multimodal LLM (GPT-4o / Claude Vision)

**Approach:**
Send the image to a multimodal LLM which describes the clothing item in text, then perform a text-based search in the catalogue. The LLM can also interpret style preferences expressed in natural language.

| Pros | Cons |
|---|---|
| Zero-shot — no training required | High API cost per call at scale |
| Rich semantic understanding | User images sent to a third party → GDPR risk |
| Easily extensible to blogs/influencers | Higher latency |

> **Recommendation:** Start with **Option A** for the PoC. Integrate Option B as a complementary layer in the production phase for style description enrichment, using self-hosted models on Azure to avoid GDPR exposure.

### Training / Evaluation Data

| Source | Role |
|---|---|
| **Fashion-Insta catalogue** | ~840 product references, multi-angle images, style tags, prices |
| **DeepFashion / Polyvore / iMaterialist** | Public datasets for pre-training and fine-tuning diversity |
| **Synthetic test set** | Simulated user outfit photos to replicate real use cases |

---

## Slide 6 — Success Criteria

### Technical Metrics

| Metric | Target | Rationale |
|---|---|---|
| **Top-5 Precision** | ≥ 60% | At least 3 out of 5 recommendations judged relevant by an evaluator |
| **Recall@10** | ≥ 50% | Among the top 10 results, ≥ 50% match the style |
| **API Latency** | < 3 seconds | Acceptable response time for a mobile experience |
| **Pipeline Coverage** | 100% | All catalogue references successfully processed |

### Business Metrics

| Metric | Target |
|---|---|
| **Business Panel Score** | ≥ 3.5 / 5 — average relevance score from 5 buyers/stylists |
| **Style Accuracy** | System correctly distinguishes all 5 Fashion-Insta styles |
| **Price Coherence** | Recommendations within ±30% of the source outfit price range |
| **Data Privacy** | Zero user images transmitted to external LLMs |

### PoC Failure Condition

> If Top-5 Precision falls below **40%** after fine-tuning, or if API latency exceeds **5 seconds**, the PoC is considered **inconclusive**. A root-cause analysis will be conducted before reconsidering the approach.

---

## Slide 7 — PoC Timeline (10 Weeks)

```
Weeks   1──2──3──4──5──6──7──8──9──10
        [Phase 1][─── Phase 2 ────][Phase 3][P4]
```

### Phase 1 — Data & Architecture (Weeks 1–2)

**Deliverables:**
- Full catalogue extraction (images, tags, prices)
- Data exploration & cleaning report
- Public dataset selected and integrated
- Validated technical architecture

**Staffing:** Data Engineers ×2 · Data Scientist ×1 · Tech Lead ×1

---

### Phase 2 — Modelling (Weeks 3–6)

**Deliverables:**
- Image encoding pipeline (CLIP / ResNet fine-tuned)
- Azure AI Search vector index populated
- Model evaluation report (Precision Top-5, Recall@10)
- MLflow experiment tracking

**Staffing:** Data Scientists ×3 · Data Engineer ×1 · Tech Lead ×1

---

### Phase 3 — API & Demo (Weeks 7–9)

**Deliverables:**
- REST API deployed on Azure Functions
- Lightweight demo interface
- Load & latency tests
- Business panel validation session

**Staffing:** Data Scientist ×1 · Data Engineer ×1 · MLOps ×1 · Tech Lead ×1

---

### Phase 4 — Wrap-Up & Decision (Week 10)

**Deliverables:**
- Full PoC results report
- Go / No-Go recommendation
- Recommendations for the production phase

**Staffing:** Full team + Alicia (VP Product)

---

### Governance Instances

| Instance | Frequency | Participants |
|---|---|---|
| Weekly Copil | Every week | Alicia, Tech Lead, DS Lead |
| Business Expert Check-in | Bi-weekly | Business reps, DS team |
| Sprint Review (Phases 2 & 3) | Every 2 weeks | Full team |
| COMEX Final Presentation | Week 10 | COMEX, full team |

---

## Slide 8 — Cost Estimation & ROI

### Team Profiles & Day Rates

| Profile | Count | Day Rate |
|---|---|---|
| Data Scientist | 3 | €350 / day |
| Data Engineer | 2 | €370 / day |
| Tech Lead Data | 1 | €400 / day |
| MLOps Engineer | 1 | €360 / day |

---

### PoC Human Resource Cost — by Phase

> 1 week = 5 working days. Staffing rates reflect actual involvement per phase.

#### Phase 1 — Data & Architecture (Weeks 1–2 · 10 days)

| Profile | Count | Rate | Days (%) | Cost |
|---|---|---|---|---|
| Data Engineer | 2 | €370 | 10 days @ 100% | **€7,400** |
| Data Scientist | 1 | €350 | 10 days @ 100% | **€3,500** |
| Tech Lead Data | 1 | €400 | 10 days @ 100% | **€4,000** |
| **Phase 1 Subtotal** | | | | **€14,900** |

#### Phase 2 — Modelling (Weeks 3–6 · 20 days)

| Profile | Count | Rate | Days (%) | Cost |
|---|---|---|---|---|
| Data Scientist | 3 | €350 | 20 days @ 100% | **€21,000** |
| Data Engineer | 1 | €370 | 10 days @ 50% | **€3,700** |
| Tech Lead Data | 1 | €400 | 10 days @ 50% | **€4,000** |
| **Phase 2 Subtotal** | | | | **€28,700** |

#### Phase 3 — API & Demo (Weeks 7–9 · 15 days)

| Profile | Count | Rate | Days (%) | Cost |
|---|---|---|---|---|
| Data Scientist | 1 | €350 | 15 days @ 100% | **€5,250** |
| Data Engineer | 1 | €370 | 15 days @ 100% | **€5,550** |
| MLOps Engineer | 1 | €360 | 15 days @ 100% | **€5,400** |
| Tech Lead Data | 1 | €400 | 7.5 days @ 50% | **€3,000** |
| **Phase 3 Subtotal** | | | | **€19,200** |

#### Phase 4 — Wrap-Up & Decision (Week 10 · 5 days)

| Profile | Count | Rate | Days (%) | Cost |
|---|---|---|---|---|
| Tech Lead Data | 1 | €400 | 5 days @ 100% | **€2,000** |
| Data Scientist | 3 | €350 | 2.5 days @ 50% | **€2,625** |
| MLOps Engineer | 1 | €360 | 2.5 days @ 50% | **€900** |
| Data Engineer | 2 | €370 | 1.25 days @ 25% | **€925** |
| **Phase 4 Subtotal** | | | | **€6,450** |

---

### Total PoC Cost Summary

| Cost Category | Best Case | Base Case | Worst Case |
|---|---|---|---|
| **Human Resources (man-days)** | €60,000 | **€69,250** | €83,000 |
| Azure ML Compute (GPU — fine-tuning) | €400 | €600 | €1,200 |
| Azure AI Search (standard, 3 months) | €600 | €750 | €900 |
| Azure Blob Storage (images, 3 months) | €20 | €30 | €60 |
| Azure Functions (API calls) | €30 | €50 | €100 |
| **Total Technology Costs** | **€1,050** | **€1,430** | **€2,260** |
| **TOTAL PoC** | **~€61,050** | **~€70,680** | **~€85,260** |

> One-shot cost. No recurring infrastructure cost during PoC phase (non-production environment).

---

### ROI Estimation

**Revenue baseline (2024):**
- CA Web: €5,200,000 · CA Physical: €5,200,000

**Projected gains (Marketing estimates):**

| Lever | Annual Gain at Steady State |
|---|---|
| +14% CA Web (app redirects to site) | **+€728,000 / year** |
| +4% CA Physical (new customer attraction) | **+€208,000 / year** |
| **Total Annual Gain** | **~€936,000 / year** |

**Cumulative P&L projection:**

| Period | Investment | Revenue Gain | Cumulative Balance |
|---|---|---|---|
| Year 0 — PoC | -€71,000 | €0 | **-€71,000** |
| Year 1 — Build & Deploy | -€300,000 (est.) | +€200,000 (partial ramp) | **-€171,000** |
| Year 2 — Full operation | -€50,000 (recurring tech) | +€936,000 | **+€715,000** |
| Year 3 — Scale-up (400k users) | -€70,000 (infra scale) | +€936,000 | **+€1,581,000** |

> Break-even estimated around **Month 18–20** post PoC approval.
> Conservative assumption: gains start only once the app is live (Month 12 onwards).

---

## Slide 9 — GDPR & Data Privacy Risks

> ⚠️ The DPO will be present at COMEX. The solution must guarantee that user personal data — particularly images — will **not be used to train third-party LLMs**.

### Key GDPR Principles Applied

| Principle | Application |
|---|---|
| **Data Minimisation** | Collect only the photos strictly needed for recommendation — no facial biometrics |
| **Privacy by Design** | Anonymisation integrated into the pipeline from the PoC phase onwards |
| **Transparency** | Explicit, revocable user consent for image use clearly stated in privacy policy |
| **Right to Erasure** | In-app interface for account deletion, data download (DSAR), and unsubscription |

### Risk Register

| Risk | Description | Mitigation | Level |
|---|---|---|---|
| **Images → Third-party LLM** | User photos sent to an external API without explicit consent | Use self-hosted models on Azure (CLIP, ViT). If external LLM used, anonymise image before sending. | 🔴 High |
| **Unsecured photo storage** | Photos stored without encryption or access control | AES-256 encryption at rest (Azure Blob Storage), access via temporary SAS tokens | 🔴 High |
| **Unlimited data retention** | Photos and usage history kept indefinitely | Automatic retention policy: purge after N months of inactivity (user-configurable) | 🟡 Medium |
| **No right to erasure** | User cannot easily delete their data | GDPR interface in-app: account deletion, data download, unsubscription | 🟡 Medium |
| **Behavioural profiling** | Cross-referencing browsing, purchase, and photo history = sensitive profiling | Data siloing, granular consent, clear privacy policy | 🟢 Low |

### Where to Implement Anonymisation (in the System Design)

- **At ingestion** — strip EXIF metadata from user photos (location, device info)
- **Before inference** — crop to clothing item only, remove background with segmentation
- **At API boundary** — if external LLM is called, send only the cropped, anonymised image patch

---

## Slide 10 — Roadmap & Next Steps

### What the PoC Validates

- ✅ Feasibility of visual similarity-based recommendation
- ✅ Fashion-Insta catalogue as a usable data foundation
- ✅ Acceptable performance (latency < 3s, precision ≥ 60%)
- ✅ Scalable Azure architecture for production
- ✅ GDPR compliance from day one

### COMEX Commitments Requested

| Ask | Detail |
|---|---|
| **Budget approval** | PoC phase budget: **~€71k base case** (see cost estimation slide) |
| **Catalogue access** | Full access to product image catalogue |
| **Team mobilisation** | 7 Data profiles allocated for 10 weeks |
| **Business testers** | 5 buyers / stylists available for validation (Weeks 8–9) |
| **Azure environment** | Provisioned before Week 1 |

### Roadmap Beyond the PoC

| Horizon | Phase | Key Milestones |
|---|---|---|
| **Now → Week 10** | PoC | Visual recommendation · COMEX Go/No-Go |
| **Weeks 11–30** | Phase 1 Production | Full system design · Virtual try-on · Scalable pipeline |
| **Weeks 31–52** | Mobile App Deployment | MLOps & monitoring · Full GDPR implementation |
| **Year 2** | Scale-up | 400k users · Trend & blog-based recommendation · +14% CA Web measured |

---

> *Document prepared for Fashion-Insta COMEX · Owner: VP Product Alicia · Infrastructure: Microsoft Azure*
