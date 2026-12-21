<p align="center">
  <a href="https://nelmkt.com"><img src="assets/banner.png" width="100%" alt="Nelly Almaktoum - نيللي المكتوم: ML researcher and inventor"></a>
</p>

<p align="center">
  Computer science at King Abdulaziz University (FCIT, Waed track), Jeddah<br>
  <b>Youngest UN-Certified Saudi Researcher</b>, a title for excellence in research in the technology sector | <b>18 awards and honours in total</b>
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

It started with a trash bin. In my last year of high school I built [Aykah](https://github.com/nelmkt/Smart-Bin-Aykah), a solar-powered smart bin. It turned into a patent (No. SA49506833), and at 16 it got me the UN's Young Researchers Award in Modern Technologies at COP16 in Riyadh. Separately, I hold the title of youngest UN-certified Saudi researcher, for excellence in research in the technology sector.

What Aykah really taught me is that I love the whole loop: notice a problem, build something for it, then test it until I actually believe it works. Building is the fun part. Testing is where I learn things.

These days I study computer science at KAU, and most of my time goes into machine learning on messy data. [Wahaj](https://github.com/nelmkt/Wahaj-Framework) uses satellite images to measure how much trees really cool Jeddah, and it refuses to trust a model just because the model looks accurate. [Maeen](https://github.com/nelmkt/maeen) listens to sensors inside water pipes and tells you what's leaking, where, and why.

My projects so far lean towards sustainability, but that's where the problems happened to find me, not the only thing I want to work on. I'd love to take on engineering and health problems next, anywhere careful ML and real data can make a difference.

I want to do a Ph.D. and stay in research for as long as they'll let me. Outside of research I'm a gamer, and I draw and paint a lot, so [my website](https://nelmkt.com) ended up as a little arcade you can actually play (there's a normal version too).

<p align="center"><img src="assets/divider.svg" width="600" alt=""></p>

## Research and projects

### [Maeen - مَعين](https://github.com/nelmkt/maeen)

<a href="https://github.com/nelmkt/maeen"><img align="right" width="360" src="https://raw.githubusercontent.com/nelmkt/maeen/main/reports/leak_size_sweep.png" alt="Maeen: leak detection and correct pipe segment for every leak size, from under 2% of the flow upward"></a>

My newest one. Water pipes leak quietly, and by the time someone notices, a lot of water is gone. Maeen watches pressure, flow and water-quality sensors along a pipeline and gives a plain answer: what's wrong, where, how bad, and what to do about it. The name is the Quranic word for pure, flowing water.

The numbers I'm proudest of: 94.1% accuracy across 6 fault types with only 0.3% false alarms, on scenarios it never saw in training. The usual threshold rules get 78.5%. It points to the right pipe segment 99.9% of the time, within about 110 m on a 5 km line, and catches a typical leak in about 5 minutes. To be clear, it's a working prototype trained and stress-tested on a physics-based simulator, not a deployed system yet. It has a FastAPI service and an Arabic/English dashboard that explains every alert in words.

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

<a href="https://nelmkt.github.io/Wahaj-Framework/demo/"><img align="right" width="360" src="https://raw.githubusercontent.com/nelmkt/Wahaj-Framework/v11-framework-ml/docs/assets/wahaj_demo.png" alt="The Wahaj interactive demo: measured cooling, model error and the cost of each degree of cooling in Jeddah"></a>

Jeddah plants trees to cool down, but almost every one of them is watered with desalinated seawater, and desalination eats energy. I wanted to know if that trade is actually worth it, so I built a framework in Python and Google Earth Engine to measure it from Landsat images.

The good news: each greened pixel outside the built-up area cools the ground by about 1.18 °C, and that held up under every robustness check I threw at it. The plot twist was the machine learning. My XGBoost model scored R² 0.795 in spatial cross-validation, which looks great, and it still got the cooling from planting wrong by up to 7.2 °C. That's why Wahaj tests the model against real measurements before anyone is allowed to use it, and blocks it where it can't be trusted. It also puts a bill on every degree of cooling (about 2.9–5.3 MWh a year of desalination), so a city can see what it's really paying.

Wahaj won three international special awards and two medals at SIIF 2026 in Seoul, including the NRCT Gold Medal for Best International Invention. Everything is archived on Zenodo, so anyone can rerun it and check my work.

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

Where it all started: a smart bin I designed and built from scratch. An ultrasonic sensor in the lid times its echo off the waste below, and a Raspberry Pi turns that distance into a live fill level. The Pi drives an LCD and LED indicators so anyone walking up can see the bin's status. The whole thing runs off a solar panel with no mains connection, and an air filter keeps the smell down. Every part is cheap and off the shelf, so it could be deployed in numbers. Before building anything I surveyed 222 people about how they actually throw things away, and their answers shaped the design.

Aykah won me the Young Researchers Award (Modern Technologies) at UNCCD COP16 when I was 16. It's also patented (No. SA49506833), took bronze at i3EC 2026 in Malaysia, and the [Saudi Gazette](https://saudigazette.com.sa/article/664214/saudi-arabia/how-curiosity-led-a-saudi-teenager-to-develop-a-un-award-winning-smart-waste-management-solution) wrote a story about it.

<p>
  <img src="https://img.shields.io/badge/Patent-SA49506833-a855e0?style=flat-square" alt="Patent No. SA49506833">
  <img src="https://img.shields.io/badge/IoT-a855e0?style=flat-square" alt="IoT">
  <img src="https://img.shields.io/badge/Raspberry%20Pi-a855e0?style=flat-square&logo=raspberrypi&logoColor=white" alt="Raspberry Pi">
  <img src="https://img.shields.io/badge/Solar%20power-a855e0?style=flat-square" alt="Solar power">
  <img src="https://img.shields.io/badge/Ultrasonic%20sensing-a855e0?style=flat-square" alt="Ultrasonic sensing">
  <img src="https://img.shields.io/badge/Embedded%20systems-a855e0?style=flat-square" alt="Embedded systems">
  <img src="https://img.shields.io/badge/Rapid%20prototyping-a855e0?style=flat-square" alt="Rapid prototyping">
</p>

<br clear="right">

<p align="center"><img src="assets/divider.svg" width="600" alt=""></p>

## Recognition

If it has a link, you can click it and see the proof.

### Awards & medals

| Year | Award | Awarded by |
| :---: | --- | --- |
| 2024 | [**Young Researchers Award, Modern Technologies**](https://nelmkt.com/proof/unccd-cop16-young-researchers.jpg) for Aykah. Selected by an international panel and received at 16 (youngest of 209 researchers and professors from 36 countries) | United Nations Convention to Combat Desertification (UNCCD COP16) |
| 2026 | [**International Special Award - Thailand**](https://x.com/nelmkt/status/2130191466756493548) for Wahaj at the Seoul International Invention Fair (SIIF) 2026, representing Saudi Arabia | National Research Council of Thailand (NRCT) |
| 2026 | [**International Special Award - Taiwan**](https://x.com/nelmkt/status/2130191466756493548) for Wahaj at SIIF 2026, representing Saudi Arabia | Taiwan, SIIF 2026 |
| 2026 | [**International Special Award - Hong Kong**](https://x.com/nelmkt/status/2130191466756493548) for excellence in research and invention, for Wahaj at SIIF 2026, representing Saudi Arabia; youngest inventor in the King Abdulaziz University delegation | Hong Kong, SIIF 2026 |
| 2026 | [**Gold Medal for Best International Invention**](https://x.com/nelmkt/status/2130191466756493548), naming Wahaj the best international invention across the participating countries at SIIF 2026, representing Saudi Arabia | National Research Council of Thailand (NRCT) |
| 2026 | [**Special Medal for Breakthrough Invention**](https://x.com/nelmkt/status/2130191466756493548) for Wahaj at SIIF 2026, representing Saudi Arabia | Taiwan, SIIF 2026 |
| 2026 | [**Bronze medal**](https://nelmkt.com/proof/i3ec-26-bronze-certificate.jpg), International Invention, Innovation & Entrepreneurship Idea Competition 2026 (i3EC’26), representing King Abdulaziz University with Aykah | Kolej Poly-Tech MARA (KPTM), Malaysia |
| 2026 | [Academic Excellence Award 2025–2026](https://nelmkt.com/proof/kau-academic-excellence.jpg), for a GPA of 4.5 or higher across two consecutive semesters | King Abdulaziz University |
| 2025 | [IEEE Ideation Competition, **3rd place**](https://nelmkt.com/proof/ieee-ideation-effat.jpg) for best technological innovation at the 22nd International Learning and Technology Conference, as presenter and team lead of five | IEEE |

### Honours & recognition

| Year | Honour | Awarded by |
| :---: | --- | --- |
| 2026 | [**Poster finalist**](https://nelmkt.com/proof/kaust-hpcai-finalist.png), student poster session at the Saudi HPC/AI Conference 2026, with “When an Accurate Urban Heat Model Cannot Forecast Greening Effects in Jeddah” (Wahaj) | KAUST |
| 2026 | International recognition for Aykah’s bronze-medal entry at i3EC’26 | Malaysia Innovation, Invention & Creativity Association (MIICA) |
| 2026 | [Certificate of Appreciation](https://nelmkt.com/proof/kau-appreciation.jpg) for distinguished participation in local and international competitions | King Abdulaziz University |
| SA49506833 | **Patent** for Aykah, a solar-powered IoT smart waste management system | Inventor: Nelly Almaktoum |
| 2026 | [Feature story](https://saudigazette.com.sa/article/664214/saudi-arabia/how-curiosity-led-a-saudi-teenager-to-develop-a-un-award-winning-smart-waste-management-solution) on my journey from curiosity to the award-winning Aykah smart bin | Saudi Gazette |
| 2025 | **Youngest UN-Certified Saudi Researcher**, a title for excellence in research in the technology sector | UN Open Source Week, UN Headquarters (New York) |
| 2024 | [National recognition](https://x.com/NCMKSA/status/1867220237566849266) for Aykah among the selected Young Researchers at UNCCD COP16 | National Center for Meteorology (NCM) |
| 2024 | National recognition for Aykah | Ministry of Environment, Water and Agriculture (MEWA) |
| 2022 | [National Mathematics Olympiad, final stage](https://nelmkt.com/proof/math-olympiad-2022.jpg), representing the Western Region; also part of the National Science and Mathematics Olympiad (NSMO) with Mawhiba | Ministry of Education, Saudi Arabia |

<p align="center"><img src="assets/divider.svg" width="600" alt=""></p>

## Education

| School | Programme | Years |
| --- | --- | :---: |
| **King Abdulaziz University** | BS Computer Science, FCIT - Waed Distinctive Excellence track for gifted students | 2025–2030 |
| **Dar Al Fikr International Schools**, Jeddah | **American High School Diploma** - Mawhiba Alumna | 2022–2025 |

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
  <img src="https://img.shields.io/badge/SQL-ff8a3d?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQL">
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
  <img src="https://img.shields.io/badge/Physics--based%20simulation-f2c12e?style=for-the-badge" alt="Physics-based simulation">
</p>

**Remote sensing**

<p>
  <img src="https://img.shields.io/badge/Google%20Earth%20Engine-2fbf71?style=for-the-badge&logo=googleearthengine&logoColor=white" alt="Google Earth Engine">
  <img src="https://img.shields.io/badge/Landsat%208%20Collection%202-2fbf71?style=for-the-badge" alt="Landsat 8 Collection 2">
</p>

**Web development**

<p>
  <img src="https://img.shields.io/badge/HTML-3d9be9?style=for-the-badge&logo=html5&logoColor=white" alt="HTML">
  <img src="https://img.shields.io/badge/CSS-3d9be9?style=for-the-badge&logo=css&logoColor=white" alt="CSS">
  <img src="https://img.shields.io/badge/React-3d9be9?style=for-the-badge&logo=react&logoColor=white" alt="React">
  <img src="https://img.shields.io/badge/Next.js-3d9be9?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/Tailwind%20CSS-3d9be9?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/Node.js-3d9be9?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/FastAPI%20%26%20REST%20APIs-3d9be9?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI & REST APIs">
  <img src="https://img.shields.io/badge/Pydantic-3d9be9?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic">
  <img src="https://img.shields.io/badge/WebSockets-3d9be9?style=for-the-badge" alt="WebSockets">
  <img src="https://img.shields.io/badge/SQLite-3d9be9?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/Arabic%20RTL%20interfaces-3d9be9?style=for-the-badge" alt="Arabic RTL interfaces">
</p>

**Tools**

<p>
  <img src="https://img.shields.io/badge/Git-ff4f9a?style=for-the-badge&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/Docker-ff4f9a?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/GitHub%20Actions-ff4f9a?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/GitHub%20Pages-ff4f9a?style=for-the-badge&logo=githubpages&logoColor=white" alt="GitHub Pages">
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
  <img src="https://img.shields.io/badge/Rapid%20prototyping-a855e0?style=for-the-badge" alt="Rapid prototyping">
</p>

<p align="center"><img src="assets/divider.svg" width="600" alt=""></p>

## Community

I like being in the room where things get planned. Right now that mostly means tech teams at KAU:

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

Working on something in ML, engineering, health, remote sensing or sustainability and want another pair of hands? I'd really like to hear about it. [Email](mailto:nelly@nelmkt.com) or [LinkedIn](https://www.linkedin.com/in/nelmkt/) reaches me fastest, and I'm on [X](https://x.com/nelmkt) too. Arabic or English, both are fine.

Or skip all that and go press start at [nelmkt.com](https://nelmkt.com).

<p align="center"><i>stay curious</i></p>
