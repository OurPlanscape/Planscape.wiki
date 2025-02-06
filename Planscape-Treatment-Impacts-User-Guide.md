# Planscape Treatment Impacts User Guide

## Overview
The Impacts tool in Planscape helps planners assess the direct effects of treatments within their project areas. With an intuitive interface, users can create and compare multiple treatment plans to evaluate their impacts and identify the optimal arrangement that supports their resiliency goals.

Planscape's treatment analysis is powered by the Forest Vegetation Simulator (FVS), a growth and yield model developed by the USDA Forest Service. FVS provides regionally specific estimates of forest conditions over time under both treated and untreated scenarios. This tool leverages the USFS TreeMap dataset within the FVS framework to simulate the effects of various fuel treatments on every forested acre in California.

For non-forested areas, the Impacts tool utilizes the LANDFIRE Total Fuel Change Tool, which estimates post-treatment surface fuel characteristics to support comprehensive treatment analysis.
Once a treatment plan is finalized, Impacts generates a 20-year analysis showing direct effects at 5-year time steps (0, 5, 10, 15, and 20 years). More details on the methodology for calculating direct effects for both forested and non-forested areas can be found [here] 

### Collaboration
Users with creator, owner, or collaborator roles for the Planning Area can create, edit and run Treatment Plans.

##Getting Started
To begin Impact planning, either create a new shapefile in Planscape, or upload an existing planning area where treatments can be applied.  Refer to ___ in the User Guide to get started. 

Once you have created your plan, you need to either run a new scenario or upload an existing scenario. To upload an existing scenario, select “Upload Scenario” and upload the shapefile of the project area(s) to be used for the scenario. 

To start applying treatments, go to the scenario and select either Create New Treatment from the scenario card, or from the Treatment Plans tab. Selecting “+New Treatment Plan” prompts you to name the new treatment area. Once named, the treatment plan will be created, displaying the planning area and its associated project areas. This may take a few minutes, depending on the size of the treatment area. If a shapefile was uploaded, the project areas will show in that shapefile.


The Treatment Plans tab will display the treatment tool and any treatments that are in process or completed.

##Treatment Planning Page
The Treatment Planning page shows all of the priority areas and the status of treatments applied to each of the priority areas. This page is updated anytime new treatments are applied to different project areas. Note that for any treatment plan, multiple people on that plan can apply treatments. Treatment plans are created by applying available treatments at the stand level. To start, click on one of the project areas on the map, or on the project area in the list. This will zoom into the selected project area, and treatments can start being applied.

There are three tabs on the treatment planning page: Project Areas, Base Maps and About. “Project Areas” is the main tab, and enables treatment selection, as well as providing the detail about the treatment selection. Base Maps provides the ability to change between Road, Terrain or Satellite as the base map. About provides high level information about the planning area. (TBR w notes)

To get started, select a single hexagon, representing a stand, for treatment. To select multiple stands, click and drag the cursor over the hexagons that you want to choose, then select the treatment type from the available treatments list, including single or sequenced treatments. The treatment types will be color coded so that they can be easily differentiated. To remove a stand from the selection, click on it a second time. Once finished selecting treatments, click on Apply. Incomplete treatment plans will be saved, and can be finished or updated at any time prior to running the Treatment Analysis.

Note that under “Treatment Prescription” there are options for Single or Sequence treatments. Single treatments will generate the impact of one treatment (RX Burn, mastication, etc…) on that stand for a 20  year period. Sequenced treatments provide the choice of an initial treatment (year 0) and a subsequent treatment (year 10). The results will show the impact of these treatments over 20 years.

(insert screens)

Sequenced treatments provide the choice of an initial treatment (year 0) and a subsequent treatment (year 10). The results will show the impact of these treatments over 20 years.

(insert screen)

After treatments have been applied, the treatments column will update with the treatment types and the number of stands and acres targeted for treatment. It may take a few seconds for this to update. The treatments are searchable - use the search box to review different treatment prescriptions across priority areas. If the planning area is large and contains a high volume of treatments across priority areas, search makes it easy to find where a specific treatment has been applied. To go back to the main planning window, select the “Back to Overview” button in the lower right hand corner of the screen.


To view where treatments have been applied on all available project areas, select the “View Treatment Layers” toggle. This will allow you to have an overview of the status of treatment planning. 

(insert screen)

After treatments are applied, and the treatment plan is correct, select “Run Treatment Analysis”. The treatment plan will be run through the impacts model, and will generate the direct effect results, which will be displayed at 5  year time steps for stands within the project areas. Depending on the number of treatments that are planned, impacts may take up to several minutes to generate. Planscape will send an email to notify planners when Impacts generation is complete and the results are available to review.

