# Financial-Report-Generator

## File guide

| File | Use |
| --- | --- |
| [report_generator_v2.py](report_generator_v2.py) | V2 source for the interactive, Windows-style workflow below |
| [report_generator.py](report_generator.py) | Earlier source version |
| [report_generator.exe](report_generator.exe) and [_internal/](_internal/) | Packaged Windows application and its accompanying runtime |
| [公司組合cp.xlsx](公司組合cp.xlsx) | Customer grouping workbook read from the working directory |

The v2 Python workflow uses pandas, NumPy, dbfread, openpyxl and XlsxWriter.

### A single-year example (v2)

For a fictitious customer `DEMO` and ROC year `113`, the program expects this layout in the working directory. The archive keeps its HSERP filename even though its contents are ZIP-formatted.

```text
公司組合cp.xlsx
113/
  DEMO.13a
```

The backup reader looks for `invent.dbf`, `xmaster.dbf` and the customer text file (`DEMO_.TXT` here). Start `python report_generator_v2.py` in that directory, select `all`, enter `DEMO`, then enter `113` for both year prompts. With a corresponding backup and workbook, the expected output path is `產出報表/全項目_DEMO_113.xlsx`.


This project focuses on parsing the backup zip files of HSERP into financial reports automatically. The goal is to streamline the process of generating comprehensive financial reports from raw data, ensuring accuracy and efficiency. The project involves the following key aspects:

1. **Data Extraction**: Extracting relevant financial data from the backup zip files.
2. **Data Processing**: Cleaning and organizing the extracted data for analysis.
3. **Report Generation**: Automatically generating detailed financial reports in a user-friendly format.

This project showcases my skills in data parsing, automation, and financial analysis, providing a valuable tool for efficient financial reporting.
