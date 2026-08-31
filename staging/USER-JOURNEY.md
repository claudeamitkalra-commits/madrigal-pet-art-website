# EN / USD site — user journey (search → lead)

How a visitor is meant to move through the **Madrigal Pet Art English / USD** page — from discovery to a lead at WhatsApp or `contacto@madrigalpetart.com`.

**Today:** `staging.madrigalpetart.com` is `noindex,nofollow` (preview only).  
**Intended:** same page flow once the EN / USD build is public (indexable). Spanish / COP stays on the live apex site.

Rendered: [`user-journey.svg`](user-journey.svg) · [`user-journey.png`](user-journey.png)

![Search to lead journey for the EN/USD page](user-journey.png)

```mermaid
flowchart TB
  subgraph DISC["1 · Discovery"]
    direction LR
    G["Google"]
    AI["AI Overviews<br/>FAQ + LocalBusiness"]
    IG["Instagram<br/>@madrigalpetart"]
    REF["Referral"]
  end

  LAND["2 · Land — EN / USD page<br/>#hero · logo · Medellín &amp; New York Metro<br/>CTA: Commission yours → #contact<br/>Floating WhatsApp available immediately"]

  DISC --> LAND

  subgraph PAGE["3 · On-page flow — scroll order &amp; sticky nav"]
    direction TB
    A["#about — Vet / anesthesiologist · artist"]
    S["#services — Portraits · Sculptures · Prints<br/>tags: $550–$2,000 · from $150"]
    P["#gallery — Paintings<br/>Dogs &amp; cats · Other species · Flowers"]
    PR["#pricing — Sizes &amp; Pricing · NY Metro / US<br/>USD ranges · size chips · FAQ"]
    SC["#esculturas — Sculptures gallery"]
    PRO["#process — Consult → Deposit → Create → Deliver"]
    SH["#shipping — US handoff/ship · Colombia note"]
    C["#contact — WhatsApp · email · form"]

    A --> S --> P --> PR --> SC --> PRO --> SH --> C
  end

  LAND -->|"scroll or sticky nav"| A

  subgraph DEC["4 · Decision points on this page"]
    direction TB
    D1{"Portrait, sculpture,<br/>or prints?"}
    D2{"USD range OK?<br/>Portraits $550–$2,000<br/>Sculptures from $150"}
    D3{"FAQ clear?<br/>What · timeline · NY handoff · vet"}
    D4{"Ready to inquire?"}
    D1 --> D2 --> D3 --> D4
  end

  S --> D1
  P --> D1
  SC --> D1
  PR --> D2
  PR --> D3
  C --> D4

  subgraph CONV["5 · Conversion → lead"]
    direction TB
    WA["WhatsApp<br/>Contact CTA or floating button<br/>wa.me/573337586938"]
    EM["Email<br/>mailto:contacto@madrigalpetart.com"]
    FORM["Contact form<br/>Name · Email · Subject · Message<br/>+ optional photo attach"]
    FS["FormSubmit → contacto@madrigalpetart.com"]
    FORM --> FS
  end

  D4 --> WA
  D4 --> EM
  D4 --> FORM
  LAND -.->|"anytime"| WA
  PR -->|"Request your portrait"| C

  LEAD["6 · Lead arrives<br/>WhatsApp +57 333 758 6938<br/>and/or contacto@madrigalpetart.com<br/>optional pet photos for personal quote"]

  WA --> LEAD
  EM --> LEAD
  FS --> LEAD

  classDef soft fill:#FDF8F8,stroke:#B76E79,color:#3A2830;
  classDef rose fill:#F0DEDE,stroke:#956068,color:#3A2830;
  classDef plum fill:#B76E79,stroke:#956068,color:#fff;
  classDef deep fill:#956068,stroke:#3A2830,color:#fff;
  class G,AI,IG,REF soft;
  class LAND,A,S,P,PR,SC,PRO,SH,C rose;
  class WA,EM,FORM,FS plum;
  class LEAD deep;
```

## Legend — what each step is for

| Step | Purpose on *this* site | Where visitor / lead lands |
|------|------------------------|----------------------------|
| **1. Discovery** | Find the EN / USD offer via Google, AI answers (FAQ + LocalBusiness JSON-LD), Instagram, or referral. *Staging is noindex today; diagram shows the intended public journey.* | EN page URL (staging now; public EN URL later). COP stays on `madrigalpetart.com`. |
| **2. Land / hero** | Brand + offer in one screen; **Commission yours** jumps to Contact; floating WhatsApp can convert immediately. | `#hero` or WhatsApp chat. |
| **3. Page flow** | Real scroll order (also sticky nav): About → Services → Paintings → **Sizes & Pricing** → Sculptures → Process → Shipping → Contact. | Anchors `#about` `#services` `#gallery` `#pricing` `#esculturas` `#process` `#shipping` `#contact`. |
| **4. Decisions** | Portrait vs sculpture vs prints; whether **$550–$2,000** / **from $150** fits; FAQ (what she paints, 3–6 weeks, NY Metro handoff, veterinarian); then inquire. | Mostly `#services`, `#pricing` (+ FAQ), galleries, `#process`. |
| **5. Conversion** | WhatsApp, email, or form (optional photos via FormSubmit). Pricing CTA **Request your portrait** → `#contact`. Float works from any section. | `wa.me/573337586938` · `mailto:contacto@madrigalpetart.com` · FormSubmit to same inbox. |
| **6. Lead arrives** | Conversation with Alejandra for a personal quote — not a SKU checkout. | **WhatsApp +57 333 758 6938** and/or **contacto@madrigalpetart.com**. |

### Persistent shortcuts

- Sticky nav → jump without full scroll  
- Floating WhatsApp → convert from any section  
- Hero **Commission yours** + pricing **Request your portrait** → `#contact`  
- ES | EN → live Spanish / COP site for Colombia pricing; EN page stays USD range-only  
