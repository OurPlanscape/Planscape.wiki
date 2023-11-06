# Stands & Metric Layers

Planscape and Forsys utilizes the RRK datasets to run it's scenarios. These layers are available in raster form and need to be loaded in the database, for us to calculate the metrics used by Planscape.

## Rationale

To keep our Forsys runs short, we decided to cache everything we could cache before-hand. All of the data is pre-calculated by a series of scripts, allowing our Forsys runs to focus just on fetching the pre-calculated data.

There are a few important tables that needs to be populates:

1. `stands_stand` (`stands/models.py::Stand`)
1. `stands_standmetric` (`stands/models.py::StandMetric`)
1. `conditions_basecondition` (`conditions/models.py::BaseCondition`)
1. `conditions_condition` (`conditions/models.py::Condition`)
1. `conditions_conditionraster` (`conditions/models.py::ConditionRaster`)

The `stands_stand` stores information about our planning subdivisions, the stands. Each stand is a hexagon, created by `ST_HexagronGrid` function in PostGIS. The `stands_standmetric` table has a foreign key to `stands_stand` and represents a list of metrics for a given condition in that stand. Each row stores the `min`, `avg`, `max`, `count` and `sum` for that stand. 

## How to load the data

We have a list of Django management commands in order to load this data. They should be run in order:

1. Create Stands (this is a simple SQL function - we need to create the management command);
1. Load Conditions;
2. Load Rasters;
3. Load Metrics v2;

All of these commands and functions takes up several parameters, allowing you to tweak how you want to run it.

### Create Stands

### Load Conditions

### Load Rasters

### Load Metrics v2
