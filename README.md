# NHS GLP-1 Receptor Agonist Market Analysis

Analysis of NHS prescribing data examining the competitive dynamics between Semaglutide (Ozempic/Wegovy) and Tirzepatide (Mounjaro) following their market entry in 2018 and 2022 respectively.

## Research Question

How has Tirzepatide's market entry affected the established GLP-1 landscape, and what are the implications for NHS spending?

## Key Findings

### Market Dominance
- **Semaglutide remains market leader** with 216,607 patients (42% of GLP-1 market)
- **Tirzepatide captured 36.6% market share** (188,065 patients) within 2 years of launch
- Together they control **79% of the entire GLP-1 market**

### Growth Dynamics
- **Tirzepatide explosive growth:** 8,288% year-over-year (2,242 → 188,065 patients)
- **Semaglutide steady growth:** 17.1% year-over-year (184,934 → 216,607 patients)

### NHS Budget Impact
- **Combined 2024/25 spend: £264.4M** on these two drugs
- Semaglutide: £145.9M (£673.53 per patient)
- Tirzepatide: £118.5M (£630.13 per patient)
- **£43.40 cost differential per patient**

## Data Source

NHS Business Services Authority - [Prescribing for Diabetes – England – 2015/16 to 2024/25](https://www.nhsbsa.nhs.uk/statistical-collections/prescribing-diabetes-england)

**Coverage:** Primary care prescriptions in England (excludes secondary care, prisons, and private prescriptions)

## Technologies Used

- **Python 3.x**
- **pandas** - Data manipulation and analysis
- **matplotlib** - Data visualization
- **Jupyter Notebook** - Analysis environment

## Project Structure
```
glp1-analysis/
├── data/
│   └── raw/              # NHS data files (not included in repo)
├── glp1_analysis.ipynb   # Main analysis notebook
├── requirements.txt
└── README.md
```

## Installation & Usage
```bash
# Clone repository
git clone https://github.com/laurajane-projects/glp1-analysis.git
cd glp1-analysis

# Install dependencies
pip install -r requirements.txt

# Download data from NHS BSA (link above)
# Place PfD_2024_2025_treatment_type_v001.xlsx in data/raw/

# Open and run notebook
jupyter notebook glp1_analysis.ipynb
```

## Limitations

This analysis examines prescribing patterns and costs but cannot assess clinical effectiveness or patient outcomes. Cost per patient figures reflect spending patterns but should not be interpreted as evidence of comparative clinical or cost-effectiveness.

## Author

[Laura Jane] https://github.com/laurajane-projects

## Acknowledgments

NHS Business Services Authority for public data access. Analysis covers primary care prescriptions in England only (excludes secondary care, prisons, and private prescriptions).