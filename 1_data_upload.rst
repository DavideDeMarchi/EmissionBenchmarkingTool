Gridded Data Upload
===================

.. toctree::
   :maxdepth: 3

Upload interface
----------------

The interface for uploading your dataset inside the Emission Benchmarking Tool is made up of two parts, separated by a vertical line: 

* on the left part, the input emission file can be selected from the local disk of the user's PC, the geographic coordinate system (SRS) can be inserted (if not guessed autonomously by the tool), and other input parameters can be selected.


* on the right part, a dataset can be created and one or more layers can be added by selecting a combination of year/pollutant/sector. A single layer can be loaded, or a bulk loading of all the available layers in your input data file can be requested, as respectively described in the following chapters :ref:`load-single` and :ref:`load-bulk`.


.. figure:: graphics/LoadingMain.png

   The upload interface: select input file on the left, select destination year/pollutant/sector on the right


Upload toolbar buttons
----------------------

On the right side of the upload interface, a toolbar of buttons is available for the loading functions. Here a description of the buttons:

.. figure:: graphics/LoadingToolbar.png

   The buttons of the upload toolbar

The following table summarizes the function of each button:

.. rubric::  Upload Toolbar Buttons and Functions

.. list-table::
   :widths: 15 35 50
   :header-rows: 1

   * - Button
     - Description
     - Function
   * - |icon_1|
     - Add layer (or Add bulk layers) to the current dataset/year
     - Load a single layer to the user selected dataset or proceed with loading all the filtered bulk layers
   * - |icon_2|
     - Remove current layer from dataset/year
     - Remove the currently selected layer from the user dataset upon user confirmation
   * - |icon_3|
     - Preview currently selected layer on a map
     - Opens the preview dialog-box to view the currently selected layer on a map (for instance to verify its alignment with the background map). See :ref:`load-preview`
   * - |icon_4|
     - Completely remove the current dataset
     - Remove all the layers of the currently selected dataset, upon user confirmation
   * - |icon_5|
     - Bulk add multiple layers
     - Analyze the input raster file to find which layers can be automatically imported from it. See :ref:`load-bulk`
   * - |icon_6|
     - Filter bulk layers
     - Filter the possible bulk layers to be imported, before proceeding with the import operation. See :ref:`load-bulk-filter`

.. Image definitions
.. |icon_1| image:: graphics/LoadingButton1.png
   :width: 32px
   :alt: Add layer (or Add bulk layers) to the current dataset/year

.. |icon_2| image:: graphics/LoadingButton2.png
   :width: 32px
   :alt: Remove current layer from dataset/year

.. |icon_3| image:: graphics/LoadingButton3.png
   :width: 32px
   :alt: Preview currently selected layer on a map

.. |icon_4| image:: graphics/LoadingButton4.png
   :width: 32px
   :alt: Completely remove the current dataset

.. |icon_5| image:: graphics/LoadingButton5.png
   :width: 32px
   :alt: Bulk add multiple layers

.. |icon_6| image:: graphics/LoadingButton6.png
   :width: 32px
   :alt: Filter bulk layers



Select your dataset
-------------------

To upload an emission file, click on the "Gridded data upload" button displayed on the previous figure. This opens the dialog-box shown below:

.. figure:: graphics/LoadingSelect.png

   Dialog-box for the selection of the input emission raster file

Clicking the central line (labeled "Click to select a raster file") allows the user to select a NetCDF or GeoTIFF raster file from their local PC. 

After the loading ends, the OK button on the bottom of the input selection dialog-box is enabled and by clicking on it, the uploaded file is stored into the server storage memory. If the file is correctly georefenced, the tool is able to select the appropriate EPSG code of the correspondant geographic coordinate system (displayed on the "EPSG code" input field). In case of need, the user can manually select a different coordinate system, by clicking on the "Select from list..." button, as explained in the :ref:`load-srs` chapter below.

As an alternative, the Emission Benchmarking Tool comes with a sample dataset that can be loaded in the user space by simply clicking on the "Load sample input file" button. This can be useful to test the Tool's functions even if a custom dataset is not available, or to better analyze the input format accepted by the Tool. The sample input file is a NetCDF file from the CAMS-REG-ANT (Copernicus Atmosphere Monitoring Service Regional Anthropogenic) emission inventory, containing 0.1° x 0.1° PM10 emissions data.


