# EN / USD site — user journey (search → lead)

How a visitor is meant to move through the **Madrigal Pet Art English / USD** experience — from discovery to a lead at WhatsApp or `contacto@madrigalpetart.com`.

**Today:** staging pages are `noindex,nofollow` (preview only).  
**Intended:** same flows once EN / USD is public. Spanish / COP stays on the live apex site.

**Two entry surfaces**

| Surface | Path | Role |
|---------|------|------|
| Full EN brochure | `index.html` | Search / Instagram / general browse — full galleries |
| Partner short path | [`memorial.html`](memorial.html) | Pet-loss / memorial partners, soft outreach, ads later |

Rendered: [`user-journey.svg`](user-journey.svg) · [`user-journey.png`](user-journey.png)

![Search to lead journey including partner short path](user-journey.png)

```mermaid
flowchart TB
  subgraph DISC["1 · Discovery"]
    direction LR
    G["Google / AI Overviews"]
    IG["Instagram"]
    REF["General referral"]
    PART["Partner / memorial referral<br/>Paws at Peace · AMC Social Work<br/>Bideawee · soft outreach"]
  end

  FULL["2a · Full EN page<br/>index.html · #hero<br/>Tell me about your pet"]
  SHORT["2b · Partner short path<br/>memorial.html<br/>Likeness made with care"]

  G --> FULL
  IG --> FULL
  REF --> FULL
  PART --> SHORT
  FULL -->|"Memorial &amp; gifts nav / services lane"| SHORT

  subgraph PAGE["3a · Full page scroll"]
    direction TB
    A["About → Services → Paintings"]
    PR["Sizes &amp; Pricing · FAQ"]
    SC["Sculptures → Process → Shipping"]
    C1["Contact"]
    A --> PR --> SC --> C1
  end

  subgraph SHORTF["3b · Short path only"]
    direction TB
    SH["Hero · NY Metro handoff early"]
    SW["Curated work · proof strip"]
    SK["Calm memorial / gift block"]
    SR["USD ranges · tight FAQ"]
    C2["Contact"]
    SH --> SW --> SK --> SR --> C2
  end

  FULL --> A
  SHORT --> SH

  subgraph DEC["4 · Decisions"]
    D1{"Portrait or keepsake?"}
    D2{"USD range OK?<br/>$550–$2,000 / from ~$150"}
    D3{"Ready to inquire?"}
    D1 --> D2 --> D3
  end

  PR --> D1
  SR --> D1
  SK --> D1

  subgraph CONV["5 · Conversion → lead"]
    WA["WhatsApp +57 333 758 6938"]
    EM["Email contacto@"]
    FORM["Short form + optional photos"]
  end

  D3 --> WA
  D3 --> EM
  D3 --> FORM
  FULL -.->|"float anytime"| WA
  SHORT -.->|"float anytime"| WA

  LEAD["6 · Lead arrives<br/>WhatsApp and/or contacto@madrigalpetart.com"]
  WA --> LEAD
  EM --> LEAD
  FORM --> LEAD

  classDef soft fill:#FDF8F8,stroke:#B76E79,color:#3A2830;
  classDef rose fill:#F0DEDE,stroke:#956068,color:#3A2830;
  classDef partner fill:#fff3cd,stroke:#B76E79,color:#3A2830;
  classDef plum fill:#B76E79,stroke:#956068,color:#fff;
  classDef deep fill:#956068,stroke:#3A2830,color:#fff;
  class G,IG,REF soft;
  class PART,SHORT,SHORTF,SH,SW,SK,SR,C2 partner;
  class FULL,A,PR,SC,C1 rose;
  class WA,EM,FORM plum;
  class LEAD deep;
```

## Legend — what each step is for

| Step | Purpose | Where visitor / lead lands |
|------|---------|----------------------------|
| **1. Discovery** | Organic search / AI / Instagram / general referral **or** partner memorial referral (Paws at Peace, AMC Social Work, Bideawee, future soft ads). | Full EN URL **or** `memorial.html` short path. |
| **2a. Full land** | Brochure hero on `index.html` — **Tell me about your pet** + soft link to memorial short path. | `#hero` → full scroll or WhatsApp float. |
| **2b. Partner land** | Short-path hero: vet + hyperreal acrylic + Medellín & NY Metro; **in-person NY Metro handoff** called out early; primary CTA **Tell me about your pet**. | `memorial.html#hero`. |
| **3a. Full flow** | About → Services → Paintings → Pricing/FAQ → Sculptures → Process → Shipping → Contact. Full galleries kept. | Anchors on `index.html`. |
| **3b. Short flow** | Proof strip → curated 6 works → calm memorial/gift block → USD ranges → tight FAQ → contact. No 8-section brochure. | Sections on `memorial.html`. |
| **4. Decisions** | Portrait vs keepsake; **$550–$2,000** / **from about $150**; 50% to begin; ~3–6 weeks; memorial OK. | Pricing + calm block + FAQ. |
| **5. Conversion** | WhatsApp, email, or short form (optional photos). Float available on both pages. | `wa.me/573337586938` · `contacto@madrigalpetart.com`. |
| **6. Lead arrives** | Personal quote conversation — not SKU checkout. Soft tone; no urgency. | WhatsApp and/or inbox. |

### Persistent shortcuts

- Full site sticky nav includes **Memorial & gifts** → `memorial.html`
- Short path nav → Recent work · Keepsakes · Pricing · FAQ · Contact (+ link back to full site)
- Floating WhatsApp on both pages
- ES | EN / footer links → live Spanish COP site for Colombia pricing  
