DATASET INFORMATION

Primary dataset: Accidents0515.csv
Supporting datasets: Casualties0515.csv, Vehicles0515.csv
Lookup tables: contextCSVs/

The primary collision file covers 2005–2015 and contains approximately 1.78 million collision records.

Severity codes in contextCSVs/Accident_Severity.csv:
1 = Fatal
2 = Serious
3 = Slight

Keep these original files unchanged. The notebooks read the collision CSV and create analysis copies in memory. The casualty and vehicle CSVs are included for future supporting analysis; this core case study does not need to join them.
