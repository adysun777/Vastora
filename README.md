# Vastora IX - Global Export Trading Company Website

## What Was Built

A complete, professional, multi-page website for **Vastora IX** — a global export trading company specializing in engineering equipment and waste management products. The design is inspired by [mmexports.com](https://www.mmexports.com/) with a modern navy-blue and gold color scheme.

All content comes directly from your **Vastora_IX_Business_Plan.docx** document.

---

## File Structure

```
D:\Vastora\
│
├── index.html          → Main landing page (home)
├── about.html          → About Us page
├── products.html       → Products & Services page
├── markets.html        → Target Markets page
├── contact.html        → Contact Us + RFQ + Partnership forms
│
├── css/
│   └── styles.css      → All styling for every page (responsive)
│
├── js/
│   └── main.js         → Animations, slider, menu, form handling
│
├── images/             → Empty folder — add your own images here
│
└── README.md           → This file
```

---

## Page-by-Page Breakdown

### 1. `index.html` — Home Page

The main landing page visitors see first. Contains these sections:

| Section | What It Shows |
|---------|---------------|
| **Header** | Logo (VASTORA IX), navigation links, "Request Quote" button, mobile hamburger menu |
| **Hero Slider** | 3 rotating banners with different taglines — auto-rotates every 5 seconds |
| **Stats Bar** | 4 animated counters: 4+ Regions, Up to 18% Margins, 50+ Products, 90 Days target |
| **About Preview** | Short intro about the company with 3 key features (Partnerships, Buyer Acquisition, Margins) |
| **Products Section** | 3 tabs — Engineering Products, Waste Management, Value-Added Services — each showing product cards |
| **Markets Section** | 4 cards for GCC, MENA, Europe, Latin America with key demand areas |
| **Why Choose Us** | 6 competitive advantages (Agility, Partnerships, Expertise, Pricing, Compliance, Network) |
| **Process Timeline** | 5-step sales process from Prospect Identification to Order Execution |
| **CTA Banner** | Call-to-action encouraging visitors to request a quotation |
| **Contact Preview** | 3 boxes: Business Enquiry, Manufacturer Partnership, Submit RFQ |
| **Footer** | Logo, about text, quick links, product links, contact info, social media icons |

### 2. `about.html` — About Us Page

| Section | What It Shows |
|---------|---------------|
| **Page Banner** | "About Vastora IX" with breadcrumb navigation |
| **Company Overview** | Full description of who Vastora IX is, zero-capital model, how revenue works |
| **Vision & Mission** | Two cards — Vision (trusted export gateway) and Mission (enabling global expansion) |
| **Business Model** | 3 pillars: Manufacturer Partnerships, Buyer Acquisition, Margin Generation |
| **30-Day Timeline** | Week-by-week launch plan (Foundation → Outreach → Penetration → First Deal) |
| **Manufacturer Profile** | 4 cards showing what kind of manufacturers Vastora IX partners with |

### 3. `products.html` — Products & Services Page

| Section | What It Shows |
|---------|---------------|
| **Engineering Products** | 5 detailed cards: Industrial Pumps, Structural Steel, HDPE Pipes, Material Handling, Power & Electrical |
| **Waste Management** | 5 detailed cards: Compactors, Shredders, Wastewater Treatment, Recycling Equipment, Environmental Monitoring |
| **Value-Added Services** | 3 cards: Export Documentation, Compliance Consulting, Technical Pre-Sales Support |
| **Certifications** | 4 cards: ISO 9001, CE Marking, ASTM Standards, GCC Conformity |

### 4. `markets.html` — Target Markets Page

| Section | What It Shows |
|---------|---------------|
| **Market Stats** | $1.2T engineering market, $220B waste management market, growth rates |
| **GCC Detail** | Saudi Arabia, UAE, Qatar, Kuwait, Oman, Bahrain — Vision 2030 demand |
| **MENA Detail** | Egypt, Iraq, Jordan, Morocco, Libya, Algeria — urbanization-driven demand |
| **Europe Detail** | Eastern/Southern Europe, Balkans — CE-certified product demand |
| **Latin America Detail** | Brazil, Mexico, Colombia, Chile, Peru — infrastructure deficit opportunities |
| **Trade Shows** | ADIPEC, Big 5, IFAT, Ecolatina — events where Vastora IX will participate |

### 5. `contact.html` — Contact Page

Contains **3 separate forms**:

| Form | Purpose | Key Fields |
|------|---------|------------|
| **Business Enquiry** | General questions and project discussions | Name, Email, Company, Phone, Subject, Message |
| **RFQ (Request for Quotation)** | Buyers requesting product quotes | Name, Email, Company, Region dropdown, Product Category dropdown, Budget range, Specifications, Incoterms |
| **Manufacturer Partnership** | Manufacturers wanting to join the network | Contact Person, Company, Country, Product Categories, Annual Capacity, Certifications |

Plus a sidebar with contact info (email, website) and social media links.

---

## Design Details

### Color Scheme

| Color | Hex Code | Used For |
|-------|----------|----------|
| Deep Navy | `#0a1628` | Primary background, headers, footer |
| Medium Navy | `#1a3a5c` | Gradients, hover states |
| Gold | `#c8a84e` | Accent color, buttons, highlights, icons |
| White | `#ffffff` | Card backgrounds, text on dark |
| Off-White | `#f8f9fa` | Alternate section backgrounds |
| Light Gray | `#e9ecef` | Borders, dividers |

### Fonts (loaded from Google Fonts)

- **Playfair Display** — Used for headings (elegant, serif font)
- **Inter** — Used for body text (clean, modern sans-serif)

### Icons

All icons come from **Font Awesome 6** (loaded via CDN). No images are required for the website to function — all visual elements use CSS gradients, SVG patterns, and icon fonts.

---

## Interactive Features (JavaScript)

| Feature | How It Works |
|---------|--------------|
| **Preloader** | Shows "VASTORA IX" with a loading bar, disappears after page loads |
| **Hero Slider** | 3 slides auto-rotate every 5 seconds, clickable dots to switch manually |
| **Sticky Header** | Navigation bar becomes darker/smaller when you scroll down |
| **Mobile Menu** | Hamburger button opens full-screen nav on phones/tablets |
| **Counter Animation** | Numbers animate from 0 to their target when scrolled into view |
| **Scroll Reveal** | Cards and sections fade in as you scroll down the page |
| **Product Tabs** | Click Engineering/Waste/Services tabs to switch product panels |
| **Form Handling** | Shows a "Sending..." spinner then "Sent Successfully!" message (demo only) |
| **Back to Top** | Gold circular button appears after scrolling, clicks to scroll back up |
| **Active Nav Link** | Current page is highlighted in the navigation menu |

---

## How to View the Website

### Option 1: Direct File Open
Double-click `index.html` in your file explorer — it will open in your default browser.

### Option 2: Local Server (already running)
A Python server is already running. Open your browser and go to:
```
http://localhost:8080
```

### Option 3: Start Server Manually
Open a terminal in the `D:\Vastora` folder and run:
```bash
python -m http.server 8080
```
Then visit `http://localhost:8080` in your browser.

---

## What You Need to Customize

### 1. Images
The `images/` folder is empty. Add your own photos:
- Company/team photos for the About page
- Product photos for the Products page
- Office/facility images for backgrounds

Then update the HTML `<img>` tags or CSS `background-image` properties to reference them.

### 2. Contact Information
Currently set to:
- **Email:** contact@vastoraix.com
- **Website:** www.vastoraix.com

Update these in the footer and contact page if your actual details are different.

### 3. Social Media Links
All social links (`<a href="#">`) point to `#`. Replace with your actual LinkedIn, Twitter, Facebook, and Instagram URLs.

### 4. Form Backend
The forms currently only show a success animation — they don't actually send data anywhere. To make them work, you need to connect them to a form service:

- **Free options:** [Formspree](https://formspree.io/), [Netlify Forms](https://www.netlify.com/products/forms/), [Web3Forms](https://web3forms.com/)
- **Custom:** Set up your own backend API and update the form `action` attributes

### 5. Logo
Currently the logo is text-based (VASTORA IX). If you have a logo image, replace the `<a class="logo">` elements in the header and footer of each HTML file.

---

## Technologies Used

| Technology | Purpose |
|------------|---------|
| HTML5 | Page structure and content |
| CSS3 | Styling, animations, responsive design |
| JavaScript (Vanilla) | Interactivity, no frameworks needed |
| Google Fonts | Typography (Playfair Display + Inter) |
| Font Awesome 6 | Icons throughout the website |

No build tools, no npm, no frameworks — just plain HTML/CSS/JS files that work in any browser.

---

## Browser Compatibility

Works in all modern browsers:
- Google Chrome
- Mozilla Firefox
- Microsoft Edge
- Safari
- Opera

Fully responsive for Desktop, Tablet, and Mobile screens.
