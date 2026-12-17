# Lasha Japaridze

Final-year Software Development student at **SETU Carlow** (BSc Hons, graduating 2027, 75% in third year), working remotely as a freelance developer alongside my degree. I build full-stack apps end to end, from the database to the app store release.

**Open to graduate software developer roles for 2027, including remote.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lasha-japaridze-651144252/)
[![Portfolio](https://img.shields.io/badge/Portfolio-0F6B5C?style=flat&logo=githubpages&logoColor=white)](https://lashajaparidze15.github.io/portfolio/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:lashajapara68@gmail.com)

---

### Experience

**Software Developer (freelance, remote)**, [activ.ie](https://activ.ie) health & wellness platform *(Feb 2026 to present, production)*
Sole developer on the platform, working directly with the CEO. Started as an internship and stayed on as a freelancer. I own the **Strapi + PostgreSQL** backend on Heroku, three **React** dashboards (clinical, university and sports), and the **React Native** member app, which I release to the App Store and Google Play. Day to day that means REST APIs, membership and nutrition-plan logic, single sign-on between the app and the website, and health data integrations: Garmin, Fitbit, Google Health, Apple Health, Dexcom and FreeStyle Libre.

### Open source

**[@fastify/http-proxy #472](https://github.com/fastify/fastify-http-proxy/pull/472)**: *merged into `main` by Fastify's lead maintainer.* Fixed a bug where a proxied request crashed entirely if an upstream response contained invalid HTTP header characters (control chars or code points > 0xFF). Added `sanitizeHeaderValue` / `sanitizeHeaders` utilities (handling both string and array values like `set-cookie`) with unit tests, now shipping in the published package.

### Featured projects

**[SummitCast](https://github.com/LashaJaparidze15/summitcast)**: my final-year project. A route-aware mountain weather planner: upload a hillwalking route (GPX) and a start time, and it works out when you'll reach each point (Naismith's rule with descent corrections), pulls the Met Éireann forecast for that place at that time, and flags unsafe sections with data-driven hazard rules that explain every warning. Java 21 + Spring Boot backend, React + Leaflet frontend, JUnit tests.

**[Dublin Bikes predictor](https://github.com/LashaJaparidze15/dublin-bikes-predictor)**: answers "will station X have a bike in 30 minutes?". LightGBM models trained on 18 months of station history and Met Éireann weather beat the naive baseline by 13% at 60 minutes. Served through a FastAPI endpoint and a Streamlit dashboard, with live predictions logged to Postgres and checked against what really happened.
&nbsp;&nbsp;**Live → [Streamlit dashboard](https://dublin-bikes-predictor-xemaugbi5xtyxcss4hkhzs.streamlit.app/)**

**Endzela**: a hub that lets AI coding agents (Claude Code, Codex) on different machines build one project together. Shared task board, file leases so agents don't overwrite each other, reviewed API contracts, and a live room where people can follow along and step in. TypeScript, Express, PostgreSQL and the Model Context Protocol. Built with one collaborator, code is private for now.
&nbsp;&nbsp;**Live → [Endzela](https://hub-production-6e86.up.railway.app)**

**[bizfinder.ie](https://github.com/LashaJaparidze15/bizfinder-ie)**: a national Irish business directory & analytics platform. Next.js SSR for SEO, an Expo mobile app, a Fastify API and Python scrapers, all on Supabase with PostGIS + pgvector and Stripe billing. Holds **46,000+ businesses across all 26 counties**, with semantic "similar business" search, first-party reviews and a business-owner claim flow. Built with one other developer.

### Earlier projects

| Project | What it is | Stack |
| --- | --- | --- |
| **[DevConnect](https://github.com/LashaJaparidze15/devconnect)** | Developer networking platform with real-time chat | React · Node/Express · MongoDB · Socket.io · JWT |
| **[Buddy](https://github.com/LashaJaparidze15/Buddy)** | Smart daily planner with tasks, weather, news & stock data | React · Python/FastAPI |
| **[Car Rental System](https://github.com/LashaJaparidze15/car-rental-company)** | Booking & fleet management system | PHP · MySQL |
| **[Purchase Manager](https://github.com/LashaJaparidze15/purchase-manager)** | Inventory & vendor order tracking (desktop app) | Java · Swing · MySQL |
| **[Surviving the Jungle](https://github.com/LashaJaparidze15/surviving-the-jungle)** | Text-adventure game written from scratch in Motorola 68000 assembly | M68K Assembly |

### Tech I work with

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black)

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Strapi](https://img.shields.io/badge/Strapi-4945FF?style=flat&logo=strapi&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=flat&logo=tailwindcss&logoColor=white)

![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)
![Heroku](https://img.shields.io/badge/Heroku-430098?style=flat&logo=heroku&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
