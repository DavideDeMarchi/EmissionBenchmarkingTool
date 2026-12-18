Qualitative Compare
===================

.. toctree::
   :maxdepth: 3

Qualitative compare page allows for the visual side-by-side comparison of any couple of emissions layers on top of an interactive map. User can compare standard emissions inventory layers among them or against custom loaded emissions layers. Opening the page, a map is displayed, having on the top side two dropdown selection widgets for the choice of which emission layer to display on the left and which on the right:

.. figure:: graphics/QualitativeSelect.png

   Qualitative Compare page displaying the map and two layer selection dropdown widgets on the top bar


Select dataset, year, pollutant and sector
------------------------------------------

The first selection must be done on the "Available Dataset:" dropdown list, which contains both standard datasets (EDGAR, EMEP and CAMS), followed by all the custom dataset the user has created:

.. figure:: graphics/QualitativeAvailable.png

   Selection of a standard (EDGAR, EMEP or CAMS) or a custom dataset (for instance, a custom dataset named "test")
   
After the selection of one of the available datasets, the list of available years and, for each of the years, the available combinations of pollutants and sectors is displayed using a green background, as shown in the following figure:

.. figure:: graphics/QualitativeSelection.png

   By selecting CAMS8.1 standard dataset, the available years are shown in green
   
The selected year is displayed with a black border and the combinations of pollutants and sectors is updated at each selection on the horizontal years list (use the left and right arrows to move beyond the visible years). After the year, the user can select the pollutant on the rows and the sector on the columns of the bidimensional matrix, by simply clicking on one of the green chips (for instance NOx/F in the previous figure). The dropdown list is then updated with the full "path" of the selected layer, made up by the dataset, year, pollutant and sector names separated by a slash (in this figure "CAMS 8.1/2022/NOx/F").

