<table>
  <tr>
   <td><strong>Revision</strong>
   </td>
   <td><strong>1.7</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Issue Date</strong>
   </td>
   <td><strong>May 13, 2024</strong>
   </td>
  </tr>
</table>


# 


# Planscape User Guide


## Overview

Planscape is a wildfire resilience planning support and collaboration tool to help you plan and prioritize landscape fire resilience treatments by leveraging the latest data and climate models. 

Understanding the ecosystems of very large wilderness landscapes is challenging. Planning where to place treatments on those large landscapes takes a tremendous amount of time, staff and money. Even just finding accurate data to understand the state of the land - where have there been fires in the last 10 years, what’s the mean FRID, how many acres comprise endangered species territory - can be very complex. The goal of Planscape is to provide landscape-scale planners:



* Access to the best available data from the Regional Resource Kits
* Ability to determine, based on the project goals, the best areas on the land to place treatments. 

For landscape analysis backend, Planscape uses the [ForSys](www.forsysplanning.org) planning tool, developed by the USDA Forest Service.

Using Planscape, a landscape planner can determine the most effective areas to plan treatments on a given landscape, based on their inputs and criteria. The tool makes it easy to run multiple scenarios with a variety of inputs to determine the most effective treatment areas. 


### Pillars of Resilience

