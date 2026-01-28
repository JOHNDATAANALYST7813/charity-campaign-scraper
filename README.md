# CharityExtra & CauseMatch Data Scraper
**Date:** January 28, 2026  
**Project Type:** Web Scraping & Data Analysis  
**Status:** Completed
<img width="1169" height="675" alt="image" src="https://github.com/user-attachments/assets/05430f7b-d7c4-4ae0-8597-384187adeb04" />
<img width="960" height="542" alt="image" src="https://github.com/user-attachments/assets/45da577c-34a7-4c0a-945f-b8577c4da5ff" />



## Executive Summary
The objective of this project was to extract, clean, and analyze campaign data from two major crowdfunding platforms: **CharityExtra** and **CauseMatch**. The goal was to generate a comprehensive lead list of nonprofit organizations, including their financial performance (funds raised), donor engagement, and contact details.

Despite technical challenges regarding website pagination and dynamic content, a custom Python-based solution was developed to successfully harvest data from hundreds of campaigns. The final deliverable is a clean, structured dataset suitable for financial analysis and outreach

## Methodology & Tech Stack

### Tools Used
* **Python 3.10+**: Core programming language.
* **Selenium WebDriver**: For browser automation and handling JavaScript-heavy "Single Page Applications" (SPA).
* **Pandas**: For data transformation, cleaning, and export.
* **Regular Expressions (Regex)**: For extracting clean numerical data from unstructured text strings.

### Scraping Strategy
Initial attempts to scrape the main "All Campaigns" page revealed a hard limit on infinite scrolling (stopping at ~60 results). To overcome this, I engineered a **"Category Iteration" strategy**:
1.  **Sector Targeting:** The bot navigates to distinct sector categories (Education, Health, Religion, Community).
2.  **Aggregation:** It collects unique campaign URLs from each sector to ensure maximum coverage.
3.  **Extraction:** It visits each URL individually to extract granular data points.

---

## Data Cleaning Process

Raw data extracted from the web is rarely usable immediately. A robust cleaning pipeline was implemented to normalize the dataset:

| Data Field | Cleaning Logic Applied |
| :--- | :--- |
| **Campaign Name** | Removed system suffixes (e.g., " - Charity Extra") to isolate the organization name. |
| **Amount Raised** | Stripped currency symbols (`£`, `$`, `€`) and commas; converted strings to integers for sorting/math. |
| **Donor Count** | Removed the word " Donors" to leave pure numerical values. |
| **Contact Info** | Extracted `mailto:` links and cleaned email artifacts (e.g., removing `?subject=...`). |
| **Status/Date** | Implemented a check to identify if a campaign was "Live," "Completed," or had a "Countdown." |

---

## Key Findings
Based on the analysis of the scraped data, the following observations were made regarding the platform's campaigns:

* **High-Value Campaigns:** The platform hosts massive fundraising efforts. Top-performing campaigns identified include:
    * *Hatzola North London HQ:* Raised **£3,216,102** (17,447 donors).
    * *Mir 2021:* Raised **£3,159,364** (11,655 donors).
    * *Camp Simcha 2025:* Raised **£3,009,603** (14,228 donors).
* **Donor Engagement:** There is a strong correlation between campaign visibility and donor count, with top campaigns averaging over 8,000 unique donors.
* **Sector Diversity:** The data spans multiple sectors including educational institutions (Gesher School), medical support (Chai Cancer Care), and community organizations.

---

## Challenges & Solutions

| Challenge | Impact | Solution |
| :--- | :--- | :--- |
| **Infinite Scroll Limit** | The main page stopped loading after ~60 items, limiting the dataset size. | **Solution:** Switched to a category-based traversal method, effectively multiplying the number of discoverable links. |
| **Unstructured Emails** | Emails contained "subject" parameters (e.g., `info@org.com?subject=Hi`). | **Solution:** Applied a string-splitting cleaning function to retain only the valid email address. |
| **Dynamic Loading** | Campaign details (currency, donors) loaded via JavaScript. | **Solution:** Used Selenium with explicit waits to allow the DOM to fully render before extraction. |

---

## Deliverables
The final project output consists of:

1.  **`CharityExtra_Cleaned_Data.csv`**: A professional, formatted report containing sorted campaign data.
2.  **`CauseMatch_Final.csv`**: A clean dataset of active campaigns from CauseMatch.
3.  **`Source Code`**: The Python scripts used for extraction and cleaning, documented for future reuse.

---

*Project executed by [John]*
