<!-- CARROT:GENERATED schema="1" locale="zh-tw" group="STEER_FEEL" param="LowSpeedRadarGuard" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 低速近距雷達輔助

**選單:** 駕駛控制 \> 轉向 \> 轉向手感

---

<!-- CARROT:SETTING:BEGIN LowSpeedRadarGuard -->
<a id="LowSpeedRadarGuard"></a>

## 低速近距雷達輔助

`LowSpeedRadarGuard`

時速 15 公里以下，前方雷達連續確認接近目標時，限制 openpilot 縱向控制的正加速度。側方有目標或雷達失效時，暫緩新的自動轉彎請求。這些訊號無法量測牆面淨距。

<!-- CARROT:AUTO:BEGIN LowSpeedRadarGuard -->
<!-- CARROT:AUTO:SOURCE facts="ba33e5f02f52899378fa55742cc19a01d200cf20b6b9ad994bb3f4f76577a055" semantic="2daf7c8d9946d5aba8152c1a68abb9c8ea0a70692d3a23d8a390eb3222389f13" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **型別:** 開關
- **預設值:** `0`
- **範圍:** `0` ~ `1`
- **選單:** 駕駛控制 \> 轉向 \> 轉向手感
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LowSpeedRadarGuard -->

<!-- CARROT:MANUAL:BEGIN LowSpeedRadarGuard -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END LowSpeedRadarGuard -->

<!-- CARROT:SETTING:END LowSpeedRadarGuard -->
