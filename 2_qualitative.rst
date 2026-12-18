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
   
The selected year is displayed with a black border (2022 in the previous figure) and the combinations of pollutants and sectors is updated at each selection on the horizontal years list (use the left and right arrows to move beyond the visible years). After the year, the user can select the pollutant on the rows and the sector on the columns of the bidimensional matrix, by simply clicking on one of the green chips (for instance NOx/F in the previous figure). The dropdown list is then updated with the full "path" of the selected layer, made up by the dataset, year, pollutant and sector names separated by a slash (in this figure "CAMS 8.1/2022/NOx/F").


Visual comparison on the map
----------------------------

Once the selection of the left and right layer is done, the two dataset are displayed on the map: a vertical slider appears in the middle of the map and the user can drag it to the left or the right. The mouse wheel can be used in this phase to interactively change the zoom level and concentrate on specific locations. 

.. figure:: graphics/QualitativeCompare.png

   Two layers compared by moving the vertical slider

Each time the slider is moved, a blue marker is positioned on the vertical center of the slider and the correspondant emission density (in tons per squared kilometer) of the two layers is displayed on the top bar, together with the North and East coordinate of the current marker position. The user can autonomously move the marker by simply clicking on any area of the map to query emission density at any location.

.. figure:: graphics/QualitativeQueryPixel.png

   By clicking on any location, the blue marker is moved and the emission density of the two layers is displayed on the top bar
   
   
Other comparison functions
--------------------------

On the left side of the top bar a small toolbar is displayed, made up of three buttons:

.. figure:: graphics/QualitativeToolbar.png

   Toolbar icons to switch from layers comparison to single layer display of left or right layer
   
By default the third button is activated ("Compare left and right grid"), which sets up the comparison of the two selected layers and the presence, on top of the map, of the movable vertical slider. By clicking on the first or the second icon of the toolbar, the single layer visualization is activated, respectively on the left or right layer, allowing for the inspection of only one of the two layers.

At the lower-left side of the map, a panel displaying the legend is present. It contains a graduated legend of the colors used to represent emission density values. The top and bottom value of the legend are automatically calculated from the mean and standard deviation of the emission density values of the two selected layers.

.. figure:: graphics/QualitativeLegend.png

   Lower-left panel: legend and opacity widgets
   
The opacity slider can be used to apply a general transparency to all the pixels of the two displayed layers, so that the background map can be visible. On the bottom of the panel an on/off transparency switch enables the user to make completely transparent all the pixels that have zero emission density.

