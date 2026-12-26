# BCG X Financial Chatbot

This BCG X job simulation notebook demonstrates a Python chatbot that retrieves prepared financial metrics for Apple, Microsoft and Tesla. The dialogue supports fiscal years 2021–2023.

## How it works

```mermaid
flowchart TD
    A["Choose company and fiscal year"] --> B{"Match the exact question"}
    B -->|Annual metric| C["Look up company and year in the annual CSV"]
    B -->|Average growth| D["Look up company in the summary CSV"]
    B -->|Unknown question| E["Return a fallback message"]
    C --> F["Print the financial metric"]
    D --> F
```

Annual queries use the selected fiscal year. Average-growth queries use a company-level summary covering 2021–2023.

## Open the notebook

[View the financial chatbot notebook](bcgx-generative-ai-task-2%5B1%5D.ipynb). It uses Python and pandas with `final_data_report.csv` and `Summary_final_report.csv`. Supply the exercise files and update the two Kaggle input paths if running outside the original environment. Start the dialogue with `Hi`, then try `What is the total revenue?`.

The chatbot uses exact question matching and reads values from the prepared reports. It requires both input files to run the full workflow.


## Live application — FinSight

[Open FinSight](https://finsight-financial-chatbot.vercel.app/)

Responsive, light/dark financial dashboard and rule-based chatbot. The web app extends the research notebook with local annual CSV import, metric cards, interactive trend charts, year-over-year calculations, and clear missing-value handling. The original notebook is unchanged.

### FinSight web workflow

```mermaid
flowchart TD
    A["Import annual CSV or load fictional sample"] --> B["Keep financial records in the browser"]
    B --> C["Select company, year and metric"]
    C --> D["Show metric cards and trend chart"]
    C --> E["Answer supported questions from the same records"]
```

The dashboard and chatbot use the same local records. You can try the fictional sample immediately or load an annual CSV for your own analysis.

**Data availability:** Both original Kaggle CSV reports are absent from this repository. The initial dashboard uses clearly labelled fictional Illustrative Co. figures, not Apple, Microsoft or Tesla results. Upload `final_data_report.csv` with Company, Year, Total Revenue, Net Income, Total Assets, Total Liabilities, and Cash Flow from Operating Activities. Files are parsed locally and not sent to a server. Choose the units matching the input report. Growth is computed as `(current - prior) / abs(prior) * 100`; a zero/missing baseline returns N/A. Average growth is the arithmetic mean of both available 2022 and 2023 growth rates. This is a web-app calculation rather than a lookup from the missing original summary CSV. No LLM or live market data is used.

Run `node test.cjs` (10 assertions), or serve the folder with `python -m http.server 8000` and open the local URL.

Vercel deployment is a static, direct-source production deployment; GitHub automatic deployment is not configured because account linking requires user authentication.
