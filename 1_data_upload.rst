Gridded Data Upload
===================

.. toctree::
   :maxdepth: 3

Upload interface
----------------

The interface for uploading your dataset inside the Emission Benchmarking Tool is made up of two parts: 

* on the left part, the input emission file can be selected from the local disk of the user's PC, the geographic coordinate system (SRS) can be inserted (if not guessed autonomously by the tool), and other input parameters can be selected.


* on the right part, a dataset can be created and one or more layers can be added by selecting a combination of year/pollutant/sector. A single layer can be loaded, or a bulk loading of all the available layers in your input data file can be requested, as respectively described in the following chapters :ref:`load-single` and :ref:`load-bulk`.


.. figure:: graphics/LoadingMain.png

   The upload interface: select input file on the left, select destination year/pollutant/sector on the right


Select your dataset
-------------------

To upload an emission file, click on the "Gridded data upload" button displayed on the previous figure. This opens the dialog-box shown below:

.. figure:: graphics/LoadingSelect.png

   Dialog-box for the selection of the input emission raster file

Clicking the central line (labeled "Click to select a raster file") allows the user to select a NetCDF or GeoTIFF raster file from their local PC. After the loading ends, the OK button on the bottom of the input selection dialog-box is enabled and by clicking on it, the uploaded file is stored into the server storage memory. If the file is correctly georefenced, the tool is able to select the appropriate EPSG code of the correspondant geographic coordinate system (displayed on the "EPSG code" input field). In case of need, the user can manually select a different coordinate system, by clicking on the "Select from list..." button, as explained in the :ref:`load-srs` chapter below


Inspect medatata and select SRS
-------------------------------

Inspect metadata to understand year/pollutant/sector
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. figure:: graphics/LoadingMetadata.png

.. _load-srs:

Manually select a geographic coordinate system
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. figure:: graphics/LoadingSRS.png


.. _load-single:

Load a single layer
-------------------

.. figure:: graphics/LoadingSingle.png

.. figure:: graphics/LoadingPreview.png


.. _load-bulk:

Bulk upload 
-----------

.. figure:: graphics/LoadingBulk.png

.. figure:: graphics/LoadingBulkFilter.png