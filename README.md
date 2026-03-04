# Azure Master Case Studies

> Azure Case Studies and Labs for AZ-900 · AZ-104 · AZ-305 · AZ-400, Forked from Official Microsoft Documentation

A unified learning portal by **Reyas Khan** that aggregates every hands-on lab, exercise, and case study from five official Microsoft Azure learning paths into a single, beautifully designed interface.

---

## Courses Included

| Certification | Title | Labs |
|---|---|---|
| **AZ-900** | Microsoft Azure Fundamentals | 5 |
| **AZ-104** | Microsoft Azure Administrator | 14 |
| **AZ-305** | Designing Microsoft Azure Infrastructure Solutions | 13 |
| **AZ-400** | Designing and Implementing Microsoft DevOps Solutions | 16 |
| **mslearn** | DevOps Mastery (Basic · Intermediate · Advanced · Agentic) | 28 |

**Total: 76 labs across 5 learning paths**

---

## Features

- Inline markdown lab viewer — no external redirects, reads directly inside the portal
- Box-style tab navigation with SVG icons (no emojis)
- Dark / Light theme toggle
- Live search across all 76 labs simultaneously
- Fully static — deploys to GitHub Pages via GitHub Actions

---

## Live Site

Deployed automatically to GitHub Pages on every push to `main`.  
URL: `https://<your-username>.github.io/<repo-name>/`

---

## Local Development

```bash
# Serve locally (required for the markdown viewer to work)
python -m http.server 5500

# Then open:
# http://localhost:5500/
```

---

## Sources

Forked and aggregated from official Microsoft Learning repositories:

- [AZ-900-Microsoft-Azure-Fundamentals](https://github.com/MicrosoftLearning/AZ-900-Microsoft-Azure-Fundamentals)
- [AZ-104-MicrosoftAzureAdministrator](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator)
- [AZ-305-DesigningMicrosoftAzureInfrastructureSolutions](https://github.com/MicrosoftLearning/AZ-305-DesigningMicrosoftAzureInfrastructureSolutions)
- [AZ400-DesigningandImplementingMicrosoftDevOpsSolutions](https://github.com/MicrosoftLearning/AZ400-DesigningandImplementingMicrosoftDevOpsSolutions)
- [mslearn-devops](https://github.com/MicrosoftLearning/mslearn-devops)

---

## Deployment

The included GitHub Actions workflow at [`.github/workflows/pages.yml`](.github/workflows/pages.yml) automatically:

1. Clones all 5 Microsoft Learning repos at deploy time
2. Stages them alongside `index.html` into a single `_site/` directory
3. Deploys to GitHub Pages

To enable: go to your repo **Settings → Pages → Source** and select **GitHub Actions**.

---

*Content sourced from Microsoft Learning repositories · Portal by Reyas Khan · March 2026*
