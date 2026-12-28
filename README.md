## MNREGA Social: Social Audit Data for MNREGA

Scripts for scraping and parsing https://mnregaweb4.nic.in/netnrega/SocialAuditFindings/SA-GPReport.aspx?page=S&lflag=eng

### Data

The [Parquet snapshot](data/final_audit_results_translit.parquet) contains
295,315 rows. A path-year counts each combination of state, district, block,
gram panchayat (GP) codes and fiscal year once, using the first five fields
of `source_file`. The same GP code can appear under different paths. Counting
only state, GP code and year gives 278,254 combinations. Neither key establishes
how many distinct councils existed over time.

```
State                Rows  Filenames  Path-years
UTTAR PRADESH      129799     129799      128150
RAJASTHAN           48117      47522       45968
ANDHRA PRADESH      27847      27847       26881
HIMACHAL PRADESH    22903      22903       18692
MEGHALAYA           15403      15403        9422
ASSAM                9966       9966        9959
HARYANA              9779       9779        9774
BIHAR                8941       8941        8939
TRIPURA              6498       6498        6326
PUNJAB               3622       3622        3622
MIZORAM              3609       3609        3541
MANIPUR              2954       2954        2953
CHHATTISGARH         2338       2338        2337
KERALA               1763       1763        1763
ARUNACHAL PRADESH     896        896         896
SIKKIM                880        880         880
Total              295315     294720      280103
```

Keep the report dates when studying repeat audits. For example, Meghalaya GP
2102002001 has separate reports covering April–September 2017 and October
2017–March 2018. In Rajasthan, 595 filenames occur twice. Of those pairs,
585 are identical and ten differ only in transliteration fields. Count each
filename once for report-level amounts and check for overlapping periods
before summing across reports.

To reproduce the counts with pandas and PyArrow, run from the repository root.

```python
import pandas as pd

reports = pd.read_parquet(
    "data/final_audit_results_translit.parquet", columns=["state", "source_file"]
)
reports["path_year"] = reports.source_file.str.split("_", n=5).str[:5].str.join("_")
print(reports.groupby("state").agg(
    Rows=("state", "size"),
    Filenames=("source_file", "nunique"),
    Path_years=("path_year", "nunique"),
))
```

The checked-in CSV files cover smaller samples. Running the notebooks on
these inputs can overwrite the larger snapshot. Work on a copy.
The transliteration notebook now keeps one lookup entry per name and
leaves conflicting spellings unmatched. The stored snapshot is unchanged.


Final data posted at:  https://doi.org/10.7910/DVN/KAIZ1B

Pair with https://github.com/in-rolls/mnrega



<!-- adjacent:start -->

## 🔗 Adjacent Repositories

- [in-rolls/mnrega](https://github.com/in-rolls/mnrega) — Scripts to scrape MNREGA R1, R3, R5, and R6 reports
- [in-rolls/electoral_rolls_parse_searchable](https://github.com/in-rolls/electoral_rolls_parse_searchable) — Parse Searchable Electoral Rolls
- [in-rolls/electoral_rolls_parse_unsearchable](https://github.com/in-rolls/electoral_rolls_parse_unsearchable) — Parse Unsearchable Electoral Rolls
- [in-rolls/electoral_rolls](https://github.com/in-rolls/electoral_rolls) — PDFs of Indian Electoral Rolls
- [in-rolls/electoral_rolls_up_2023](https://github.com/in-rolls/electoral_rolls_up_2023) — Uttar Pradesh Electoral Rolls 2023

_Powered by [Adjacent](https://github.com/gojiplus/adjacent)_

<!-- adjacent:end -->
