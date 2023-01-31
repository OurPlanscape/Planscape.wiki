# Values

- **Raw Values (RV)**: Numeric data per pixel that describe ecological status, constrained to a range of possible values.
  - Example: Number of large trees, with 0 as the minimum and 100 as the maximum.

- **Normalized Values (NV)**: Raw Values scaled linearly from –1 to 1.
  - Example: For the RV of large trees, 0 large trees is –1, 100 large trees is 1, and the midpoint of 50 is 0.

- **Interpreted Values (IV)**: Raw Values interpreted on the range from –1 to 1, where –1 means "undesirable conditions" and 1 means "desirable conditions".
  - Example: For the RV of large trees, 0 large trees is –1, 1 large tree is 0, and 10 or more large trees is 1.

- **(Un)desired condition**: Undesirable condition and desirable conditions that are assigned as "-1" and "1" based on 1) literature, 2) expert opinion, 3) available data
  - Other name: target condition, reference condition

# Conditions and Scores

## Condition
A description of what's being measured on the landscape. A condition has a name and a condition level.

## Condition Level

Either Ecosystem, Pillar, Element, or Metric
- Metric: measured condition of the landscape
  Examples: large trees, probability of high-severity fire

- Element: average or minimum (depending on the element) for the metrics in that element while weighing all metrics equally.
  Examples: forest composition, fire severity

- Pillar: average of elements in that pillar, weighing all elements equally
  Examples: carbon sequestration, fire-adapted communities

- Ecosystem: average of all pillars, weighing all elements equally


## Condition Score
A set of Raw Values or Interpreted Values associated with a condition. 
Raw Values are available only for metrics. There are several kinds of condition scores:

- **Basic Score** :
  - Current conditions
    - Raw value with [min, max] - metrics only.  Example: flame length [0, 10 meters].
    - Interpreted value – metrics, elements, pillars
  - Future conditions
    - Not displayed to users
   

- **Derived Scores** : Computed from both Current and Future Interpreted Values
  - **Individual scores (AMPT)**: informs _how_ to treat.
    - Adapt: bad now, good later (but needs treatment to make sure it's good later)
    - Monitor: good all around
    - Protect: good now, bad later
    - Transform: bad all around
    - Computed from the distance to the four corners of the [-1, 1] square (current score on x axis, future score on y axis)
    - Other names: strategy score

  - **Benefit score**: Combination of Adapt/Protect.  Recommends treatment option based on land condition.
      Adapt suggests treatments to take an area in poorer condition into a better state.
      Protect suggests treatments to keep an area currently in good condition that way into the future.
      - Explanation: informs _where_ to treat, most actionable score, most helpful at the HUC/ecosystem level
      - The higher of the adapt, protect score, rescaled to [-1, 1] range

  - **Performance score**: Informs _why_ to treat by explaining the impact
    - Rescaled average of Monitor and Current scores
    - Other names: evaluation score, pre-treatment score, post-treatment score
    - Name for the delta: performance delta, treatment impact

# Planning

- **Region**: One of the four regions according to the Regional Resource Kit (RRK).  Note this is different than a USFS region.
  - The official RRK names are Sierra Cascade Inyo, North Coast Inland, Coastal Inland, and Southern California.

- **Plan**: A plan has a corresponding planning area. A user can create multiple plans in the same region.
  A plan contains the planning area, multiple scenarios as well as all the projects, treatments and activities 
  associated with the planning areas.

- **Planning area**: A relatively large area that needs treatment. 
  A user can create many scenarios on the same planning areas - a planning area may have many scenarios.

- **[Aspatial] Scenario**: A scenario is created by user identifying certain management objectives and constraints
  for a planning area. This information will then be fed into ForSys to generate projects. A scenario has many projects.
  - **Objective**: A pillar, element, or metric or "fire risk" used in prioritizing projects.

  - **Constraint**: Constraints for the planning algorithm, e.g., exclude private land or stop when hit a budget maximum.

- **Project** : A project is an area prioritized by ForSys based on a user defined scenario
  (objective + constraints). A project can have multiple treatments.
  - ITS ([Interagency tracking system](https://wildfiretaskforce.org/wp-content/uploads/2022/05/WFR-TF-Tracking-System-Plan-V1.pdf)) 
    definition: Largest discrete unit used for planning and implementation purposes; a project may be
    comprised of one or more treatments. Some areas within the project may not receive treatment.
    The spatial extent of a project is represented by a map polygon in the tracking system geodatabase.
  - Alternative names: project area

- **Treatment**: A treatment is a land management approach prescribed by the land manager,
  e.g. Broadcast Burn, Fuel Reduction, Fuel Break, Road Way Clearance. A project can have
  many treatments that either happen at the same time in different sub-project regions 
 (e.g. mechanical thinning at various spots) or have different treatments happen serially (e.g. mechanical thinning then prescribed burn).
  - ITS definition: The application of one or more land management activities in order to 
    achieve one or more natural resource objectives within the project area. 
    The spatial extent of a treatment is represented by a polygon in the tracking system geodatabase.

- **[Aspatial] Activity**: A specific task when it comes to implementation (e.g. prescribed burn, hand thinning, mastication).
  - ITS definition: Application of a spatially and temporally discrete land management prescription in order to complete a treatment. An
    Activity is represented by an attribute table associated with a treatment map polygon in the tracking system geodatabase.

# ForSys

- **Project parameters** – the parameters that patchmax uses to generate project areas
- **Project area set** – the project areas from the patchmax output
- **Prioritization parameters** – the parameters that ForSys uses to prioritze projects (a subset of project parameters)
- **Scenario set** – a set of 66 scenarios generated by Forsys given Prioritization parameters
- **Scenario** – one of the 66 scenarios generated by Forsys given prioritization parameters (i.e. an instance of prioritization parameter values)