Planscape uses the following ten [Pillars of Resilience](https://sierranevada.ca.gov/tcsi-releases-framework-for-resilience/) to organize and visualize the [Regional Resource Kit](https://wildfiretaskforce.org/regional-resource-kits-page/#kits) elements and metrics data:



* Air quality
* Biodiversity conservation
* Carbon sequestration
* Economic diversity
* Fire dynamics
* Fire adapted communities
* Forest resilience
* Social & cultural well being
* Water security
* Wetland integrity

To learn more, see [Framework For Resilience Tahoe-Central Sierra Initiative](https://www.fs.usda.gov/research/psw/partnerships/tcsi#:~:text=The%20%22Framework%20for%20Resilience%22%20defines,to%20monitor%20change%20over%20time.). Also, to learn about the metrics, see the following metric dictionaries:



* Sierra Nevada: [https://rrk.sdsc.edu/sierra/p/SN_RRK_Metric%20Dictionary_v2023Oct18.pdf](https://rrk.sdsc.edu/sierra/p/SN_RRK_Metric%20Dictionary_v2023Oct18.pdf)
* So Cal: [https://wildfiretaskforce.org/wp-content/uploads/2023/02/SoCal_RRK_Metric-Dictionary_v20230201.pdf](https://wildfiretaskforce.org/wp-content/uploads/2023/02/SoCal_RRK_Metric-Dictionary_v20230201.pdf)
* Central Coast: [https://rrk.sdsc.edu/centralcal/p/Central_Coast_RRK_Metric%20Dictionary_v20230509.pdf](https://rrk.sdsc.edu/centralcal/p/Central_Coast_RRK_Metric%20Dictionary_v20230509.pdf)
* Northern California: [https://rrk.sdsc.edu/norcal/p/Northern%20California%20Region%20Metric%20Dictionary18Oct23.pdf](https://rrk.sdsc.edu/norcal/p/Northern%20California%20Region%20Metric%20Dictionary18Oct23.pdf)


### Regional Resource Kits

[The Regional Resource Kit](https://wildfiretaskforce.org/regional-resource-kits-page/#kits)s (RRK) contain a core set of data layers that reflect management-relevant metrics for the Sierra Nevada region. These datasets and metrics are vetted by federal, state, and academic scientists. To learn more about science that supports that task force, see the [Science Advisory Panel](https://wildfiretaskforce.org/science-advisory-panel/).

Planscape uses these RRK data layers to visualize map views based on the options you choose. To learn more, see [Sierra Nevada](https://wildfiretaskforce.org/sierra-nevada-regional-resource-kit/), [Southern California](https://wildfiretaskforce.org/southern-california-regional-resource-kit/), [Northern California](https://wildfiretaskforce.org/northern-california-regional-resource-kit/) or [Central Coast](https://wildfiretaskforce.org/central-coast-regional-resource-kit-2/) Regional Resource Kits.

Planscape allows you to view all of the RRK data in the way you want to view them. You can either draw a planning area or upload a share file to show relevant data layers underlying the view of the planning area that you have defined in the plan. Understanding the state of the land is critical to do accurate planning. Planscape makes it simple to view all the relevant data layers in your project on the maps.

You will use the RRK data to create plans and scenarios.



* **Plans** - View a specific location on the map, apply different data layers to clearly identify the area that meets your treatment planning requirements and draw or upload a shape file to create the planning area. Each planning area can include multiple scenarios. 
* **Scenarios** -  Scenarios allow you to identify a set of variables in your planning area that will determine the best areas to apply treatments (project areas). Planscape helps you create scenarios that identify the best places to treat for issues such as reducing the risk of high severity fire, protecting the Wildland User Interface or areas with carbon sinks. This is an iterative step, but with Planscape’s simple user interface and fast computation, it’s easy for you to build a set of scenarios that can help to hone in on the best areas for treatment.
* **Project Areas** - Project Areas are the land areas defined by the treatment goals and constraints set in your scenario. Using ForSys, the tool auto generates up to 10 project areas per scenario, based on your treatment goals and constraints. The project areas are ranked according to how well they match your treatment goals.


## Planscape Application

Planscape is a free, open source web based software application, built on tools and data provided by state and federal governments. 

This beta version of Planscape gives you an opportunity to explore data sets on maps for all of California, and allows you to do planning to identify optimal treatment areas for the Sierra Nevada region. Planning capability for the other three regions will be available soon.  

At a high level, you will use Planscape to perform the following tasks:


![PlanscapeTasks](https://github.com/OurPlanscape/Planscape/assets/154492566/825e06e6-4ae6-485b-9acc-324c36981237)

Fig1: Planscape Tasks

When you launch Planscape, you are considered as a Guest User. You can explore the maps as a guest user. When you want to create and save plans and scenarios, you will need to create a Planscape Account. To get started with Planscape, go to https://app.planscape.org


### Map Views

The map view gives you the flexibility to choose three different map layouts. You can choose to display a 1-, 2- or 4-map view on the screen by selecting one of the Map Views options.




![Figure1-Twomaps](https://github.com/OurPlanscape/Planscape/assets/154492566/76b79c14-3612-4688-ab8a-3aa38ae4743e)

Figure 2: Two maps view




![Figure2-Fourmaps](https://github.com/OurPlanscape/Planscape/assets/154492566/554f2550-9657-42fd-a3b9-ca98334215b1)

Figure 3: Four maps showing four different perspectives for same area

When you are looking at a specific area in the map, you can: 



* Visualize up to four different perspectives for the same area to explore the conditions by choosing different options
* Click on a specific map (or the map label in the left panel) to select which map is active. Changing options in the left panel will only update the active map
* View the legend that is specific to each map and understand the colors on the map
* Use the plus (+) and (-) icons on the map or mouse scroll click function to zoom in and out of these maps to view your selection better
* If you have chosen Recent Treatment Areas for a map, you can hover over a specific area for more detail.
* Tooltips are available for more information
* You have a transparency controller to adjust the opacity of the data layer for all conditions


    > **Note**: The zoom function is coordinated between the maps you are viewing to give you the ability to focus on a spot to get different perspectives for planning fire resilience treatments.



Using the map controls on the left pane, you can change the base map and boundary layers. 



* **Basemaps** - The default option displays Roads. Select one of the other options to change the view.
* **Boundaries** - The boundary layers are the predefined boundaries based on the data Planscape receives from different data sources. By default, the option is set to None. Select different options to change the map view.

  >   **Caution**:  From **Boundaries**, if you select one of the **HUC** options, **Prescribed burns,** along with **Recent Treatment Areas > Existing Projects** in all four maps, the tool will have to handle very large datasets that may slow down the tool’s performance.

* **Recent Treatment Areas** - This data is sourced from CalMapper. When you are in the recent treatment areas, you can view a pop-up card that shows details of the project if they are populated in the database. 
* **Current Conditions**- The data ranges for these options are in different data units, which is the raw data unit for each metric type. These can only be viewed at the individual metric level.  The overall Current Condition data is represented based on data from 2021, organized by each Pillar of Resilience. You can click Current Conditions to view the data.
    * The map legend shows the color range and data units.
    * The icon layers provide more information into the data provider & source. You can click learn more to view the [data dictionary](https://data.fs.usda.gov/geodata/rastergateway/regional-resource-kit/docs/RRK_Metric_Dictionary_v2.pdf) of the data you are looking at. It gives how the data was collected and what the data you are viewing means.


---

> If the map is slow to load, use one of the following two recommended options to improve loading time:



> * Turn off Existing projects, HUC-12 boundary, Prescribed Burns boundary, and Fires boundary. These layers use more computer memory, so loading time will improve with these options turned off.
> * Switch to the One Map view - the leftmost icon above the map tabs on the panel
> * Use built-in map zoon tools rather than mouse scroll to zoom.


---


### Exploring Maps

You can use the options on the left pane to visualize different boundaries and data sets on the maps. Based on the options you choose, the application uses data sets from the RRKs to display different layers on the maps. 



1. You can click the following icons to view respective responses as explained below:
    * ![Questionmark](https://github.com/OurPlanscape/Planscape/assets/154492566/be08d773-babc-4ae9-8d51-d540d323f7e3) - Opens user guide & release notes
    * ![Zoominout](https://github.com/OurPlanscape/Planscape/assets/154492566/e76cc398-8313-4ed5-94f3-cb8e7d145414) - You can use the Plus to zoom in or the minus sign to zoom out of a map.
    * ![Infoicon](https://github.com/OurPlanscape/Planscape/assets/154492566/1114624a-11d6-409a-a24a-30d641159d15)  - Information about the specific page or dialog box you are in.

You can see the **Start Planning:** **Draw Area** or **Upload Area** options. Choosing either of these options will enable you to start planning treatment areas.  To draw or upload an area shape file, you will first need to create a user account.


## Account Management

When you launch Planscape for the first time using the web link app.planscape.com, Planscape considers you as a guest user.

As a guest user, you can:


* Explore data from the Regional Resource Kits
* View publicly available plans and scenarios*

*Accessible only via direct links.

When you create a Planscape account, you will have access to the complete capabilities of the application. 

As a logged in user with an user account, you can:



* Create plans, scenarios and project areas
* Test different land management options and view outcomes
* Save planning areas
* Download shapefiles and metadata from your plans


### Creating a User Account

A Planscape user account is required for you to use the treatment area planning capabilities. 

To create a user account:



1. On the Home page, scroll below** Explore** and click **Create an Account**. 


![Figure3-Createaccount](https://github.com/OurPlanscape/Planscape/assets/154492566/2961a121-f718-4219-b170-4d36f089ef4e)

Fig4: Link to create an account on Home page.

You can also click on **Sign In** on the menu bar.

2. In the **Create your account** page, enter your First name, Last name, a valid email address, enter a password, and repeat the same password in the Confirm password field.

    **Note**: You must make sure the passwords in **Create password **and **Confirm password** fields match to see the blue Create Account button become visible. 

3. Click **Create Account**. This action sends an email to the email ID you have added to the account. You will see the message below:

    

![Figure4-Confirmation-email](https://github.com/OurPlanscape/Planscape/assets/154492566/1d430bd0-5f2a-4002-836a-5f43b5b91be3)

Fig5: Confirmation that the registration went successfully.

4. Check your email inbox. You should see an email similar to the one below:

 
![Figure5-Samplevalidationemail](https://github.com/OurPlanscape/Planscape/assets/154492566/63a53244-b01a-482e-83bd-cd457f6e7dd3)

Fig6: Sample of validation email in your inbox.

5. Click the link to validate your email. This takes you to the **Sign in to Planscape** screen. Enter your email and password to log into Planscape. 

> **Note**: if you don’t receive a validation email, please check your spam folder.

After creating your user account, you can edit your information or deactivate your user account at any time.


### Editing a User Account

You can edit your personal information on your account at any time. 

To edit your user personal information:



1. Click user user name on the top right corner of the screen to display the drop down options and click **Account**.
2. In the **Edit Personal Information** page, edit the information you want to and click **Save**.


### Deactivating a User Account

Planscape gives you an option to deactivate your account. Deactivating your account deactivates your plans from the application as well. Deactivation is not deleting the account. So if you ever want to reactivate your account, reach out to the Planscape team.


## Planning Treatment Areas

Helping you determine the best locations for land treatment in your area of interest is the core capability of Planscape. This version of Planscape will help you to identify the best areas to treat depending on your requirements. At this time Planscape does not provide recommended treatment _types_. Recommended treatment type capability will be coming in future releases.

The planning capabilities of Planscape are built on top of [ForSys](https://www.forsysplanning.org/), which is an open source tool developed by the USDA Forest Service. ForSys has been in use for years by the Forest Service to determine the most optimal treatment areas for any given project. Our goal with Planscape is to simplify the use of ForSys, and make it easier for people to get started with planning.


### Creating New Plans

You can create a new plan by doing one of the following:



* Drawing a polygon to select your area of interest
* Uploading a shape file

When you are creating a new plan, you should first review the areas you are interested in on the map view. For example, if you are interested in running a scenario on High Severity Fire, it’s helpful to review the High Severity Fire RRK data, as well as other fire severity related data, to understand if there are viable areas for treatment within your area of interest. To review the data on the landscape:



* Use the four map view to display different RRK data for the same area
* Overlay different data point options in the same map to view the area from different perspectives. Overlaying past fires or current fire reduction projects on your map view can help better understand what is on your landscape.

Reviewing the data displayed in the maps helps you to identify your treatment planning area that meets the criteria you are looking to treat on the maps. 

> **Note**: It’s helpful to think about Plans and Scenarios as folders and files. A Plan acts like a folder, in which you can place all your Scenarios for this planning area. In the top navigation, you can jump from scenarios to plans the same way you navigate file folders. In the example below, you can click on “nyack to foresthill” to go back to the scenario listing page, and “Planning Areas” to return to the Plan home page.

![Newplanname-nonumber](https://github.com/OurPlanscape/Planscape/assets/154492566/2c865a03-1c5b-4f53-a4d8-be1184af685a)

Fig7: New plan's name

### Creating a New Plan by Drawing a Polygon

To draw a new plan:

1. In the **Planning Area/New Plan** page, on the left navigation pane, select the type of **Basemaps**, **Boundaries**, **Recent Treatment Areas**, and **Regional Resource Kit Data** options you want to display in the maps. Note that for planning reasons, it’s useful to show the Fires/Prescribed Burn areas so that you are not trying to plan treatment areas that have recently burned.
2. Click inside the map you want to select and draw an area and click **Draw Area**. If you are in a multiple map view, clicking **Draw Area** shows the map you selected on the right map view panel.
    

![Figure6-Blueoutline-Mapselection](https://github.com/OurPlanscape/Planscape/assets/154492566/9477d9fb-7f61-45b7-9a88-f474eecfbf27)

Fig8: Blue outline on the selected map.

3. Mouse over to the area you want to select and click. Follow the directions on the screen to complete the drawing.

    > **Note**: When you have selected the area you want, click on the starting point to complete the drawing.




![Figure7-New-Area](<img width="1512" alt="Screenshot 2024-05-03 at 10 32 31 AM" src="https://github.com/OurPlanscape/Planscape/assets/153860764/1f04915d-176f-4766-90e9-87a3826025dd">)

Fig9: Drawing of a new area.



4. Click **Done**. This opens the **Name your plan** dialog box on the screen.
5. Give a name to the plan and click** Save**. This takes you to the Plan page. You can view the details of the area you have selected and add notes for your later reference.

> **Note**: It’s important to note the size of the planning area that you have created. When drawing a polygon, it’s very easy to create a planning area that is larger in acreage than you may want or need. Additionally, when you start creating scenarios, it’s important to remember the size of your planning area, as the scenario acreage needs to be between 20 and 80% of your overall planning area. For example, if your planning area is 100,000 acres, your scenario acreage needs to be between 20,000 and 80,000 acres. The minimum planning area size is 100 acres. You can see your planning area acreage in the header bar once you have completed the polygon. You can see your planning area acreage in the header bar once you have completed the polygon.


![Figure8-New-PlanPage](https://github.com/OurPlanscape/Planscape/assets/154492566/8fec3b7b-4675-4e13-a1da-1094cba7ef8f)

Fig10: New plan page.

You can create scenarios for your plans from this page. As you create new scenarios for your planning area, they will show up here.


### Creating a New Plan by Uploading a Shapefile

In many instances you will have an existing shapefile for your area of interest. You can use your existing Shapefile to create a new plan. The Shapefiles must be a .zip file. 



1. In the **PlanningArea/New Plan** page, inside the ma[s, click the **Upload Area** button. This action prompts to select a file to upload.


![Figure9-UploadShapefile](https://github.com/OurPlanscape/Planscape/assets/154492566/776cf36c-0352-4466-a9d0-8086332e95aa)

Fig11: Upload a Shape File.



2. Browse to the file location and select your .zip file.
3. Your Shape file will be displayed in your mapview. 

    You can switch to the 4-map view and change the underlying map layers to better understand what is happening on the land in your planning area. 

4. After reviewing the maps, select **Done**. This prompts you to name your planning area. 

After naming and saving your planning area, you will be taken to the home page for that Plan, see Figure 8. You will be able to start creating scenarios for your planning area.


### Creating a New Scenario

You can create multiple scenarios for each planning area. Each scenario can only have one treatment goal, and the variables per scenario are also very likely to change.

To create a new scenario:



1. On the **Planning areas** page, click one of your plans that you want to create a scenario for and click **Scenarios** from the lower right corner of the screen. You can also double-click on the planning area to get to the scenarios.


![Figure9-Your-PlansPage](https://github.com/OurPlanscape/Planscape/assets/154492566/f0474d13-3b24-474c-ac8b-ba6b3faf6a12)

Fig12: Your plans page.

2. Click **New Scenario**. The **Planning Areas / &lt;your plan name> / New Scenario** page opens and shows the map view panel your planning area.

    

![Figure10-Create-Scenario](https://github.com/OurPlanscape/Planscape/assets/154492566/6dbdb905-e54a-458e-8f79-c7b6dc8dfe78)

Fig13: Create scenario

3. In the left pane, enter a name for your scenario and select options for the following based on your treatment goals:
    * **Name your Scenario - ** When you name your scenario, it is** **recommended to include treatment type/acreage/stand size to make sure you can find specific information easily among multiple scenarios. For example: HiSev, 100k, Med to represent a scenario comprised of High Severity Fire Areas, 100K acres and Medium stand size.
    * **Treatment Goals** - You can select only one treatment goal per scenario. Select one treatment goal from the options. Note, the treatment goals differ for each region.


![Figure11-TreatmentGoals](https://github.com/OurPlanscape/Planscape/assets/154492566/72942aaa-2479-47cc-9c65-1bf7fc3ba3f2)

Fig14: Treatment Goals


 * **Constraints** -  You can choose either **Max acres to be treated** or **Max budget **as one of your constraints per scenario. 

> **Note**: The max areas to be treated should be between 20% and 80% of your total planning area acreage. If your acreage is outside this range, you’ll see a pop-up telling you the available acreage range for your plan.

 > * The default treatment cost is $2470/acre, derived from the RRKs. You can modify it. If you know your treatment type and cost, you can enter the cost directly. This is an average across the state and across treatment types. We recommend that you modify it to a more accurate number for your plan.
 >  * You can enter your maximum slope and distance from roads. Note that the more constraints that you input, the fewer acres the tool can identify for treatment. For initial scenarios, you may want to input only one of these variables.
 >  * You can choose from small, medium or large stand sizes. Large stand size is the default, however small stand sizes are more accurate. However, if you have a very large planning area you may want to start with Large or Medium stands and scale down from there. However, choosing small stand size tends to deliver more accurate results.


> **Note**: The stand sizes represent the number of acres per stand. **Small** stand size equates to 10 acres/stand, **Medium** stand size is 100 acres/stand, and **Large** equates to 500 acres/stand. 


![Figure12-Constraints](https://github.com/OurPlanscape/Planscape/assets/154492566/98b1e8d6-6acd-4791-aec1-72db8621cd44)

Fig15: Scenario Constraints


 * **Exclude Areas** - If you want to exclude any of the six listed areas from your scenario, select them. You can choose more than one exclusion, although the more you exclude, the less land that Planscape will be able to identify for treatment. Choosing too many exclusions will increase the likelihood that your scenario may fail due to lack of available land to treat. 

        
![Figure13-ExcludeAreas](https://github.com/OurPlanscape/Planscape/assets/154492566/abfee061-e1a0-492f-818f-180d085fa908)


Fig16: Exclude Areas

4. Click **Generate**. This will give you the results of your query on the **Results** page. 
    * The map shows a maximum of 10 numbered areas. These numbers on the project area listing correspond to the numbers for each project area and are listed in priority from 1-10, based on effectiveness. You can see the information for each project area - acreage, cost and ranking in terms of how effective it will be in achieving the goal you chose on the configuration page. 
    * Below the **Project area** listing, you’ll see a number of graphs. These correspond to the metrics that are impacted by the scenario that is run. Note the numbers on the X axis correspond to the project areas.
    * If you click on the down arrow on the right, it will show you additional metrics that can be displayed.
    * If you click on the map icon on the left, it will bring up the map of that metric layer, from the regional resource kit, overlaid by the project areas. This is useful for additional data analysis.

![Figure14-Scenariowith-Results](https://github.com/OurPlanscape/Planscape/assets/154492566/72844fa4-ee62-4bd0-a60f-113e1916c53b)

Fig17: Scenario with results

> **Note**: if your scenario fails, it is likely because there are too many constraints applied. Constraints reduce the amount of available land on which the project areas can be identified. To reduce failure events, ensure that you set the maximum available acreage, limit constraints and exclusion areas. If your scenario continues to fail, eliminate all constraints and then add them back in iteratively. It can be challenging to identify which constraint is causing the failure. We recommend running all biodiversity questions, and the "Reduce fire risk to the WUI" question with SMALL stand size selected. 

You can save the metrics output as a .csv file for input into Excel or Google Sheets for further analysis. You can also print or save the map as a shape file.

You can create multiple scenarios for your plan. 

To create another scenario:

1. Click either on the back arrow button in the header, or the name of your plan. This will take you back to the **New Scenario** page. You can see the list of all the scenarios you have created on this page.


![Figure15-Optiontogoback-to-scenario](https://github.com/OurPlanscape/Planscape/assets/154492566/b447a9df-87d6-4cd2-a67c-b37e6b464fb0)

Fig18: Options to back to create New Scenario

2. Similar to the Plan home page, you can either double click on a scenario or click the view button to bring that scenario back into view. If you have scenarios that have either failed or that you don’t need, you can also delete them from this page.

![Figure16-ListofScenarios](https://github.com/OurPlanscape/Planscape/assets/154492566/e4c89079-e652-4de7-adb0-6a9ac1d02124)

Fig19: List of scenarios


### Understanding Project Areas

Project areas are derived from the treatment goal and constraints such as budget, acreage, distance from roads, exclusion areas, and stand size you define for a scenario. The project areas are numbered sequentially, with #1 always being the highest ranked treatment area.



![Figure17-ProjectAreas](https://github.com/OurPlanscape/Planscape/assets/154492566/6b67b175-43ae-48c0-8611-d4a21215e7a9)

Fig20: Project areas


In Figure 17 above, the score column lists the score derived by the calculation behind the treatment goal question, combined with the available acreage and stand size. It’s important to understand what has gone into the formula to derive these outputs. For more information, see [How ForSys Supports Deriving Treatment Questions](#how-forsys-supports-deriving-treatment-questions-22).

Different treatment goals will generate different project areas within a planning area. For example, determining where to best treat the land to prevent high severity fire may have very different results from determining where to best treat to protect spotted owl habitat. This is why it’s important to run multiple different scenarios per planning area to understand the optimal treatment areas for different needs. Also note that the treatment goal questions are different based on the region in which you are doing your planning, based on the ecology of regions. Some treatment goals may not be applicable to all regions.

Total available acreage is another important variable in determining project areas. If you run a budget constrained scenario, it’s likely that you will have fewer project areas. For larger available acreage, it’s likely that more project areas will be identified.

Stand size has a high impact on the project areas. Selecting a small stand size will provide the most granular and accurate output, however for large planning areas (>50K acres) this can take a long time to run. We recommend performing the initial scenario runs with medium or large stand sizes to test the outputs, and when the variables are set, then do the run selecting the small stand size. Small stand size runs of >100K acres can take 20-30 minutes. You will note that the project area priorities will be different at different stand sizes - this is as expected, as the tool is pulling much more granular information with smaller stand sizes, which changes the output.

The graphs on the Results page in Figure 17 provide information on the secondary metrics in the scenario. The default shows four charts, however by selecting the down-arrow on the top right of the chart, additional metrics can be selected. Each of these metrics comes from the Regional Resource Kit, and more information on those metrics can be found in the data dictionaries, described above. The X-axis shows the project area, while the Y-axis provides the measurement data related to the metric. These charts can be useful in reviewing a scenario, as it may show that a scenario run to identify optimal areas to prevent high severity fire may be contraindicated for spotted owls or other endangered species. 

All of the metrics output is available in a .csv file for import into other tools. A shapefile of the project areas can also be generated.

## Collaboration

Planscape makes collaborating with other members of your planning team easier.


### Map Sharing

Map views that are created in Explore can easily be shared with anyone. Users do not need to have an account or be logged in to share or open shared maps. 

To share map views created in Explore, simply click on the “Share” button in the menu bar. 


![Figure18-Sharemap](https://github.com/OurPlanscape/Planscape/assets/154492566/d7e7a366-c332-4250-93cc-7b9e6a84a277)

_Fig 18: Share option when you explore maps_

The “Share” button will open a dialog box that will allow you to copy the URL to share out the link with other users. 

![Figure19-Mapsharelink](https://github.com/OurPlanscape/Planscape/assets/154492566/35d0314f-976b-47eb-8bb7-846e0ca13ea6)

_Fig 19: Map link to share_

When the other users you share the link with receives and activates the link, they will be taken into the Planscape application and directly to the map view that was shared with them.

### Sharing and Collaborating on Planning Areas

Collaboration is a key part of developing landscape treatment plans. Because you will want to both allow other people to look at your plans, and create their own scenarios based on their expertise, Planscape allows you to share your Planning Areas, and their associated Scenarios, with other users that you select. There are four access levels for Plans with different capabilities:

**Creator**

<li> Creates the original planning area. Creator cannot be assigned to any other users. If a “Creator” leaves the project, the Owner can facilitate their tasks.</li>
<li> Can access planning area</li>
<li> Can delete planning areas</li>
<li> Can create scenarios</li>
<li> Can view all scenarios</li>
<li> Can invite others to planning areas</li>

**Owner**

<li> Can access planning area</li>
<li> Can view all scenarios</li>
<li> Create scenarios</li>
<li> Can invite others to planning areas</li>
<li> Can change Collaborator and Viewer access permissions</li>

**Collaborator**

<li> Can access planning area</li>
<li> Can view all scenarios</li>
<li> Create scenarios</li>

**Viewer**

<li> Can access planning area</li>
<li> Can view all scenarios</li>

#### How to share a Planning Area
There are two ways to share a Planning area. 
1. Start from the Planning Area main page which lists all of your plans, select the plan you want to share, and then select the “Share” button at the bottom of the screen. A popup will then let you enter the email address of the person you want to share with, with options to let them be “Owner”, “Collaborator” or “Viewer”. Enter the email address and select the access level, then select “Done”. This will send an email to invite the shared user into the plan. This popup also lists the other collaborators in that Plan and their access levels.

<img width="1512" alt="Main plan screen sharing with popup" src="https://github.com/OurPlanscape/Planscape/assets/153860764/e347c298-0a55-456e-94e9-208780da3359">

_Collaboration Figure 1_

2. Start from the Plan Scenario list page, and select “Share” from the menu bar. Note that you are not just sharing a scenario, you are sharing the entire Plan. The same popup will appear after you select “Share”, prompting you to add an email address and select the access level. 

<img width="1512" alt="collab sharing images" src="https://github.com/OurPlanscape/Planscape/assets/153860764/aba3653f-10fe-4844-9f1b-10ca907a569b">

_Collaboration Figure 2_

If a Creator or Owner wants to change access permissions, they will need to select the “Share” button, which lists the users and their access levels. They can then change permissions from that screen, including removing access.

**Receiving Collaboration Invitations**

After sending the invitation to join in the plan, the user(s) will receive email invitations.  Those invitations will include a link to the planning area. 

Users need to be logged in to access a plan. If the invitee is not yet a user, then they will need to create an account by selecting “Create an Account” or “Sign In” on the Planscape home page. If the invitee was issued an invitation to collaborate, then the email will read “You have been invited to **collaborate** on Planning Area xyz.”  If the invitee is a viewer, then the email will read “You have been invited to **view** “Planning Area xyz.”

If your invitee does not receive an email, please have them check their spam folder. 

**Viewing Shared Plans and Scenarios**

Once a plan has been shared, you will be able to see plans that you have been invited to on your Planning Areas page. When you go into that planning area, you will see any scenarios that have been created by your plan collaborators. Note in the image above that you will be able to use the toggle to show only your scenarios, or all scenarios. 

Likewise on the Planning Areas page, if you click on the “Creator” title at the top of that column, it will toggle between showing most recent plans, or plans listed by the creator in alphabetical order.

### Planning Area Notes

To facilitate collaboration, “Notes” can be added to planning areas by any plan collaborator. Notes are simple text comments that are made by users to add context or information about the plan.

<img width="1508" alt="notes screenshot" src="https://github.com/OurPlanscape/Planscape/assets/153860764/6896b86c-e4e6-42dc-b826-67785799efb8">

_Collaboration Figure 3_

To add a note, click on the “Notes” tab at the top left of the scenarios screen, and start to type your note into the “Add a Note” box at the bottom of the column. The user name and date the note was created will be added to the Notes list, in sequential order by time. Notes can be deleted by clicking on the ellipse next to the note.

**Archiving Scenarios**

Because plans may contain many scenarios, some of which may become outdated, scenarios may be archived. Scenarios have two states: Active and Archived. Any scenario can be archived, and archived scenarios can be restored.

Planning area creators, owners, and scenario creators can archive and restore scenarios. Viewers cannot archive or restore scenarios. However, anyone who has access to a plan can view all scenarios, including archived scenarios. 

<img width="1508" alt="first archive page" src="https://github.com/OurPlanscape/Planscape/assets/153860764/4350cbc0-733d-4bc9-b1b0-aae8533a612f">

_Collaboration Figure 4_

Scenarios can be archived by selecting a scenario and clicking on the “Archive” button.

<img width="1508" alt="archived scenario list" src="https://github.com/OurPlanscape/Planscape/assets/153860764/6a8511ab-85af-4df8-8f7b-7ecd4e46c700">

_Collaboration Figure 5_

Archived scenarios can be restored to the active column by selecting the scenario and clicking on the “Restore” button. 




## How ForSys Supports Deriving Treatment Questions

As mentioned above, [ForSys](http://www.forsysplanning.org) is used to calculate the project areas for the defined scenarios. ForSys calculates treatment areas based on the input of specific **Primary Metrics** and **Thresholds**. For the **Treatment Goals** used in Scenario Planning, Planscape has pre-determined the primary metrics and thresholds for each question. At this time, these are not user modifiable parameters. However, it is important for the planner to understand the metrics that are used in each of these questions. 

Note that the primary metrics are derived from a specific RRK data layer. The thresholds are also derived from the RRKs, however some of those parameters are operational layers that are not available to view in the map view, but can be found in the specific metrics dictionary for that region. 


**Treatment Question Detail for the Sierra Nevada Region**


<table>
  <tr>
   <td><strong>Treatment Goal</strong>
   </td>
   <td><strong>Detail</strong>
   </td>
   <td><strong>Primary Metrics</strong>
   </td>
   <td><strong>Threshold Layers</strong>
   </td>
  </tr>
  <tr>
   <td><strong>High Severity Fire Areas</strong>
   </td>
   <td>For a selected area of interest, ForSys results will identify areas with the highest probability of high severity fire
   </td>
   <td>Probability of Fire Severity (High)
   </td>
   <td>Probability of Fire Severity (High) > 0
   </td>
  </tr>
  <tr>
   <td><strong>Reduce WUI Fire Risk</strong>
   </td>
   <td>For a selected area of interest, ForSys should identify areas for fuels reduction treatment within Wildland Urban Interface (Intermix and Interface/Defense Zone).
   </td>
   <td>Equal Weighting Of: 
<p>
1) Structure Exposure Score
<p>
2) Damage Potential
   </td>
   <td>1) Wildland Urban Interface is = "1" or "2"  
<p>
2) Total Fuels Exposed to Fire is > "0", 
<p>
3) Probability of Fire Severity (High) is > "0", 
<p>
4) Structure Exposure Score is > "0", 
<p>
5) WUI Damage Potential is greater than "Very Low", (i.e., is equal to 2, 3, 4, or 5),  
<p>
6) Mean FRI Departure Condition Class is > 33% (i.e., = "2" or "3")
   </td>
  </tr>
  <tr>
   <td><strong>Fuel Load Reduction Opportunities</strong>
   </td>
   <td>For a selected area of interest, ForSys should identify areas with the highest total fuel loads and have a high probability of high severity fires.
   </td>
   <td>Equal weighting of: 
<p>
1) Total Fuel Exposed to Fire  
<p>
2) Probability of Fire Severity (High)
   </td>
   <td>1) Total Fuel Exposed to Fire is > 0, 
<p>
2) Probability of Fire Severity (High) is > 0 
   </td>
  </tr>
  <tr>
   <td><strong>Areas for Prescribed Burns</strong>
   </td>
   <td>For a selected area of interest, ForSys should identify where existing conditions would allow for prescribed burning with minimal pre-treatment of vegetation.
   </td>
   <td>Equal weighting of:
<p>
 1) Total Fuel Exposed to Fire
<p>
2) Standing Dead and Ladder Fuels
   </td>
   <td>1) Probability of Fire Severity (High) is > 0 and &lt; 0.2, 
<p>
2) Mean FRID Condition Class is "1" (i.e., 0 to 33% departure)
   </td>
  </tr>
  <tr>
   <td><strong>Reduce Fire Risk to Riparian Habitat</strong>
   </td>
   <td>Where are the priority opportunities to effectively reduce high severity fire risk to riparian habitats?
   </td>
   <td>Equal weighting of: 
<p>
1) Probability of Fire Severity (High), and 
<p>
2) Total Fuel Exposed to Fire
   </td>
   <td>1) Probability of Fire Severity (High) is > 0, 
<p>
2) Total Fuel Exposed to Fire is > 0, 
<p>
3) CWHR - Vegetation Type is not 1200 or 2700 or 3300 or 1100 or 1300 or 1900 or 2900 or 3800 (these codes indicate riparian habitat)
   </td>
  </tr>
  <tr>
   <td><strong>Reduce Fire Risk in Owl Habitat</strong>
   </td>
   <td>For a selected area of interest, ForSys results should show areas adjacent to/along the margins of spotted owl habitats with high severity fire risk.
   </td>
   <td>Equal weighting of: 
<p>
1) Probability of Fire Severity (High), 
<p>
2) Total Fuel Exposed to Fire
   </td>
   <td>1) Probability of Fire Severity (High) is > 0, 
<p>
2) Total Fuel Exposed to Fire is > 0, and 
<p>
3) California Spotted Owl habitat  = 0 (areas suitable for treatment should not be associated with owl habitat and  stands closest to habitat should get priority)
   </td>
  </tr>
  <tr>
   <td><strong>Identify Wildlife Rich Areas Exposed to Fire</strong>
   </td>
   <td>For a selected area of interest, ForSys results should show areas that have both relatively high native wildlife species richness (fauna) and high severity fire risk
   </td>
   <td>Equal weighting of: 
<p>
1) Probability of Fire Severity (High) 
<p>
2) Wildlife Species Richness 
   </td>
   <td>1) Probability of Fire Severity (High) is > 0 
<p>
2) Wildlife Species Richness is > 0
   </td>
  </tr>
  <tr>
   <td><strong>Threatened/Endangered Species Exposed to Fire</strong>
   </td>
   <td>For a selected area of interest, ForSys results should show areas that have both relatively high threatened/ endangered species richness (fauna) and high severity fire risk
   </td>
   <td>Equal weighting of:
<p>
1) Probability of Fire Severity (High) 
<p>
2) Threatened/Endangered Vertebrate Species Richness
   </td>
   <td>1) Probability of Fire Severity (High) is > 0, and 
<p>
2) Threatened/Endangered Vertebrate Species Richness is > 0
   </td>
  </tr>
  <tr>

   <td><strong>Areas with Long Term Carbon Storage</strong>
   </td>
   <td>For a selected area of interest, ForSys results should show areas with relatively elevated tree biomass carbon 
   </td>
   <td>Aboveground Live Tree Carbon
   </td>
   <td>Aboveground Live Tree Carbon > 0 Mg C/ha
   </td>
  </tr>
  <tr>
   <td><strong>Reduce Fire Risk in Carbon Sinks</strong>
   </td>
   <td>What areas support elevated above ground carbon and could be managed to reduce exposure to high severity fire events?
   </td>
   <td>Equal Weighting of:
<p>
1) Probability of Fire Severity (High)
<p>
2) Aboveground Live Tree Carbon 
   </td>
   <td>1) Probability of Fire Severity (High) > 0, 
