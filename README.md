<div align="center">

<a href="https://doi.org/10.14569/IJACSA.2026.0171097"><img src="./hero.svg" width="100%" alt="Babak Rad Jahanbani: MSc researcher at Bahçeşehir University. Trustworthy ML evaluation, data leakage, reproducible research." /></a>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1300&color=D4A84B&center=true&vCenter=true&width=720&lines=Can+an+offline+score+be+trusted%3F;Reported+ROC-AUC+0.995+%E2%86%92+about+0.63+at+decision+time;MSc+Information+Technologies+%40+Bah%C3%A7e%C5%9Fehir+%C2%B7+CGPA+3.84;Full-stack+developer+%C2%B7+30%2B+production+platforms;Looking+for+a+PhD+position+in+ML+%C2%B7+autumn+2027" alt="Can an offline score be trusted?" />

<p>
  <a href="mailto:babakrad.jahanbani@bahcesehir.edu.tr"><img src="https://img.shields.io/badge/Email-0A0E16?style=for-the-badge&logo=maildotru&logoColor=D4A84B" alt="Email" /></a>
  <a href="https://orcid.org/0009-0001-6910-9747"><img src="https://img.shields.io/badge/ORCID-0009--0001--6910--9747-0A0E16?style=for-the-badge&logo=orcid&logoColor=D4A84B&labelColor=0A0E16" alt="ORCID" /></a>
  <a href="https://www.linkedin.com/in/babak-rad-jahanbani"><img src="https://img.shields.io/badge/LinkedIn-0A0E16?style=for-the-badge&logo=linkedin&logoColor=D4A84B" alt="LinkedIn" /></a>
  <a href="https://doi.org/10.14569/IJACSA.2026.0171097"><img src="https://img.shields.io/badge/Paper-IJACSA_2026-0A0E16?style=for-the-badge&logo=doi&logoColor=D4A84B&labelColor=0A0E16" alt="Paper" /></a>
</p>

</div>

---

### `$ whoami`

```yaml
name:       Babak Rad Jahanbani
now:        MSc candidate, Information Technologies (English, thesis) · Bahçeşehir University, Istanbul
supervisor: Prof. Ahmet Sayar
cgpa:       3.84 / 4.00 · all course work done · defence April 2027 · degree June 2027
research:   trustworthy ML evaluation · data leakage · point-in-time correctness · reproducible research
next:       PhD in machine learning or data science · from autumn 2027
work:       Full-Stack Developer @ WebVista Co., Istanbul · co-founder of Xponent (2015–2025)
languages:  Persian, Azerbaijani (native) · English (fluent) · Turkish (C1, TÖMER)
```

---

### 🔬 Research

My research asks one question: **can an offline score be trusted?**

A cart-abandonment model reported a ROC-AUC of **0.995** on 43,917 sessions. I traced every feature back to the raw event log and found three leakage mechanisms. With only the information available at decision time, the score fell to about **0.63**.

My second study turns that audit into a point-in-time checklist. It tests the checklist on five independent e-commerce datasets with 26 seeded leaks and 14 leak-free controls. The checklist flagged 11 leaks, partly flagged 3 and missed 12, with no false alarm. Two independent raters scored it, and the low agreement led to revised scoring rules.

#### Publications

