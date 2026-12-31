# Biplob Gon

**Senior Data Scientist at Ford Motor Company · Applied AI Engineering**

I build forecasting models and AI applications for decisions about cost, risk and resource allocation. My independent projects explore two questions: what evidence supports a recommendation, and what happens when that evidence is incomplete?

MSc Statistics, University of Calcutta · Chennai, India

[LinkedIn](https://www.linkedin.com/in/biplobgon/) · [Résumé (PDF)](https://github.com/biplobgon/biplobgon/blob/main/Biplob_Gon_Data_Scientist_Resume.pdf) · [Portfolio](https://biplob-gon-data-scientist-portfolio.b12sites.com/)

## Selected projects

### Warranty intelligence

**Which records should an analyst read first when investigating a claim?** A component code can be an exact match even when two descriptions of the same fault use different words. My [warranty retriever](https://github.com/biplobgon/warranty-intelligence-agent/blob/main/app/rag/retriever.py) combines keyword and vector rankings using reciprocal rank fusion. Without a keyword index, it returns vector matches alone. That distinction matters when comparing retrieval methods.

### Credit risk

**How many defaults could a team find by reviewing about one in five applications?** On the Home Credit holdout, the [RED risk band](https://github.com/biplobgon/proactive-defaulter-flagging-system/blob/main/configs/model_config.yaml) covered 1,940 of 10,000 applications and captured 419 of 795 defaults (52.7%). By contrast, a fixed 0.5 cutoff flagged nobody. The [evaluation report](https://github.com/biplobgon/proactive-defaulter-flagging-system/blob/main/outputs/reports/evaluation_report.csv) shows why I look at review volume alongside recall. These are retrospective results, not losses prevented.

### Financial research

**Can an analyst still find relevant passages if one search fails?** My [financial document retriever](https://github.com/biplobgon/financial-RAG-research-assistant/blob/main/app/rag/retriever.py) runs two queries concurrently and combines their rankings. If one fails, the other can still supply candidates. A passage ranking alone cannot establish that a figure belongs to the right reporting period.

## Technical focus

I work in Python on retrieval, forecasting and decision models. My background in automotive quality, marketing mix modelling, pricing and credit risk shapes how I evaluate them: start with a simple baseline and measure the consequences of changing the decision rule.