<p>
2) Aboveground Live Tree Carbon > 0 Mg C/ha
   </td>
  </tr>
</table>


**Treatment Question Detail for the Southern California Region**


<table>
  <tr>
   <td><strong>Treatment Goal</strong>
   </td>
   <td><strong>Detail</strong>
   </td>
   <td><strong>Primary Metrics</strong>
   </td>
   <td><strong>Threshold Layers</strong>
   </td>
  </tr>
  <tr>
   <td><strong>High Severity Fire Areas</strong>
   </td>
   <td>For a selected area of interest, ForSys results will identify areas with the highest probability of high severity fire
   </td>
   <td>Probability of Fire Severity (High)
   </td>
   <td>Probability of Fire Severity (High) > 0
   </td>
  </tr>
  <tr>
   <td><strong>Reduce WUI Fire Risk</strong>
   </td>
   <td>For a selected area of interest, ForSys should identify areas for fuels reduction treatment within Wildland Urban Interface (Intermix and Interface/Defense Zone).
   </td>
   <td>Equal Weighting Of: 
<p>
1) Structure Exposure Score
<p>
2) Damage Potential
<p>
3) Probability of Fire Severity (High)
   </td>
   <td>1) Wildland Urban Interface is = "1" and "2"   
<p>
2) Probability of Fire Severity (High) is > "0", 
<p>
3) Structure Exposure Score is not "SES 1", 
<p>
4) WUI Damage Potential is not "0", (and is 1, 2, 3, 4, or 5),  
   </td>
  </tr>
  <tr>
   <td><strong>Reduce Fire Risk to Riparian Habitat</strong>
   </td>
   <td>Where are the priority opportunities to effectively reduce high severity fire risk to riparian habitats? 
 </td>
