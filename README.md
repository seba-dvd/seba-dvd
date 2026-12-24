<!-- Banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Hi,%20I'm%20Sebastian%20👋&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Telecom%20student%20·%20Security%20and%20software%20·%20Brașov,%20Romania&descAlignY=58&descSize=18" alt="Header banner" />
</p>

<p align="center">
  <a href="https://github.com/seba-dvd">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1000&color=36BCF7&center=true&vCenter=true&width=600&lines=Radio+%26+IoT+security+on+Raspberry+Pi;Full-stack+web+%26+mobile+apps;Python+%7C+Java+%7C+TypeScript+%7C+C%2B%2B;Spring+Boot+%2B+React+%2B+Docker;Always+building+something+new+%F0%9F%9A%80" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=seba-dvd&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views" />
</p>

---

## 👨‍💻 About me

- 🎓 Final-year **Telecommunications** student at **Transilvania University of Brașov** (class of 2027)
- 📡 Writing my bachelor's thesis: a portable **Raspberry Pi** platform for auditing radio and IoT security
- 🛡️ Building **Straja**, a self-hosted mini-SOC in Java and Spring Boot
- 🤝 Project manager and backend developer in two university teams
- 🎯 Looking for an **internship or junior role in cybersecurity** (SOC, penetration testing, radio and IoT security)
- 🌐 Portfolio and CV: **[seba-pilat.vercel.app](https://seba-pilat.vercel.app/en)**

## 🧰 Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,java,ts,js,cpp,php,html,css&perline=8" alt="Languages" />
  <br/><br/>
  <img src="https://skillicons.dev/icons?i=raspberrypi,kali,linux,spring,fastapi,react,docker,githubactions,mysql,postgres,redis,supabase,git,vscode&perline=7" alt="Frameworks and tools" />
</p>

## ⭐ Flagship project

<!-- Thesis: the repository is private until the defence (2027). Once it is public, change the "code" badge. -->
<a href="https://seba-pilat.vercel.app/en/projects/rpi-pentest"><img src="https://capsule-render.vercel.app/api?type=soft&color=0:f59e0b,100:b45309&height=120&text=Multi-Tool%20Pentesting%20Platform&fontSize=38&fontColor=ffffff&fontAlignY=42&desc=Bachelor's%20thesis%20·%20Radio%20and%20IoT%20security%20on%20Raspberry%20Pi&descSize=17&descAlignY=72" width="100%" alt="Multi-Tool Pentesting Platform, bachelor's thesis" /></a>

<p align="center">
  <img src="https://img.shields.io/badge/status-in%20progress-f59e0b?style=for-the-badge" alt="Status: in progress" />
  <a href="https://seba-pilat.vercel.app/en/projects/rpi-pentest"><img src="https://img.shields.io/badge/project%20page-0e75b6?style=for-the-badge" alt="Project page" /></a>
  <a href="https://github.com/seba-dvd/rpi-multitool-pentest"><img src="https://img.shields.io/badge/code-private%20until%20the%20defence-555555?style=for-the-badge&logo=github&logoColor=white" alt="Code: private until the defence" /></a>
</p>
<p>A portable, modular <b>Raspberry Pi 4</b> device that captures and analyses short-range radio and IoT protocols, then writes the audit report automatically. It builds on proven open-source tools such as libnfc; my contribution is the integration, the audit method and the reporting.</p>
<table align="center">
  <tr><th>Module</th><th>What it audits</th><th>Tested so far</th></tr>
  <tr><td><b>Sub-GHz</b> · CC1101</td><td>433 MHz remotes: fixed or rolling code</td><td>✅ On the Pi: 4 of 4 fixed-code test signals</td></tr>
  <tr><td><b>Wi-Fi</b></td><td>Encryption, WPS and PMF, from a passive scan</td><td>✅ On the Pi: first passive scans</td></tr>
  <tr><td><b>Bluetooth LE</b></td><td>Scan and read-only GATT inspection</td><td>🔧 On the Pi: scan works, inspection in progress</td></tr>
  <tr><td><b>NFC / RFID</b> · PN532</td><td>13.56 MHz cards, read-only</td><td>🧪 On a PC, hardware next</td></tr>
  <tr><td><b>Infrared</b></td><td>NEC, Samsung, Sony and RC5 remotes</td><td>🧪 On a PC, hardware next</td></tr>
</table>
<ul>
  <li><b>One interface for every module</b> (detect → capture → analyse → report) on top of a hardware abstraction layer, so 290+ automated tests run without the device</li>
  <li><b>Three ways to use it:</b> command line, local web dashboard (FastAPI) and a TFT screen interface, which runs in a simulator for now</li>
  <li><b>Privacy built in:</b> card and device identifiers appear in reports only as pseudonyms</li>
  <li><b>Authorised testing only:</b> my own equipment or written permission, receive-only by default</li>
</ul>
<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Raspberry%20Pi%204-A22846?style=flat-square&logo=raspberrypi&logoColor=white" alt="Raspberry Pi 4" />
  <img src="https://img.shields.io/badge/Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white" alt="Kali Linux" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/SPI%20·%20I²C%20·%20GPIO-334155?style=flat-square" alt="SPI · I²C · GPIO" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest" />
</p>

## 🚀 Top projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/seba-dvd/Straja"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:6366f1,100:1e1b4b&height=110&text=🛡️%20Straja&fontSize=60&fontColor=ffffff" width="100%" alt="Straja" /></a>
      <p>Self-hosted mini-SOC: scheduled TCP, HTTP and TLS checks, incidents that open and close on their own, and an audit log. Spring Boot microservices behind a gateway with Keycloak sign-in and rate limiting. Attack detection is on its way in an open pull request.</p>
      <img src="https://img.shields.io/badge/Java%2021-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 21" />
      <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
      <img src="https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white" alt="Keycloak" />
      <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
      <img src="https://img.shields.io/badge/in%20progress-f59e0b?style=flat-square" alt="in progress" />
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/seba-dvd/live-auction-app"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:f97316,100:7c2d12&height=110&text=🔨%20Live%20Auction%20App&fontSize=60&fontColor=ffffff" width="100%" alt="Live Auction App" /></a>
      <p>Auction platform with virtual coins, built as Spring Boot microservices.</p>
      <p><b>Working:</b> accounts, JWT login and gateway, wallet, fund reservations and settlements.<br/><b>Next:</b> live bidding over WebSockets, anti-sniping, automatic closing.</p>
      <p><b>My role:</b> project manager · user-service &amp; api-gateway</p>
      <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
      <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
      <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
      <img src="https://img.shields.io/badge/team-5%20members-8957e5?style=flat-square" alt="Team of 5" />
      <img src="https://img.shields.io/badge/in%20progress-f59e0b?style=flat-square" alt="in progress" />
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0ea5e9,100:0c4a6e&height=70&text=🏦%20VaultCore%20Bank%20Network&fontSize=34&fontColor=ffffff" width="100%" alt="VaultCore Bank Network" />
      <p>Network of a fictional bank, designed and built in Cisco Packet Tracer: headquarters in Brașov, a branch in Cluj, 19 VLANs and 22 configured devices.</p>
      <a href="assets/vaultcore-topology.jpg"><img src="assets/vaultcore-topology.jpg" width="100%" alt="VaultCore Bank topology in Packet Tracer: simulated Internet, card processor, perimeter firewall, DMZ, routing core, server room, access floors and the Cluj branch" /></a>
      <ul>
        <li><b>Perimeter:</b> ASA firewall with a DMZ, PAT, and an AES-256 IPsec tunnel to the card processor</li>
        <li><b>Core:</b> two-area OSPF with MD5 authentication, inter-VLAN routing with HSRP, Rapid-PVST+</li>
        <li><b>Tested:</b> STP and OSPF take the backup path when a link goes down, traffic crosses the IPsec tunnel, and port security shuts the port when an unknown device connects</li>
      </ul>
      <img src="https://img.shields.io/badge/Cisco%20Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white" alt="Cisco Packet Tracer" />
      <img src="https://img.shields.io/badge/OSPF-334155?style=flat-square" alt="OSPF" />
      <img src="https://img.shields.io/badge/IPsec-334155?style=flat-square" alt="IPsec" />
      <img src="https://img.shields.io/badge/Cisco%20ASA-334155?style=flat-square" alt="Cisco ASA" />
      <img src="https://img.shields.io/badge/VLAN-334155?style=flat-square" alt="VLAN" />
      <img src="https://img.shields.io/badge/course%20project-8957e5?style=flat-square" alt="course project" />
      <img src="https://img.shields.io/badge/code:%20private-555555?style=flat-square" alt="Private code" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://seba-pilat.vercel.app/en/projects/nutritrack"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:22c55e,100:166534&height=110&text=🥗%20NutriTrack&fontSize=60&fontColor=ffffff" width="100%" alt="NutriTrack" /></a>
      <p>Mobile nutrition and strength-training app with calorie and macro tracking, 262 foods, 58 exercises, workout routines and weight-based goal adjustments. Bilingual English/Romanian interface backed by Supabase.</p>
      <img src="https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React Native" />
      <img src="https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white" alt="Expo" />
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
      <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
      <img src="https://img.shields.io/badge/code:%20private-555555?style=flat-square" alt="Private code" />
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/seba-dvd/KubiDoIt"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:3FCF8E,100:065f46&height=110&text=✅%20KubiDoIt&fontSize=60&fontColor=ffffff" width="100%" alt="KubiDoIt" /></a>
      <p>To-do app for individuals and groups sharing tasks, synced in real time across web, Android and iOS.</p>
      <p><b>My role:</b> project manager · backend — Supabase schema, Row Level Security, sync</p>
      <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
      <img src="https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React Native" />
      <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
      <img src="https://img.shields.io/badge/team-4%20members-8957e5?style=flat-square" alt="Team of 4" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/seba-dvd/CodeStorm"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:3b82f6,100:1e3a8a&height=110&text=📄%20EduDocSync&fontSize=60&fontColor=ffffff" width="100%" alt="EduDocSync" /></a>
      <p>Hackathon project (Transilvania CodeStorm 2026): client-server app that processes academic PDFs (study plans, course sheets): text extraction, OCR fallback for scans, automatic field parsing and a React dashboard.</p>
      <p><b>My role:</b> AI agent with Ollama · backend · Docker</p>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
      <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
      <img src="https://img.shields.io/badge/team-4%20members-8957e5?style=flat-square" alt="Team of 4" />
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/seba-dvd/IP_Tracker"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:14b8a6,100:f97366&height=110&text=🌍%20IP%20Tracker&fontSize=60&fontColor=ffffff" width="100%" alt="IP Tracker" /></a>
      <p>Looks up any IP or domain: location on a map, time zone with live local time, ISP and search history. Vanilla JS page, React web app and React Native mobile app.</p>
      <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
      <img src="https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React Native" />
      <img src="https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white" alt="Leaflet" />
      <img src="https://img.shields.io/badge/team-3%20members-8957e5?style=flat-square" alt="Team of 3" />
    </td>
  </tr>
</table>

## 📦 More repositories

<p align="center">
  <a href="https://github.com/seba-dvd/seba-portfolio"><img src="https://github-readme-stats.vercel.app/api/pin/?username=seba-dvd&repo=seba-portfolio&theme=tokyonight&hide_border=true" alt="seba-portfolio" /></a>
  <a href="https://github.com/seba-dvd/PortScanner"><img src="https://github-readme-stats.vercel.app/api/pin/?username=seba-dvd&repo=PortScanner&theme=tokyonight&hide_border=true" alt="PortScanner" /></a>
  <a href="https://github.com/seba-dvd/ContactBook"><img src="https://github-readme-stats.vercel.app/api/pin/?username=seba-dvd&repo=ContactBook&theme=tokyonight&hide_border=true" alt="ContactBook" /></a>
</p>

## 📊 GitHub stats

<!-- 3D contribution graph, regenerated daily by .github/workflows/profile-3d.yml -->
<p align="center">
  <img width="100%" src="profile-3d-contrib/profile-night-rainbow.svg" alt="3D contribution graph" />
</p>

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=seba-dvd&show_icons=true&count_private=true&include_all_commits=true&theme=tokyonight&hide_border=true" alt="GitHub stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=seba-dvd&layout=compact&langs_count=8&theme=tokyonight&hide_border=true" alt="Top languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=seba-dvd&theme=tokyonight&hide_border=true" alt="GitHub streak" />
</p>

## 📫 Get in touch

<p align="center">
  <a href="https://seba-pilat.vercel.app/en/contact"><img src="https://img.shields.io/badge/Contact%20me-0e75b6?style=for-the-badge" alt="Contact me" /></a>
  <a href="https://seba-pilat.vercel.app/en"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://seba-pilat.vercel.app/en/cv"><img src="https://img.shields.io/badge/CV-166534?style=for-the-badge" alt="CV" /></a>
  <a href="https://www.linkedin.com/in/david-sebastian-pilat-a620aa376"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="https://github.com/seba-dvd"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=100&section=footer" alt="Footer" />
</p>
