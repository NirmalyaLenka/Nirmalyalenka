<!--
  Nirmalya Lenka — GitHub profile
  Original design inspired by expressive developer profiles; project claims are kept grounded.
  See FEATURE_REPORT.md for what was built, what was simplified, and why.
-->

<p align="center">
  <img src="assets/profile-hero.svg" alt="Animated terminal banner introducing Nirmalya Lenka" width="100%" />
</p>

<p align="center">
  <img src="assets/nirmalya-portrait.jpg" alt="Portrait of Nirmalya Lenka" width="155" />
</p>

<h1 align="center">Nirmalya Lenka</h1>

<p align="center">
  <strong>Engineering Student · Embedded Systems · IoT · Robotics</strong>
</p>

<p align="center">
  <em>Building at the intersection of hardware, code, and real-world problems.</em>
</p>

<p align="center">
  <a href="https://github.com/NirmalyaLenka"><img src="https://img.shields.io/badge/GitHub-NirmalyaLenka-161b22?style=for-the-badge&logo=github" alt="GitHub profile" /></a>
  <a href="mailto:carmodbhai@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-0e7490?style=for-the-badge&logo=gmail&logoColor=white" alt="Email contact" /></a>
  <img src="https://komarev.com/ghpvc/?username=NirmalyaLenka&style=for-the-badge&color=0891b2" alt="Profile views" />
  <img src="https://img.shields.io/badge/dynamic/json?style=for-the-badge&color=0891b2&label=Public%20Repos&query=public_repos&url=https%3A%2F%2Fapi.github.com%2Fusers%2FNirmalyaLenka" alt="Public repository count" />
</p>

---

## `$ whoami`

I'm an engineering student at **Ajay Binay Institute of Technology**, interested in embedded systems, connected devices, robotics, and practical engineering.

I like projects where software has to interact with the physical world: sensors need to give sensible readings, hardware needs to be wired correctly, and a demo should be honest about what has—and has not—been tested.

> **Build it. Measure it. Debug it. Document it.**

- 🔭 **Exploring:** embedded systems, robotics, sensor-driven projects, and applied computer vision
- 🌱 **Learning:** PCB design, hardware security, FPGA basics, edge AI, and stronger C/C++, Python, and Rust fundamentals
- 🧰 **Hands-on interests:** ESP32/ESP8266, Arduino, Raspberry Pi, sensors, microcontrollers, Linux, and prototyping
- 🤝 **Open to:** student collaborations and learning-focused open-source work in IoT and embedded engineering

## 🧪 My engineering lab

<p align="center">
  <img src="assets/engineering-lab.svg" alt="Diagram connecting a central lab node to Embedded Systems, IoT, Robotics, Computer Vision, Electronics/PCB, and Documentation" width="100%" />
</p>

Most of what I build falls into one of six overlapping areas: embedded firmware, connected (IoT) devices, small robotics, applied computer vision, electronics/PCB work, and writing the documentation that makes a build reproducible. The project gallery below is drawn from that same set.

## ⚙️ Technical toolbox

<p>
  <strong>Languages</strong><br/>
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=111827" alt="C" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/MicroPython-2B2728?style=flat-square&logo=python&logoColor=white" alt="MicroPython" />
  <img src="https://img.shields.io/badge/Rust%20(learning)-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust, learning" />
</p>
<p>
  <strong>Embedded &amp; hardware</strong><br/>
  <img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="ESP32" />
  <img src="https://img.shields.io/badge/ESP8266-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="ESP8266" />
  <img src="https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white" alt="Arduino" />
  <img src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white" alt="Raspberry Pi" />
  <img src="https://img.shields.io/badge/Sensors-0F766E?style=flat-square" alt="Sensors" />
  <img src="https://img.shields.io/badge/PCB%20Design-334155?style=flat-square" alt="PCB design" />
  <img src="https://img.shields.io/badge/FPGA%20(learning)-334155?style=flat-square" alt="FPGA, learning" />