<td>1) Probability of Fire Severity (High)
 </td>
<td>1) Total Fuel Exposed to Fire is > 0, 
<p>
2) CWHR Vegetation - CWHR Code is not ASP or DRI or MHC or VRI or POS or MRI or DSW or WTM or EST or MAR or RIV
   </td>
  </tr>
  <tr>
   <td><strong>Reduce Fire Risk in Owl Habitat</strong>
   </td>
   <td>For a selected area of interest, ForSys results should show areas adjacent to/along the margins of spotted owl habitats with high severity fire risk.
   </td>
<td>1) Probability of Fire Severity (High), 
   </td>
   <td>1) Probability of Fire Severity (High) is > 0, 
<p>
2) California Spotted Owl habitat  = 0 (areas suitable for treatment should not be associated with owl habitat and  stands closest to habitat should get priority)
   </td>
  </tr>
  <tr>
   <td><strong>Identify Wildlife Rich Areas Exposed to Fire</strong>
   </td>
   <td>For a selected area of interest, ForSys results should show areas that have both relatively high native wildlife species richness (fauna) and high severity fire risk
   </td>
   <td>Equal weighting of: 
<p>
1) Probability of Fire Severity (High) 
<p>
2) Wildlife Species Richness 
   </td>
   <td>1) Probability of Fire Severity (High) is > 0 
