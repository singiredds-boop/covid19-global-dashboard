# COVID-19 Global Dashboard

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Category](https://img.shields.io/badge/Category-Data-Analysis-green)
![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-orange)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

## Overview
Interactive choropleth maps and animated time-series tracking global COVID-19 cases, deaths, and vaccination rates.

## Tech Stack
pandas,plotly,dash,requests

## Project Structure
```
covid19-global-dashboard/
├── data/               # Raw & processed datasets
├── notebooks/          # Jupyter exploration notebooks
│   └── exploration.ipynb
├── src/                # Source code
│   ├── __init__.py
│   ├── data_loader.py
│   ├── model.py
│   └── evaluate.py
├── tests/              # Unit tests
├── requirements.txt
├── main.py
└── README.md
```

## Quick Start
```bash
git clone https://github.com/singiredds-boop/covid19-global-dashboard.git
cd covid19-global-dashboard
pip install -r requirements.txt
python main.py
```

## Results
> Run `python main.py` to see model metrics and outputs.

## Contributing
Pull requests are welcome! Please open an issue first to discuss what you'd like to change.

## License
MIT
