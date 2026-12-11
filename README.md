<p align="center">
  <a href="https://nelmkt.com"><img src="assets/banner.png" width="100%" alt="Nelly Almaktoum - نيللي المكتوم: ML researcher and inventor"></a>
</p>

<p align="center">
  <b>Hi, I'm Nelly. I build things that measure the real world and then check whether they're right.</b><br>
  CS student at King Abdulaziz University (FCIT, Waed track) in Jeddah, Saudi Arabia<br>
  Youngest UN-certified Saudi researcher - 9 national and international awards
</p>

<p align="center">
  <a href="https://nelmkt.com"><img src="https://img.shields.io/badge/Portfolio-nelmkt.com-ff4f9a?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=2a0a20" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/nelmkt/"><img src="https://img.shields.io/badge/LinkedIn-nelmkt-ff8a3d?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHZpZXdCb3g9JzAgMCAyNCAyNCc+PHBhdGggZmlsbD0nd2hpdGUnIGQ9J00yMC40NSAyMC40NWgtMy41NnYtNS41N2MwLTEuMzMtLjAyLTMuMDQtMS44NS0zLjA0LTEuODUgMC0yLjE0IDEuNDUtMi4xNCAyLjk0djUuNjdIOS4zNVY5aDMuNDF2MS41NmguMDVjLjQ4LS45IDEuNjQtMS44NSAzLjM3LTEuODUgMy42IDAgNC4yNyAyLjM3IDQuMjcgNS40NnY2LjI4ek01LjM0IDcuNDNhMi4wNiAyLjA2IDAgMSAxIDAtNC4xMyAyLjA2IDIuMDYgMCAwIDEgMCA0LjEzek03LjEyIDIwLjQ1SDMuNTZWOWgzLjU2djExLjQ1ek0yMi4yMiAwSDEuNzdDLjc5IDAgMCAuNzcgMCAxLjczdjIwLjU0QzAgMjMuMjMuNzkgMjQgMS43NyAyNGgyMC40NWMuOTggMCAxLjc4LS43NyAxLjc4LTEuNzNWMS43M0MyNCAuNzcgMjMuMiAwIDIyLjIyIDB6Jy8+PC9zdmc+&labelColor=2a0a20" alt="LinkedIn"></a>
  <a href="https://x.com/nelmkt"><img src="https://img.shields.io/badge/X-@nelmkt-f2c12e?style=for-the-badge&logo=x&logoColor=white&labelColor=2a0a20" alt="X"></a>
  <a href="mailto:nelly@nelmkt.com"><img src="https://img.shields.io/badge/Email-nelly%40nelmkt.com-2fbf71?style=for-the-badge&logo=gmail&logoColor=white&labelColor=2a0a20" alt="Email"></a>
</p>

<p align="center">
  <a href="https://orcid.org/0009-0007-9887-0280"><img src="https://img.shields.io/badge/ORCID-0009--0007--9887--0280-3d9be9?style=flat-square&logo=orcid&logoColor=white&labelColor=2a0a20" alt="ORCID"></a>
  <a href="https://scholar.google.com/citations?user=MAgd-b0AAAAJ"><img src="https://img.shields.io/badge/Google%20Scholar-Nelly%20F.%20Almaktoum-6e62e5?style=flat-square&logo=googlescholar&logoColor=white&labelColor=2a0a20" alt="Google Scholar"></a>
  <a href="https://www.researchgate.net/profile/Nelly-Almaktoum"><img src="https://img.shields.io/badge/ResearchGate-Nelly--Almaktoum-a855e0?style=flat-square&logo=researchgate&logoColor=white&labelColor=2a0a20" alt="ResearchGate"></a>
</p>

<p align="center"><img src="assets/divider.svg" width="600" alt=""></p>

## About me

