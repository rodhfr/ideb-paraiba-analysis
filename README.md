# Geospatial Data Analysis of IDEB in Paraiba, Brazil

> Analyzing geographic disparities in the Basic Education Development Index (IDEB) across Paraiba state municipalities, with focus on the impact of the COVID-19 pandemic.

![IDEB Score Evolution by Municipality](ideb_animation.gif)
*Evolution of average IDEB scores across Paraiba municipalities (2005-2023)*

## Overview

This project examines the IDEB (Indice de Desenvolvimento da Educacao Basica) for the state of Paraiba, applying statistical analysis and geoprocessing techniques to uncover geographic patterns in educational performance.

**Key findings:**
- Clear geographic disparity exists between coastal and inland regions
- Contrary to economic expectations, the Sertao and Agreste regions achieved higher IDEB scores than the coast and the metropolitan area of Joao Pessoa
- The COVID-19 pandemic disrupted IDEB assessments and exacerbated disparities statewide

## Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Python** | Statistical analysis and geoprocessing |
| **Power BI** | Interactive dashboard for data visualization |
| **Geopandas / Folium** | Geospatial data manipulation and mapping |

## Project Structure

```
.
├── README.md
├── Dashboard_Grupo_1_Fabio_Rodolfo.pbix   # Interactive Power BI dashboard
├── Grupo_01_-_relatrio_final.pdf           # Full research report (PT-BR)
├── Grupo_1-Verso_1-Projeto_de_Pesquisa_-_CORRIGIDO_.docx  # Research proposal
└── ideb_animation.gif                      # Animated choropleth map
```

## Data

- **Source:** IDEB public data (INEP/MEC), 2005-2023
- **Scope:** All 223 municipalities of Paraiba
- **Granularity:** Municipal level, biennial assessments

## Dashboard

The Power BI dashboard (`Dashboard_Grupo_1_Fabio_Rodolfo.pbix`) provides interactive exploration of IDEB data with geographic filters, time series analysis, and comparative views across regions.

## Authors

- **Rodolfo Franca de Souza**
- **Fabio Filipe Martins Figueiredo**

Research conducted at **Universidade Federal da Paraiba (UFPB)** - Centro de Informatica, under the supervision of Prof. Elizabet Maria Spohr de Medeiros.

## License

This project is for academic and portfolio purposes. The IDEB data is publicly available through [INEP](https://www.gov.br/inep/).
