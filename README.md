# DSCI 554 - Assignment 1: Data Visualization of Global GDP Trends and Population Density

This assignment focuses on creating various data visualizations using Plotly, Google Charts, and basic web technologies (HTML, CSS, and JavaScript). It visualizes trends in global GDP data and population density with interactive graphs and maps.

## Project Structure

The project contains the following files:

- `index.html`: The main webpage that hosts all visualizations, including:
  - Bar charts displaying GDP trends for countries with the highest population density.
  - Line graphs showcasing the top 10 countries with the highest GDP values.
  - A choropleth map visualizing global GDP distribution.
- `gdp_high.csv`: Contains data for the top 10 countries with the highest GDP values over the years.
- `final_comp.csv`: Contains GDP data and population density for various countries.
- `gdp_all.csv`: Data used to create the choropleth map for GDP distribution.
- `pop_graph.html`: An iframe to show the bar chart of the top 10 countries by population density.
- `data_wrangling.ipynb`: A Jupyter Notebook file used for performing data wrangling and preprocessing on the raw data before feeding it into the visualizations.

## Getting Started

### Prerequisites

To run this project, ensure you have the following:

- A web browser (Chrome, Firefox, etc.)
- Internet access (to load external libraries like Plotly and Google Charts)
- Jupyter Notebook (if you want to run the `.ipynb` file for data preprocessing)
- Data folder contains csv directly from https://data.un.org/.

### Running the Project

1. Clone or download the repository to your local machine.
2. Open the `index.html` file in your browser to view the visualizations.
3. To explore the data wrangling process, open the `data_wrangling.ipynb` file using Jupyter Notebook and run the code to view the preprocessing steps.

The data visualizations are interactive and can be explored by hovering over the charts and maps.

### Visualization Descriptions

1. **GDP with Population Density Bar Chart:**
   - Shows the comparisions of top 2 countries having highest GDP among top 10 by population density and their respective GDP values over time.

2. **Top 10 Countries by GDP (Line Chart):**
   - Compares the GDP trends of the top 10 countries with the highest GDP values across multiple years.

3. **Choropleth Map:**
   - Visualizes the global distribution of GDP using color gradients on a world map.

4. **Top 10 Countries by Population Density (Bar Chart):**
   - Displays the top 10 countries with the highest population density in 2021, embedded in an iframe from `pop_graph.html`.

### Data Wrangling with Jupyter Notebook

The raw data for the visualizations was processed using a Jupyter Notebook (`data_wrangling.ipynb`). This file contains code for loading, cleaning, and transforming the data, including handling missing values, normalizing datasets, and formatting data for visualization. The `.csv` files generated from this notebook were then used to feed the visualizations.

### External Libraries Used

- **Plotly.js**: Used for creating interactive line charts and visualizations.
- **Google Charts**: Used for generating bar charts and a choropleth map.
- **D3.js**: Data is loaded and processed using D3 for both Plotly and Google Charts.

### Data Sources

- The data used in this assignment is hypothetical and stored in `.csv` files:
  - `gdp_high.csv`: Contains data for GDP trends of the top 10 countries.
  - `final_comp.csv`: Contains GDP and population density data for various countries.
  - `gdp_all.csv`: Used for the choropleth map representing GDP values globally.

### Author

- **Your Name**

### Notes

- This assignment was enhanced with assistance from ChatGPT. You can find the shared link to ChatGPT for generating some of the graph code here: [ChatGPT Link](https://chatgpt.com/share/2e7c21e0-04d2-4692-a736-382bc8db1de5).

