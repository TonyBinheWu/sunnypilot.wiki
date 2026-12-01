<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_LANECHANGE" param="LaneChangeBsd" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 变道盲点监测 (BSD)

**菜单:** 驾驶控制 \> 转向 \> 变道 (自动转向)

---

<!-- CARROT:SETTING:BEGIN LaneChangeBsd -->
<a id="LaneChangeBsd"></a>

## 变道盲点监测 (BSD)

`LaneChangeBsd`

目标侧盲区警示亮起时，各设置都会暂缓变道。已启用且受支持的角雷达还须确认该侧净空。警示解除后，-1 跳过警示延时，0 允许驾驶员在延时期间向同侧施加方向盘力矩重试，1 等延时结束后再尝试。

<!-- CARROT:AUTO:BEGIN LaneChangeBsd -->
<!-- CARROT:AUTO:SOURCE facts="48831885b1c785ac697d72cec09468c8536abbc8fd183d81e85b5fdb80ca2c01" semantic="20ce0fd44bb2044379d5384c8fd2309462fcf5e44a8ed1acd15c363e66e37a02" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `0`
- **范围:** `-1` ~ `1`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 转向 \> 变道 (自动转向)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LaneChangeBsd -->

<!-- CARROT:MANUAL:BEGIN LaneChangeBsd -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END LaneChangeBsd -->

<!-- CARROT:SETTING:END LaneChangeBsd -->