##Treatment Type Definitions
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-216cea58-7fff-2e92-fc33-5f12a5946416"><div dir="ltr" style="margin-left:0pt;" align="left">
Treatment type | Treatment details | Vegetation types where applied | Land usages where applied
-- | -- | -- | --
Clearcut | Thin all trees | Conifer forest | Utility corridor (50 ft buffer)
Shaded fuel break + pile burn | Thin from below to residual 40% canopy cover, retain all wood on site, pile burn 80% of surface fuels | Conifer forest | Road buffer, WUI interface (slopes 0-49%)
Hand thin + pile burn | Moderate thinning & no biomass removal, pile burn stems & branchwood | Conifer forest | Road buffer, WUI interface, private industrial, and non-conservation wildland including WUI intermix and influence zone (slopes 50-69%). Sensitive areas where WHP is high and very high (slopes 0-69%).
Mechanical thin + rx fire | Thin to overall residual SDI=35% of max for 0-30in DBH; leave branchwood only; simulate early spring prescribed fire following thinning | Conifer forest | Private industrial and non-conservation wildland including WUI intermix and influence zone (slopes 0-49%)
Prescribed fire | Early spring prescribed fire, wind speed 8 mph, temp 70 degrees, dry moisture condition, 70% of stand burned | Conifer forest, conifer woodland, hardwood forest, hardwood woodlands | Wilderness (0-69% slope where WHP is low or moderate), sensitive habitat (0-69% slope where WHP is low or moderate), road buffer, WUI interface, and non-conservation wildland (0-69% slope)
Salvage logging + herbicide application | Salvage all species snags of both hard and soft decay class; mimic herbicide | Conifer forest; large patch (>100 acres) high severity burned in 2020-2022 | 100% of area in  private industrial lands for all scenarios; 20% or 80% on public lands, depending on scenario.
Non-forest treatment | Simulate annual mowing or mastication by replacing surface fuel model with model characterized by low flame length and rate of spread. | Annual grassland | Road buffer

</div></b>

##Treatment Analysis
The Planscape Treatment Impacts provides extensive analytical capabilities for both forested and non-forested areas.  

After selecting “Run Treatment Analysis”, a 20 year analysis of the treatment plans will be generated. Again, note that for forested areas, this analysis is generated using FVS. For non-forested landscapes, the analysis is generated using the LFTFCT. The results will provide extensive data to be reviewed and analyzed. Note that depending on the size of the landscape and number of treatments, it may take up to an hour for results to be available.

The results will be delivered via email after processing is complete. Clicking on the email link, or going to the designated Treatment Plan under the Treatment Plans tab in the scenario, will bring up the results page.

(insert screen)

(UPdate languange) To start, select up to 4 metrics which will show the relative change by project area or stand. To change the metric that is being shown, click on the map icon next to the metric name.  Change over time is shown in 5 year increments for each metric selected for each project area, and for each stand. Scrolling over the project area will show the treatment that was applied to that area.

(insert screen)

To select specific treatment types to be viewed, go to the Treatment Type drop down and choose a treatment. These treatments are the same ones selected during the planning process.  This will then display on the map in all project areas where that treatment was applied. The map displays the percentage change for each treatment type per stand. See the Map Legend at the bottom of the map for display information.

(insert screen)

(update language) For stand-level results, select a stand on the map to show the details. The selected stand will be highlighted, and the details for that stand will be shown in the Stand Results in the bottom left chart. Change the results by selecting different metrics to be viewed from the Metrics Selector at the top, For example in the image below, the metric Canopy Base Height for Project Area 1, Stand 2568648 is displayed, with the change over time shown for that metric. 

(insert screen)

To review the results by treatment type, toggle the “View treatment prescription” to on, select a stand, review the Applied Treatment prescriptions and select a prescription. The treatment legend will be shown to help identify the type of treatment that was applied at a glance. 

(insert screen)
##Metrics for Forested Landscapes:

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-466e9a56-7fff-09d0-8760-063898bc4e7c"><div dir="ltr" style="margin-left:0pt;" align="center">
Metric | Description
-- | --
Crown Bulk Density | the weight of the crown per unit volume
Canopy Base Height | the average height above the ground where the tree crowns begin.
Canopy Cover | the percentage of the ground covered by the vertical projection of the tree crowns.
Large Tree Biomass | the amount of woody material (weight or volume) contained in trees above a certain size threshold. This threshold can vary depending on the forest type and management objectives
Merchantable Biomass | the weight of the stem and branches of a tree that can be used for lumber or pulp.
Non-merchantable Biomass | the weight of the other parts of a tree, such as the leaves, needles, and roots.
Mortality | the number of trees that die in a stand.
Potential Smoke | the amount of smoke that could be produced by a fire in a stand.
Probability of Torching | the likelihood that a tree crown will ignite and burn intensely. Canopy Base Height, Canopy Bulk Density, Fuel Moisture and Fire Intensity all impact the output of the probability of torching.
Quadratic Mean Diameter | the average diameter of the trees in a stand, calculated by taking the square root of the average of the squared diameters of the trees.
Stand Density Index | a measure of the number of trees per acre.
Total Height | the height of the tallest tree in a stand.
Total Flame Severity | a measure of the intensity of a fire in a stand.
Total Carbon | the amount of carbon stored in a stand.

</div></b>

(update for Non-forested after input in UG from dave/noah)



