# ai-supply-chain-sustainability-survey-analysis
Python/Jupyter analysis of primary survey data (Google Forms, n≈130) on how AI perception and AI use affect sustainable supply chain performance. Includes reliability, correlation, regression, mediation and moderation tests, plus the MBA thesis, appendix and defence slides.
# AI, Automation & Sustainability in Supply Chains: Survey Data Analysis

MBA dissertation project examining how **AI perception** and **AI use** relate to
**sustainable supply chain performance**, and whether **environmental attitude**
changes that relationship.

**Promoter:** Professor Balachandar Kaliappan · **Academic year:** 2025–2026

## Research question
How do AI perception, AI use in supply chain operations, and environmental attitude
relate to sustainable supply chain performance and resilience?

## Hypotheses
- **H1:** AI perception → AI use
- **H2:** AI use → sustainable supply chain performance
- **H3:** AI use mediates the link between AI perception and sustainable performance
- **H4:** Environmental attitude moderates the AI use → performance relationship

## Data
- Primary data collected through a **Google Forms** questionnaire (5-point Likert scale)
- ~130 responses; four constructs (AI Perception, AI Use, Sustainable SC Performance,
  Environmental Attitude), 4 items each, plus demographics and one open-ended question
- Raw responses are **not included** to protect respondent privacy; the cleaned,
  anonymised results are in `results/Primary_Survey_Analysis.xlsx`

## Methods
Data cleaning and coding → descriptive statistics → frequency distributions →
Cronbach's alpha → Pearson correlation → multiple regression →
bootstrap mediation (H3) → moderation analysis (H4)

## Key findings
- AI perception strongly predicts AI use (β = .764, p < .001, R² = .649)
- AI use strongly predicts sustainable SC performance (β = .826, p < .001, R² = .679)
- Significant indirect effect of AI use (.263, 95% bootstrap CI [.116, .413])
- See the thesis and `results/` workbook for the full H3/H4 results

## Tech stack
Python · Jupyter · pandas · NumPy · SciPy · statsmodels · matplotlib · seaborn · openpyxl

## Repository contents
| Folder | Contents |
|---|---|
| `notebooks/` | Full analysis notebook |
| `results/` | Excel workbook with all output tables |
| `docs/` | Thesis, appendix, questionnaire, defence slides |
| `screenshots/` | Output screenshots from the notebook |

## How to run
1. Clone the repo and install: `pip install pandas numpy matplotlib seaborn scipy statsmodels openpyxl`
2. Place your Google Forms CSV (with "Raw" in the filename) next to the notebook
3. Run the notebook top to bottom

## License
Code: MIT. Thesis, slides and documents: © the author, all rights reserved.
