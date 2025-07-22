<table>
  <tr>
   <td><strong>Revision</strong>
   </td>
   <td><strong>1.8</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Issue Date</strong>
   </td>
   <td><strong>July 22, 2025</strong>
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


## Planscape Application

Planscape is a free, open source web based software application, built on tools and data provided by state and federal governments. 

Planscape gives you an opportunity to explore datasets, and identify optimal treatment areas. 

At a high level, you will use Planscape to perform the following tasks:


![PlanscapeTasks](https://github.com/OurPlanscape/Planscape/assets/154492566/825e06e6-4ae6-485b-9acc-324c36981237)

Fig1: Planscape Tasks

When you launch Planscape, you are considered as a Guest User. You can explore the maps as a guest user. When you want to create and save plans and scenarios, you will need to create a Planscape Account. To get started with Planscape, go to https://app.planscape.org


# 🗺️ Map Viewer

The Map Viewer provides interactive visualization tools to explore datasets relevant to scenario planning. It features two primary tabs for data interaction: **Data Layers** and **Base Layers**.

![Data Layers Screenshot](https://github.com/user-attachments/assets/5e0dd08c-8c34-407b-924f-049584cf4b71)

### 📑 Data Layers

Data Layers are thematic datasets that vary in spatial extent. These layers represent dynamic data used in scenario planning workflows.

- Use the **search bar** to filter datasets by keywords.
- Only one Data Layer can be displayed at a time per map view.



---

### 🗺️ Base Layers

Base Layers are vector datasets that provide context for planning decisions. These include:

- Ownership boundaries  
- Disturbance history  
- Planning regions or administrative boundaries  

Only one Base Layer (boundary) can be shown at a time per map view.

---

### 🧭 Map Controls

![Map Controls Screenshot](https://github.com/user-attachments/assets/22267650-d36a-4b40-b7b2-2bc85ecc9f18)

The control bar at the top of the map allows you to manage how maps are displayed:

- **Base Map Selectors**: Toggle between different base maps (e.g., satellite, terrain).
- **View Layout Toggle**: Choose between 1, 2, or 4 map views simultaneously.
- **Opacity Slider**: Adjust the visibility of Data Layers across all map views.

---

### ✏️ Create a Planning Area

![Create Planning Area Screenshot](https://github.com/user-attachments/assets/53ffb345-226b-4de6-8ccb-070113f2106c)

You can define your planning region in two ways:

1. **Upload a polygon** file (e.g., GeoJSON or shapefile).
2. **Draw directly on the map** using tools located on the far-right panel.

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

 > * The default treatment cost is $2470/acre. You can modify it. If you know your treatment type and cost, you can enter the cost directly. This is an average across the state and across treatment types. We recommend that you modify it to a more accurate number for your plan.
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