<p>
2) Wildlife Species Richness is > 0
   </td>
  </tr>
  <tr>
   <td><strong>Threatened/Endangered Species Exposed to Fire</strong>
   </td>
   <td>For a selected area of interest, ForSys results should show areas that have both relatively high threatened/ endangered species richness (fauna) and high severity fire risk
   </td>
   <td>Equal weighting of:
<p>
1) Probability of Fire Severity (High) 
<p>
2) Threatened/Endangered Vertebrate Species Richness
   </td>
   <td>1) Probability of Fire Severity (High) is > 0, and 
<p>
2) Threatened/Endangered Vertebrate Species Richness is > 0
   </td>
  </tr>
  <tr>
   <td><strong>Areas with Long Term Carbon Storage</strong>
   </td>
   <td>For a selected area of interest, ForSys results should show areas with relatively elevated tree biomass carbon 
   </td>
   <td>Equal weighting of:
<p>
   1) Aboveground Live Tree Carbon, and
<p>
  2) Probability of Fire Severity (High)
   </td>
   <td>Total Aboveground Carbon > 0 Mg C/ha
   </td>
  </tr>
  <tr>
   <td><strong>Reduce Fire Risk in Carbon Sinks</strong>
   </td>
   <td>What areas support elevated above ground carbon and could be managed to reduce exposure to high severity fire events?
   </td>
   <td>Equal Weighting of:
