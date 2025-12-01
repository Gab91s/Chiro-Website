# Chiro Website

This is a static website for a chiropractic practice, originally built in Webflow and exported as HTML/CSS/JS. It has been cleaned and deployed via [Cloudflare Pages](https://pages.cloudflare.com) for fast, secure, and free hosting.

## 🚀 Features

- Fully static site (HTML, CSS, JS, images, fonts)
- Responsive layout and animation (Webflow-based)
- Hosted via Cloudflare Pages on global edge CDN
- Ready for contact form integration via third-party

## 📂 Structure
/
├── index.html
├── about.html
├── contact-us.html
├── css/
├── js/
├── images/
├── fonts/

/
├── public/  
│   ├── pages/  
│   │   ├── index.html  
│   │   ├── contact.html  
│   │   ├── faqs.html  
│   │   ├── gonstead.html  
│   │   ├── resources.html  
│   │   ├── new-patients.html  
│   │   ├── treatments.html  
│   │   └── meet.html  
│   ├── 401.html
│   ├── 404.html
│   ├── privacy-policy.html
│   ├── projects/  
│   │   ├── project-1.html  
│   │   └── project-2.html  
│   ├── css/  
│   │   └── global.css  
│   ├── js/  
│   │   └── global.js  
│   │
│   └── assets/  
│        ├── img/  
│        └── fonts/  
├── readme.md  
├── LICENSE  
├── NOTICE  
│

## 🔐 Security

- HTTPS is enabled by default
- Site is served via Cloudflare's edge network
- Additional WAF and Access features can be added later

## 📬 Contact Form (optional)

To keep the site static, you can use [Formspree](https://formspree.io) or [Getform](https://getform.io). These allow you to receive submissions without a backend.

Or build a Cloudflare Worker that:

    - Accepts POST requests
    - Validates fields
    - Emails you or stores in a service like KV or R2

## 🛠️ Deploy

To deploy via Cloudflare Pages:

1. Push to GitHub
2. Connect repo at [pages.cloudflare.com](https://pages.cloudflare.com)
3. Set build output directory to `.`
4. Deploy!

## 📝 License

This project is private or client-owned. Do not redistribute without permission.

 