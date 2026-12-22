# India Survey Atlas

**[Open the Survey Feasibility Dashboard](https://binaywwb.github.io/survey-feasibility-dashboard/)**

Which Indian surveys ask about bank accounts? Which variables are available in a particular NSS round? India Survey Atlas lets you explore both questions using the [MoSPI Microdata Catalogue](https://microdata.gov.in/NADA/index.php/catalog/).

## Try a search

1. In **Idea → Data**, click **Clear all**, type `bank account` and click **+**. The December 2026 snapshot returns 11 survey records.
2. Open **ASUSE 2023–24**. In **Data → Idea**, search the dictionary for `bank account` to see the original variable label. In this survey, the question refers to the establishment.
3. To compare rounds, return to **Idea → Data**, select several concepts and choose **All selected**. Use **Coverage matrix** to compare matches or **Network** to explore how concepts connect to survey records. You can export the results as a CSV.

## Catalogue coverage

The 20 December 2026 snapshot includes **185 survey records**, **52,094 variable entries**, **1,722 data file descriptions** and **1,951 resource listings**.

A match is a starting point. Check the original questionnaire for the unit of analysis, wording and reference period before combining rounds. Gaps in a catalogue entry can also cause a search to miss a variable.

## Repository files

| File | Contents |
| --- | --- |
| [index.html](index.html) | The dashboard and its embedded metadata. Download and open it in a modern browser to explore offline. |
| [downloads.csv](downloads.csv) | Links to survey documentation and other resources listed by MoSPI. |
| [extraction_log.csv](extraction_log.csv) | Extraction status and record counts for each survey. |

The dashboard contains survey metadata only. Follow the official catalogue links for documentation and access to unit-level data.

An independent research tool by [Binay Shankar](mailto:binaywwb@gmail.com).