<p>
1) Probability of Fire Severity (High)
<p>
2) Total Aboveground Carbon 
   </td>
   <td>1) Probability of Fire Severity (High) > 0, 
<p>
2) Total Aboveground Carbon > 0 Mg C/ha
   </td>
  </tr>
</table>


**Treatment Question Detail for the Northern California Region**


<table>
  <tr>
   <td><strong>Treatment Goal</strong>
   </td>
   <td><strong>Detail</strong>
   </td>
   <td><strong>Primary Metrics</strong>
   </td>
   <td><strong>Threshold Layers</strong>
   </td>
  </tr>
  <tr>

   <td><strong>High Severity Fire Areas</strong>
   </td>
   <td>For a selected area of interest, ForSys results will identify areas with the highest probability of high severity fire
   </td>
   <td>Probability of Fire Severity (High)
   </td>
   <td>Probability of Fire Severity (High) > 0
   </td>
  </tr>
  <tr>

   <td><strong>Reduce WUI Fire Risk</strong>
   </td>
   <td>For a selected area of interest, ForSys should identify areas for fuels reduction treatment within Wildland Urban Interface (Intermix and Interface/Defense Zone).
   </td>
   <td>Equal Weighting Of: 
<p>
1) Structure Exposure Score
<p>
2) Damage Potential
   </td>
   <td>1) Damage Potential is greater than "Very Low" (is equal to 1, 2, 3, 4, or 5),  
