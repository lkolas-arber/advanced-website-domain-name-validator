# Advanced Website Domain Name Validator Scraper
> A fast, multi-layer domain analyzer built to reveal whether a website is active, moved, or inactive while extracting technologies, social profiles, and basic company details. It helps teams validate domains at scale and enrich datasets with reliable intelligence.
> This domain validator scraper reduces false positives through layered checks and returns structured website insights ready for automation and analysis.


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
  If you are looking for <strong>Advanced Website Domain Name Validator</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project validates whether a domain is still functional, redirects, has moved, or is no longer active. Beyond uptime checks, it captures technology stacks, social profiles, emails, and simple company metadata.
It's designed for teams that maintain large domain datasets, enrich CRMs, or track changes in web properties.

### Why Domain Intelligence Matters
- Helps eliminate outdated or dead domains from business datasets.
- Reduces bounce rates in outreach by confirming website activity beforehand.
- Automatically identifies what tools or platforms a site uses.
- Detects social media profiles tied to a brand for further enrichment.
- Captures signs of domain migration or corporate transitions.

## Features
| Feature | Description |
|---------|-------------|
| Multi-step domain validation | Performs HTTP, HTTPS, browser rendering, and ping checks to confirm domain health. |
| Technology detection | Identifies analytics, advertising, CMS, tracking, and automation tools embedded in pages. |
| Social profile extraction | Finds associated LinkedIn, Facebook, Instagram, and other profile links. |
| Email scraping | Retrieves publicly available business emails when present. |
| Domain movement tracking | Detects redirects, rebranding, and domain ownership changes automatically. |
| Metadata enrichment | Extracts company names, descriptions, and on-page identifiers. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| domain | The domain being validated. |
| website_is_up_browser | Whether the browser-rendered version of the site loads successfully. |
| website_onping | URL returned during ping or redirection checks. |
| techs_list | Array of detected technologies used by the website. |
| techs_csv_format | Same technologies returned as a CSV string. |
| scraped_linkedin | Extracted LinkedIn profile associated with the domain. |
| scraped_facebook | Extracted Facebook profile. |
| scraped_instagram | Extracted Instagram profile. |
| scraped_website_emails | Publicly available emails found on the website. |
| scraped_company_description | Short description inferred from metadata or content. |
| scraped_company_name | Company name when detectable. |

---

## Example Output


    {
      "domain": "silvr.co",
      "website_is_up_browser": true,
      "website_onping": "https://www.silvr.co/",
      "techs_list": [
        "hubspot",
        "google_call_conversion_tracking",
        "facebook_pixel",
        "facebook_ads",
        "hubspot_analytics",
        "ahrefs",
        "google_adsense",
        "google_ads",
        "google_tag",
        "doubleclick"
      ],
      "techs_csv_format": "hubspot,google_call_conversion_tracking,facebook_pixel,facebook_ads,hubspot_analytics,ahrefs,google_adsense,google_ads,google_tag,doubleclick",
      "scraped_linkedin": "https://www.linkedin.com/company/getsilvr/",
      "scraped_facebook": "https://www.facebook.com/getsilvr/",
      "scraped_instagram": "https://www.instagram.com/getsilvr/",
      "scraped_website_emails": "",
      "scraped_company_description": "",
      "scraped_company_name": ""
    }

---

## Directory Structure Tree


    Advanced Website Domain Name Validator/
    ├── src/
    │   ├── runner.py
    │   ├── validators/
    │   │   ├── http_checker.py
    │   │   ├── browser_checker.py
    │   │   └── ping_checker.py
    │   ├── extractors/
    │   │   ├── tech_detector.py
    │   │   ├── social_parser.py
    │   │   └── email_scraper.py
    │   ├── utils/
    │   │   ├── request_handler.py
    │   │   └── html_helpers.py
    │   ├── outputs/
    │   │   └── formatter.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.txt
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Sales teams** validate prospect domains to ensure outreach goes to active, legitimate websites, improving conversion rates.
- **Data enrichment platforms** use it to append technology stacks and social profiles to existing datasets, raising data value.
- **Researchers** track domain migrations or expired sites to monitor digital footprints over time.
- **Marketing teams** clean outdated CRM entries so engagement efforts target real, functioning businesses.
- **B2B SaaS tools** integrate it into pipelines to maintain fresh domain intelligence at scale.

---

## FAQs

**Does this scraper work with domains that redirect?**
Yes. It detects and returns the final redirect URL and can classify whether the domain has moved or rebranded.

**Will it capture technologies even if the page loads scripts dynamically?**
The browser-rendering step increases detection accuracy for dynamic front-end frameworks.

**Can it detect social media profiles not explicitly linked in navigation?**
It scans all discoverable page links, increasing the chances of locating hidden or embedded profile URLs.

**What happens if a domain is temporarily down?**
The validation logic marks uncertainty but avoids false negatives by running multiple checks before classification.

---

### Performance Benchmarks and Results

**Primary Metric:**
Typical validation time averages around a few seconds per domain, even with browser checks enabled.

**Reliability Metric:**
Multi-layer testing provides a high accuracy rate when classifying active versus inactive domains, reducing false positives significantly.

**Efficiency Metric:**
Optimized request handling ensures stable throughput, allowing large lists of domains to be processed consistently.

**Quality Metric:**
Technology detection and metadata extraction regularly return high-completeness results, especially on well-structured websites.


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
