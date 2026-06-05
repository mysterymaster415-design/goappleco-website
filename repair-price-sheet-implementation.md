# Phone Repair Price Sheet — Claude Code Implementation Guide

## What to build
A phone repair pricing page displaying all iPhone and iPad repair prices, organized by model series. Prices are shown in cards grouped by series (XR/XS, 11, 12, 13, 14, 15, 16, iPad). Updated prices are highlighted in orange.

---

## Data

Use this exact pricing data as your source of truth:

```js
const repairData = [
  {
    series: "iPhone XR & XS Series",
    models: [
      {
        name: "iPhone XR",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 70, updated: true },
          { type: "Battery Replacement", price: 49.99 },
          { type: "Charging Port", price: 49.99 },
          { type: "Rear Camera", price: 85 },
        ],
      },
      {
        name: "iPhone Xs Max",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 80 },
          { type: "Battery Replacement", price: 48 },
          { type: "Charging Port", price: 68 },
          { type: "Rear Camera", price: 78 },
        ],
      },
    ],
  },
  {
    series: "iPhone 11 Series",
    models: [
      {
        name: "iPhone 11",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 70 },
          { type: "Battery Replacement", price: 58 },
          { type: "Charging Port", price: 68 },
          { type: "Rear Camera", price: 68.99 },
        ],
      },
      {
        name: "iPhone 11 Pro",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 80 },
          { type: "Battery Replacement", price: 48 },
          { type: "Charging Port", price: 68 },
          { type: "Rear Camera", price: 98 },
        ],
      },
      {
        name: "iPhone 11 Pro Max",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 100 },
          { type: "Battery Replacement", price: 58 },
          { type: "Charging Port", price: 78 },
          { type: "Rear Camera", price: 98 },
        ],
      },
    ],
  },
  {
    series: "iPhone 12 Series",
    models: [
      {
        name: "iPhone 12 Mini",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 80 },
          { type: "Battery Replacement", price: 58 },
          { type: "Earpiece Speaker", price: 46 },
        ],
      },
      {
        name: "iPhone 12 / 12 Pro",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 90 },
          { type: "Battery Replacement", price: 58 },
          { type: "Charging Port", price: 78 },
        ],
      },
      {
        name: "iPhone 12 Pro Max",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 100 },
          { type: "Battery Replacement", price: 68 },
          { type: "Charging Port", price: 98 },
        ],
      },
    ],
  },
  {
    series: "iPhone 13 Series",
    models: [
      {
        name: "iPhone 13 Mini",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 100 },
          { type: "Battery Replacement", price: 56 },
          { type: "Charging Port", price: 78 },
        ],
      },
      {
        name: "iPhone 13",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 90 },
          { type: "Battery Replacement", price: 98 },
          { type: "Charging Port", price: 78 },
        ],
      },
      {
        name: "iPhone 13 Pro",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 90 },
          { type: "Battery Replacement", price: 58 },
          { type: "Charging Port", price: 78 },
        ],
      },
      {
        name: "iPhone 13 Pro Max",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 110 },
          { type: "Battery Replacement", price: 68 },
          { type: "Charging Port", price: 98 },
        ],
      },
    ],
  },
  {
    series: "iPhone 14 Series",
    models: [
      {
        name: "iPhone 14",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 100 },
          { type: "Battery Replacement", price: 68 },
        ],
      },
      {
        name: "iPhone 14 Plus",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 100 },
          { type: "Battery Replacement", price: 68 },
        ],
      },
      {
        name: "iPhone 14 Pro",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 110 },
          { type: "Battery Replacement", price: 68 },
        ],
      },
      {
        name: "iPhone 14 Pro Max",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 120 },
          { type: "Battery Replacement", price: 68 },
        ],
      },
    ],
  },
  {
    series: "iPhone 15 Series",
    models: [
      {
        name: "iPhone 15",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 110, updated: true },
          { type: "Battery Replacement", price: 68, updated: true },
        ],
      },
      {
        name: "iPhone 15 Plus",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 120 },
          { type: "Battery Replacement", price: 78 },
        ],
      },
      {
        name: "iPhone 15 Pro",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 120 },
        ],
      },
      {
        name: "iPhone 15 Pro Max",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 198, updated: true },
        ],
      },
    ],
  },
  {
    series: "iPhone 16 Series",
    models: [
      {
        name: "iPhone 16",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 110 },
          { type: "Battery Replacement", price: 78 },
        ],
      },
      {
        name: "iPhone 16 Plus",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 120 },
        ],
      },
      {
        name: "iPhone 16 Pro",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 138 },
        ],
      },
      {
        name: "iPhone 16 Pro Max",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 180 },
        ],
      },
    ],
  },
  {
    series: "iPad",
    models: [
      {
        name: "iPad 2 / 3 / 4",
        repairs: [
          { type: "Glass Digitizer & LCD Replacement", price: 85 },
        ],
      },
      {
        name: 'iPad 10.2"',
        repairs: [
          { type: "Glass Digitizer & LCD Replacement", price: 100 },
        ],
      },
      {
        name: "iPad Mini / Air",
        repairs: [
          { type: "Glass Digitizer LCD Replacement", price: 100 },
        ],
      },
    ],
  },
];
```

---

## Layout & Design instructions

- Dark header bar at the top with shop name and tagline: **"Part & Labor · Prices do not include tax"**
- Yellow notice banner below header: **"All phone check-up: $25 non-refundable"**
- Each series has a section label (uppercase, small, muted, with a divider line)
- Models within each series display as a responsive card grid (`auto-fit, minmax(200px, 1fr)`)
- Each card shows the model name in bold at the top, then rows of repair type + price
- Prices with `updated: true` display in **orange** with a small "updated" badge next to them
- Footer note: *"Prices subject to change · Taxes not included · Orange = recently updated prices"*

---

## Component structure (React recommended)

```
<PriceSheet>
  <Header />
  <NoticeBanner />
  {repairData.map(series =>
    <Section key={series.series}>
      <SectionLabel>{series.series}</SectionLabel>
      <CardGrid>
        {series.models.map(model =>
          <ModelCard key={model.name} model={model} />
        )}
      </CardGrid>
    </Section>
  )}
  <Footer />
</PriceSheet>
```

---

## Key styling rules

| Element | Style |
|---|---|
| Header bg | `#1a1a1a` dark |
| Accent color | `#4fc3f7` light blue (for shop name highlight) |
| Updated price color | `#e65100` orange |
| Updated badge bg | `#fbe9e7` with `#bf360c` text |
| Notice banner bg | `#fff8e1` with `#ffe082` border |
| Card border | `1px solid #e0e0e0` (light mode) |
| Section label | `11px`, `letter-spacing: 2px`, uppercase, muted color |
| Repair row | `display: flex; justify-content: space-between` with a thin bottom border |
| Price font-weight | `600` |
| Card grid gap | `8px` |

---

## Notes for implementation

- Prices do **not** include tax — display this clearly
- The `updated: true` flag marks prices that were hand-corrected on the original sign
- iPhone XR LCD is **$70** (not $50 — was corrected)
- iPhone 15 LCD is **$110** (crossed out from $120 on sign)
- iPhone 15 Pro Max LCD is **$198** (crossed out from $165 on sign)
- Add a search/filter input at the top so users can type a model name to filter cards
- Consider adding a "Get a Quote" CTA button on each card that links to a contact form
