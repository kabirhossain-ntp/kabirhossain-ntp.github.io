# Md. Kabir Hossain — Network, Server & Cyber Security Portfolio

Personal portfolio website of **Md. Kabir Hossain**, Senior Network, Server & Cyber Security specialist based in Dhaka, Bangladesh.

🌐 **Live site:** https://kabirhossain-ntp.github.io/

## About

The site presents enterprise networking, server infrastructure, and cyber security work, including:

- Core domains: Enterprise Networking (BGP/OSPF, Cisco, Juniper, MikroTik), Server & Virtualization (Linux, Windows Server, Proxmox/KVM), and Cyber Security & Defense (NGFW, Zero-Trust, SIEM)
- An interactive NOC terminal demo with sample diagnostic commands (`help`, `whoami`, `show bgp summary`, `systemctl status cluster`, `audit --zero-trust`)
- Filterable architecture deployment case studies with detail modals
- Professional experience and vendor certifications (MCT, MCSA, RHCSA, Cisco CCNA/CCNP track, CompTIA A+/N+, NSDA Level-3)
- Contact form (opens the visitor's email client with a pre-filled brief), WhatsApp quick chat, and LinkedIn/GitHub profile links
- Dark/light theme toggle, saved in the browser

## Repository Structure

```text
kabirhossain-ntp.github.io/
├── index.html      # Entire site: markup, styles, and scripts in one file
├── 1000002099.jpg  # Portrait photo used in the hero and social previews
├── robots.txt      # Search-engine crawling rules
├── sitemap.xml     # Sitemap for search engines
└── README.md
```

## Tech Stack

- HTML5 with Tailwind CSS (CDN) and custom CSS
- Vanilla JavaScript (theme toggle, case-study filtering/modal, terminal demo, contact and WhatsApp handlers, animated topology canvas)
- Google Fonts: Plus Jakarta Sans and JetBrains Mono
- SEO: meta description, canonical URL, Open Graph/Twitter cards, Schema.org `Person` structured data, `robots.txt`, and `sitemap.xml`

## Local Preview

No build step is required. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deployment (GitHub Pages)

This repository is published with GitHub Pages from the `main` branch root:

1. Push changes to `main`.
2. In **Settings → Pages**, keep **Build and deployment → Branch** set to `main` and `/ (root)`.
3. The site updates at https://kabirhossain-ntp.github.io/ within a few minutes.

## Contact

- Email: kabir.ntp@gmail.com
- LinkedIn: https://www.linkedin.com/in/kabirhossain99
- GitHub: https://github.com/kabirhossain-ntp

© Md. Kabir Hossain. All rights reserved.
