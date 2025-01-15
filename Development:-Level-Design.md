wip
## Basic Level Setup

All stages are separated into two parts:
1. **Static** - Contains level data that is shared by all stages in an Act. See _**Creating Static.tscn**_ below.

1. **Act** - Contains specific level data for each stage.

Inside of Act:

* **CullingMap** - Contains StageTriggers that determine when certain Sections are activated or deactivated. You don't need to add this if you don't have multiple object sections. StageTriggers are also discussed more in their own section below.

* **Sections** - Stores the objects contained in each section of the level. These nodes typically have a Culling Trigger attached to them, and get activated and deactivated by the StageTriggers in CullingMap.

## Creating Static.tscn
_**Static.tscn**_ contains all the level data that is shared between different variants of an Act. This includes:

* Collision
* Level Geometry
* Paths
* Cameras
* Background Music
* World Environment Settings
* Environment Effects (Such as PlanarReflections)

To create a Static.tscn, follow these steps:

1. Under the Scene menu, click New Scene.
1. Add a new Node3D and rename it to Static.
1. Select Static and add StageSettings.cs in the inspector.
1. Instance Collision.tscn. Creating Collision.tscn has its own section.
1. Create a new Node3D called Visuals. Import the level geometry as children of Visuals. Add a Culling Map as needed.
1. Create a new Node3D and rename it to Paths. Add Path nodes as children of Paths. Add PathTriggers as needed. 
1. Add a WorldEnvironment node and set its Environment resource to the level's environment resource. 
1. Create a new Node3Dand rename it to Camera. Add CameraTriggers as needed.