<p>
2) Probability of Fire Severity (High) is > "0", 
<p>
3) Structure Exposure Score is > "0", 
  </td>
  </tr>
  <tr>

<td><strong>Areas for Prescribed Burns</strong>
   </td>
   <td>For a selected area of interest, ForSys should identify where existing conditions would allow for prescribed burning with minimal pre-treatment of vegetation.
   </td>
   <td>FRID Condition Class for Departure
   </td>
   <td>1) Probability of High Severity Fire is > 0 and &lt; 0.2, 
<p>
2) FRID Condition Class is "1" (i.e., 0 to 33% departure)
<p>
3) is Not Wildland Urban Interface (WUI = "0";) an operational layer 
   </td>
  </tr>
  <tr>

   <td><strong>Reduce Fire Risk to Pacific Fisher Habitat</strong>
   </td>
   <td>For a selected area of interest, ForSys results should show areas with greatest probability of high severity fire and lowest quality Pacific Fisher habitat. 
   </td>
   <td>Probability of High Severity Fire
   </td>
   <td>1) Probability of High Severity Fire is > 0 
<p>
2) Pacific Fisher Predicted Habitat > 0 and < 0.25  (areas suitable for treatment should not be associated with higher quality pacific fisher habitat)
  </td>
  </tr>
  <tr>

   <td><strong>Reduce Fire Risk to Riparian Habitat</strong>
   </td>
   <td>Where are the priority opportunities to effectively reduce high severity fire risk to riparian habitats? 
 </td>
<td>Equal Weighting of:
<p> 
1) Probability of Fire Severity (High)
<p>
2) Wildfire Hazard Potential
 </td>
<td>1) Probability of High Severity Fire is > 0
<p>
2) Wildfire Hazard Potential > 0
<p>
3) Riparian Habitat (is not Riparian Habitat code = "0")
   </td>
  </tr>
  <tr>
  

   <td><strong>Reduce Fire Risk to Northern Spotted Owl Habitat</strong>
   </td>
   <td>For a selected area of interest, ForSys results should show areas with greatest probability of high severity fire and lowest quality NSPO nesting/roosting habitat.
 </td>
 <td>Equal weighting of:
