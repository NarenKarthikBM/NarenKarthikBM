# Hi there, I'm Naren! 👋

### 🌍 Earth & Environmental Sciences @ IISER Bhopal | 🤖 ML for Climate | 💻 Full-Stack Engineer & Founder
*Half climate scientist, half software engineer: I build research tools and production apps.*

[![](./horizontal-divider-gradiant.md)](#)

## ⚡ Stats & Contributions

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=NarenKarthikBM&show_icons=true&theme=radical&hide_border=true&count_private=true" alt="Naren's Stats" height="150" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=NarenKarthikBM&layout=compact&theme=radical&hide_border=true" alt="Top Languages" height="150" />
</div>

[![](./horizontal-divider-gradiant.md)](#)

## 🚀 About Me

I'm a final-year **BS-MS student in Earth & Environmental Sciences at IISER Bhopal**, applying for PhDs in climate science and AI for weather and climate.
My MS thesis builds **100 m future land-use maps for 124 Indian cities** under four SSP–RCP scenarios (2050 and 2085), made as input for city-scale **WRF** climate simulations.
On the engineering side, I've spent **5+ years building full-stack products**. I founded **ClubCaddy**, a platform that runs memberships and tournaments for Indian golf federations, and I've shipped **10+ production websites, APIs and apps** for clients, startups and IISER Bhopal.
I bring that habit to research: tested, reproducible code that installs with one command.

- 🔭 Currently working on: my **MS thesis** with **[landuse-projector](https://github.com/NarenKarthikBM/landuse-projector)**, **ClimXtract** (downscaled CMIP6 precipitation over India), and the **ClubCaddy** mobile app.
- 🌱 Next up: deep-learning land-use projectors and ML emulators for climate.
- 💬 Ask me about: **land-use modelling (PLUS/FLUS), CDO, xarray, Django, Next.js and AWS**.
- 📫 Reach me: [naren22@iiserb.ac.in](mailto:naren22@iiserb.ac.in) · [narenkarthikbm@gmail.com](mailto:narenkarthikbm@gmail.com) · [LinkedIn](https://linkedin.com/in/narenkarthikbm)

[![](./horizontal-divider-gradiant.md)](#)

## 🛠️ Technical Expertise

| Domain | Skills & Tools |
| :--- | :--- |
| **Climate & EO Data** | **CDO**, **xarray**, NetCDF, CMIP6, ERA5 / Copernicus CDS, LUH2, Landsat |
| **ML & Modelling** | **scikit-learn** (RF, gradient boosting, neural nets), cellular-automaton land-change models, sensitivity analysis |
| **Geospatial & GIS** | **rasterio**, GeoPandas, PostGIS, TiTiler, QGIS, Leaflet |
| **Research Software** | **Python packaging & PyPI**, pytest, GitHub Actions CI, Docker, Numba |
| **Full-Stack & Cloud** | **Python** (Django, FastAPI), **TypeScript** (Next.js, React, React Native), **AWS** (Lambda, RDS, Amplify, EC2), PostgreSQL |

[![](./horizontal-divider-gradiant.md)](#)

## 🔬 Research Software

### 🗺️ [landuse-projector](https://github.com/NarenKarthikBM/landuse-projector) (`lup`) | *Author*
[![PyPI](https://img.shields.io/pypi/v/landuse-projector?color=e94560)](https://pypi.org/project/landuse-projector/) ![License](https://img.shields.io/badge/license-BSD--3-blue)

The PLUS and FLUS land-use change models rewritten in Python, with swappable ML potential (random forest, gradient boosting, ANN) and cellular-automaton allocation.
- **Impact:** runs the land-use projections in my thesis; the original tools are closed Windows programs.
- **Tech:** Python, NumPy, Numba, rasterio, scikit-learn. Seed-reproducible runs, provenance records, FoM/Kappa validation.

### 🐍 [python-cdo-wrapper](https://github.com/NarenKarthikBM/python-cdo-wrapper) | *Author*
[![PyPI](https://img.shields.io/pypi/v/python-cdo-wrapper?color=e94560)](https://pypi.org/project/python-cdo-wrapper/) ![License](https://img.shields.io/badge/license-MIT-yellow)

A modern Python wrapper for Climate Data Operators (CDO), with chainable, lazily evaluated queries and xarray integration.
- **Impact:** lets climate scientists write CDO pipelines in Python instead of long shell commands.
- **Tech:** Python, CDO, xarray.

### 🔁 [cdo-flow](https://github.com/NarenKarthikBM/cdo-flow) | *Author*
[![PyPI](https://img.shields.io/pypi/v/cdo-flow?color=e94560)](https://pypi.org/project/cdo-flow/) ![License](https://img.shields.io/badge/license-MIT-yellow)

A workflow layer on top of python-cdo-wrapper: write multi-step CDO pipelines in YAML or Python and run them in parallel, with provenance.
- **Impact:** reusable, version-controlled climate-data workflows instead of bash history.
- **Tech:** Python, CDO, YAML, Rich TUI.

### 🌧️ [ClimXtract](https://dlhrp.narenwebworks.in/) | *Author (in development)*
A browser tool for exploring downscaled CMIP6 precipitation projections over India: ensemble means, trends, model and scenario spread, and district/state time series.

### 🛰️ [IndiGIS](https://github.com/NarenKarthikBM/indigis) | *Author*
A climate-risk and geospatial portal for India that computes ETCCDI extreme indices, GEV return levels and trends at state and district level.
- **Tech:** Django, PostGIS, TiTiler, React, Docker.

[![](./horizontal-divider-gradiant.md)](#)

## 💻 Full-Stack & Product Work

### ⛳ ClubCaddy | *Founder & Lead Engineer* (2022–present)
Club-management and tournament platform used by the **[Tamil Nadu Golf Federation](https://tngf.in/)** and the **[South Zone Golf Tour](https://southzonegolftour.in/)**.
- **Impact:** 3,300+ members on the platform; digitised bookings, memberships and tournament management for both organisations.
- **What I own:** architecture, backend, frontend, mobile, deployment, monitoring and user support, end to end.
- **Tech:** Django, PostgreSQL, Next.js, React Native, serverless AWS (Lambda, RDS, Amplify).

### 🛒 [VendoLoco](https://vendoloco.com/) | *Co-founder & Developer* (2024–present)
A trusted local marketplace where IISER Bhopal students buy, sell and trade campus essentials.
- **Impact:** used by hundreds of students.
- **Tech:** Django, PostgreSQL, Next.js, AWS.

### 🧰 [NarenWebWorks](https://narenwebworks.in/) | *Freelance Software Engineer*
Custom web and mobile apps, APIs and cloud set-ups for clients, from small-business sites to production SaaS.

### 🎓 Building for IISER Bhopal
- 🌊 [WRH Lab website](https://wrh-lab-website.vercel.app) and the [Enal Diazo group](https://github.com/NarenKarthikBM/enal-diazo-group-iiserb) website for research groups.
- 🗳️ [EES symposium](https://github.com/NarenKarthikBM/ees-symposium): a live audience-polling app (vote, results, admin).
- 👾 [Cyberheathens](https://github.com/NarenKarthikBM/cyberheathens-home) coding-club site (core committee, 2023–25); web developer for the Science Council (2023–24).
- 🌦️ [FGRSWeatherStationAPI](https://github.com/NarenKarthikBM/FGRSWeatherStationAPI): a Django REST API serving weather-station observations.

[![](./horizontal-divider-gradiant.md)](#)

## 🏆 Awards & Honors

- 🥇 **Winner, ArmaCode 2025**: built *Planora*, an end-to-end event-management app, in a 24-hour hackathon at IISER Bhopal. ([API](https://github.com/NarenKarthikBM/planoraAPI) · [frontend](https://github.com/NarenKarthikBM/planora-frontend))
- 🥉 **3rd Place, StatusCode2 (2025)**: built *PawHub*, an animal-welfare platform (Django API, Next.js dashboard, Flutter app, ML lost-pet matching), at the 36-hour hackathon by IISER Kolkata & IIIT Kalyani, Vultr track. ([API](https://github.com/NarenKarthikBM/pawhubAPI))

---
<div align="center">
  <i>Last updated: December 2026</i>
</div>
