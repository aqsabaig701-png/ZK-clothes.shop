# ZK Cloth.Shop — AI-Powered Online Storefront

## What it does & the problem it solves

ZK Cloth.Shop is an online storefront for a real unstitched women's clothing business (lawn prints, digital prints, and embroidered suits) that previously only sold through an offline stall in Narowal, Punjab and informal WhatsApp/Instagram/TikTok messages. This app gives the business a proper, always-open storefront where customers can browse the collection by category and place an order in one tap — with an AI assistant on hand to answer common questions instantly, in Roman Urdu/Hinglish, even when the shop owner isn't available to reply.

**Who it's for:** small home-based clothing sellers in Pakistan (like ZK Cloth.Shop) who want an affordable, easy way to move from informal social-media selling to a real online presence — and the customers who want to browse and order without waiting for a WhatsApp reply.

## Live URL

🔗 **https://zk-clothshop.vercel.app/**

## Features

- Responsive storefront with hero section, brand story, and product catalog
- Category filter (All / Lawn Print / Digital Print / Embroidery / 2Pc / 3Pc)
- Product cards with image, price, and piece count
- One-tap "Order on WhatsApp" button per product — pre-fills a message with the product name and price
- Floating WhatsApp contact button
- AI chatbot widget ("ZK Assistant") that answers customer questions about pricing, categories, ordering process, and shop location in Roman Urdu/Hinglish
- Quick-reply suggestion buttons in the chatbot for common questions
- Mobile-first, fully responsive design

## AI Feature

**ZK Assistant** is a chat widget embedded in the storefront (bottom-left button) that customers can open to ask questions without waiting for a WhatsApp reply.

**Instructions behind it (system logic):** the assistant is instructed to respond only in Roman Urdu/Hinglish, keep answers short and shop-relevant, and route customers toward specific outcomes:
- If asked about price/qeemat, it states the shop's price range (Rs 2,200–Rs 5,200) depending on design and embroidery.
- If asked about lawn or embroidery specifically, it gives the relevant sub-range and piece options.
- If asked how to order, it directs the customer to the "Order on WhatsApp" button or to message the shop directly.
- If asked about location/stall, it shares that the offline stall is in Narowal, Punjab.
- For anything else, it gives a friendly fallback response encouraging the customer to message on WhatsApp for details.

This keeps the interaction scoped to the shop's real catalog and ordering flow instead of answering arbitrary questions.

## Tools, services, and models used

- HTML5, CSS3, vanilla JavaScript — no framework, single-file storefront
- Google Fonts (Unbounded, Manrope) for typography
- WhatsApp Click-to-Chat API (wa.me links) for order handling
- Vercel for live deployment/hosting
- GitHub for version control and public code hosting
- Built with the help of Claude (Anthropic) for design, layout, and chatbot logic

## Screenshots
![Homepage](Screenshot_2026-07-25-21-15-06-764_com.android.chrome.jpg)




![Product Catalog](Screenshot_2026-07-25-21-15-17-989_com.android.chrome.jpg)




![Product Detail](Screenshot_2026-07-25-21-15-24-241_com.android.chrome.jpg)

a
## How to run the project

This is a static single-file website — no build step or server required.

**Option A — View live:**
Open https://zk-clothshop.vercel.app/ in any browser.

**Option B — Run locally:**
1. Clone this repository:
   git clone https://github.com/aqsabaig701-png/ZK-clothes.shop.git
2. Open the index-1.html file directly in any web browser.
3. No dependencies, no installation, no build process needed.

**Option C — Redeploy:**
The project is deployed on Vercel connected to this repository.
