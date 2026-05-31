# inianDMeter2

inianDMeter2는 Windows용 비공식 전투 미터입니다. 게임 네트워크 이벤트를 기반으로 전투 DPS, 보스 체력, 파티/포스 구성, 전투 기록, 스킬 상세, 숙제표를 표시합니다.

> 이 프로젝트는 비공식 도구이며 게임사와 관련이 없습니다. 사용자는 게임 이용약관과 지역별 규정을 직접 확인한 뒤 사용해야 합니다.

## 주요 기능

- 실시간 DPS / 파티 / 포스 카드 표시
- 보스 체력바, 전투 시간, 기여도 표시
- 전투 기록 저장 및 상세 분석
- 플레이어별 스킬 상세, 타임라인, 타격 로그 표시
- 던전, 보스, 문지기 정예몹, 훈련용 허수아비 감지
- 카드만 보기 창, 항상 위 고정, 단축키, UI 배율/색상/투명도 설정
- 숙제표 및 감지된 로컬 캐릭터 기준 숙제 보기
- 선택형 미터기 사용 공유/조회, 자동 전송, 신고 조회 기능
- 진단용 패킷/이벤트 로그 저장

## 요구 사항

- Windows 10/11 x64
- .NET 8 SDK
- PowerShell
- 패킷 캡처 드라이버: Npcap 권장

Npcap이 없으면 패킷 캡처가 정상 동작하지 않을 수 있습니다.

## 프로젝트 구조

```text
src\inianDMeter2.App           WPF UI, 설정창, 전투기록창, 숙제창
src\inianDMeter2.Core          전투 모델, 세션, 기록, 카탈로그 로직
src\inianDMeter2.NativeBridge  네이티브 패킷 엔진과 C# 사이의 브리지
src\inianDMeter2.Diagnostics   진단용 앱
native\PacketEngine2           C/C++ 패킷 캡처 및 파서
docs                           개발/분석 문서
scripts                        배포 및 검증 스크립트
assets                         원본/보조 에셋
```

## 런타임 데이터

사용자 설정, 전투 기록, 진단 로그는 실행 파일 옆이 아니라 `%APPDATA%\inianDMeter2` 아래에 저장됩니다.

```text
%APPDATA%\inianDMeter2\combat_records
%APPDATA%\inianDMeter2\diagnostics
%APPDATA%\inianDMeter2\reports
```

진단 로그에는 패킷 분석에 필요한 정보가 포함될 수 있으므로 공유 전 내용을 확인하세요.

## 개인정보 및 동의

앱은 첫 실행 시 사용 동의 창을 표시합니다. 선택 기능은 설정에서 끄거나 켤 수 있습니다.

- 미터기 사용 공유/조회
- 자동 전송
- 신고 조회
- 진단 로그 저장

파티원 정보는 공개 표시가 아니라 기능 제공 및 통계 목적의 비공개 데이터로 다루는 것을 기준으로 합니다. 신고 조회 결과는 외부 신고 정보가 포함될 수 있으며, 허위 신고 가능성이 있으므로 참고용으로만 사용해야 합니다.

## 개발 기준

- 던전, 보스, 맵코드는 확인된 샘플만 등록합니다.
- 보스/소환수/기믹 피해는 플레이어 DPS에 섞이지 않도록 관리합니다.
- 알 수 없는 고체력 대상이 확인된 보스를 덮어쓰지 않도록 합니다.
- 체력과 피해량은 임의로 보정하지 않고, 보정/추정이 필요한 경우 UI에서 구분합니다.
- 런타임 에셋은 앱 내부 `Data`, `UiAssets` 기준으로 해석합니다.

## 문서

세부 개발 문서는 `docs` 폴더에 있습니다.

- `docs\ARCHITECTURE.md`
- `docs\DEPLOYMENT.md`
- `docs\SETTINGS_AND_RELEASE.md`
- `docs\COMBAT_TRACKING.md`
- `docs\RECORDS_AND_SKILLS.md`
- `docs\GAME_DB_KOREAN_MANAGEMENT.md`

## 라이선스

현재 저장소에는 별도 라이선스 파일이 포함되어 있지 않습니다. 공개 배포 전에 `LICENSE` 파일을 추가하는 것을 권장합니다.