- **B. Rad Jahanbani** and A. Sayar (2026). *When Offline Performance Misleads: A Leakage Audit of Completed-Session Features for Cart-Abandonment Prediction.* International Journal of Advanced Computer Science and Applications (IJACSA), 17(10), 1109–1118. [doi:10.14569/IJACSA.2026.0171097](https://doi.org/10.14569/IJACSA.2026.0171097)
- **B. Rad Jahanbani** and A. Sayar. *Does a Leakage Checklist Transfer? Testing and Extending a Point-in-Time Audit for Cart-Abandonment Prediction on Independent E-Commerce Data.* Manuscript under review, 2026.

<details>
<summary><b>Cite the paper (BibTeX)</b></summary>

```bibtex
@article{RadJahanbani2026Leakage,
  author  = {Rad Jahanbani, Babak and Sayar, Ahmet},
  title   = {When Offline Performance Misleads: A Leakage Audit of
             Completed-Session Features for Cart-Abandonment Prediction},
  journal = {International Journal of Advanced Computer Science and Applications},
  volume  = {17},
  number  = {10},
  pages   = {1109--1118},
  year    = {2026},
  doi     = {10.14569/IJACSA.2026.0171097}
}
```

</details>

#### Research software

| Repository | What it does |
|---|---|
| [**cart-abandonment-leakage-audit**](https://github.com/brjahanbani/cart-abandonment-leakage-audit) <br/> [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24202793.svg)](https://doi.org/10.5281/zenodo.24202793) | Code and aggregate results for both papers, MIT licence. One script rebuilds the data table from the raw event log and recomputes every number quoted in the papers. Each number has a provenance record. |
| Streaming scoring pipeline <br/> <sub>course project, Big Data and Analytics</sub> | Real-time scoring with Apache Kafka, Apache Spark, MongoDB and an LSTM model in PyTorch. |

**Thesis (working title):** *When Offline Evaluation Misleads: Auditing Cart-Abandonment Prediction for Leakage and Testing Whether the Audit Transfers.*

---

### 🛠️ Engineering

I built production software for more than ten years before research. That work is why I ask what a model could really know at the moment it predicts.

#### Live now: built at WebVista Co., Istanbul (since Aug 2026)

Seven web platforms for the brands of a multi-company group, and a custom Kanban and CRM application.

<table>
<tr>
<td width="25%" valign="top" align="center"><a href="https://web-vista.com"><b>🌐 Web Vista</b></a><br/><sub>Digital agency</sub></td>
<td width="25%" valign="top" align="center"><a href="https://yanginkriminal.com"><b>🔍 Yangın Kriminal</b></a><br/><sub>Fire investigation</sub></td>
<td width="25%" valign="top" align="center"><a href="https://yanginegitim.net"><b>🎓 Yangın Eğitim</b></a><br/><sub>Fire-safety training</sub></td>
<td width="25%" valign="top" align="center"><a href="https://yanginmalzeme.com"><b>🧯 Yangın Malzeme</b></a><br/><sub>E-commerce store</sub></td>
</tr>
<tr>
<td width="25%" valign="top" align="center"><a href="https://mareliainvest.com"><b>🏛️ Marelia Invest</b></a><br/><sub>Real estate</sub></td>
<td width="25%" valign="top" align="center"><a href="https://mareliahealth.com"><b>🦷 Marelia Health</b></a><br/><sub>Health tourism</sub></td>
<td width="25%" valign="top" align="center"><a href="https://ledvistamedia.com"><b>💡 Ledvista Media</b></a><br/><sub>Digital media</sub></td>
<td width="25%" valign="top" align="center"><b>🗂️ Kanban + CRM</b><br/><sub>Client tracking and task automation</sub></td>
</tr>
</table>

#### Featured build

**💍 Gold-Solution:** full-stack e-commerce for gold jewellery. Prices follow the live gold price, gram weight, tax and labour cost. It supports variant inventory, tiered customer badges, and online, point-of-sale and assisted orders.
`NestJS` `Next.js 14` `Prisma` `Supabase` `Turborepo`

<details>
<summary><b>📜 Experience</b></summary>
<br/>

| When | Role | Highlights |
|---|---|---|
| **Aug 2026 – now** | Full-Stack Developer · **WebVista Co.**, Istanbul | 7 web platforms and a custom Kanban/CRM app for a multi-company group |
| **Feb 2022 – Aug 2026** | Web Developer · **Xponent**, Tehran | E-commerce in Angular and Node.js; pricing engine for jewellery shops based on the live gold price |
| **Feb 2015 – Sep 2025** | Co-Founder, Product Owner and Business Systems Analyst · **Xponent** | 30+ production platforms in retail, manufacturing, luxury goods and e-learning · 2M+ customer orders · 80%+ client retention |
| 2020 – 2023 | ↳ Bargheman (Ministry of Energy) | UI/UX and product flows for a national bill-payment platform, 25M+ registered users |
| 2018 – 2025 | ↳ Darbaran (door manufacturer) | 7–8 spreadsheet and paper processes replaced by one B2B order platform |
| **Jan 2013 – Feb 2015** | ERP Advisor and Systems Analyst · **Hesab Rayan** | Gap analyses, ERP configuration, process automation |
| 2009 – 2012 | Instructor · Primavera P6 and MS Project | Project-planning software courses, Tabriz |

</details>

---

### ⚙️ Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,mongodb,kafka,postgres,latex,git&theme=dark" alt="Python, PyTorch, MongoDB, Kafka, PostgreSQL, LaTeX, Git" /><br/>
  <img src="https://skillicons.dev/icons?i=ts,js,angular,react,nextjs,nestjs,nodejs,prisma,supabase,docker,figma&theme=dark" alt="TypeScript, JavaScript, Angular, React, Next.js, NestJS, Node.js, Prisma, Supabase, Docker, Figma" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/scikit--learn-0A0E16?style=flat-square&logo=scikitlearn&logoColor=D4A84B" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/pandas-0A0E16?style=flat-square&logo=pandas&logoColor=D4A84B" alt="pandas" />
  <img src="https://img.shields.io/badge/XGBoost-0A0E16?style=flat-square" alt="XGBoost" />
  <img src="https://img.shields.io/badge/Apache_Spark-0A0E16?style=flat-square&logo=apachespark&logoColor=D4A84B" alt="Apache Spark" />
  <img src="https://img.shields.io/badge/Agile_·_Scrum-0A0E16?style=flat-square&logo=jira&logoColor=D4A84B" alt="Agile and Scrum" />
  <img src="https://img.shields.io/badge/Claude_Code-0A0E16?style=flat-square&logo=anthropic&logoColor=D4A84B" alt="Claude Code" />
  <img src="https://img.shields.io/badge/Copilot-0A0E16?style=flat-square&logo=githubcopilot&logoColor=D4A84B" alt="GitHub Copilot" />
</p>

<p align="center"><sub><b>Methods:</b> temporal validation · leakage auditing · ROC and PR analysis · Cohen's κ · systems and requirements analysis</sub></p>

---

### 🎓 Education

| | Degree | School |
|:--:|---|---|
| 🧪 | **MSc, Information Technologies** (English, with thesis) · CGPA 3.84 / 4.00 · 2025 – 2027 | Bahçeşehir University, Istanbul |
| 📈 | **MBA, Marketing Management** · 2012 – 2015 | Kharazmi University, Tehran |
| ⚙️ | **BSc, Industrial Engineering** · 2006 – 2011 | University of Tabriz |

<sub><b>Selected MSc courses:</b> Machine Learning and Pattern Recognition · Data Mining · Big Data and Analytics · Computer Vision (A) · Research Methods and Ethics (A)</sub>

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/brjahanbani/brjahanbani/output/github-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/brjahanbani/brjahanbani/output/github-snake.svg" alt="Contribution snake" width="100%" />
</picture>

**Open to PhD positions in machine learning and data science, from autumn 2027.**

<a href="mailto:babakrad.jahanbani@bahcesehir.edu.tr"><img src="https://img.shields.io/badge/GET_IN_TOUCH_→-D4A84B?style=for-the-badge&labelColor=0A0E16" alt="Get in touch" /></a>

<sub>Istanbul, Türkiye</sub>

</div>
