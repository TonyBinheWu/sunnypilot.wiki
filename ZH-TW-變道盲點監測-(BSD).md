<!-- CARROT:GENERATED schema="1" locale="zh-tw" group="STEER_LANECHANGE" param="LaneChangeBsd" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 變道盲點監測 (BSD)

**選單:** 駕駛控制 \> 轉向 \> 變道 (自動轉向)

---

<!-- CARROT:SETTING:BEGIN LaneChangeBsd -->
<a id="LaneChangeBsd"></a>

## 變道盲點監測 (BSD)

`LaneChangeBsd`

目標側盲點警示亮起時，各設定都會暫緩變換車道。已啟用且受支援的角雷達也要確認該側淨空。警示解除後，-1 略過警示保留時間，0 允許駕駛在保留期間向同側施加方向盤扭矩重試，1 等保留時間結束後再嘗試。

<!-- CARROT:AUTO:BEGIN LaneChangeBsd -->
<!-- CARROT:AUTO:SOURCE facts="a29db30b5492717a3e63c05bc104fffcebff8854aad7186ab6e6ed3e71fa8c8b" semantic="20ce0fd44bb2044379d5384c8fd2309462fcf5e44a8ed1acd15c363e66e37a02" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **型別:** 分段選擇
- **預設值:** `0`
- **範圍:** `-1` ~ `1`
- **步長:** `1`
- **選單:** 駕駛控制 \> 轉向 \> 變道 (自動轉向)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LaneChangeBsd -->

<!-- CARROT:MANUAL:BEGIN LaneChangeBsd -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 運作方式

選定值會依下列方式改變行為。

- `0` — 偵測 BSD（允許駕駛施加轉向扭矩）
- `1` — 阻擋駕駛施加轉向扭矩
- `-1` — 忽略 BSD
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用方式

在車道線清楚且附近無車流處測試，確認打方向燈後的等待、車道檢查及完成時機。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 補充說明

BSD 無法取代駕駛對盲點及後方車流的檢查。請參閱[變換車道說明（英文）](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/lane-change.md)。
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END LaneChangeBsd -->

<!-- CARROT:SETTING:END LaneChangeBsd -->
