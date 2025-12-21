# NHS GLP-1 Receptor Agonist Market Analysis

Analysis of NHS prescribing data examining the competitive dynamics between Semaglutide (Ozempic/Wegovy) and Tirzepatide (Mounjaro) - two GLP-1 medications transforming diabetes treatment.

## Research Question

How has Tirzepatide's market entry affected the established GLP-1 landscape, and what are the implications for NHS spending?

## Key Findings

### Market Dominance
- **Semaglutide remains market leader** with 216,607 patients (42.2% of GLP-1 market)
- **Tirzepatide captured 36.6% market share** (188,065 patients) in just 2 years since launch
- Together they control **79% of the entire GLP-1 market** (513,785 total patients)
- Older drugs (Dulaglutide, Liraglutide, Exenatide) declining to minority share

### Growth Dynamics
- **Tirzepatide explosive growth:** +8,288% year-over-year (2,242 → 188,065 patients)
- **Semaglutide still growing:** +17.1% year-over-year (184,934 → 216,607 patients)
- Market expanding, not cannibalizing - both drugs growing simultaneously

### NHS Budget Impact
- **Combined 2024/25 spend: £264.4 million** on just these two drugs
- Semaglutide: £145.9M (£674 per patient annually)
- Tirzepatide: £118.5M (£630 per patient annually)
- **Tirzepatide is £44 cheaper per patient** - explaining rapid NHS adoption despite being newer

### Projection
At current growth rates, Tirzepatide will likely overtake Semaglutide as market leader by 2025/26 or 2026/27.

## Data Source

NHS Business Services Authority - [Prescribing for Diabetes – England – 2015/16 to 2024/25](https://www.nhsbsa.nhs.uk/statistical-collections/prescribing-diabetes-england)

## Technologies Used

- **Python 3.12**
- **pandas** - Data manipulation
- **matplotlib** - Visualization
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

## Installation
```bash
# Clone repository
git clone https://github.com/laurajane-projects/glp1-analysis.git
cd glp1-analysis

# Install dependencies
pip install -r requirements.txt
```

## Usage

1. Download NHS Prescribing for Diabetes data from [NHS BSA website](https://www.nhsbsa.nhs.uk/statistical-collections/prescribing-diabetes-england)
2. Place `PfD_2024_2025_treatment_type_v001.xlsx` in `data/raw/` directory
3. Open and run `glp1_analysis.ipynb`

## Key Insights for Stakeholders

**For NHS:**
- Tirzepatide's lower per-patient cost offers potential savings
- If all Semaglutide patients switched to Tirzepatide: ~£9.5M annual savings
- Rapid growth suggests strong clinical preference

**For Pharmaceutical Industry:**
- GLP-1 market consolidating around two dominant players
- Total addressable market expanding (not zero-sum competition)
- Tirzepatide's success demonstrates advantage of later market entry with competitive pricing

**For Healthcare Policy:**
- £264M annual spend on two drugs highlights budget pressure
- Market dynamics favor newer, cheaper alternatives
- Prescribing patterns suggest clinical confidence in both drugs

## Author

**LJ** 



[GitHub Profile](https://github.com/laurajane-projects)

## License

MIT License - see LICENSE file for details

## Acknowledgments

NHS Business Services Authority for public data access. Analysis covers primary care prescriptions in England only (excludes secondary care, prisons, and private prescriptions).
