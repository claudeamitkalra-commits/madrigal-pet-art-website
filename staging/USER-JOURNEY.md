# EN / USD site — user journey (search → lead)

Diagram of how a visitor is meant to move through the **Madrigal Pet Art English / USD** page — from discovery to a lead at WhatsApp or `contacto@madrigalpetart.com`.

**Today:** `staging.madrigalpetart.com` is `noindex,nofollow` (preview only).  
**Intended:** same page flow once the EN / USD build is public (indexable), with Spanish / COP remaining on the live apex site.

Rendered diagram: [`user-journey.svg`](user-journey.svg) · [`user-journey.png`](user-journey.png)

![Search to lead journey for the EN/USD page](user-journey.png)

```mermaid
flowchart TB
  %% ── Discovery ──
  subgraph DISC["1. Discovery"]
    direction TB
    G["Google search<br/>pet portrait / NY Metro / acrylic"]
    AI["AI Overviews / assistants<br/>FAQ + LocalBusiness schema"]
    IG["Instagram @madrigalpetart"]
    REF["Referral / word of mouth"]
  end

  LAND["2. Land on EN / USD page<br/>Hero · logo · Medellín &amp; New York Metro<br/>CTA: Commission yours → #contact<br/>+ floating WhatsApp always available"]

  G --> LAND
  AI --> LAND
  IG --> LAND
  REF --> LAND

  %% ── On-page scroll / nav ──
  subgraph PAGE["3. Page flow — scroll order &amp; nav anchors"]
    direction TB
    H["#hero — Hyperrealistic portraits &amp; polymer clay"]
    A["#about — Veterinarian / anesthesiologist · artist"]
    S["#services — Portraits · Sculptures · Prints<br/>range tags: $550–$2,000 · from $150"]
    P["#gallery — Paintings<br/>tabs: Dogs &amp; cats · Other species · Flowers"]
    PR["#pricing — Sizes &amp; Pricing · NY Metro / US<br/>USD ranges only · canvas size chips · FAQ"]
    SC["#esculturas — Sculptures gallery"]
    PRO["#process — Consult → Quote/deposit → Create → Deliver"]
    SH["#shipping — US handoff / ship · Colombia note"]
    C["#contact — WhatsApp · email · form"]

    H --> A --> S --> P --> PR --> SC --> PRO --> SH --> C
  end

  LAND --> H

  %% Nav shortcuts (skip ahead)
  NAV["Sticky nav shortcuts<br/>About · Services · Sizes &amp; Pricing · Paintings · Sculptures · Process · Contact"]
  LAND -.-> NAV
  NAV -.-> A
  NAV -.-> S
  NAV -.-> PR
  NAV -.-> P
  NAV -.-> SC
  NAV -.-> PRO
  NAV -.-> C

  %% ── Decisions ──
  subgraph DEC["4. Key decision points"]
    direction TB
    D1{"Portrait or sculpture<br/>or prints?"}
    D2{"Fits USD range?<br/>Portraits $550–$2,000<br/>Sculptures from $150"}
    D3{"FAQ clears doubts?<br/>What / how long / NY delivery / vet"}
    D4{"Ready to inquire?"}
  end

  S --> D1
  P --> D1
  SC --> D1
  D1 --> PR
  PR --> D2
  D2 --> D3
  D3 --> D4
  PRO --> D4
  C --> D4

  %% Early exits via persistent WhatsApp
  WA_FLOAT["Floating WhatsApp<br/>+57 333 758 6938"]
  LAND --> WA_FLOAT
  D4 -->|Yes · fastest| WA_FLOAT
  D2 -->|Still browsing| P
  D2 -->|Still browsing| SC
  D3 -->|Not yet| PRO

  %% ── Conversion ──
  subgraph CONV["5. Conversion paths → lead arrives"]
    direction TB
    WA["WhatsApp CTA<br/>Contact section or float<br/>wa.me/573337586938"]
    EM["Email CTA<br/>mailto:contacto@madrigalpetart.com"]
    FORM["Contact form<br/>Name · Email · Subject · Message<br/>optional photo attach"]
    FS["FormSubmit → contacto@madrigalpetart.com"]
    FORM --> FS
  end

  D4 -->|WhatsApp| WA
  D4 -->|Email| EM
  D4 -->|Form| FORM
  WA_FLOAT --> WA
  C --> WA
  C --> EM
  C --> FORM
  PR -->|Request your portrait| C

  %% ── Lead destination ──
  LEAD["6. Lead arrives<br/>WhatsApp chat with Alejandra<br/>and/or inbox: contacto@madrigalpetart.com<br/>optional pet photos attached"]

  WA --> LEAD
  EM --> LEAD
  FS --> LEAD

  classDef disc fill:#FDF8F8,stroke:#B76E79,color:#3A2830;
  classDef page fill:#F0DEDE,stroke:#956068,color:#3A2830;
  classDef dec fill:#fff,stroke:#B76E79,color:#3A2830;
  classDef conv fill:#B76E79,stroke:#956068,color:#fff;
  classDef lead fill:#956068,stroke:#3A2830,color:#fff;
  class G,AI,IG,REF disc;
  class H,A,S,P,PR,SC,PRO,SH,C page;
  class D1,D2,D3,D4 dec;
  class WA,EM,FORM,FS,WA_FLOAT conv;
  class LEAD lead;
```

