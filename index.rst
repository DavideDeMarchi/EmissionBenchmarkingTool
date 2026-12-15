.. Emission Benchmarking Tool documentation master file, created by
   sphinx-quickstart on Wed Jul  1 08:08:59 2026.
   You can adapt this file completely to your liking, but it should at least
   contain the root `toctree` directive.

Emission Benchmarking Tool
==========================

The Emission Benchmarking Tool can accessed by loading this page: `Emission Tool main page <https://jeodpp.jrc.ec.europa.eu/eu/vaas/voila/render/fairmode/fairmode/Emissions/main.ipynb>`_ upon insertion of a valid EU-login account credentials.

As an alternative, it can also be accessed from the home page of the full suite of JRC FAIRMODE tools: `Fairmode Home Portal <https://jeodpp.jrc.ec.europa.eu/eu/vaas/voila/render/fairmode/fairmode/home.ipynb>`_

When the tool opens, the starting page displays the four main functions of the tool:

* :ref:`Gridded Data Upload`
* :ref:`Qualitative Compare`
* :ref:`Quantitative Compare`
* :ref:`Large Inconsistency Detection Tool`

.. note::

       Only the first three functions are available at the moment. The Large Inconsistency Detection Tool page is still in the development phase and will be publicly released during the first half of 2027
       
.. figure:: graphics/FirstPage.png

   Starting page of the Emission Benchmarking Tool

The four rectangles can be clicked to open the corresponding page. When one of the application page is opened, the main toolbar is displayed on the top bar, which enables the user to easily navigate through the pages.

.. figure:: graphics/Toolbar.png
   :width: 260px
   :align: center
   
   Main toolbar for easy switching among the four main functions


.. important::

      The Emission Benchmarking Tool adopts the Gridded Nomenclature For Reporting standard, mapping detailed inventory codes into 12 primary anthropogenic sectors (A–L), plus S for the total emission per pollutant. This is the list of codes and their description:
      
        +-----------------------+--------------------------------------------------------------------------------------------------------+
        | GNFR Code             | Description                                                                                            |
        +=======================+========================================================================================================+
        | A_PublicPower         | Public electricity and heat production                                                                 |
        +-----------------------+--------------------------------------------------------------------------------------------------------+
        | B_Industry            | Combustion and industrial processes in manufacturing, refineries, and construction                     |
        +-----------------------+--------------------------------------------------------------------------------------------------------+
        | C_OtherStationaryComb | Small-scale stationary combustion in commercial, institutional, residential, and agricultural sectors  |
        +-----------------------+--------------------------------------------------------------------------------------------------------+
        | D_Fugitive            | Fugitive emissions from solid fuels, oil, and natural gas extraction, refining, and storage            |
        +-----------------------+--------------------------------------------------------------------------------------------------------+
        | E_Solvents            | Domestic and industrial solvent and product use                                                        |
        +-----------------------+--------------------------------------------------------------------------------------------------------+
        | F_RoadTransport       | Road transport exhaust, fuel evaporation, and tire, brake, and road abrasion                           |
        +-----------------------+--------------------------------------------------------------------------------------------------------+
        | G_Shipping            | National maritime navigation, inland waterways, and national fishing                                   |
        +-----------------------+--------------------------------------------------------------------------------------------------------+
        | H_Aviation            | Domestic and international civil aviation landing and take-off (LTO) cycles                            |
        +-----------------------+--------------------------------------------------------------------------------------------------------+
        | I_Offroad             | Off-road mobile machinery, railways, pipeline transport, and military mobile sources                   |
        +-----------------------+--------------------------------------------------------------------------------------------------------+
        | J_Waste               | Solid waste disposal, biological treatment, waste incineration, open burning, and wastewater handling  |
        +-----------------------+--------------------------------------------------------------------------------------------------------+
        | K_AgriLivestock       | Agricultural emissions from livestock, manure management, and sewage sludge/manure applied to soils    |
        +-----------------------+--------------------------------------------------------------------------------------------------------+
        | L_AgriOther           | Other agricultural activities including inorganic fertilizers, crop residues, field burning, and       |
        |                       | pesticides                                                                                             |
        +-----------------------+--------------------------------------------------------------------------------------------------------+
        | S_Sum                 | Sum of all sectors                                                                                     |
        +-----------------------+--------------------------------------------------------------------------------------------------------+


.. toctree::
   :maxdepth: 3
   :caption: Contents:
   
   self
   
   1_data_upload
   2_qualitative
   3_quantitative
   4_inconsistency
