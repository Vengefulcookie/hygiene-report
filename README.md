# Website Hygiene Report
> Check if any website is healthy and secure. Tests SSL, security headers, privacy policies, and best practices — then gives a letter grade from A+ to F.

[![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen)](https://vcookie-website-hygiene-report.netlify.app)
[![GitHub Repo](https://img.shields.io/badge/GitHub-Repo-blue)](https://github.com/Vengefulcookie/website-hygiene-report)

## What This Project Does
Think of this as a health checkup for websites. Enter any URL, and the tool scans for security issues, privacy concerns, and performance problems. It checks things like whether the site uses HTTPS, has proper security headers (HSTS, CSP, X-Frame-Options), includes alt text on images, and loads quickly. At the end, you get a letter grade — A+ for excellent, F for "please fix this."

**What the report checks:**
- HTTPS encryption and SSL certificate validity
- Security headers (HSTS, Content-Security-Policy, X-Frame-Options)
- Privacy policy presence
- Image alt text for accessibility
- Page load time
- Overall security score (A+ through F)

## How I Built This
- **JavaScript** - Scanning and analysis logic
- **CORS Proxy** - To bypass cross-origin restrictions
- **Security APIs** - For header validation
- **Web Vitals** - For performance metrics

## Try It Yourself
[Click here to open the live app](https://vcookie-website-hygiene-report.netlify.app)
Try it with `https://google.com` or your own website!

## What I Learned
This project taught me about web security standards I never knew existed. I learned what HSTS and CSP headers do, why CORS is a thing, and how to use proxies to work around it. The grading system was fun to design — I had to decide what matters most for security and how to weigh different factors.

## Running Locally
```bash
git clone https://github.com/Vengefulcookie/website-hygiene-report.git
cd website-hygiene-report
npm install
npm start
```
Note: The first request may take a few seconds due to the CORS proxy warming up.

## Contact
- GitHub: github.com/Vengefulcookie
- LinkedIn: linkedin.com/in/snethemba-shangase-softw-mech-civil0101

Built with ☕ and security awareness

