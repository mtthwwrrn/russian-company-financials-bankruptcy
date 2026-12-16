# Russian Company Financial Statements and Bankruptcy Cases

**Финансовая отчётность и дела о банкротстве российских компаний** · 2011–2025

## Русский

- **[Финансовая отчётность RFSD](#файлы-rfsd--rfsd-files):** 63 308 662 строки, все 223 исходных поля, 15 годовых Parquet. Файлы совпадают с оригиналами побайтно.
- **[Таблица дел ЕФРСБ](https://github.com/mtthwwrrn/russian-company-financials-bankruptcy/releases/download/v1.0.0/efrsb_case_lookup.parquet):** 198 261 корпоративный ИНН. Наблюдаемый год дела, номер и идентификатор записи, где они есть. У 14 068 записей год неизвестен.

Соединяйте по ИНН как по строке. Признаки, метку и разбиение выбирайте под свою задачу. Если совпадения нет, это значит, что запись не найдена в таблице связи, а не что компания платёжеспособна.

## English

- **[RFSD financial statements](#файлы-rfsd--rfsd-files):** 63,308,662 rows, all 223 original columns, 15 annual Parquet files. Files are byte-for-byte copies of the source.
- **[EFRSB case lookup](https://github.com/mtthwwrrn/russian-company-financials-bankruptcy/releases/download/v1.0.0/efrsb_case_lookup.parquet):** 198,261 corporate tax IDs, with observed case year, case reference and registry ID where available. The year is missing in 14,068 rows.

Join on INN as text. Choose your features, labels and splits. An unmatched company has no linked record in this snapshot; an observed case is not a court declaration of bankruptcy.

## Файлы RFSD / RFSD files

Все годы доступны ниже из закреплённой версии RFSD. [GitHub](https://github.com/mtthwwrrn/russian-company-financials-bankruptcy/releases/tag/v1.0.0): 15/15.

All years are available from the pinned RFSD release below. [GitHub](https://github.com/mtthwwrrn/russian-company-financials-bankruptcy/releases/tag/v1.0.0): 15/15.

| Year | Rows | Official source | GitHub mirror |
| ---: | ---: | --- | --- |
| 2011 | 5146635 | [Original Parquet](https://huggingface.co/datasets/irlspbru/RFSD/resolve/bde9b8b129a8be582b66de4e30ed79c9187a8515/RFSD/year=2011/part-0.parquet) | [Mirror Parquet](https://github.com/mtthwwrrn/russian-company-financials-bankruptcy/releases/download/v1.0.0/rfsd_2011.parquet) |
| 2012 | 5038483 | [Original Parquet](https://huggingface.co/datasets/irlspbru/RFSD/resolve/bde9b8b129a8be582b66de4e30ed79c9187a8515/RFSD/year=2012/part-0.parquet) | [Mirror Parquet](https://github.com/mtthwwrrn/russian-company-financials-bankruptcy/releases/download/v1.0.0/rfsd_2012.parquet) |
| 2013 | 4923048 | [Original Parquet](https://huggingface.co/datasets/irlspbru/RFSD/resolve/bde9b8b129a8be582b66de4e30ed79c9187a8515/RFSD/year=2013/part-0.parquet) | [Mirror Parquet](https://github.com/mtthwwrrn/russian-company-financials-bankruptcy/releases/download/v1.0.0/rfsd_2013.parquet) |
| 2014 | 4908221 | [Original Parquet](https://huggingface.co/datasets/irlspbru/RFSD/resolve/bde9b8b129a8be582b66de4e30ed79c9187a8515/RFSD/year=2014/part-0.parquet) | [Mirror Parquet](https://github.com/mtthwwrrn/russian-company-financials-bankruptcy/releases/download/v1.0.0/rfsd_2014.parquet) |
| 2015 | 4901756 | [Original Parquet](https://huggingface.co/datasets/irlspbru/RFSD/resolve/bde9b8b129a8be582b66de4e30ed79c9187a8515/RFSD/year=2015/part-0.parquet) | [Mirror Parquet](https://github.com/mtthwwrrn/russian-company-financials-bankruptcy/releases/download/v1.0.0/rfsd_2015.parquet) |
| 2016 | 5047775 | [Original Parquet](https://huggingface.co/datasets/irlspbru/RFSD/resolve/bde9b8b129a8be582b66de4e30ed79c9187a8515/RFSD/year=2016/part-0.parquet) | [Mirror Parquet](https://github.com/mtthwwrrn/russian-company-financials-bankruptcy/releases/download/v1.0.0/rfsd_2016.parquet) |
| 2017 | 4756003 | [Original Parquet](https://huggingface.co/datasets/irlspbru/RFSD/resolve/bde9b8b129a8be582b66de4e30ed79c9187a8515/RFSD/year=2017/part-0.parquet) | [Mirror Parquet](https://github.com/mtthwwrrn/russian-company-financials-bankruptcy/releases/download/v1.0.0/rfsd_2017.parquet) |
| 2018 | 4494239 | [Original Parquet](https://huggingface.co/datasets/irlspbru/RFSD/resolve/bde9b8b129a8be582b66de4e30ed79c9187a8515/RFSD/year=2018/part-0.parquet) | [Mirror Parquet](https://github.com/mtthwwrrn/russian-company-financials-bankruptcy/releases/download/v1.0.0/rfsd_2018.parquet) |
| 2019 | 4138474 | [Original Parquet](https://huggingface.co/datasets/irlspbru/RFSD/resolve/bde9b8b129a8be582b66de4e30ed79c9187a8515/RFSD/year=2019/part-0.parquet) | [Mirror Parquet](https://github.com/mtthwwrrn/russian-company-financials-bankruptcy/releases/download/v1.0.0/rfsd_2019.parquet) |
| 2020 | 3714798 | [Original Parquet](https://huggingface.co/datasets/irlspbru/RFSD/resolve/bde9b8b129a8be582b66de4e30ed79c9187a8515/RFSD/year=2020/part-0.parquet) | [Mirror Parquet](https://github.com/mtthwwrrn/russian-company-financials-bankruptcy/releases/download/v1.0.0/rfsd_2020.parquet) |
| 2021 | 3412469 | [Original Parquet](https://huggingface.co/datasets/irlspbru/RFSD/resolve/bde9b8b129a8be582b66de4e30ed79c9187a8515/RFSD/year=2021/part-0.parquet) | [Mirror Parquet](https://github.com/mtthwwrrn/russian-company-financials-bankruptcy/releases/download/v1.0.0/rfsd_2021.parquet) |
| 2022 | 3264713 | [Original Parquet](https://huggingface.co/datasets/irlspbru/RFSD/resolve/bde9b8b129a8be582b66de4e30ed79c9187a8515/RFSD/year=2022/part-0.parquet) | [Mirror Parquet](https://github.com/mtthwwrrn/russian-company-financials-bankruptcy/releases/download/v1.0.0/rfsd_2022.parquet) |
| 2023 | 3222892 | [Original Parquet](https://huggingface.co/datasets/irlspbru/RFSD/resolve/bde9b8b129a8be582b66de4e30ed79c9187a8515/RFSD/year=2023/part-0.parquet) | [Mirror Parquet](https://github.com/mtthwwrrn/russian-company-financials-bankruptcy/releases/download/v1.0.0/rfsd_2023.parquet) |
| 2024 | 3195978 | [Original Parquet](https://huggingface.co/datasets/irlspbru/RFSD/resolve/bde9b8b129a8be582b66de4e30ed79c9187a8515/RFSD/year=2024/part-0.parquet) | [Mirror Parquet](https://github.com/mtthwwrrn/russian-company-financials-bankruptcy/releases/download/v1.0.0/rfsd_2024.parquet) |
| 2025 | 3143178 | [Original Parquet](https://huggingface.co/datasets/irlspbru/RFSD/resolve/bde9b8b129a8be582b66de4e30ed79c9187a8515/RFSD/year=2025/part-0.parquet) | [Mirror Parquet](https://github.com/mtthwwrrn/russian-company-financials-bankruptcy/releases/download/v1.0.0/rfsd_2025.parquet) |

[Полная схема / Schema](schema.json) · [Манифест файлов / Manifest](rfsd_source_manifest.json) · [SHA-256](SHA256SUMS)

**Источники / Sources.** [Russian Financial Statements Database, v3.1.0](https://huggingface.co/datasets/irlspbru/RFSD) ([paper](https://doi.org/10.1038/s41597-025-05150-1), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)); [ЕФРСБ / Fedresurs](https://bankrot.fedresurs.ru/bankrupts), [выгрузка / snapshot](https://github.com/mtthwwrrn/russian-bankruptcy-register).

<details><summary>JOIN example (Python / Polars)</summary>

Save the two input files under the names shown below. The example adds fields without changing the RFSD columns.

```python
import os
from pathlib import Path

os.environ.setdefault("POLARS_MAX_THREADS", "4")
import polars as pl

lookup = (
    pl.scan_parquet("efrsb_case_lookup.parquet")
    .rename({"inn": "_join_inn"})
    .with_columns(pl.lit(True).alias("efrsb_registry_match"))
)

for year in [2022]:  # use range(2011, 2026) after downloading all annual parts
    source = pl.scan_parquet(f"rfsd_{year}.parquet")
    identifiers = pl.col("inn").str.strip_chars()
    output = Path(f"joined_{year}.parquet")
    if output.exists():
        raise FileExistsError(output)
    (
        source.with_columns(
            pl.when(identifiers.str.contains(r"^[0-9]{1,10}$"))
            .then(identifiers.str.pad_start(10, "0"))
            .otherwise(None)
            .alias("_join_inn"),
            pl.lit(year, dtype=pl.Int16).alias("report_year"),
        )
        .join(lookup, on="_join_inn", how="left", maintain_order="left")
        .drop("_join_inn")
        .sink_parquet(output, engine="streaming")
    )
```

</details>