Inspect medatata and select SRS
-------------------------------

Before proceeding with the data upload, it is important to inspect the metadata of the selected input raster file to confirm the specific year, pollutant, and sector the data represent. At the same time, selecting the appropriate geographic coordinate system is crucial to load the input data correctly. These steps are described in greater detail in the following two subchapters.

Inspect metadata to assess year/pollutant/sector
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

After an input file is loaded, the "File metadata" dropdown button enables the user to view the metadata information that are stored inside the file itself. In general these information contain the names of the subdatasets present in the input file (for instance in case of NetCDF data format), or other important information that must be known before proceeding with the data upload. When a subdataset is selected, the "Subdataset metadata" dropdown becomes visible exactly to the right of the "File metadata" dropdown. This second button can be clicked to read the specific metadata information for the selected subdataset.

 .. note::

       In case of an input file in NetCDF format, many subdatasets can be present. For instance, inside the files from the CAMS emission inventories, each sector is stored in a specific subdataset (named *A_PublicPower*, *B_Industry*, etc...). For input files in GeoTIFF format, no subdataset is available.


Metadata can contain information regarding the pollutant, the year, the specific sector and must be consulted before proceeding with the finalization of the upload procedure, in order to be sure to load the correct layer of information for the combination of year/pollutant/sector selected in the right part of the upload interface.

.. figure:: graphics/LoadingMetadata.png

   Display of file metadata
   

.. _load-srs:

Manually select a geographic coordinate system
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

When a custom raster input file is loaded, the Tool tries to read the geographic coordinate system (SRS) that the raster uses to correctly georeference its data. The guessed SRS is displayed in the "EPSG code" field in the form of an integer number (for example *4326* means the standard code for the World Geodetic System 1984 geographic coordinate system, which locates points on Earth using latitude and longitude in degrees). In case the user knows that this information is not correct, by clicking on the "Select from list..." button, a dialog-box is opened that displays a list of the most common european coordinate system, as shown in the following figure:

.. figure:: graphics/LoadingSRS.png

   Dialog-box to manually select a geographic coordinate system for the input raster file

Geographic coordinate system can be searched inside this dialog-box, by inserting their EPSG code or a partial description into the "Search" field, to filter the listed SRS and ease the selection.


.. _load-single:

Load a single layer
-------------------

.. important::

      In the Emission Benchmarking Tool these terms are used to qualify the uploaded data components:
      
      * **layer**: a single bidimensional matrix containing emissions mass in Tons per year for a specific combination of year/pollutant/sector
      * **dataset**: a set of layers 
      * **custom dataset**: a set of layers loaded by a user from one or more input raster files (each user can create one or more datasets)
      * **standard dataset**: a dataset preloaded inside the Emission Benchmarking Tool (currently EMEP, EDGAR and CAMS for multiple year and almost all pollutants/sectors combinations available)
      
      The comparison functions, both qualitative and quantitative, compare two layers, where one layer can belong or to a **custom dataset** or to a **standard dataset**. So it is possible to compare two custom layers, or two standard layers or one custom layer with a standard one.


Before proceeding with the data loading, it is important that the correct units of measures are selected from the left part of the data loading interface:

.. figure:: graphics/LoadingUnits.png

   Selection of the units of measure for an input raster file

The importing function creates layers storing emission masses in Tons per year, so the selected unit of measure for the input raster files defines the conversion to be applied (for instance, if the input files stores kg/year, when importing a layer, the pixel values are divided by 1 million to convert them to Tons/year).


To activate the "Add layer" button |icon_1| (the button displaying the 'Plus' sign just on the right of the "User dataset" dropdown selection), the user must:

* Select a subdataset from the "Subdatasets" dropdown list (in case of an input raster file in NetCDF format)
* Select one of the bands from the "Bands" dropdown list
* Select the correct units of measure for the input raster file data
* Select a valid EPSG code for the geographic coordinate system of the input raster file
* Insert or select a name for its custom dataset (for instance "dataset1" in the figure that follows)
* Select the destination year on the horizontal list of years (just below the "User dataset" dropdown selection)
* Select a combination of pollutant and sector from the bidimensional matrix of sector letters (PM10/F in the figure that follows)

