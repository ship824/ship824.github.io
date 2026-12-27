# Shipra Sodhou: Portfolio Website

My personal portfolio, covering my projects, work experience, skills, education and certifications.

**Live site:** https://ship824.github.io/

## About the site

The whole site is one hand-written HTML file, with no framework, JavaScript or build step.

- **Responsive:** the layout adapts to phones, tablets and desktops.
- **Light and dark themes:** colours follow the visitor's system setting.
- **Accessible:** includes a skip link, visible keyboard focus and support for reduced motion.
- **Search friendly:** includes a page description, canonical URL, Open Graph tags and a sitemap.

## Built with

- HTML and CSS
- Google Fonts (Archivo and IBM Plex Mono)
- GitHub Pages for hosting

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The full website: content and styles |
| `sitemap.xml` | Tells search engines which page to index |
| `robots.txt` | Allows search engines to crawl the site and points them to the sitemap |
| `README.md` | This file |

## Featured projects

| Project | What it does | Built with |
| --- | --- | --- |
| [Memory Assist](https://github.com/ship824/memory_asst) | Records desktop tasks and replays them on Windows and Linux (X11) | Python, JavaScript, HTML, CSS |
| [Critical Care Optimisation System](https://github.com/ship824/critical-care-optimisation-app) | Shows step by step how data structures support hospital logistics | Python, JavaScript, HTML, CSS |
| [Student Performance Prediction System](https://github.com/ship824/student-performance-prediction) | Helps teachers identify students at risk of failing their final exams | Python, scikit-learn, Streamlit |
| [Retail Sales Analytics System](https://github.com/ship824/powerbi-retail-sales) | Reports on 24,000 retail orders across stores and online | Power BI, DAX, Power Query M, Python, SQL |
| [Linux Server Health Check](https://github.com/ship824/linux-server-healthcheck) | Summarises server health in a single command-line report | Bash |

## Run it locally

```bash
git clone https://github.com/ship824/ship824.github.io.git
cd ship824.github.io
python3 -m http.server 8000
```

Then open http://localhost:8000. You can also open `index.html` directly in a browser.

## Updating the site

1. Edit `index.html`.
2. Change the `<lastmod>` date in `sitemap.xml` when the page content changes.
3. Push to `main`, and GitHub Pages publishes the update.

## Contact

- Email: [shipra.sodhou@gmail.com](mailto:shipra.sodhou@gmail.com)
- LinkedIn: [shipra-sodhou](https://www.linkedin.com/in/shipra-sodhou-895846344/)
- GitHub: [ship824](https://github.com/ship824)
