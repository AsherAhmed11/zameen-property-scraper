# Zameen.com Property Scraper 🏠🔍

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange.svg?style=flat&logo=Jupyter)](https://jupyter.org/)
[![BeautifulSoup](https://img.shields.io/badge/Library-BeautifulSoup4-green.svg)](https://www.crummy.com/software/BeautifulSoup/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A Python-based Jupyter Notebook web scraper designed to extract, filter, and structure real estate property listings from **Zameen.com**. The project is specifically optimized for the **Karachi** region, allowing users to scrape listing details, perform deep-page description audits, filter by specific localities, and identify key property features using keyword analysis.

---

## 🚀 Key Features

* **Karachi Locality Filtering**: Employs a whitelist of **200+ Karachi neighborhoods** (including DHA, Clifton, Scheme 33, Gulshan-e-Iqbal, Bahria Town, North Nazimabad, etc.) to filter out irrelevant listings.
* **Deep Scraping (Sub-page Audits)**: Automatically follows individual property links to fetch the full detailed description of the property.
* **Feature Keyword Extractor**: Scans listing titles and description texts to auto-detect premium features, including:
  * *Layout & Position*: `corner`, `west open`, `park facing`, `main road`, `double road`, `wide road`, `boundary wall`
  * *Facilities*: `near mosque`, `near school`, `near market`, `gated`, `brand new`
* **Metadata Extraction**: Extracts core property metrics:
  * Listing Title & Price
  * Neighborhood/Location
  * Number of Bedrooms & Bathrooms
  * Property Area (e.g., Sq. Yards, Sq. Feet, Marla)
  * Direct Link to the Zameen listing
* **Robust Parsing**: Includes alternative scraping cells using regex fallbacks to parse beds/baths/area from titles directly if the property page structure varies.
* **Structured Output**: Saves all scraped listings directly into a clean, query-ready JSON file (`zameen_karachi_data.json`).

---

## 🛠️ Tech Stack & Dependencies

* **Jupyter Notebook**: For interactive development, debugging, and execution.
* **Requests**: For making HTTP requests with customized header agents to avoid bot detection.
* **BeautifulSoup4 & lxml**: For DOM parsing and HTML element extraction.
* **Pandas**: For potential data structuring and tabular manipulation.
* **Re (Regex)**: For parsing text and extracting numerical/area values dynamically.

---

## 📂 Repository Structure

```
zameen-property-scraper/
│
├── zameen-scrapper.ipynb    # The Jupyter Notebook containing the scraping scripts (development -> production loop)
├── .gitignore               # Excludes Jupyter checkpoints and local temporary files
└── README.md                # Project documentation and guide
```

---

## ⚙️ Installation & Setup

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/AsherAhmed11/zameen-property-scraper.git
   cd zameen-property-scraper
   ```

2. **Set Up a Virtual Environment (Recommended)**:
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install Dependencies**:
   ```bash
   pip install requests beautifulsoup4 lxml pandas jupyter
   ```

4. **Launch the Jupyter Notebook**:
   ```bash
   jupyter notebook zameen-scrapper.ipynb
   ```

---

## 📖 How to Use

The notebook `zameen-scrapper.ipynb` is structured in sequential order:

1. **Cells 1–2 (Connection & Parser Test)**: Verifies successful connections to Zameen.com and parses raw HTML using BeautifulSoup.
2. **Cells 3–5 (Card & Page Previews)**: Tests extracting single cards and lists HTML outputs to map tags (`article`, `span.dp-meta-value`, etc.).
3. **Cell 6 & 8 (Production Scrapers)**: The main scraping loops. Features the complete list of Karachi locations, keyword filters, and secondary requests to fetch property descriptions.
   * *Configuring pagination*: Update the page range in the loop `for page in range(1, 3):` to target more pages (e.g., `range(1, 1100)`).
   * *Anti-throttling*: Includes a default `time.sleep(2)` delay between page requests to be respectful of server load and prevent IP blocking.
4. **Cell 7 (Regex Fallback Scraper)**: An alternative version that extracts bed/bath counts and area specs directly from the title/card texts via regular expressions, minimizing the need to request individual property detail pages.

---

## 📊 Sample Output Schema (`zameen_karachi_data.json`)

```json
[
  {
    "title": "Naya Nazimabad Ready To Move Apartment | FL-04 | 3 Bed D/D",
    "price": "1.35 Crore",
    "location": "Naya Nazimabad, Karachi",
    "beds": "3",
    "baths": "3",
    "area": "120 Sq. Yd.",
    "description": "This is a beautifully finished, brand new apartment. Located on a 100ft wide road, corner unit, facing the mosque and park...",
    "keywords": [
      "brand new",
      "corner",
      "near mosque",
      "park facing",
      "wide road"
    ],
    "link": "https://www.zameen.com/Property/karachi_naya_nazimabad_fl_04-1234567.html"
  }
]
```

---

## ⚠️ Disclaimer

This project was built for educational and research purposes to study web parsing structures and property trends. Please ensure compliance with Zameen.com's Terms of Service and `robots.txt` policies when adjusting page ranges and request frequencies.
