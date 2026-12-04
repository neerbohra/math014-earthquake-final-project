# Where, How Deep, and When? What 30 Days of Earthquakes Reveal

Neer Bohra - MATH 014 Introduction to Data Science, Fall 2026, Howard University

My final project on the USGS "All Earthquakes, Past 30 Days" data (downloaded December 1, 2026). I looked at where earthquakes happen the most, whether deeper earthquakes are stronger, and whether the time of day matters, and I checked every result again with only M4.5+ earthquakes because small earthquakes are only recorded where there are lots of sensors.

## Files

- `Neer_Bohra_final_project_report.pdf` - final report
- `Neer_Bohra_final_project.ipynb` - Jupyter notebook with all my code
- `Neer_Bohra_final_project.html` - the notebook with all outputs and the interactive charts (download it and open it in a browser)
- `Neer_Bohra_final_project.csv` - cleaned dataset (9,362 earthquakes, 21 variables)
- `all_month.csv` - original USGS data (9,668 events); it must be in the same folder as the notebook for the notebook to run
- `Neer_Bohra_presentation_slides.pptx` - presentation slides

## How to run

Put `Neer_Bohra_final_project.ipynb` and `all_month.csv` in the same folder and run all cells in Jupyter. It uses pandas, NumPy, Matplotlib, Seaborn and Plotly.

Data source: U.S. Geological Survey, Earthquake Hazards Program, "All Earthquakes, Past 30 Days" (https://earthquake.usgs.gov/earthquakes/feed/v1.0/csv.php).
