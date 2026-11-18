<!-- CARROT:GENERATED schema="1" locale="ko" group="SYS_NET" param="HotspotOnBoot" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 부팅시 핫스팟켜기

**메뉴:** 시스템 \> 네트워크·지도

---

<!-- CARROT:SETTING:BEGIN HotspotOnBoot -->
<a id="HotspotOnBoot"></a>

## 부팅시 핫스팟켜기

`HotspotOnBoot`

USIM이 준비되고 이동통신 데이터가 연결되면 저장된 Wi-Fi 핫스팟을 자동으로 켜고 인터넷을 공유합니다. 수동 끄기는 이번 부팅 동안 자동 시작을 일시 정지합니다.

<!-- CARROT:AUTO:BEGIN HotspotOnBoot -->
<!-- CARROT:AUTO:SOURCE facts="1d52ce16a17fab84a2fc4f06123eeec4b1511523aaf94d0bb5cb7377174917e6" semantic="483a8e450bc5248e62520b76fc55c79fad20bff0753ad2f7a1540169a0b7c434" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 시스템 \> 네트워크·지도
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END HotspotOnBoot -->

<!-- CARROT:MANUAL:BEGIN HotspotOnBoot -->
<!-- CARROT:REVIEW reviewed-for="f60b11ad1a9e01c9a2140827ce36a15ff5fc686b902d45a7c578afb846582f96" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

- **켜짐:** 장치 부팅 후 사용 가능한 셀룰러 연결로 핫스팟 자동 시작을 요청합니다.
- **꺼짐:** 부팅 시 핫스팟을 자동으로 켜지 않습니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

네트워크 연결 상태에서 변경하고, 다음 연결 또는 지도 화면에서 적용 결과를 확인합니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

<!-- CARROT:NOTICE level="NOTE" -->
> [!NOTE]
> USIM과 셀룰러 네트워크를 사용할 수 있는 장치에서만 자동 핫스팟 시작이 가능합니다.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END HotspotOnBoot -->

<!-- CARROT:SETTING:END HotspotOnBoot -->
