Qualitative Compare
===================

.. .. toctree::
..    :maxdepth: 3

The Qualitative Compare page allows for the visual side-by-side comparison of
any pair of emission layers on top of an interactive map. Users can compare
standard emission inventory layers against one another or against custom-loaded
emission layers. When opening the page, a map is displayed with two dropdown
selection widgets along the top bar to choose which emission layer to display
on the left and which on the right:

.. figure:: graphics/QualitativeSelect.png

   Qualitative Compare page displaying the map and two layer selection dropdown
   widgets on the top bar.


Select dataset, year, pollutant, and sector
-------------------------------------------

The first selection must be made from the ``Available Dataset:`` dropdown list,
which contains the standard datasets (EDGAR, EMEP, and CAMS), followed by all
custom datasets the user has created:

.. figure:: graphics/QualitativeAvailable.png

   Selection of a standard (EDGAR, EMEP, or CAMS) or custom dataset (for
   instance, a custom dataset named ``test``).

After selecting one of the available datasets, the list of available years—and
for each year, the available combinations of pollutants and sectors—is displayed
with a green background, as shown in the following figure:

.. figure:: graphics/QualitativeSelection.png

   When selecting the ``CAMS 8.1`` standard dataset, the available years are
   shown in green, with the currently selected year highlighted by a black
   border.

The selected year is displayed with a black border (``2022`` in the previous
figure), and the available pollutant and sector combinations update whenever a
different year is selected in the horizontal years list (use the left and right
arrows to scroll beyond the visible years). After choosing a year, select the
pollutant along the rows and the sector along the columns of the
two-dimensional matrix by clicking one of the green chips (for instance,
``NOx/F`` in the previous figure). The dropdown list then updates with the full
path of the selected layer—consisting of the dataset, year, pollutant, and
sector names separated by slashes (in this figure, ``CAMS 8.1/2022/NOx/F``).


Visual comparison on the map
----------------------------

Once both the left and right layers are selected, the two datasets are
displayed on the map: a vertical slider appears in the center that you can drag
to the left or right. The mouse wheel can be used in this phase to zoom in and
out interactively on specific locations.

.. figure:: graphics/QualitativeCompare.png

   Two layers compared by moving the vertical slider.

Each time the slider is moved, a blue marker is positioned at the vertical
center of the slider, and the corresponding emission density (in tons per
square kilometer) of the two layers is displayed on the top bar, along with the
North and East coordinates of the current marker position. Users can also move
the marker directly by clicking anywhere on the map to query emission density
at that location.

.. figure:: graphics/QualitativeQueryPixel.png

   Clicking any location moves the blue marker and displays the emission
   density of both layers on the top bar.


Other comparison functions
--------------------------

On the left side of the top bar, a small toolbar is displayed with three
buttons:

.. figure:: graphics/QualitativeToolbar.png

   Toolbar icons to switch between layer comparison and single-layer display
   of the left or right layer.

By default, the third button is active (``Compare left and right grid``), which
enables comparison of the two selected layers with the movable vertical slider
over the map. Clicking the first or second icon activates single-layer
visualization for the left or right layer, respectively, allowing you to
inspect one layer at a time.

In the lower-left corner of the map, a legend panel displays a graduated color
scale representing emission density values. The upper and lower bounds of the
legend are automatically calculated from the mean and standard deviation of the
emission density values across the two selected layers.

.. figure:: graphics/QualitativeLegend.png

   Lower-left panel: legend and opacity widgets.

The opacity slider applies uniform transparency to all pixels of both displayed
layers so the background map remains visible. At the bottom of the panel, an
on/off transparency switch lets you make all pixels with zero emission density
completely transparent.