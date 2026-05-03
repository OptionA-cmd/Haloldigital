# 🖨️ Halol Digital — Graphics & Stationery Website

A professional single-page website for **Halol Digital**, a stationery, art supplies and print solutions shop based in Halol, Gujarat. Built with pure HTML, CSS and JavaScript — no frameworks, no dependencies, no backend needed.

---

## 🌐 Live Demo

> Add your Netlify / GitHub Pages URL here after deployment

---

## ✨ Features

- **DOMS-style dark hero** — animated marquee strip, product imagery, stat bar and info band
- **60+ product catalog** with category filters (Pens, Art, Paper, Files, Craft, Office)
- **Working shopping cart** — add, remove, and adjust quantity with +/− buttons
- **WhatsApp ordering** — cart orders and quick enquiries send directly to WhatsApp
- **Buy Now modal** — collect name, phone, quantity and address before sending to WhatsApp
- **Contact form** — sends enquiry directly to WhatsApp
- **Responsive design** — works on mobile, tablet and desktop
- **No backend required** — fully static, deploy anywhere for free

---

## 📁 File Structure

```
haloldigital/
└── index.html      ← entire website in one file (rename haloldigital.html → index.html)
└── README.md       ← this file
```

---

## 🚀 How to Deploy (Free)

### Option A — Netlify (Recommended, 5 minutes)

1. Go to [netlify.com](https://netlify.com) and sign up free
2. Rename `haloldigital.html` to `index.html`
3. Drag and drop the file onto the Netlify deploy area
4. Your site is live instantly at a URL like `haloldigital.netlify.app`

### Option B — GitHub Pages

1. Create a new GitHub repository (e.g. `haloldigital`)
2. Rename `haloldigital.html` to `index.html` and upload it
3. Go to **Settings → Pages → Source → main branch**
4. Your site is live at `https://yourusername.github.io/haloldigital`

---

## 🌍 Custom Domain Setup

1. Buy a domain from [Hostinger](https://hostinger.in) or [GoDaddy](https://godaddy.com) (~₹800–₹1200/year)
2. In Netlify → **Site settings → Domain management → Add custom domain**
3. Copy the 4 nameservers Netlify gives you
4. In your domain registrar → **DNS settings → Replace nameservers** with Netlify's
5. Wait 30–60 minutes → domain goes live with free HTTPS ✅

---

## ✏️ How to Customise

Open `index.html` in VS Code and edit these:

| What to change | Where to find it |
|---|---|
| WhatsApp number | Search `WA_NUMBER` — line ~839 |
| Shop address | Search `Kanjari Road` |
| Store hours | Search `Mon–Sat 9 AM` |
| Hero headline | Search `Everything you write` — line ~500 |
| Products list | Search `const products` — line ~843 |
| Footer text | Search `footer-brand` — line ~786 |

### Adding a new product

Find `const products = [` in the JavaScript section and add a new entry:

```js
{
  id: 61,
  name: "Your Product Name",
  cat: "pen",          // pen | art | paper | file | craft | office
  emoji: "🖊️",
  brand: "Brand Name",
  price: 99,
  bg: "#E3F2FD"        // light background colour for the product card
},
```

---

## 🛒 Cart & Ordering Flow

1. Customer clicks **Add to cart** → item appears in slide-in cart panel
2. **+** / **−** buttons adjust quantity; hitting − at 1 removes the item
3. **Place order on WhatsApp** → sends full cart summary to your WhatsApp
4. **Buy Now** → opens a modal to collect name, phone, qty and address, then sends to WhatsApp
5. **WhatsApp enquiry** on each product card → sends a quick enquiry message

---

## 🎨 Colour Scheme

| Variable | Colour | Used for |
|---|---|---|
| `--sky` | `#00B4D8` | Accents, buttons, marquee |
| `--sky-deep` | `#0096C7` | Hover states, category labels |
| `--navy` | `#0E1B2A` | Hero background, headings, nav |
| `--navy-soft` | `#17324A` | Info cards |
| `--success` | `#25D366` | WhatsApp buttons |
| `--bg` | `#F7FBFD` | Page background |

---



## 🛠️ Built With

- HTML5 + CSS3 + Vanilla JavaScript
- [Google Fonts](https://fonts.google.com) — Inter + Poppins
- No npm, no build tools, no frameworks — just one file

---

## 📄 License

This website was built for **Halol Digital**, Halol, Gujarat. All rights reserved.
