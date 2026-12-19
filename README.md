# Hey, I'm Naren 👋

### 🌍 Climate science student · 💻 Full-stack dev · ⛳ Founder of ClubCaddy

I'm in the final year of a BS-MS in Earth & Environmental Sciences at IISER Bhopal.
I've been writing code for over five years, mostly web apps, and lately a lot of climate data tools.

🌐 [research.narenwebworks.in](https://research.narenwebworks.in) &nbsp;·&nbsp; 📄 [CV (PDF)](https://research.narenwebworks.in/Naren_Karthik_BM_CV.pdf) &nbsp;·&nbsp; 💼 [LinkedIn](https://linkedin.com/in/narenkarthikbm)

[![](./horizontal-divider-gradiant.md)](#)

## ⚡ Stats & Contributions

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=NarenKarthikBM&show_icons=true&theme=radical&hide_border=true&count_private=true" alt="Naren's Stats" height="150" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=NarenKarthikBM&layout=compact&theme=radical&hide_border=true" alt="Top Languages" height="150" />
</div>

[![](./horizontal-divider-gradiant.md)](#)

## 🚀 About Me

Most of my time right now goes into my MS thesis. I'm working out how Indian cities will grow by 2050 and 2090: where new buildings will go, and which farmland and forest they'll replace.
The output is 100 m maps for 122 cities under four climate scenarios. These maps will go into WRF runs, so climate simulations of these cities stop assuming the city of 2090 looks like the city of 2020.
The models I needed (PLUS and FLUS) only existed as closed Windows programs, so I rewrote them in Python. That became [landuse-projector](https://github.com/NarenKarthikBM/landuse-projector).

Before climate took over, I mostly built web apps. I started **ClubCaddy** in 2022, and today the Tamil Nadu Golf Federation and the South Zone Golf Tour run their memberships, bookings and tournaments on it.
I also co-founded **VendoLoco**, a marketplace for students on campus, and I take on freelance work through **NarenWebWorks**.

I'm applying for PhDs in climate science and AI for weather and climate. If you work on that, I'd love to hear from you.

- 🔭 Working on: my thesis and landuse-projector, ClimXtract, and the ClubCaddy mobile app
- 🌱 Learning: deep learning for weather and climate
- 🎤 Recently: attended TROPMET 2026, the Indian Meteorological Society's symposium on physics-driven and AI-enabled weather prediction (NCMRWF, Noida)
- 💬 Ask me about: CDO, xarray, land-use models, Django, Next.js, AWS
- 📫 Reach me: [website](https://research.narenwebworks.in) · [naren22@iiserb.ac.in](mailto:naren22@iiserb.ac.in) · [narenkarthikbm@gmail.com](mailto:narenkarthikbm@gmail.com) · [LinkedIn](https://linkedin.com/in/narenkarthikbm)

[![](./horizontal-divider-gradiant.md)](#)

## 🛠️ What I Work With

| Area | Tools |
| :--- | :--- |
| **Climate & EO data** | CDO, xarray, NetCDF, CMIP6, ERA5 / Copernicus CDS, LUH2, Landsat |
| **ML & modelling** | scikit-learn (random forests, gradient boosting, neural nets), cellular-automaton land-change models |
| **Geospatial** | rasterio, GeoPandas, PostGIS, TiTiler, QGIS, Leaflet |
| **Web & mobile** | Django, FastAPI, Next.js, React, React Native, PostgreSQL |
| **Cloud & tooling** | AWS (Lambda, RDS, Amplify, EC2), Vercel, Docker, GitHub Actions, PyPI packaging |

[![](./horizontal-divider-gradiant.md)](#)

## 🔬 Climate Tools I've Built

**🗺️ [landuse-projector](https://github.com/NarenKarthikBM/landuse-projector)** &nbsp; [![PyPI](https://img.shields.io/pypi/v/landuse-projector?color=e94560)](https://pypi.org/project/landuse-projector/)<br>
My Python version of the PLUS and FLUS land-use models, and the engine behind my thesis. Give it the same config and seed and you get the same map, and it scores its predictions against real maps.

**🐍 [python-cdo-wrapper](https://github.com/NarenKarthikBM/python-cdo-wrapper)** &nbsp; [![PyPI](https://img.shields.io/pypi/v/python-cdo-wrapper?color=e94560)](https://pypi.org/project/python-cdo-wrapper/)<br>
I got tired of writing long CDO commands in bash, so I wrote a wrapper: chain the operators in Python and get an xarray dataset back.

**🔁 [cdo-flow](https://github.com/NarenKarthikBM/cdo-flow)** &nbsp; [![PyPI](https://img.shields.io/pypi/v/cdo-flow?color=e94560)](https://pypi.org/project/cdo-flow/)<br>
The next step: write a whole CDO pipeline once in YAML or Python, run it in parallel, and keep a record of everything it did.

**🌧️ [ClimXtract](https://dlhrp.narenwebworks.in/)** (manuscript in preparation)<br>
Browse deep-learning-downscaled CMIP6 rainfall projections for India (16 models, 1950–2100) by state or district. Ensemble means and trends are worked out in your browser, straight from Zarr stores, with no server in between.

**🧪 CLIWO, the Climate Impact Workbench** (design, paused)<br>
A design for one desktop workbench for climate-model evaluation and bias correction (ESMValTool, CSTools). The full app is still on paper, but its data core is what became python-cdo-wrapper and cdo-flow. [Slides](https://research.narenwebworks.in/docs/cliwo-presentation.pdf) · [design report](https://research.narenwebworks.in/docs/cliwo-design-report.pdf)

**🛰️ [IndiGIS](https://github.com/NarenKarthikBM/indigis)**<br>
A course project that grew: a climate-risk map of India with extreme rainfall and temperature indices, return levels and trends. [Report](https://research.narenwebworks.in/docs/indigis-report.pdf)

**📚 Smaller course projects**<br>
Mapping reservoir extent and water quality from Landsat 8 ([report](https://research.narenwebworks.in/docs/reservoir-report.pdf) · [QGIS model](https://research.narenwebworks.in/docs/reservoir-qgis-model.model3)), regression versus empirical methods for predicting evaporation ([report](https://research.narenwebworks.in/docs/evaporation-report.pdf)), and a review of CFD for indoor aerosol transport ([term paper](https://research.narenwebworks.in/docs/cfd-aerosol-term-paper.pdf)).

[![](./horizontal-divider-gradiant.md)](#)

## 💻 Things I've Shipped

**⛳ ClubCaddy** (2022 – now)<br>
My longest-running project. It handles memberships, bookings and tournaments for the [Tamil Nadu Golf Federation](https://tngf.in/) and the [South Zone Golf Tour](https://southzonegolftour.in/), with 3,300+ members on it.
I built the whole thing (backend, web, mobile, AWS) and I still run it, support included.<br>
<sub>Django · PostgreSQL · Next.js · React Native · AWS Lambda, RDS, Amplify</sub>

**🛒 [VendoLoco](https://vendoloco.com/)** (2024 – now)<br>
A buy-and-sell marketplace for IISER Bhopal students, used by a few hundred people on campus.<br>
<sub>Django · PostgreSQL · Next.js · AWS</sub>

**🧰 [NarenWebWorks](https://narenwebworks.in/)**<br>
Where my freelance work lives: websites, apps and cloud set-ups for clients.

**🎓 Around campus**
- Websites for the [WRH Lab](https://github.com/NarenKarthikBM/WRH-lab-website) and the [Enal Diazo group](https://github.com/NarenKarthikBM/enal-diazo-group-iiserb)
- A live polling app for the [EES symposium](https://github.com/NarenKarthikBM/ees-symposium)
- The [Cyberheathens](https://github.com/NarenKarthikBM/cyberheathens-home) coding club site (core team, 2023–25), and web dev for the Science Council (2023–24)
- A small Django [API for weather-station data](https://github.com/NarenKarthikBM/FGRSWeatherStationAPI)

[![](./horizontal-divider-gradiant.md)](#)

## 🏆 Hackathons

- 🥇 **Won ArmaCode 2025** with *Planora*, an event-management app we built in 24 hours ([API](https://github.com/NarenKarthikBM/planoraAPI) · [frontend](https://github.com/NarenKarthikBM/planora-frontend))
- 🥉 **3rd place at StatusCode2 2025** with *PawHub*, an animal-welfare platform with an ML model that matches lost pets ([API](https://github.com/NarenKarthikBM/pawhubAPI))

---
<div align="center">
  <i>Last updated: December 2026</i>
</div>
