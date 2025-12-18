# GLP-1 Prescribing Analysis

Exploratory analysis of prescribing of medicines used for the treatment of diabetes in primary care settings in England, with particular focus on Semaglutide and Tirzepatide.

## About
This project explores whether Tirzepatide is following a similar growth trajectory to Semaglutide by comparing their early adoption patterns in the NHS.

## Key Findings

- **Early adoption comparison**: When comparing each drug's first two years post-launch, Tirzepatide's Year 2 prescription volume was approximately 8x higher than Semaglutide's Year 2, suggesting accelerated market adoption
- Tirzepatide (launched late 2023) achieved 1.1 million items in its first full year (2024/25), compared to Semaglutide reaching 137k items in its second year (2019/20)

- Both drugs show similar patterns of low initial uptake in Year 1 followed by rapid growth in Year 2, but Tirzepatide's trajectory is significantly steeper

## Data Source

NHS Business Services Authority - Prescribing for Diabetes – England – 2015/16 to 2024/25

## Technologies Used

- Python 3.12
- pandas
- matplotlib
- Jupyter Notebook

## Project Structure
```
glp1-analysis/
├── data/
│   └── raw/          # NHS data files (not included in repo)
├── exploration.ipynb  # Main analysis notebook
├── requirements.txt
└── README.md
```

## How to Run

1. Clone this repository
2. Install dependencies: `pip install -r requirements.txt`
3. Download NHS Prescribing for Diabetes data and place in `data/raw/`
4. Open and run `exploration.ipynb`