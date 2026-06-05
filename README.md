# VELDT — Modern Living · Customer Support Chat Widget

> Built for **Cedcoss Technologies × LPU Placement Drive 2026** — Round 2 Task  
> Candidate: **Rachait**

A fully static, single-file e-commerce landing page for **VELDT**, a premium Indian home-furnishings brand. Includes a product showcase, animated marquee, trust strip, and a built-in customer support chat widget — zero dependencies, no build step required.

---

## 🚀 Live Demo

Open `index.html` in any browser. No server needed.

---

## ✅ Task Requirements Met

| Requirement | Status |
|---|---|
| Chat widget at bottom-right | ✅ Done |
| Customer can type a message | ✅ Done |
| At least 5 auto-replies | ✅ 10 topics covered |
| Typing animation (bonus) | ✅ 3 bouncing dots before every reply |
| Built with HTML, CSS, JavaScript | ✅ Pure vanilla — no frameworks |

---

## 📁 File Structure

```
ecommerce-task-cedcoss/
├── index.html     ← entire app (HTML + CSS + JS, self-contained)
└── README.md      ← this file
```

In a real Shopify project this would be structured as:
```
sections/chat-widget.liquid
assets/chat-widget.css
assets/chat-widget.js
snippets/chat-fab.liquid
```

---

## ▶️ Getting Started

No dependencies. No npm. No build step.

```bash
git clone https://github.com/YOUR_USERNAME/ecommerce-task-cedcoss.git
cd ecommerce-task-cedcoss
open index.html   # or just double-click the file
```

---

## 💬 Chat Widget — Auto Reply Topics

The widget lives at the bottom-right of the page. Supports the following intents via keyword matching:

| Intent | Example phrases |
|---|---|
| 📦 Order tracking | "where is my order", "track", "delivery status" |
| ↩️ Returns & refunds | "return", "refund", "exchange", "damaged" |
| ❌ Cancellations | "cancel", "stop order" |
| 💳 Payment issues | "payment failed", "charged twice", "UPI" |
| 🧑 Human agent | "agent", "speak to someone", "live chat" |
| 🎉 Coupons | "discount", "promo code", "offer" |
| 🛡️ Warranty | "warranty", "broken", "defect" |
| 📍 Address changes | "wrong address", "change address" |
| 💵 Cash on delivery | "COD", "cash on delivery" |
| 🔧 Assembly | "assemble", "install", "setup" |

Quick-reply chips (Track order, Returns, Cancel, Payment, Agent) are shown above the input bar for one-tap access.

The order tracking response renders a **live order status card** (Order #VDT-2847) showing:  
`Confirmed → Packed → Out for Delivery → Delivered`

---

## ✨ Features

- **Responsive layout** — works across desktop, tablet, and mobile
- **Sticky header** with blur/glass effect (`backdrop-filter`)
- **Hero section** with product tiles and CTA buttons
- **Scrolling marquee** — shipping/brand highlights
- **Product grid** — 4-column best sellers with add-to-cart buttons
- **Trust strip** — delivery, returns, sustainability, warranty badges
- **Chat widget extras:**
  - Spring bounce open/close animation
  - Typing indicator (3 animated dots with staggered delay)
  - Ping badge on FAB button
  - Timestamps on every message
  - Closes on `Escape` key and outside click
  - Fully accessible (ARIA labels, keyboard navigation)

---

## 🎨 Customisation

### Brand & Colours
All design tokens are CSS custom properties at the top of the `<style>` block:

```css
:root {
  --ink: #0f0e0c;        /* primary text */
  --paper: #f8f5f0;      /* page background */
  --accent: #b5651d;     /* warm brown highlight */
  --chat-green: #1a6b45; /* chat widget colour */
}
```

### Products
Edit the `.pcard` blocks in the HTML to change product names, prices, and emoji icons.

### Chat responses
The `KB` array in the `<script>` block maps keyword arrays to HTML reply strings. Add, remove, or edit entries to match your store's policies.

### Promo banner
```html
<div class="ann">Free delivery on orders above <strong>₹999</strong> · Use <strong>VELDT15</strong> for 15% off</div>
```

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| HTML5 | Page structure and semantics |
| CSS3 | Layout (Grid, Flexbox), animations, responsive design |
| Vanilla JavaScript | Chat logic, keyword matching, DOM manipulation |
| Google Fonts | Cormorant Garamond + Outfit typefaces |
| Claude AI | Helped generate and explain code structure |

---

## 🌐 Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge).  
Uses CSS Grid, `backdrop-filter`, and CSS custom properties — no polyfills included.

---

## 👤 Author

**Rachait**  
LPU — Cedcoss Technologies Placement Drive 2026  
Round 2 Submission
