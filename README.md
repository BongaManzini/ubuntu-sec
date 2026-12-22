# UbuntuSec

**Discipline:** Cybersecurity

UbuntuSec is a South African cybersecurity awareness and threat defense web platform inspired by the Ubuntu philosophy ("Umuntu ngumuntu ngabantu"). Built for the NEMISA Discothon hackathon, it teaches youth and local communities cybersecurity fundamentals, phishing defense, and how to recognize and report common online scams.

Live demo: https://bongamanzini.github.io/ubuntu-sec/

## Features

- **Dashboard**: Displays a national risk indicator alongside tutorial completion counts, estimated scam losses avoided, and mobile-targeting trends.
- **Interactive tutorials**: Module-based lessons covering phishing and scams, password safety, safe browsing, social engineering, ransomware and malware, and mobile security.
- **Threat map**: Visualizes active cyber threats across South African provinces and sectors.
- **Alerts and reporting**: Tracks active local scam alerts (such as SMS banking fraud and fake EFT verification requests) with an incident-reporting flow and curated security resources.
- **Certificates and logs**: Issues completion certificates for finished modules and includes an admin view for platform activity and security event logs.
- **AI cyber-safety assistant**: Floating chat helper with voice input support for answering cybersecurity questions in a South African context.
- **Responsive layout**: Mobile-first interface with bottom navigation on small screens and a collapsible sidebar on desktop.

## Stack

- **Frontend**: HTML5, CSS3, Tailwind CSS (CDN), Lucide Icons (CDN), Vanilla JavaScript (ES6+)
- **Prototype and profiling (`CybersecurityAwarenessPlatform/`)**: React, Vite, Recharts, and Python/Streamlit scripts in `streamlit_files/`
- **Hosting**: Static site via `index.html` with `netlify.toml` and `vercel.json` configuration

## Running locally

The main site in `index.html` requires no build step and loads Tailwind CSS and Lucide Icons from CDNs (an internet connection is needed on first load).

Clone the repo and open `index.html` directly in a browser, or serve the root directory locally:

```bash
git clone https://github.com/BongaManzini/ubuntu-sec.git
cd ubuntu-sec
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

To run the earlier React prototype or Streamlit profiling scripts inside `CybersecurityAwarenessPlatform/`:

```bash
# React prototype
cd CybersecurityAwarenessPlatform
npm install
npm run dev

# Streamlit profiler
cd CybersecurityAwarenessPlatform/streamlit_files
pip install streamlit pandas ydata-profiling
python run_streamlit.py
```

## License

MIT License — Copyright (c) 2025 NEMISA (National Electronic Media Institute of South Africa).
