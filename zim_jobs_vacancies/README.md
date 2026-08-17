# Zimbabwe Jobs Vacancies Dataset

This folder contains a structured dataset of job vacancies relevant to Zimbabwe.

## File

- `vacancies.csv`

## Overview

This dataset contains job posting records with information about:

- the role being advertised
- the employer or hiring organization
- location details
- job category and sector information
- qualification and experience requirements
- skills, certifications, and tools mentioned in the posting
- application channel and posting timeline metadata

At the time of documentation, the CSV contains 9,185 rows.

Based on the `posted_month` and `posted_year` fields, the vacancy posting range covered in this file runs from `2024-01-01` to `2026-06-01`.

The deadline fields cover a wider and less consistent range because some rows have missing values and a small number of outlier dates, so the posting range is the more reliable summary of dataset coverage.

## Update Notes (18 August 2026)

- Added one more data source.
- Duplicate posts might exist.
- Data collected up to 18 August 2026. The CSV now contains 17,964 rows.

## Column Guide

| Column | Description | Typical values / format |
| --- | --- | --- |
| `job_id` | Unique identifier for each vacancy record. | UUID string such as `626dc27b-dd9a-5cf1-9504-0716239235fe` |
| `job_title` | Title of the advertised role. | `Senior Loans Officer`, `Operations Clerk`, `Cashier` |
| `company_name` | Employer or organization name when available. | `WebZim`, `The Avenues Clinic`, sometimes blank |
| `city` | City or locality attached to the vacancy. | `Harare`, `Bulawayo`, `Gweru`, `Harare CBD` |
| `province` | Province or broader location label. | `Harare`, `Midlands`, `Manicaland`, sometimes location labels like `Zimbabwe` |
| `field` | Broad job function or occupational field. | `Finance`, `Engineering`, `Health`, `Sales & Marketing` |
| `industry` | Industry associated with the employer or job posting. | `Education`, `NGO`, `Public Health`, `Retail Banking` |
| `sector` | Higher-level sector classification where available. | `Private`, `Public`, `NGO` |
| `employment_type` | Nature of employment. | `Full-Time`, `Internship`, `Contract`, `Part-Time`, `Consultancy` |
| `requires_degree` | Indicates whether a degree is explicitly required. | `True`, `False`, sometimes blank |
| `qualification_type` | Qualification wording taken from the job post. | `Degree`, `Diploma`, `Bachelor's degree`, `Diploma, Degree`, `Certificate` |
| `degree_level` | Degree level or education stage if stated. | `Undergraduate`, `Honours`, `Masters`, `Diploma` |
| `degree_field` | Discipline or subject area requested. | `Accounting or Finance`, `Law`, `Sales and Marketing` |
| `professional_certifications` | Certifications or additional professional credentials mentioned. Stored as array-like text. | `[]`, `["CPA", "ACCA or equivalent"]` |
| `requires_license` | Indicates whether a licence is explicitly required. | `True`, `False` |
| `experience_min_years` | Minimum years of experience requested when extractable. | Numeric text like `0.0`, `2.0`, `5.0` |
| `skills_needed` | Technical, practical, or role-specific skills mentioned in the post. Stored as array-like text. | `["credit analysis", "business appraisal"]` |
| `specific_software_tools` | Software, systems, or digital tools explicitly named. Stored as array-like text. | `[]`, `["SYSPRO ERP system"]`, `["Microsoft Office"]` |
| `soft_skills_needed` | Communication, leadership, teamwork, and other soft skills. Stored as array-like text. | `[]`, `["Mature", "Professional", "Responsible"]` |
| `application_method` | Raw application instructions captured from the posting. | `email`, `online form`, `email, physical address`, `Walk-in` |
| `salary_listed` | Indicates whether salary information was explicitly listed in the source posting. | `True`, `False` |
| `application_method_standardized` | Standardized application channel derived from the raw method. | `email`, `online`, `physical`, `other`, `Unknown` |
| `posted_month` | Month the vacancy was posted, where available. | Numeric text like `5.0`, `6.0`, `10.0` |
| `posted_year` | Year the vacancy was posted, where available. | Numeric text like `2024.0`, `2025.0`, `2026.0` |
| `deadline_month` | Application deadline month, where available. | Numeric text like `5.0`, `6.0` |
| `deadline_year` | Application deadline year, where available. | Numeric text like `2024.0`, `2025.0`, `2026.0` |

## Data Format Notes

- Some fields are incomplete because not every job post includes all details.
- Several columns store list values as text that looks like JSON arrays.
- Empty list-style fields usually appear as `[]`.
- Boolean-style fields are stored as text values such as `True` and `False`.
- Month and year fields are stored as numeric text with decimal formatting such as `5.0` or `2026.0`.
- `application_method` preserves the original wording more closely, while `application_method_standardized` groups methods into a smaller consistent set.

## Common Value Patterns

- `employment_type` is dominated by `Full-Time`, with smaller numbers of `Internship`, `Contract`, `Casual`, and `Part-Time` records.
- `application_method_standardized` is most often `email`, with some `online`, `physical`, `other`, and `Unknown` values.
- `salary_listed` is usually `False`, meaning most postings do not state salary information explicitly.
- `sector` is sparsely populated compared with `field` and `industry`.

## Missing Values

Users of this dataset should expect missing values in columns such as:

- `company_name`
- `city`
- `field`
- `industry`
- `sector`
- `requires_degree`
- `degree_level`
- `degree_field`
- `experience_min_years`
- `application_method`
- `deadline_month`
- `deadline_year`

## Suggested Usage

This dataset can be useful for:

- Zimbabwe job market analysis
- skills demand tracking
- qualification trend analysis
- application channel analysis
- building job classification or recommendation tools
- sector and location-based vacancy dashboards

## Caution

- Some values are normalized, while others preserve source wording.
- Text labels may vary slightly for the same concept, for example `online form` and `Online form`.
- Location labels are not fully standardized in every row.
- Users may want to clean categorical fields and convert list-style text into arrays before deeper analysis.
