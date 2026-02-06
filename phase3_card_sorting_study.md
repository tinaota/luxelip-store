# Phase 3: Card Sorting Study Plan
## Information Architecture for Multi-Brand Lipstick & Makeup Store

---

## 1. Research Objective

**Decision this informs:** How should we structure the product catalog, navigation, and category hierarchy so users can find lipstick/makeup across multiple brands intuitively?

**Research Questions:**
- How do users mentally categorize lipstick and makeup products?
- Do users think brand-first, product-first, or attribute-first?
- What category labels make sense to users (vs. industry jargon)?
- How should filters and facets be structured?

---

## 2. Study Design: Two-Part Approach

### Part A: Open Card Sort (Discovery)
- **Purpose:** Understand how users naturally group makeup products
- **Participants:** 25-30 users
- **What happens:** Users sort product cards into groups THEY create and name

### Part B: Tree Test (Validation)
- **Purpose:** Validate the proposed navigation structure built from Part A findings
- **Participants:** 50+ users
- **What happens:** Users find specific products in a text-only site structure

---

## 3. Part A: Open Card Sort

### Card Set (50 cards)

Cards represent real product types, brands, and attributes users will encounter on the site.

#### Product Cards (30 cards)

| # | Card Label | Notes |
|---|---|---|
| 1 | Matte Lipstick | Finish type |
| 2 | Satin Lipstick | Finish type |
| 3 | Glossy Lipstick | Finish type |
| 4 | Lip Gloss | Product type |
| 5 | Lip Liner | Product type |
| 6 | Lip Stain | Product type |
| 7 | Lip Oil | Product type |
| 8 | Lip Balm (Tinted) | Product type |
| 9 | Lip Plumper | Product type |
| 10 | Lip Kit (Lipstick + Liner Set) | Bundle |
| 11 | Liquid Lipstick | Format type |
| 12 | Bullet Lipstick | Format type |
| 13 | Crayon Lipstick | Format type |
| 14 | Red Lipstick | Shade family |
| 15 | Nude Lipstick | Shade family |
| 16 | Pink Lipstick | Shade family |
| 17 | Berry/Plum Lipstick | Shade family |
| 18 | Brown Lipstick | Shade family |
| 19 | Bold/Dark Lipstick | Shade family |
| 20 | Everyday/MLBB Lipstick | Use case |
| 21 | Long-Wear Lipstick | Benefit |
| 22 | Hydrating/Moisturizing Lipstick | Benefit |
| 23 | Transfer-Proof Lipstick | Benefit |
| 24 | Vegan Lipstick | Certification |
| 25 | Cruelty-Free Lipstick | Certification |
| 26 | Clean Beauty Lipstick | Certification |
| 27 | Drugstore/Affordable Lipstick | Price tier |
| 28 | Luxury/High-End Lipstick | Price tier |
| 29 | Mini/Travel Size Lipstick | Size |
| 30 | Lipstick Gift Set | Occasion |

#### Brand Cards (10 cards)

| # | Card Label | Category |
|---|---|---|
| 31 | MAC Cosmetics | Prestige |
| 32 | Fenty Beauty | Prestige/Inclusive |
| 33 | Charlotte Tilbury | Luxury |
| 34 | Maybelline | Drugstore |
| 35 | NYX Professional | Drugstore/Pro |
| 36 | Rare Beauty | Celebrity/Prestige |
| 37 | ColourPop | Affordable/Trendy |
| 38 | NARS | Prestige |
| 39 | e.l.f. Cosmetics | Budget |
| 40 | Pat McGrath Labs | Luxury |

#### Contextual Cards (10 cards)

| # | Card Label | Context |
|---|---|---|
| 41 | Best Sellers | Curation |
| 42 | New Arrivals | Recency |
| 43 | On Sale / Deals | Price |
| 44 | Trending on TikTok | Social proof |
| 45 | Editor's Picks | Expert curation |
| 46 | Wedding/Bridal Makeup | Occasion |
| 47 | Office/Work Appropriate | Occasion |
| 48 | Date Night Looks | Occasion |
| 49 | Lipstick for Dark Skin Tones | Skin-tone based |
| 50 | Lipstick for Fair Skin Tones | Skin-tone based |

### Instructions for Participants

