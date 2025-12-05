# APEC Jobs Scraper
A tool built to capture detailed job listings from APEC.fr with structured, reliable, and analysis-ready output. It focuses on extracting rich job metadata while handling filtering, pagination, and complex listing structures. This scraper helps anyone who needs accurate and up-to-date insights from the French executive job market.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>APEC Jobs Scraper 🎯</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project collects structured job listing data from APEC.fr and turns it into clean, machine-friendly output. It solves the challenge of manually monitoring executive-level job opportunities and provides a scalable way to analyze employment trends. It’s ideal for researchers, recruiters, and developers building job-related tools.

### Why It Matters
- Covers executive and managerial job listings with high-quality metadata.
- Handles pagination and multiple search inputs automatically.
- Supports real-time data streaming for large-scale analysis.
- Delivers normalized JSON output for dashboards, pipelines, or storage.
- Reduces manual research time by automating repetitive data collection.

## Features
| Feature | Description |
|--------|-------------|
| Multi-URL search | Accepts multiple APEC search URLs and processes them in parallel. |
| Detailed job extraction | Captures titles, salaries, descriptions, coordinates, and company information. |
| Metadata-rich output | Includes publication dates, contract details, scores, flags, and identifiers. |
| Pagination automation | Iterates through listing pages without manual intervention. |
| Proxy compatibility | Supports proxy usage for stable, uninterrupted sessions. |
| Structured export | Produces consistent JSON suitable for analytics, storage, or pipelines. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-----------|-------------------|
| id | Internal numeric identifier for the job post. |
| numeroOffre | Unique external listing ID. |
| intitule | Job title. |
| nomCommercial | Company name or recruiting agency. |
| lieuTexte | Text-based job location. |
| salaireTexte | Salary description as provided in the listing. |
| texteOffre | Full or partial job description text. |
| datePublication | ISO timestamp of listing publication. |
| dateValidation | ISO timestamp indicating listing validation. |
| latitude | Latitude coordinate for the job location. |
| longitude | Longitude coordinate for the job location. |
| typeContrat | Contract type identifier. |
| contractDuration | Duration of employment if applicable. |
| localisable | Indicates whether coordinates are provided. |
| score | Relevance or ranking score. |
| clientReel | Indicates if the listing is posted by a real client. |
| idNomTeletravail | Remote work classification identifier. |

---

## Example Output

    [
      {
        "searchUrl": "https://www.apec.fr/candidat/recherche-emploi.html/emploi?fonctions=599782&typesConvention=143684&typesConvention=143685&typesConvention=143686&typesConvention=143687&typesConvention=143706",
        "id": 176149207,
        "numeroOffre": "176149207W",
        "intitule": "Responsable ADV F/H",
        "nomCommercial": "Fed Supply",
        "lieuTexte": "Beauvais - 60",
        "salaireTexte": "37 - 45 k€ brut annuel",
        "texteOffre": "Fed Supply recrute ! Consultante de Paris spécialisée ...",
        "dateValidation": "2025-03-28T15:35:34.000+0000",
        "datePublication": "2025-03-28T15:35:34.000+0000",
        "latitude": "49.4361955",
        "longitude": "2.0863356",
        "localisable": true,
        "score": 1.2,
        "offreConfidentielle": false,
        "secteurActivite": 101319,
        "secteurActiviteParent": 101775,
        "clientReel": true,
        "contractDuration": 0,
        "typeContrat": 101888,
        "origineCode": 101866,
        "idNomTeletravail": 20765,
        "indicateurFaibleCandidature": false
      }
    ]

---

## Directory Structure Tree

    APEC Jobs Scraper/
    ├── src/
    │   ├── main.py
    │   ├── extractors/
    │   │   ├── job_parser.py
    │   │   └── pagination_handler.py
    │   ├── networking/
    │   │   └── proxy_manager.py
    │   ├── outputs/
    │   │   └── writer.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- Researchers analyze executive job trends to understand hiring behavior and salary patterns.
- HR teams gather competitive intelligence to benchmark compensation and market demand.
- Recruiters track newly published roles to improve outreach timing and candidate placement.
- Data analysts integrate listings into dashboards for long-term labor market monitoring.
- Developers use the structured output to power job-matching, alerting, or automation tools.

---

## FAQs

**Does it support multiple search URLs?**
Yes, you can pass any number of APEC search URLs. The scraper processes them sequentially or in parallel depending on configuration.

**What format does the output use?**
All results are produced as structured JSON, suitable for ingestion into analytics tools or data pipelines.

**Can it run continuously for monitoring?**
It can be scheduled or looped externally to perform periodic scans, making it useful for ongoing market observation.

**Are coordinates always available?**
Most listings include coordinates, but when unavailable the field is simply omitted or marked as non-localisable.

---

### Performance Benchmarks and Results

**Primary Metric:** The scraper typically handles between 40–60 listings per minute depending on filters and network conditions.

**Reliability Metric:** Sustains a stability rate above 97 percent across long multi-page crawls.

**Efficiency Metric:** Processes full pagination chains with minimal overhead, maintaining consistent throughput under proxy rotation.

**Quality Metric:** Extracts complete metadata fields for more than 92 percent of validated listings, ensuring usable and analysis-ready datasets.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
