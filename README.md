# Johnlewis Product Scraper

Johnlewis Product Scraper is a focused data extraction tool that collects structured product information from John Lewis product pages. It helps teams and developers turn product listings into clean, usable data for analysis, monitoring, and downstream systems.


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
  If you are looking for <strong>johnlewis-actor</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project extracts detailed product-level data from John Lewis product pages using a simple URL-based input.
It solves the problem of manually collecting product details by automating structured data retrieval.
It is designed for developers, analysts, and businesses that need consistent retail product data.

### Product Page Data Collection

- Accepts direct product page URLs as input
- Extracts standardized product attributes from each page
- Returns clean, structured JSON output
- Designed for repeatable and scalable data runs

## Features

| Feature | Description |
|----------|-------------|
| URL-Based Input | Collects product data from a list of provided product page URLs. |
| Structured Output | Returns normalized JSON records for each product. |
| Core Product Fields | Extracts name, price, image, description, and SKU. |
| Batch Processing | Processes multiple product pages in a single run. |
| Data Consistency | Ensures predictable field structure across products. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| product_name | The full name or title of the product. |
| product_price | The listed price of the product. |
| product_image | Direct URL to the main product image. |
| product_url | The original URL of the product page. |
| description | Detailed textual description of the product. |
| sku | Unique stock keeping unit identifier. |

---

## Example Output

    [
      {
        "product_name": "Oura Ring 4 Health & Fitness Tracker Smart Ring, Black",
        "product_price": "349.00",
        "product_image": "https://media.johnlewiscontent.com/i/JohnLewis/112562905",
        "product_url": "https://www.johnlewis.com/oura-ring-4-health-fitness-tracker-smart-ring-black/p112664179",
        "description": "Introducing Oura Ring 4: the latest evolution of the revolutionary smart ring...",
        "sku": "112562899"
      },
      {
        "product_name": "Oura Ring 4 Health & Fitness Tracker Smart Ring, Silver",
        "product_price": "349.00",
        "product_image": "https://media.johnlewiscontent.com/i/JohnLewis/112562967",
        "product_url": "https://www.johnlewis.com/oura-ring-4-health-fitness-tracker-smart-ring-silver/p112664239",
        "description": "Introducing Oura Ring 4: the latest evolution of the revolutionary smart ring...",
        "sku": "112562960"
      }
    ]

---

## Directory Structure Tree

    Johnlewis Actor/
    ├── src/
    │   ├── main.py
    │   ├── scraper/
    │   │   ├── product_parser.py
    │   │   └── validators.py
    │   ├── utils/
    │   │   └── http_client.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── output.sample.json
    ├── requirements.txt
    └── README.md

---

## Use Cases

- **E-commerce analysts** use it to collect product prices, so they can track pricing changes over time.
- **Retail data teams** use it to build structured product catalogs, so they can feed analytics pipelines.
- **Market researchers** use it to study product descriptions, so they can compare positioning across items.
- **Developers** use it to automate product data ingestion, so they can integrate retail data into applications.

---

## FAQs

**Does this project support multiple product URLs at once?**
Yes, it accepts a list of product page URLs and processes them in a single execution.

**What type of pages are supported?**
Only valid John Lewis product pages are supported. Non-product pages may return incomplete data.

**Is the output format consistent across products?**
Yes, all products follow the same field structure for predictable downstream usage.

**Can the data be extended with additional fields?**
The structure is designed to be extensible, allowing new product attributes to be added if needed.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes product pages with an average extraction time of 2–4 seconds per URL.

**Reliability Metric:** Maintains a high success rate when provided with valid product page URLs.

**Efficiency Metric:** Supports batch URL input to reduce repeated execution overhead.

**Quality Metric:** Delivers complete product records with consistent field coverage across runs.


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
