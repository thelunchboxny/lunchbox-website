# 🍔 The Lunch Box NYC — Website

A full-featured restaurant website for **The Lunch Box** at 3 E 53rd St, New York, NY 10022.

## 📁 File Structure

```
lunchbox-website/
├── index.html       ← Main customer-facing website
├── admin.html       ← Admin panel (password protected)
└── README.md        ← This file
```

## 🚀 How to Use Locally

Just open `index.html` in any web browser. No server required.

## 🔐 Admin Panel

Open `admin.html` in your browser.  
**Default password:** `lunchbox2024`  
*(Change it in Admin → Settings after first login)*

## ✅ Features

### Customer Website (index.html)
- Full menu with ordering system (34 items across 8 categories)
- Live Google photo gallery (auto-syncs when API key added)
- Cart with checkout, tax calculation, order confirmation
- WhatsApp integration for instant messaging
- Chatbot assistant
- FAQ section
- Contact form
- Mobile responsive

### Admin Panel (admin.html)
- Dashboard with live stats
- Menu management (add, remove, toggle availability)
- Direct image upload (drag & drop — no URL needed)
- Photo gallery manager
- Order tracking (new / done / cancelled)
- FAQ editor
- Settings (password, WhatsApp, Google API key, banner)

## 🌐 Deploying to GitHub Pages

1. Push this folder to a GitHub repository
2. Go to **Settings → Pages**
3. Set source to `main` branch / `root`
4. Your site will be live at `https://yourusername.github.io/repo-name/`

## 🔑 Google Photos Auto-Sync

To enable live photo fetching from your Google Business profile:
1. Get a [Google Places API key](https://developers.google.com/maps/documentation/places/web-service/get-api-key)
2. Open Admin Panel → Gallery tab → Paste your API key
3. Photos will auto-update whenever you upload on Google

## 📞 Contact Info Used
- Phone: (646) 410-0056
- Address: 3 E 53rd St, New York, NY 10022
- WhatsApp: +1 646 410 0056
