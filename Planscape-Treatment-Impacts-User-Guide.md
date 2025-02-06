# Planscape Treatment Impacts User Guide

## Overview
The Impacts tool in Planscape helps planners assess the direct effects of treatments within their project areas. With an intuitive interface, users can create and compare multiple treatment plans to evaluate their impacts and identify the optimal arrangement that supports their resiliency goals.

Planscape's treatment analysis is powered by the Forest Vegetation Simulator (FVS), a growth and yield model developed by the USDA Forest Service. FVS provides regionally specific estimates of forest conditions over time under both treated and untreated scenarios. This tool leverages the USFS TreeMap dataset within the FVS framework to simulate the effects of various fuel treatments on every forested acre in California.

For non-forested areas, the Impacts tool utilizes the LANDFIRE Total Fuel Change Tool, which estimates post-treatment surface fuel characteristics to support comprehensive treatment analysis.
Once a treatment plan is finalized, Impacts generates a 20-year analysis showing direct effects at 5-year time steps (0, 5, 10, 15, and 20 years). More details on the methodology for calculating direct effects for both forested and non-forested areas can be found [here] 

### Collaboration
Users with creator, owner, or collaborator roles for the Planning Area can create, edit and run Treatment Plans.

## Getting Started
To begin using Impacts, you must first define a Planning Area—either by drawing one or by uploading a shapefile, in Explore.  For detailed instructions on creating a Planning Area, refer to the Planscape User Guide section on [Creating New Plans](https://www.planscape.org/documentation/user-guide/#new-plans). Once your Planning Area is created, you can either **run a new scenario** or **upload existing project areas**.
* To upload an existing project area, select “Upload Scenario” and provide the shapefile containing the project area(s) you wish to use.

**Creating a new Treatment Plan**
To create a new treatment plan, select **“+ New Treatment Plan”** from either:
* The **Scenario Card**, or
* The **Treatment Plans** tab within a scenario.

When you create a new treatment plan, you will be prompted to **Name Your Treatment Plan**. Processing may take a few minutes, depending on the size of the area.

The **Treatment Plans** tab will show the treatment tool along with any treatment plans that are in progress or completed.



![mugu treatment plans](https://github.com/user-attachments/assets/2a159b37-f9b6-486d-9329-178c23679c49)

## Treatment Planning Page

Once a treatment plan is created and named, the **Treatment Plan Overview** page will display the **Planning Area** and its associated **Project Areas**. This page provides an overview of all project areas and the status of treatments applied to each. It updates automatically whenever new treatments are added.

The page includes three main tabs:
1. **Project Areas** (Primary Tab) – Allows users to select and apply treatments while displaying details about each treatment.
2. **Base Maps** – Enables users to switch between **Road, Terrain, or Satellite** base maps for better visualization.
3. **Notes** – Provides a space for collaborators to communicate, share updates, and coordinate on treatment planning.

Treatments are **searchable** – use the **search box** to review specific treatment prescriptions across project areas. This is especially useful for large planning areas with numerous treatments applied.

The **Treatment Summary** provides a breakdown of the total acreage for each treatment applied across all project areas.

![mugu treatment project area overview](https://github.com/user-attachments/assets/fd11d0a9-cf77-47fc-bda0-cab453dce04e)

## Applying Treatments

Treatment plans are created by applying available treatments at the stand level. To begin:

1. **Select a Project Area** – Click on a project area on the map or from the project area list. This will zoom into the selected area, allowing you to start applying treatments.
2. **Choose Stands for Treatment** – 
   * Click on a **single hexagon** (representing a stand) to apply treatment.
   * To select multiple stands, **click and drag** over the hexagons you want to include.
   * To remove a stand from selection, click it again.
3. **Apply a Treatment Type** –
* Choose a treatment from the **available treatments list**, which includes both **single activity** and **sequenced activity** options.
    * **Single Treatment** – Applies one treatment (e.g., RX Burn, Mastication) to the selected stands.
    *  **Sequenced Treatment** – Allows for a two-step approach:
      * **Initial treatment** (Year 0)
      * **Reentry treatment** (Year 10)
* Treatments are **color-coded** for easy differentiation.
* Once selections are made, click **“Apply”** to assign treatments.

**Saving and Editing Treatments:**
* Incomplete treatment plans are **automatically saved** and can be modified or completed before running the **Treatment Analysis**.

![mugu select treatments](https://github.com/user-attachments/assets/477a1704-31b8-4f9f-9b10-f72c346acfd6)

**Tracking and Searching Treatments**

Once treatments have been applied, the **Treatments** tab will update to show:
* **Treatment types assigned**
    * **Percentage of the project area** with each treatment
    * **Total acres targeted for treatment**
    * *Updates may take a few seconds to process.

**Navigating Back to the Main Planning Window**
* To return to the main planning window, click **“Back to Overview”** in the lower right-hand corner of the screen.


## Treatment Type Definitions

Treatment types were developed in cooperation with land managers to represent the most relevant treatments that are likely to be applied in forested and non-forested systems with the goal of reducing fuel loading and wildfire likelihood and severity. 

Planscape Treatment KCPs used in FVS can be found [here](https://github.com/OurPlanscape/Planscape/wiki/Planscape-KCP's).

Thinning treatments, with the exception of mastication, are followed either by biomass removal or pile burning in the same year or prescribed fire simulated in the subsequent year of treatment.

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-00115e03-7fff-e7a2-827c-b8bba766a1a7"><div dir="ltr" style="margin-left:0pt;" align="left">
Treatment type | Treatment details
-- | --
Moderate thinning and biomass removal | <td><p>test</p></td>For trees 0”-4” DBH, thin to a 5 TPA target. * For trees 4”-10” DBH, thin to a 2 TPA target. * For trees 10”-14” DBH, thin to a 10 sqft ac-1 BA target. * Remove stem biomass and pile burn branch wood.
Heavy thinning and biomass removal | For trees 0”-2” DBH, thin to a 5 TPA target.For trees 2”-10” DBH, thin to a 1 TPA target.For trees 4”-16” DBH, thin to a 2 sqft ac-1 BA target.Remove stem biomass and pile burn branch wood.
Moderate thinning and pile burn | For trees 0”-4” DBH, thin to a 5 TPA target.For trees 4”-10” DBH, thin to a 2 TPA target.For trees 10”-14” DBH, thin to a 10 sqft ac-1 BA target.Pile burn stem and branch wood.
Heavy thinning and pile burn | For trees 0”-2” DBH, thin to a 5 TPA target.For trees 2”-10” DBH, thin to a 1 TPA target.For trees 4”-16” DBH, thin to a 2 sqft ac-1 BA target.Pile burn stem and branch wood.
Moderate mastication | Masticate trees <10" DBH to 2 TPA target in 0-4" DBH size classSize of masticated fuels: 1"-3"Proportion of surface fuel composed of masticated pieces: 0.7
Heavy mastication | Masticate trees <14" DBH to 2 TPA target in 0-4" DBH size classSize of masticated fuels: 1"-3"Proportion of surface fuel composed of masticated pieces: 0.7
Prescribed fire | Wind speed: 8 mphMoisture level: 2 (Dry)Temperature: 70° F70% of stand is burnedBurning occurs in early spring
Heavy thinning and prescribed fire | For trees 0”-2” DBH, thin to a 5 TPA target.For trees 2”-10” DBH, thin to a 1 TPA target.For trees 4”-16” DBH, thin to a 2 sqft ac-1 BA target.Prescribed fire in subsequent year with settings described above.
Mastication and prescribed fire | Masticate trees <14" DBH to 2 TPA target in 0-4" DBH size classSize of masticated fuels: 1"-3"Proportion of surface fuel composed of masticated pieces: 0.7Prescribed fire in subsequent year with settings described above.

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