> "Imagine you're organizing an online makeup store that sells lipstick from many different brands. Below are 50 cards representing different products, brands, and features this store might carry.
>
> **Your task:** Group these cards in whatever way makes sense to YOU. You can create as many or as few groups as you like. When you're done, give each group a name that describes what's in it.
>
> There are no right or wrong answers. We want to understand how YOU think about these products."

### Analysis Plan for Open Card Sort

1. **Similarity Matrix:** Calculate how often each pair of cards was grouped together
2. **Dendrogram:** Hierarchical cluster analysis to visualize natural groupings
3. **Category Labels:** Analyze participant-generated names for common language
4. **Key Questions to Answer:**
   - Do users group by product type, brand, attribute, or occasion?
   - Where do brand cards end up -- separate or mixed into product groups?
   - How do users label shade-based vs. finish-based vs. benefit-based groups?
   - Are contextual cards (best sellers, trending) grouped together or spread out?

### Expected Grouping Hypotheses

| Hypothesis | What It Would Mean for IA |
|---|---|
| Users group by PRODUCT TYPE (lipstick, gloss, liner) | Product-first navigation is primary |
| Users group by BRAND | Brand-first navigation needed prominently |
| Users group by SHADE FAMILY (reds, nudes, pinks) | Shade browsing is a key discovery path |
| Users group by OCCASION (work, date, wedding) | Occasion-based collections are valuable |
| Users group by ATTRIBUTE (long-wear, hydrating) | Benefit-based filtering is critical |
| Mixed grouping patterns | Hybrid navigation with multiple entry points |

---

## 4. Part B: Tree Test

### Proposed Navigation Tree (to validate)

Based on competitive analysis + interview findings, test this structure:

```
Home
├── Lips
│   ├── Lipstick
│   │   ├── Matte
│   │   ├── Satin & Cream
│   │   ├── Glossy & Sheer
│   │   └── Liquid Lipstick
│   ├── Lip Gloss
│   ├── Lip Liner
│   ├── Lip Stain & Tint
│   ├── Lip Oil & Balm
│   ├── Lip Plumper
│   └── Lip Kits & Sets
│
├── Shop by Brand
│   ├── MAC Cosmetics
│   ├── Fenty Beauty
│   ├── Charlotte Tilbury
│   ├── Maybelline
│   ├── NYX Professional
│   ├── Rare Beauty
│   ├── ColourPop
│   ├── NARS
│   ├── e.l.f. Cosmetics
│   ├── Pat McGrath Labs
│   └── View All Brands (A-Z)
│
├── Shop by Shade
│   ├── Reds & Berries
│   ├── Pinks & Mauves
│   ├── Nudes & Browns
│   ├── Plums & Darks
│   ├── Corals & Peaches
│   └── Bold & Unconventional
│
├── Shop by Concern
│   ├── Long-Lasting & Transfer-Proof
│   ├── Hydrating & Moisturizing
│   ├── Plumping
│   ├── Clean & Vegan
│   └── Fragrance-Free
│
├── Curated
│   ├── Best Sellers
│   ├── New Arrivals
│   ├── Trending Now
│   ├── Editor's Picks
│   ├── Under $15
│   └── Gift Sets
│
├── Shop by Occasion
│   ├── Everyday / Work
│   ├── Date Night
│   ├── Bridal & Wedding
│   ├── Festival & Party
│   └── No-Makeup Makeup
│
├── Shade Finder
│   └── (Interactive shade matching tool)
│
└── Sale
```

### Tree Test Tasks (10 tasks)

Participants navigate the text-only tree to find where they'd go for each scenario.

| # | Task (Scenario) | Expected Path | What It Tests |
|---|---|---|---|
| 1 | "You want to buy a MAC matte lipstick." | Shop by Brand > MAC / Lips > Lipstick > Matte | Brand vs. product-first navigation |
| 2 | "You're looking for a nude lipstick for everyday wear." | Shop by Shade > Nudes & Browns / Lips > Lipstick | Shade-based discovery |
| 3 | "You want a lipstick that won't come off during a long workday." | Shop by Concern > Long-Lasting | Benefit-based navigation |
| 4 | "You're looking for a cruelty-free lip gloss." | Shop by Concern > Clean & Vegan / Lips > Lip Gloss | Cross-category filtering |
| 5 | "You want to see what lipsticks are currently popular." | Curated > Best Sellers / Trending Now | Curation discovery |
| 6 | "You need a lipstick for your friend's wedding." | Shop by Occasion > Bridal & Wedding | Occasion-based shopping |
| 7 | "You want to find a red lipstick under $15." | Shop by Shade > Reds & Berries / Curated > Under $15 | Price + shade intersection |
| 8 | "You want to try a lip oil -- you've never used one before." | Lips > Lip Oil & Balm | Product type navigation |
| 9 | "You want to find the right shade for your skin tone." | Shade Finder | Tool discoverability |
| 10 | "You're looking for a lipstick gift set for your mom." | Curated > Gift Sets / Lips > Lip Kits & Sets | Gift shopping path |