</p>
<p>
  <strong>Tools &amp; applied computing</strong><br/>
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=111827" alt="Linux" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/Edge%20AI-0F766E?style=flat-square" alt="Edge AI" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2671E5?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Blender-E87D0D?style=flat-square&logo=blender&logoColor=white" alt="Blender" />
</p>

## 🧪 Selected builds & explorations

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🌸 SAFFRON-AERO</h3>
      <p>Offline-first aeroponic saffron cultivation with a persistent, phase-aware ESP32 climate controller.</p>
      <ul>
        <li>DHT22 + DS18B20 sensing, NVS-backed state that survives power loss</li>
        <li>Local web API, optional Wi-Fi access-point mode, and OLED status</li>
        <li>Python dashboard for logging; Peltier/misting outputs stay disabled until wiring and safety interlocks are explicitly configured</li>
      </ul>
      <a href="https://github.com/NirmalyaLenka/SAFFRON-AERO">Explore repository →</a>
    </td>
    <td width="50%" valign="top">
      <h3>🤖 Autonomous Line Follower</h3>
      <p>ESP32-based robotics project focused on line tracking and obstacle avoidance.</p>
      <ul>
        <li>PD-based line tracking</li>
        <li>VL53L0X time-of-flight obstacle sensing</li>
        <li>Motor control and line reacquisition logic</li>
      </ul>
      <a href="https://github.com/NirmalyaLenka/autonomous-line-follower-obstacle-avoidance">Explore repository →</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🦺 SAFE-X</h3>
      <p>Computer-vision prototype for personal protective equipment (PPE) compliance monitoring.</p>
      <ul>
        <li>Object detection for selected PPE classes</li>
        <li>Prototype dashboard and audit-oriented workflow</li>
        <li>Detection output still requires real-world validation</li>
      </ul>
      <a href="https://github.com/NirmalyaLenka/SAFE-X-Project">Explore repository →</a>
    </td>
    <td width="50%" valign="top">
      <h3>🎶 RGB Sound Strip</h3>
      <p>Audio-reactive lighting concept using an ESP32 and addressable LEDs.</p>
      <ul>
        <li>Audio-level sampling and smoothing</li>
        <li>Multiple visual response modes</li>
      </ul>
      <a href="https://github.com/NirmalyaLenka/RGB-Sound-Strip">Explore repository →</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🌦️ Weather Station</h3>
      <p>Microcontroller-based environmental measurement using a BMP180 pressure sensor.</p>
      <ul>
        <li>Temperature and pressure readings</li>
        <li>Altitude estimation and sensor integration</li>
      </ul>
      <a href="https://github.com/NirmalyaLenka/wheATHER-STATION-">Explore repository →</a>
    </td>
    <td width="50%" valign="top">
      <h3>🌱 Solar–Algae Hybrid Concept</h3>
      <p>Exploration of a hybrid renewable-energy system combining solar generation and an algae bioreactor concept.</p>
      <p><em>Concept and documentation; not presented as a proven energy-yield result.</em></p>
      <a href="https://github.com/NirmalyaLenka/Solar-Panel-Algae-Bioreactor-Hybrid-System">Explore repository →</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔐 Hardware Security Field Guide</h3>
      <p>A structured learning and reference project for hardware-security concepts and experiments.</p>
      <a href="https://github.com/NirmalyaLenka/hardware-security-field-guide">Explore repository →</a>
    </td>
    <td width="50%" valign="top"></td>
  </tr>
</table>

## 🧭 How I approach projects

```text
01  Understand the problem
02  Choose the hardware and software
03  Build a small, testable prototype
04  Measure behaviour and investigate failures
05  Document wiring, setup, limitations, and next steps
```

I prefer a reproducible project with clear limitations over a flashy demo that claims more than it proves.

## 🚀 GitHub presence

