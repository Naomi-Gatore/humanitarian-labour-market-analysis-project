# Humanitarian Labour Market Analysis (HLMA)

A data analytics project that analyses the humanitarian labour market through publicly available job vacancy data. It examines recruitment patterns across humanitarian organisations, the types of roles advertised, the regions and countries with the most vacancies, the work arrangements offered, and the general trends shaping the humanitarian workforce.

**Start here:** [`hlma_project.ipynb`](hlma_project.ipynb) holds the full analysis, code and notes.

## Research question

What insights can recruitment data reveal about workforce demand, geographical distribution and general trends in the humanitarian sector?

The project explores five research areas:

1. **Employer demand:** which humanitarian organisations advertise the most vacancies?
2. **Role demand:** which humanitarian job roles are most frequently advertised?
3. **Geographical distribution:** which regions and countries have the most humanitarian job vacancies?
4. **Work arrangement demand:** which work arrangements are most common (remote, hybrid, onsite)?
5. **Remote work evolution:** are remote humanitarian jobs becoming more common?

## Stakeholders

- **Hiring humanitarian organisations** need to benchmark hiring patterns, seniority levels and the geographical distribution of roles across the sector.
- **Job seekers targeting the humanitarian sector** need to understand hiring trends: role demand, top recruiters, where roles are located and which work arrangements are available.
- **Researchers and labour market analysts** need aggregate, defensible statistics on employer concentration, role demand and geographical distribution to study sector-wide trends.

## Data sources

| Source | Method | Postings collected |
|---|---|---|
| Greenhouse (GiveDirectly, Human Rights Watch, MSF USA) | Official public API | 21, 10 and 21 |
| SmartRecruiters (Amref Health Africa) | Official public API | 8 |
| DevNet Jobs | Web scraping (BeautifulSoup) | about 628 |

In total about 690 postings were collected. After cleaning, the final dataset has **530 postings and 12 columns**. USA for UNHCR was added to the source registry but returned no postings.

## Responsible data collection

Before collecting anything, each source was checked for its terms of use, `robots.txt` rules and API availability.

- ReliefWeb was not used: its API requires a pre-approved app name, and the site was not scraped.
- Impactpool was excluded: its terms do not permit scraping.
- DevNet Jobs allows crawling in `robots.txt` and metadata use in its terms, so only metadata is stored (organisation, title, location, dates and source URL), never full posting text.

## Pipeline and cleaning

A source registry (`data/sources.csv`) lists each source, its platform and its collection method. `pull_all_jobs.py` reads it and routes every source to the right collection logic, so a new API source is one new row and a new scraped source is one new function.

The cleaning scripts then run in this order, each producing a new version of the dataset:

1. `clean_locations.py` derives `country` and `work_arrangement` from raw location text. 309 raw location formats collapse into 100 countries.
2. `final_cleanup.py` removes 145 placeholder rows and 8 blank rows.
3. `standardize_remaining.py` merges a duplicate organisation name and converts `date_posted` and `deadline` to datetime.
4. `fuzzy_matching.py` merges 6 near-duplicate organisation names (for example CARE and Care). In total 7 organisation names were merged.
5. `standardize_titles.py` drops 6 noise rows, flags 32 non-English titles, and builds `job_category` and `seniority_level` by keyword mapping. This produces the final file, `master_dataset_v4.csv`.

`location` and `source_url` are kept untouched as an audit trail.

## Handling "Not specified" values

Each derived column is built independently from either the location or the title text, so a gap in one column does not mean the row lacks value in another. Rows with a "Not specified" or default value are kept.

| Column | Rows affected | Why |
|---|---|---|
| `country` | 61 | Location text was uninformative (for example "Field Based", "Multiple Locations Considered") or described a remote or regional posting with no place named. |
| `work_arrangement` | 72 | Same location text, with no Remote or Hybrid keyword present. |
| `job_category` | 100 ("Other/Uncategorized") | Titles were too generic to match a field (for example "Director", "Executive", "Team Leader"). |
| `seniority_level` | rows marked "Mid/Standard" | This is the fallback when a title has no Leadership, Senior, Entry/Support or Consultant keyword. Read it as "no seniority signal detected", not as a confirmed mid-level role. |
| `title_language` | 32 | Titles were manually confirmed as non-English (French, Portuguese, Spanish, Dutch, Italian, Norwegian) and excluded from keyword matching to avoid misclassification. |

## Findings so far

Role demand is best read at the job category level, because individual titles rarely repeat. Program/Project Management is the most advertised field, with 80 of 530 postings (15%), followed by Operations/Admin (51), Finance (37), IT/Tech (34) and Health (33). About 100 postings were too generic to categorise.

Finance ranks fourth by category, yet its individual titles almost never repeat. Category measures field-level demand, while title frequency only measures identical wording.

Remote work evolution could not be answered reliably. Only 7 postings have a valid `date_posted`, and all come from one organisation (Amref). DevNet Jobs does not capture a posting date at all, and three of the four API sources left the field empty. This is a limit of the data collected, not of the analysis.

Employer demand, geographical distribution and work arrangement results are in the notebook.

## Limitations

- DevNet Jobs supplies 471 of the 530 postings (about 89%), so results describe the collected postings and not the whole humanitarian sector.
- About 19% of postings fall into "Other/Uncategorized" because their titles are too generic for keyword mapping.
- Keyword mapping is transparent but approximate, and non-English titles are kept in their own category instead of being guessed.
- The data is a single snapshot, so trends over time cannot be measured yet.

## Repository structure

```
hlma_project.ipynb     main notebook: analysis, code and notes
src/
  collection/          scripts that pull data from each source
  cleaning/            scripts that clean and standardise the dataset
  exploration/         exploratory analysis scripts
  quality_checks/      data quality checks
data/                  datasets (raw to v4), source registry and review files
archive/               earlier exploratory work and a dropped source
```

## How to run

Install the dependencies:

```
pip install pandas requests beautifulsoup4 jupyter
```

Some scripts, such as `fuzzy_matching.py`, may need further packages, so check the imports at the top of each file.

Run every script from the repository root so the `data/...` paths resolve. Rerunning the collection script scrapes live sites and overwrites the raw dataset, so use it deliberately:

```
python src/collection/pull_all_jobs.py
python src/cleaning/clean_locations.py
python src/cleaning/final_cleanup.py
python src/cleaning/standardize_remaining.py
python src/cleaning/fuzzy_matching.py
python src/cleaning/standardize_titles.py
```

To read the analysis without rerunning anything, open `hlma_project.ipynb`.

## Next steps

- Add more API-based sources and capture `date_posted` consistently, so trends over time can be measured.
- Collect on a schedule so the dataset can be refreshed and compared over time.
- Reduce the share of uncategorised postings.

## Author

Naomi Wanjiru Gatore, Nairobi, Kenya.
[LinkedIn](https://linkedin.com/in/naomi-gatore) | [Portfolio](https://naomi-snowy.vercel.app) | [GitHub](https://github.com/Naomi-Gatore)

Built with Python, pandas, requests, BeautifulSoup and Jupyter.