My first real project was a trash bin. [Aykah](https://github.com/nelmkt/Smart-Bin-Aykah) started as my high school graduation project and turned into a solar-powered smart bin, a patent, and a UN award at COP16 when I was 16. That's when I realised I like the whole loop: finding a problem, building something for it, and then testing it hard enough to know if it actually works.

Now I study computer science at KAU and most of my time goes into machine learning on real data. [Wahaj](https://github.com/nelmkt/Wahaj-Framework) uses satellite images to measure how much urban trees actually cool a city, and refuses to trust a model that only looks accurate. [Maeen](https://github.com/nelmkt/maeen) listens to sensors inside water pipes and says what's leaking, where, and why.

I want to do a Ph.D. and stay in research. When I'm not coding I'm usually drawing or painting, which is also why [my website](https://nelmkt.com) is a playable arcade (there's a normal version too, one click away).

<p align="center"><img src="assets/divider.svg" width="600" alt=""></p>

## Research and projects

### [Maeen - مَعين](https://github.com/nelmkt/maeen)

<a href="https://github.com/nelmkt/maeen"><img align="right" width="360" src="https://raw.githubusercontent.com/nelmkt/maeen/main/reports/leak_size_sweep.png" alt="Maeen: leak detection and correct pipe segment for every leak size, from under 2% of the flow upward"></a>

My newest project. Maeen watches pressure, flow and water-quality sensors along a pipeline and turns them into a plain answer: what's wrong, where it is, how bad it is, and what to do. The name is the Quranic word for flowing, pure water.

The part I'm proudest of is that it beats the usual threshold rules by a lot: 94.1% accuracy across 6 fault types with 0.3% false alarms on scenarios it never saw (threshold rules get 78.5%). It finds the right pipe segment 99.9% of the time, to within about 110 m on a 5 km line, and catches a typical leak in about 5 minutes. It's a working prototype, trained and stress-tested on a physics-based simulator, with a FastAPI service and an Arabic/English dashboard that explains every alert.

<p>
  <a href="https://github.com/nelmkt/maeen/blob/main/reports/EVALUATION.md"><img src="https://img.shields.io/badge/Evaluation%20report-3d9be9?style=flat-square&labelColor=2a0a20" alt="Evaluation report"></a>
  <img src="https://img.shields.io/badge/Python-3d9be9?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-3d9be9?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/Anomaly%20detection-3d9be9?style=flat-square" alt="Anomaly detection">
  <img src="https://img.shields.io/badge/FastAPI-3d9be9?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Docker-3d9be9?style=flat-square&logo=docker&logoColor=white" alt="Docker">
</p>

<br clear="right">

### [Wahaj - وهّاج](https://github.com/nelmkt/Wahaj-Framework)

<a href="https://github.com/nelmkt/Wahaj-Framework"><img align="right" width="360" src="https://raw.githubusercontent.com/nelmkt/Wahaj-Framework/v11-framework-ml/figures_r1/fig_r1_dose_contrasts.png" alt="Wahaj: measured land surface temperature change for each number of greened pixels, relative to matched never-vegetated controls"></a>

Jeddah plants trees to cool down, but the water for those trees largely comes from desalination, and that costs energy. I wanted to know if the trade is worth it, so I built a framework in Python and Google Earth Engine to measure it from Landsat images.

What it found: each greened pixel outside the built-up area cools the ground by about 1.18 °C, and that result held up under the robustness checks I ran on it. The surprise was the machine learning side. My XGBoost temperature model scored R² 0.795 in spatial cross-validation, which looks great, but it still got the cooling from planting wrong by up to 7.2 °C. So Wahaj has gates that test the model before anyone uses it, and blocks it where it can't be trusted. Each degree of cooling also comes with a water and energy bill (about 2.9–5.3 MWh a year of desalination), so a city can see the real cost.

Wahaj won three international special awards at SIIF 2026 in Seoul, including the NRCT Gold Medal for Best International Invention. Everything is archived on Zenodo so anyone can rerun it.

<p>
  <a href="https://doi.org/10.5281/zenodo.23168529"><img src="https://img.shields.io/badge/DOI-10.5281%2Fzenodo.23168529-2fbf71?style=flat-square&labelColor=2a0a20" alt="DOI"></a>
  <a href="https://github.com/nelmkt/Wahaj-Framework/releases/latest"><img src="https://img.shields.io/github/v/release/nelmkt/Wahaj-Framework?style=flat-square&color=2fbf71&labelColor=2a0a20" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Python-2fbf71?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/XGBoost-2fbf71?style=flat-square" alt="XGBoost">
  <img src="https://img.shields.io/badge/Google%20Earth%20Engine-2fbf71?style=flat-square&logo=googleearthengine&logoColor=white" alt="Google Earth Engine">
  <img src="https://img.shields.io/badge/Landsat%208-2fbf71?style=flat-square" alt="Landsat 8">
  <img src="https://img.shields.io/badge/Spatial%20statistics-2fbf71?style=flat-square" alt="Spatial statistics">
</p>

<br clear="right">

### [Aykah - آيكة](https://github.com/nelmkt/Smart-Bin-Aykah)

<a href="https://github.com/nelmkt/Smart-Bin-Aykah"><img align="right" width="220" src="https://raw.githubusercontent.com/nelmkt/Smart-Bin-Aykah/main/images/prototype.jpg" alt="The Aykah smart bin prototype"></a>

The project that started it all. Aykah is a low-cost, solar-powered smart bin: a Raspberry Pi measures how full it is with an ultrasonic sensor, shows its status on an LCD and LEDs, and filters the air. I surveyed 222 people about how they throw things away, built the prototype myself, and turned it into a business concept.

It's patented, won the Young Researchers Award (Modern Technologies) at UNCCD COP16, took bronze at i3EC 2026 in Malaysia, and the [Saudi Gazette](https://saudigazette.com.sa/article/664214/saudi-arabia/how-curiosity-led-a-saudi-teenager-to-develop-a-un-award-winning-smart-waste-management-solution) wrote about it.

<p>
  <img src="https://img.shields.io/badge/Patented-a855e0?style=flat-square" alt="Patented">
  <img src="https://img.shields.io/badge/IoT-a855e0?style=flat-square" alt="IoT">
  <img src="https://img.shields.io/badge/Raspberry%20Pi-a855e0?style=flat-square&logo=raspberrypi&logoColor=white" alt="Raspberry Pi">
  <img src="https://img.shields.io/badge/Solar%20power-a855e0?style=flat-square" alt="Solar power">
  <img src="https://img.shields.io/badge/Rapid%20prototyping-a855e0?style=flat-square" alt="Rapid prototyping">
</p>

<br clear="right">

<p align="center"><img src="assets/divider.svg" width="600" alt=""></p>

## Recognition

Everything with a link has proof behind it.

| Year | Recognition | Awarded by |
| :---: | --- | --- |
| — | **Patent** for Aykah, a solar-powered IoT smart waste management system | Inventor: Nelly Almaktoum |
| 2026 | [**International Special Award - Thailand**](https://x.com/nelmkt/status/2130191466756493548), with the Gold Medal for Best International Invention, for Wahaj at the Seoul International Invention Fair (SIIF) 2026, representing Saudi Arabia | National Research Council of Thailand (NRCT) |
| 2026 | [**International Special Award - Taiwan**](https://x.com/nelmkt/status/2130191466756493548), with the Special Medal for Breakthrough Invention, for Wahaj at SIIF 2026, representing Saudi Arabia | Taiwan, SIIF 2026 |
| 2026 | [**International Special Award - Hong Kong**](https://x.com/nelmkt/status/2130191466756493548) for excellence in research and invention, for Wahaj at SIIF 2026, representing Saudi Arabia; youngest inventor in the King Abdulaziz University delegation | Hong Kong, SIIF 2026 |
| 2026 | [**Bronze medal**](https://nelmkt.com/proof/i3ec-26-bronze-certificate.jpg), International Invention, Innovation & Entrepreneurship Idea Competition 2026 (i3EC’26), representing King Abdulaziz University with Aykah | Kolej Poly-Tech MARA (KPTM), Malaysia |
| 2026 | International recognition for Aykah’s bronze-medal entry at i3EC’26 | Malaysia Innovation, Invention & Creativity Association (MIICA) |
| 2026 | [**Poster finalist**](https://nelmkt.com/proof/kaust-hpcai-finalist.png), student poster session at the Saudi HPC/AI Conference 2026, with “When an Accurate Urban Heat Model Cannot Forecast Greening Effects in Jeddah” (Wahaj) | KAUST |
| 2026 | [Feature story](https://saudigazette.com.sa/article/664214/saudi-arabia/how-curiosity-led-a-saudi-teenager-to-develop-a-un-award-winning-smart-waste-management-solution) on my journey from curiosity to the award-winning Aykah smart bin | Saudi Gazette |
| 2026 | [Certificate of Appreciation](https://nelmkt.com/proof/kau-appreciation.jpg) for distinguished participation in local and international competitions | King Abdulaziz University |
| 2026 | [Academic Excellence Award 2025–2026](https://nelmkt.com/proof/kau-academic-excellence.jpg), for a GPA of 4.5 or higher across two consecutive semesters | King Abdulaziz University |
| 2025 | [IEEE Ideation Competition, **3rd place**](https://nelmkt.com/proof/ieee-ideation-effat.jpg) for best technological innovation at the 22nd International Learning and Technology Conference, as presenter and team lead of five | IEEE |
| 2024 | [**Young Researchers Award, Modern Technologies.**](https://nelmkt.com/proof/unccd-cop16-young-researchers.jpg) Selected by an international panel and received at 16, making me the youngest UN-certified Saudi researcher (youngest of 209 researchers and professors from 36 countries) | United Nations Convention to Combat Desertification (UNCCD COP16) |
| 2024 | [National recognition](https://x.com/NCMKSA/status/1867220237566849266) for Aykah among the selected Young Researchers at UNCCD COP16 | National Center for Meteorology (NCM) |
| 2024 | National recognition for Aykah | Ministry of Environment, Water and Agriculture (MEWA) |
| 2022 | [National Mathematics Olympiad, final stage](https://nelmkt.com/proof/math-olympiad-2022.jpg), representing the Western Region | Ministry of Education, Saudi Arabia |

<p align="center"><img src="assets/divider.svg" width="600" alt=""></p>

## Education

| School | Programme | Years |
| --- | --- | :---: |
| **King Abdulaziz University** | BS Computer Science, FCIT - Waed Distinctive Excellence track for gifted students | 2025–2030 |
| **Dar Al Fikr Schools** | American High School Diploma - Mawhiba Alumna | 2022–2025 |

<p align="center"><img src="assets/divider.svg" width="600" alt=""></p>

## Technical skills

**Languages**

<p>
  <img src="https://img.shields.io/badge/Python-ff4f9a?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Rust-ff4f9a?style=for-the-badge&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/Ruby-ff4f9a?style=for-the-badge&logo=ruby&logoColor=white" alt="Ruby">
  <img src="https://img.shields.io/badge/TypeScript-ff4f9a?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/JavaScript-ff4f9a?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript">
</p>

**Working knowledge**

<p>
  <img src="https://img.shields.io/badge/C++-ff8a3d?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/C%23-ff8a3d?style=for-the-badge&logo=dotnet&logoColor=white" alt="C#">
  <img src="https://img.shields.io/badge/Java-ff8a3d?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java">
</p>

**ML engineering and data**

<p>
  <img src="https://img.shields.io/badge/XGBoost-f2c12e?style=for-the-badge" alt="XGBoost">
  <img src="https://img.shields.io/badge/scikit--learn-f2c12e?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/PyTorch-f2c12e?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/pandas-f2c12e?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/NumPy-f2c12e?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Spatial%20cross--validation-f2c12e?style=for-the-badge" alt="Spatial cross-validation">
  <img src="https://img.shields.io/badge/Anomaly%20detection-f2c12e?style=for-the-badge" alt="Anomaly detection">
  <img src="https://img.shields.io/badge/Explainable%20AI-f2c12e?style=for-the-badge" alt="Explainable AI">
  <img src="https://img.shields.io/badge/MLOps-f2c12e?style=for-the-badge" alt="MLOps">
  <img src="https://img.shields.io/badge/Matplotlib-f2c12e?style=for-the-badge" alt="Matplotlib">
</p>

**Remote sensing**

<p>
  <img src="https://img.shields.io/badge/Google%20Earth%20Engine-2fbf71?style=for-the-badge&logo=googleearthengine&logoColor=white" alt="Google Earth Engine">
  <img src="https://img.shields.io/badge/Landsat%208%20Collection%202-2fbf71?style=for-the-badge" alt="Landsat 8 Collection 2">
</p>

**Front end**

<p>
  <img src="https://img.shields.io/badge/HTML-3d9be9?style=for-the-badge&logo=html5&logoColor=white" alt="HTML">
  <img src="https://img.shields.io/badge/CSS-3d9be9?style=for-the-badge&logo=css&logoColor=white" alt="CSS">
  <img src="https://img.shields.io/badge/JavaScript-3d9be9?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript">
  <img src="https://img.shields.io/badge/TypeScript-3d9be9?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Next.js-3d9be9?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js">
</p>

**Back end**

<p>
  <img src="https://img.shields.io/badge/Python-6e62e5?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Ruby-6e62e5?style=for-the-badge&logo=ruby&logoColor=white" alt="Ruby">
  <img src="https://img.shields.io/badge/Rust-6e62e5?style=for-the-badge&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/Node.js-6e62e5?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/FastAPI%20%26%20REST%20APIs-6e62e5?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI & REST APIs">
  <img src="https://img.shields.io/badge/Pydantic-6e62e5?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic">
</p>

**Tools**

<p>
  <img src="https://img.shields.io/badge/Git-ff4f9a?style=for-the-badge&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/Docker-ff4f9a?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/GitHub%20Actions-ff4f9a?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/pytest-ff4f9a?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest">
  <img src="https://img.shields.io/badge/MATLAB-ff4f9a?style=for-the-badge" alt="MATLAB">
</p>

**Hardware**

<p>
  <img src="https://img.shields.io/badge/Raspberry%20Pi-a855e0?style=for-the-badge&logo=raspberrypi&logoColor=white" alt="Raspberry Pi">
  <img src="https://img.shields.io/badge/Embedded%20systems-a855e0?style=for-the-badge" alt="Embedded systems">
  <img src="https://img.shields.io/badge/Ultrasonic%20sensors-a855e0?style=for-the-badge" alt="Ultrasonic sensors">
  <img src="https://img.shields.io/badge/LCD%20%26%20LED%20interfaces-a855e0?style=for-the-badge" alt="LCD and LED interfaces">
  <img src="https://img.shields.io/badge/Solar%20power%20systems-a855e0?style=for-the-badge" alt="Solar power systems">
  <img src="https://img.shields.io/badge/IoT%20prototyping-a855e0?style=for-the-badge" alt="IoT prototyping">
  <img src="https://img.shields.io/badge/Skeleton%20prototyping-a855e0?style=for-the-badge" alt="Skeleton prototyping">
</p>

<p align="center"><img src="assets/divider.svg" width="600" alt=""></p>

## Community

I like being where things get organised. These days that's mostly tech teams at KAU:

| Role | Where |
| --- | --- |
| **Technical Committee Lead** | Waed Students Community, King Abdulaziz University |
| **Webmaster** | IEEE KAU SB (Female) Research Community, 2027 term |
| **Member, Tech Department** | IEEE SB KAU, 2027 term |
| **Vice Leader, Tech Department** | Programming Club KAU, 2027 term |
| **Vice Leader, Tech Department** | Microsoft Learn Student Ambassadors Club (LSAC), KAU |
| **CM Experience Member** | Google Developer Groups on Campus, KAU |
| **Project Coordinator, Talks X** | Engineering Day 2027 |
| **Layout & Design Specialist** | Engineering Day 2027 Planning Department |
| **Member** | Scientific Research Club, KAU |
| **Coordinator** | Annual Waed Workshop 2027 |
| **Mawhiba Alumna** | National programme for gifted students (classes 2022–2025) |

<p align="center"><img src="assets/divider.svg" width="600" alt=""></p>

## Get in touch

If you're working on something in ML, remote sensing or sustainability and want a collaborator, I'd love to hear about it. [Email](mailto:nelly@nelmkt.com) or [LinkedIn](https://www.linkedin.com/in/nelmkt/) is the quickest way to reach me, and I'm on [X](https://x.com/nelmkt) too. I work in Arabic and English.

Or just go press start at [nelmkt.com](https://nelmkt.com).

<p align="center"><i>stay curious</i></p>