<div align="center">
  <table border="0" width="100%">
    <tr>
      <td align="center" width="50%" valign="top">
        <img src="https://github-readme-stats.vercel.app/api?username=NirmalyaLenka&show_icons=true&bg_color=0d1117&title_color=22d3ee&text_color=c9d1d9&icon_color=3fb950&hide_border=true&count_private=false" alt="Nirmalya's GitHub stats" width="100%" />
      </td>
      <td align="center" width="50%" valign="top">
        <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=NirmalyaLenka&layout=compact&langs_count=8&bg_color=0d1117&title_color=22d3ee&text_color=c9d1d9&icon_color=3fb950&hide_border=true" alt="Nirmalya's most-used languages" width="100%" />
      </td>
    </tr>
    <tr>
      <td align="center" colspan="2">
        <img src="https://streak-stats.demolab.com/?user=NirmalyaLenka&background=0D1117&border=21262d&ring=3fb950&fire=22d3ee&currStreakLabel=22d3ee&sideLabels=c9d1d9&dates=8b949e&hide_border=true" alt="Nirmalya's GitHub streak" />
      </td>
    </tr>
    <tr>
      <td align="center" colspan="2">
        <a href="https://github.com/ryo-ma/github-profile-trophy">
          <img src="https://github-profile-trophy.vercel.app/?username=NirmalyaLenka&theme=onedark&no-bg=true&row=1&column=7" alt="Nirmalya's GitHub trophies" width="100%" />
        </a>
      </td>
    </tr>
  </table>

  <a href="https://github.com/NirmalyaLenka">
    <img src="https://github-readme-activity-graph.vercel.app/graph?username=NirmalyaLenka&bg_color=0d1117&title_color=22d3ee&text_color=c9d1d9&line=3fb950&point=22d3ee&area_color=0f766e&hide_border=true&area=true" alt="Nirmalya's GitHub activity graph" width="100%" />
  </a>
</div>

> The cards above are hosted by independent GitHub-card services. Their refresh and caching policies are controlled by those services, so values may lag or cards may occasionally be rate-limited or unavailable; this repository does not generate or host them.

## 🐍 Contribution art

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NirmalyaLenka/Nirmalyalenka/output/assets/generated/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/NirmalyaLenka/Nirmalyalenka/output/assets/generated/github-snake.svg" />
    <img src="https://raw.githubusercontent.com/NirmalyaLenka/Nirmalyalenka/output/assets/generated/github-snake.svg" alt="GitHub contribution snake animation" width="100%" />
  </picture>
</p>

<p align="center"><strong>3D isometric contribution calendar</strong></p>
<table border="0" width="100%">
  <tr>
    <td width="50%" align="center" valign="top">
      <h5>Standard theme</h5>
      <img src="https://raw.githubusercontent.com/NirmalyaLenka/Nirmalyalenka/output/assets/generated/profile-3d-contrib/profile-green-animate.svg" alt="3D contribution calendar, standard green theme" width="100%" />
    </td>
    <td width="50%" align="center" valign="top">
      <h5>Night theme</h5>
      <img src="https://raw.githubusercontent.com/NirmalyaLenka/Nirmalyalenka/output/assets/generated/profile-3d-contrib/profile-night-view.svg" alt="3D contribution calendar, night theme" width="100%" />
    </td>
  </tr>
</table>

<p align="center">
  <sub>Generated daily by <code>.github/workflows/generate-metrics.yml</code> and published to the <code>output</code> branch — see <a href="FEATURE_REPORT.md">FEATURE_REPORT.md</a> for how this works and what manual setup it needs.</sub>
</p>

<p align="center">
  <a href="https://github.com/NirmalyaLenka?tab=repositories">Browse repositories</a>
  ·
  <a href="mailto:carmodbhai@gmail.com">Get in touch</a>
</p>

<p align="center">
  <sub>Profile maintained with care · Project status and results should be checked in each repository.</sub>
</p>

<p align="center">
  <img src="assets/profile-footer.svg" alt="Animated circuit footer: Stay curious, test real hardware, document the details" width="100%" />
</p>