1) Probability of High Fire Severity
<p>
2) Invert of NSO nesting/roosting
 </td> 
<td>1) Probability of High Severity Fire is > 0, 
<p>
2) Northern Spotted Owl Nesting/Roosting Forest <= 800
<p>
3) Cover Type Suitability Index is > 0 and < 800 (areas suitable for treatment should not be associated with high suitability northern spotted owl nesting/roosting habitat).
   </td>
  </tr>
  <tr>

   <td><strong>Identify Wildlife Rich Areas Exposed to Fire</strong>
   </td>
   <td>For a selected area of interest, ForSys results should show areas that have both relatively high native wildlife species richness (fauna) and high severity fire risk
   </td>
   <td>Equal weighting of: 
<p>
1) Probability of Fire Severity (High) 
<p>
2) Wildlife Species Richness 
   </td>
   <td>1) Probability of Fire Severity (High) is > 0 
<p>
2) Wildlife Species Richness is > 0
   </td>
  </tr>
  <tr>

   <td><strong>Threatened/Endangered Species Exposed to Fire</strong>
   </td>
   <td>For a selected area of interest, ForSys results should show areas that have both relatively high threatened/ endangered species richness (fauna) and high severity fire risk
   </td>
   <td>Equal weighting of:
<p>
1) Probability of High Severity Fire
<p>
2) Threatened/Endangered Vertebrate Species Richness
   </td>
   <td>1) Probability of High Severity Fire is > 0 
<p>
2) Threatened/Endangered Vertebrate Species Richness is > 0
   </td>
  </tr>
  <tr>

   <td><strong>Areas Supporting Elevated Aboveground Carbon</strong>
   </td>
   <td>FFor a selected area of interest, ForSys results should show areas with the greatest levels of Total Aboveground Carbon
   </td>
   <td>Equal weighting of:
<p>
   1) Aboveground Live Tree Carbon
<p>
  2) Aboveground Carbon Turnover Time
   </td>
   <td>1) Total Aboveground Carbon > 0 Mg C/ha
<p>
2) Aboveground Carbon Turnover Time > 0 years
   </td>
  </tr>
  <tr>

   <td><strong>Reduce Fire Risk in Carbon Sinks</strong>
   </td>
   <td>For a selected area of interest, show areas with the greatest levels of Total Aboveground Carbon and elevated probability of high severity fire.
   </td>
   <td>Equal Weighting of:
<p>
1) Probability of High Severity Fire
<p>
2) Total Aboveground Carbon
<p>
3) Aboveground Carbon Turnover Time 
   </td>
   <td>1) Probability of High Severity Fire > 0, 
<p>
2) Total Aboveground Carbon > 0 Mg C/ha
<p>
3) Aboveground Carbon Turnover Time > 0 years
   </td>
  </tr>
</table>


**Treatment Question Detail for the Central Coast Region**


<table>
  <tr>
   <td><strong>Treatment Goal</strong>
   </td>
   <td><strong>Detail</strong>
   </td>
   <td><strong>Primary Metrics</strong>
   </td>
   <td><strong>Threshold Layers</strong>
   </td>
  </tr>
  <tr>

   <td><strong>High Severity Fire Areas</strong>
   </td>
   <td>For a selected area of interest, ForSys results will identify areas with the highest probability of high severity fire
   </td>
   <td>Probability of Fire Severity (High)
   </td>
   <td>Probability of Fire Severity (High) > 0
   </td>
  </tr>
  <tr>

   <td><strong>Reduce WUI Fire Risk</strong>
   </td>
   <td>For a selected area of interest, ForSys should identify areas for fuels reduction treatment within Wildland Urban Interface (Intermix and Interface/Defense Zone).
   </td>
   <td>Equal Weighting Of: 
<p>
1) Structure Exposure Score
<p>
2) Damage Potential
<p>
3) Probability of Fire Severity (High)
   </td>
   <td>1) Wildland Urban Interface is = "1" and "2"   
<p>
2) Probability of Fire Severity (High) is > "0", 
<p>
3) Structure Exposure Score is not "SES 1", 
<p>
4) WUI Damage Potential is not "0", (and is 1, 2, 3, 4, or 5),  
   </td>
  </tr>
  <tr>

  
   <td><strong>Identify Wildlife Rich Areas Exposed to Fire</strong>
   </td>
   <td>For a selected area of interest, ForSys results should show areas that have both relatively high native wildlife species richness (fauna) and high severity fire risk
   </td>
   <td>Equal weighting of: 
<p>
1) Probability of Fire Severity (High) 
<p>
2) Wildlife Species Richness 
   </td>
   <td>1) Probability of Fire Severity (High) is > 0 
<p>
2) Wildlife Species Richness is > 0
   </td>
  </tr>
  <tr>


   <td><strong>Threatened/Endangered Species Exposed to Fire</strong>
   </td>
   <td>For a selected area of interest, ForSys results should show areas that have both relatively high threatened/ endangered species richness (fauna) and high severity fire risk
   </td>
   <td>Equal weighting of:
<p>
1) Probability of Fire Severity (High) 
<p>
2) Threatened/Endangered Vertebrate Species Richness
   </td>
   <td>1) Probability of Fire Severity (High) is > 0, and 
<p>
2) Threatened/Endangered Vertebrate Species Richness is > 0
   </td>
  </tr>
  <tr>

   <td><strong>Areas with Long Term Carbon Storage</strong>
   </td>
   <td>For a selected area of interest, ForSys results should show areas with relatively elevated tree biomass carbon 
   </td>
   <td>Aboveground Live Tree Carbon
   </td>
   <td>Total Aboveground Carbon > 0 Mg C/ha
   </td>
  </tr>
  <tr>

   <td><strong>Reduce Fire Risk in Carbon Sinks</strong>
   </td>
   <td>What areas support elevated above ground carbon and could be managed to reduce exposure to high severity fire events?
   </td>
   <td>Equal Weighting of:
<p>
1) Probability of Fire Severity (High)
<p>
2) Total Aboveground Carbon 
<p>
3) Aboveground Carbon Turnover Time
   </td>
   <td>1) Probability of Fire Severity (High) > 0, 
<p>
2) Total Aboveground Carbon > 0 Mg C/ha
<p>
3) Aboveground Carbon Turnover Time > 0 years
   </td>
  </tr>
</table>


In future versions of Planscape, we will enable users to choose their own variables directly. That capability is not available at this time. 
