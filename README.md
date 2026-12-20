# NARO Agricultural Data Platform

## Project Overview

This project was developed as part of the Data Engineering and Cloud Computing examination for the MSc Data Science and Analytics programme at Uganda Christian University (UCU).

It demonstrates an integrated agricultural data platform supporting data collection, processing, storage, analytics and decision-making across five Ugandan districts: Gulu, Masaka, Mbale, Mbarara and Wakiso.

## Key Features

- Multi-source agricultural data ingestion and integration.
- Automated data validation, cleaning and transformation.
- Offline data collection and synchronization.
- Relational database management using SQLite.
- Agricultural analytics and geospatial visualization.
- Interactive Streamlit dashboard and downloadable reports.
- Role-based access control demonstration, backup and recovery.

## Technologies Used

Python, Pandas, NumPy, SQLite, Matplotlib, Plotly, Streamlit and Jupyter Notebook.

## Installation and Execution

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Open and execute `NARO_Agriculture_Data_Platform.ipynb` sequentially to prepare the data and generate the analytical outputs.

Launch the dashboard:

```bash
python -m streamlit run NARO_Agricultural_Platform/app.py
```

## Dataset

The project uses supplied synthetic agricultural datasets covering farmer registrations, farms, crop production, market prices, weather observations and geospatial attributes.

## Deployment

The platform was implemented and tested in a local simulation environment, with AWS proposed for scalable production deployment.

## Author

Kenneth Okello  
MSc Data Science and Analytics  
Uganda Christian University
