# Intro

Each scenario run generates many output files. This page highlights some
of the most important output files that are likely to be reviewed after each
run.

# Loaded Network

outputs/networks/scenario_links.dbd

This roadway layer contains all the detailed assignment results in addition to 
summary fields (e.g. daily flows). This is the layer used
to create all maps and any summary tables related to flows by facility type.

Some key fields include:

- AB_Flow_Daily / BA_Flow_Daily
- Total_Flow_Daily
- VMT/VHT/Delay fields by TOD (e.g. AB_VMT_AM, AB_Delay_PM)
- AB_VOC_AM (for each period)

Keep in mind that most fields have pop-up explanation. Hover your cursor over the
field names to get more information.

# SE Data

outputs/sedata/scenario_se.bin

The output SE data contains numerous informative fields. Remember that you can
filter which fields are visible using Dataview -> Fields -> Show/Hide... From
that menu, you can start typing the name of a field to find it quickly.

In this file, you can see most of the output zonal-level data. For example:

- AreaType
- Productions/Attractions for various models

Again, most fields will have field descriptions you can view by hovering over the field name with your mouse.

# Reports

outputs/_reports/

This directory contains many useful maps and tables:

- Maps (VOC, speed, count difference)
- Link summaries (congested VMT, VHT, delay and demand)