# VELDT - Modern Living Storefront & Chat Widget

A fully static, single-file e-commerce landing page for **VELDT**, a premium Indian home-furnishings brand. Includes a product showcase, animated marquee, trust strip, and a built-in AI-style customer support chat widget - zero dependencies, no build step required.

---

## Features

- **Responsive layout** - works across desktop, tablet, and mobile
- **Sticky header** with blur/glass effect
- **Hero section** with product tiles and CTA buttons
- **Scrolling marquee** - shipping/brand highlights
- **Product grid** - 4-column best sellers with add-to-cart buttons
- **Trust strip** - delivery, returns, sustainability, warranty badges
- **Chat support widget** - floating action button with animated open/close, typing indicator, quick-reply chips, keyword-matched responses, and a rich order-tracking card

---

## File Structure

```
index.html        ← entire app (HTML + CSS + JS, self-contained)
README.md
```

---

## Getting Started

No dependencies. No npm. Just open the file.

```bash
open index.html
```

---

## Chat Widget

The widget lives at the bottom-right of the page. It supports the following intents via keyword matching:

| Intent | Example phrases |
|---|---|
| Order tracking | "where is my order", "track", "delivery status" |
| Returns & refunds | "return", "refund", "exchange", "damaged" |
| Cancellations | "cancel", "stop order" |
| Payment issues | "payment failed", "charged twice", "UPI" |
| Human agent | "agent", "speak to someone", "live chat" |
| Coupons | "discount", "promo code", "offer" |
| Warranty | "warranty", "broken", "defect" |
| Address changes | "wrong address", "change address" |
| Cash on delivery | "COD", "cash on delivery" |
| Assembly | "assemble", "install", "setup" |

Quick-reply chips (Track order, Returns, Cancel, Payment, Agent) are shown above the input bar for one-tap access.

The order tracking response renders a **live order status card** (Order #VDT-2847) showing confirmed → packed → out for delivery → delivered steps.

---

## Customisation

### Brand & Colours
All design tokens are CSS custom properties at the top of the `<style>` block:

```css
:root {
  --ink: #0f0e0c;        /* primary text */
  --paper: #f8f5f0;      /* page background */
  --accent: #b5651d;     /* warm brown highlight */
  --chat-green: #1a6b45; /* chat widget colour */
  /* … */
}
```

### Products
Edit the `.pcard` blocks in the HTML to change product names, prices, and emoji icons.

### Chat responses
The `KB` array in the `<script>` block maps keyword arrays to HTML reply strings. Add, remove, or edit entries to match your store's policies.

### Promo banner
Update the announcement bar at the top of `<body>`:
```html
<div class="ann">Free delivery on orders above <strong>₹999</strong> · Use <strong>VELDT15</strong> for 15% off</div>
```

---

## Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge). Uses CSS Grid, `backdrop-filter`, and CSS custom properties — no polyfills included.

---