## Legend — what each step is for

| Step | What it is | Where the visitor / lead lands |
|------|------------|--------------------------------|
| **1. Discovery** | How people find the EN / USD offer: Google, AI answers (FAQ + LocalBusiness JSON-LD), Instagram, or referral. *Staging is noindex today; this path is the intended public journey.* | Entry URL for the EN page (staging now; public EN URL later). Spanish / COP stays on `madrigalpetart.com`. |
| **2. Land / hero** | Brand proof in one screen: logo, “portraits & sculptures,” Medellín + New York Metro, primary **Commission yours** → `#contact`. Floating WhatsApp is available from the first pixel. | `#hero`, or immediately WhatsApp if they tap the float. |
| **3. Page flow** | Actual section order on scroll (also jumpable via sticky nav): About (vet/artist trust) → Services (offer + range tags) → Paintings gallery → **Sizes & Pricing** (NY Metro / US USD ranges + FAQ) → Sculptures gallery → Process → Shipping & handoff → Contact. | In-page anchors: `#about` `#services` `#gallery` `#pricing` `#esculturas` `#process` `#shipping` `#contact`. |
| **4. Decisions** | Concrete forks on *this* site: portrait vs sculpture vs prints; whether **$550–$2,000** / **from $150** feels right; FAQ (what she paints, timeline, NY Metro handoff, veterinarian background); then whether to inquire. | Mostly `#services`, `#pricing` (ranges + FAQ), galleries, `#process`. |
| **5. Conversion** | Three equal-intent paths from Contact (plus the float): **WhatsApp**, **email**, or **form** (subject + message + optional photos via FormSubmit). Pricing CTA **Request your portrait** also jumps to Contact. | `wa.me/573337586938` · `mailto:contacto@madrigalpetart.com` · FormSubmit post to the same inbox. |
| **6. Lead arrives** | Conversation starts with Alejandra — chat and/or email, often with reference photos for a personal quote (not a SKU checkout). | **WhatsApp +57 333 758 6938** and/or **contacto@madrigalpetart.com**. |

### Persistent shortcuts (not only linear scroll)

- Sticky nav → jump to any major section without finishing the full scroll.
- Floating WhatsApp → convert from any section.
- Hero **Commission yours** and pricing **Request your portrait** → `#contact`.
- ES | EN control → live Spanish / COP site (`madrigalpetart.com`) for Colombia pricing; EN page stays USD range-only.
