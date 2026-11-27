# Grounding Audit

| Claim in report | Evidence type | Evidence location | Verified |
|---|---|---|---|
| Adults age 20-80 in the low-income group have a mean BMI of 29.42, compared with 29.33 for the middle-income group and 28.58 for the high-income group. | Code-generated table | `income_summary` table in the **Results** section; `nhanes_equity_v6.csv` | Yes |

| Mean BMI differs across income groups, with the low-income group highest and the high-income group lowest. | Code-generated figure | `plot_df` bar chart in the **Results** section | Yes |

| The source data are derived from CDC/NCHS NHANES public-use files. | Data source citation | **Data Source** section: [@cdc-nhanes] and `references.bib` | Yes |

| The classroom dataset was restricted to adults age 20-80 and the summaries are unweighted and descriptive. | Methods paragraph | **Methods** section and the report setup/filtering code | Yes |

| The comparison does not establish causality or national population estimates, and missing BMI or income values are excluded. | Limitation statement | **Limitations** section | Yes |

| The report renders from source and produces an embeddable HTML file with generated tables and figures. | Reproducibility log | Rendered with `quarto render` from the repository root; `report.html` produced | Yes |

## Notes

The draft was reviewed against the source CSV and rendered code output. The
initial claim that low-income adults had an obesity trend over the past decade
was removed because this report does not estimate obesity prevalence or trends
and does not use appropriately weighted NHANES survey estimates.

The wording was softened to describe only modest differences in mean BMI.
The report now explicitly states that the findings are descriptive, unweighted,
exclude missing values, and do not establish causality or a national population
estimate.
