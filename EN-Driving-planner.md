<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="DrivingPlannerMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Driving planner

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN DrivingPlannerMode -->
<a id="DrivingPlannerMode"></a>

## Driving planner

`DrivingPlannerMode`

Applies on the next drive.

<!-- CARROT:AUTO:BEGIN DrivingPlannerMode -->
<!-- CARROT:AUTO:SOURCE facts="2af3aceb443a6beb6c725beba8734af06a894ebc102546b9be1ccc75e368f7b0" semantic="3b684995edeefc159a94a34274a29bf4f2b0d6ec8735dc87db97d54ecb174579" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** CarrotPlanner (`0`)
- **Range:** CarrotPlanner (`0`) ~ Vision-only E2E (experimental) (`2`)
- **Step:** `1`
- **Options:** `0` CarrotPlanner, `1` openpilot Autospeed, `2` Vision-only E2E (experimental)
- **Menu:** Driving \> Cruise & Gap \> Follow Gap
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END DrivingPlannerMode -->

<!-- CARROT:MANUAL:BEGIN DrivingPlannerMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END DrivingPlannerMode -->

<!-- CARROT:SETTING:END DrivingPlannerMode -->