When all these conditions are met, the import buttons is activated. By clicking the 'Plus' sign button  |icon_1|, the layer is created and the corresponding year/pollutant/sector background will be coloured in pale green.

.. figure:: graphics/LoadingSingle.png

   Loading of a single layer: all conditions are met for the 'Plus' button to be activated, as highlighted by the red ellipses


.. _load-bulk:

Bulk upload 
-----------

Loading layers one-by-one can be a boring and error-prone activity. For this reason a "Bulk Upload" function has been added to the Emission Benchmarking Tool: it allows the user to upload multiple layers from an single input raster file. The limitation is that the input raster file should be written in NetCDF format and with a structure that is "similar" to the structure of a CAMS dataset. In particular the conditions to be met to allow for bulk upload are:

* The input raster file currently loaded must be in **NetCDF format**.
* The subdataset of the input raster format must represent the **sector and the first letter in the name of the subdataset** must be one of the 13 letters (A-L or S). For example "A_PublicPower".
* Each subdataset must contain a variable named **long_name** containing exactly the string "Emission of " followed by the name of the pollutant ("co", "nh3", "nmvoc", "nox", "pm2_5", "pm10" or "sox")
* The units of measure must be written inside a variable named **units** in each of the subdatasets (possible values are "Ton", "Kton", "Tg" or "kg" respectively for Tonnes, KiloTonnes, Teragrams and Kilograms. All possible uppercase/lowercase variants are tolerated)
* The reference date for the calculation of the year to which the emission dataset refers must be written in the **time#units** standard variable as a string in the form "days since " followed by the starting date (for example "days since 1850-01-01 00:00")
* The variable **NETCDF_DIM_time** must contain an integer representing the number of days from the reference date of the first day of the year to which the dataset refers

When the "Bulk add multiple layers" button |icon_5| is clicked, the Tool analyzes the current input raster file and, for each of its subdatasets and for each of the respective bands, it verifies if all the above mentioned conditions are met. When the analysis si terminated, the "Bulk add multiple layers" button |icon_5| is displayed in orange colour, and the number of bands that satisfy the conditions are then listed in a small legend at the right of the button itself, using a two color legend: **orange** for the number of layers that can be safely imported (they will fall into combinations of year/pollutant/sector that are not already occupied for the currently selected user dataset) and in **red** for the number of layers that, if imported, will overlap combinations of year/pollutant/sector that are already present in the currently selected use dataset). An example of the result of this analysis is shown in the following figure:
    
.. figure:: graphics/LoadingBulk.png

   Bulk loading of many layers from the current input raster file: the layers ready to be imported are displayed in red or yellow in the year/pollutant/sector matrix


After the analysis fase, the user can click on the "Filter bulk layers" button |icon_6| to exclude some of the layers from the import (for instance those that overlap with layers already loaded). This button opens a dialog-box displaying all the importable layers in a multi-level tree structure where each of the item can be selected/deselected, as shown in the following fugure:

.. _load-bulk-filter:

.. figure:: graphics/LoadingBulkFilter.png
   :width: 400px

   Filter the bulk layers to upload
   

When the layers to import have been defined (and possibly filtered), the user can click the "Add bulk layers" button |icon_1| (the one near the "User dataset" dropdown list) to proceed with the import.

If the user decides to not proceed with the import, by simply clicking the orange "Bulk add multiple layers" button |icon_5| will deactivate the bulk upload procedure and remove the visualization of the layers in orange and red in the legend and in the year/pollutant/sector matrix.

   
.. _load-preview:

Imported layers preview
-----------------------

When a layer is imported, by selecting it, the preview button becomes active |icon_3| (the 'Eye' icon). By clicking this button, the selected layer is displayed in an overlapped dialog-box, as shown in the figure that follows. In the preview dialog-box the slider on the left-bottom side of the map enables the change of the opacity, to allow for an accurate evaluation of the overlapping of the imported layer with the background basemap.

.. figure:: graphics/LoadingPreview.png

   Geographic preview of a loaded emission layer
