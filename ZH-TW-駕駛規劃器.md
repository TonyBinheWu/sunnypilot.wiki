<!-- CARROT:GENERATED schema="1" locale="zh-tw" group="CRUISE_GAP" param="DrivingPlannerMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 駕駛規劃器

**選單:** 駕駛控制 \> 巡航與車距 \> 車距

---

<!-- CARROT:SETTING:BEGIN DrivingPlannerMode -->
<a id="DrivingPlannerMode"></a>

## 駕駛規劃器

`DrivingPlannerMode`

下次行程生效。上游模式使用視覺、跟車與巡航上限決定加速度，並跟隨模型轉向。

<!-- CARROT:AUTO:BEGIN DrivingPlannerMode -->
<!-- CARROT:AUTO:SOURCE facts="f9c0ccccab4c0ed330032097da754fc0f3d2d60b51afb3ce39af06a528baf448" semantic="3494c7c75b730e76eb58fd11220f83d946591f9cad5f0ba9154b2c8f2ae2c08d" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **型別:** 選擇
- **預設值:** CarrotPlanner (`0`)
- **範圍:** CarrotPlanner (`0`) ~ openpilot Autospeed (`1`)
- **步長:** `1`
- **選項:** `0` CarrotPlanner, `1` openpilot Autospeed
- **選單:** 駕駛控制 \> 巡航與車距 \> 車距
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END DrivingPlannerMode -->

<!-- CARROT:MANUAL:BEGIN DrivingPlannerMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END DrivingPlannerMode -->

<!-- CARROT:SETTING:END DrivingPlannerMode -->