### Tree Test Metrics

| Metric | Target | What It Tells Us |
|---|---|---|
| **Overall Success Rate** | > 75% | Can users find things? |
| **Directness** | > 60% found without backtracking | Is the path intuitive? |
| **Time to Complete** | < 30 seconds per task | Is the structure efficient? |
| **First Click Accuracy** | > 65% | Is the top-level navigation clear? |
| **Problem Areas** | Tasks with < 50% success | Where the IA is broken |

---

## 5. Participant Recruitment

### Screener (Both Studies)

**Same screener as Phase 1 interviews** with lighter criteria:

- Must purchase makeup online at least once every 6 months
- Must have bought lipstick/lip products in the past year
- Age 18-55
- Mix of skin tones and expertise levels

### Sample Sizes

| Study | Minimum | Ideal | Recruitment Target |
|---|---|---|---|
| Open Card Sort | 20 | 30 | 35 (account for drop-off) |
| Tree Test | 40 | 50+ | 60 |

### Recruitment Channels
- Online panel (Optimal Workshop recruitment, UserTesting)
- Beauty community forums and groups
- Social media ads targeting beauty/makeup interests
- Email list (if available)

### Incentive
- Card sort: $15-20 (takes ~15-20 minutes)
- Tree test: $10-15 (takes ~10 minutes)
- Combined: $25 if participant does both

---

## 6. Tools

| Activity | Recommended Tool | Alternative |
|---|---|---|
| Open Card Sort | Optimal Workshop (OptimalSort) | Maze, UXtweak |
| Tree Test | Optimal Workshop (Treejack) | UXtweak, PlaybookUX |
| Analysis | Optimal Workshop built-in analysis | Excel/Sheets for manual analysis |
| Dendrogram | Optimal Workshop auto-generated | R or Python for custom analysis |

---

## 7. Timeline

| Activity | Timeline | Owner |
|---|---|---|
| Finalize card set (review with team) | Day 1 | Researcher |
| Set up open card sort in tool | Day 2 | Researcher |
| Pilot test with 2-3 people | Day 3 | Researcher |
| Launch open card sort | Day 4 | Researcher |
| Collect responses (keep open 5-7 days) | Days 4-10 | Self-serve |
| Analyze card sort results | Days 11-12 | Researcher |
| Build proposed tree from results | Day 13 | Researcher + Designer |
| Set up tree test in tool | Day 14 | Researcher |
| Pilot tree test with 2-3 people | Day 15 | Researcher |
| Launch tree test | Day 16 | Researcher |
| Collect responses (keep open 5-7 days) | Days 16-22 | Self-serve |
| Analyze tree test results | Days 23-24 | Researcher |
| Final IA recommendations report | Day 25 | Researcher |

---

## 8. Deliverables

1. **Card Sort Analysis Report**
   - Similarity matrix and dendrogram
   - Natural category clusters with user-generated labels
   - Key insight: How users mentally organize makeup products

2. **Proposed Information Architecture**
   - Category tree refined from card sort data
   - Navigation labels using user language (not industry jargon)

3. **Tree Test Results Report**
   - Task-by-task success rates and directness scores
   - Problem areas requiring IA revision
   - First-click heatmaps per task

4. **Final IA Recommendation**
   - Validated navigation structure
   - Filter/facet priority recommendations
   - Known trade-offs and areas needing further testing

---

## 9. Success Criteria

The IA is validated when:
- [ ] 8 of 10 tree test tasks achieve > 70% success rate
- [ ] Average directness score is > 60%
- [ ] No task has < 50% success (indicates structural failure)
- [ ] First-click accuracy on top-level categories > 65%
- [ ] User-generated labels from card sort align with proposed navigation labels
