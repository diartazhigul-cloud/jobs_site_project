Website for the project 'Which professions can be replaced by automation'. A project on probability theory. Data: Frey & Osborne (2017) and BLS, file in the data folder.

How to run

What's where

app.py — entry point, menu with three pages
pages/intro.py — 'Introduction' page
pages/analysis.py — 'Main' page, here are all the calculations and charts
pages/conclusion.py — 'Conclusion' page
texts.py — all website texts, English and Russian side by side
i18n.py — language switch
calc.py — formulas and statistics (without streamlit)
charts.py — charts
data/ — original xlsx file
.streamlit/config.toml — website colors and font

All numbers on the site are calculated from the xlsx when the page is opened, none are manually in the text.
