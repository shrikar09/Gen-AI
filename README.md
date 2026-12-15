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
