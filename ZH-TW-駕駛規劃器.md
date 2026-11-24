<!-- CARROT:GENERATED schema="1" locale="zh-tw" group="CRUISE_GAP" param="DrivingPlannerMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 駕駛規劃器

**選單:** 駕駛控制 \> 巡航與車距 \> 車距

---

<!-- CARROT:SETTING:BEGIN DrivingPlannerMode -->
<a id="DrivingPlannerMode"></a>

## 駕駛規劃器

`DrivingPlannerMode`

下次行程生效。上游模式使用視覺、跟車與巡航上限決定加速度，並跟隨模型轉向。純視覺模式以鏡頭模型和視覺前車規劃，保留巡航上限；使用原廠巡航時僅提供視覺橫向。

<!-- CARROT:AUTO:BEGIN DrivingPlannerMode -->
<!-- CARROT:AUTO:SOURCE facts="ae9ed963e835ecd0f56c4c24cdb68005ccda61a168c182f9deb6c8a2b43c7952" semantic="3b684995edeefc159a94a34274a29bf4f2b0d6ec8735dc87db97d54ecb174579" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **型別:** 選擇
- **預設值:** CarrotPlanner (`0`)
- **範圍:** CarrotPlanner (`0`) ~ 純視覺端到端（實驗） (`2`)
- **步長:** `1`
- **選項:** `0` CarrotPlanner, `1` openpilot Autospeed, `2` 純視覺端到端（實驗）
- **選單:** 駕駛控制 \> 巡航與車距 \> 車距
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END DrivingPlannerMode -->

<!-- CARROT:MANUAL:BEGIN DrivingPlannerMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END DrivingPlannerMode -->

<!-- CARROT:SETTING:END DrivingPlannerMode -->
