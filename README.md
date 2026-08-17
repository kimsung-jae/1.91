# 보글사다리 V1.9 SHORT16 + 독립 SHADOW 검증기

## 실전 엔진
- V1.9 AUTO-RANGE 계열을 최근 최대 16회 입력으로 제한합니다.
- 후보 학습길이는 12~16회입니다.
- 실전 저장 history도 최대 16회만 유지합니다.
- 화면에는 4개 조합 중 1개를 제외한 삼치기 1세트만 표시합니다.

## 독립 SHADOW 수집
- BEPICK API에서 받은 결과를 `shadow_history`에 별도로 최대 5,000회 누적합니다.
- SHADOW 데이터는 `FlowCore.analyze()` 또는 `savePending()`에 전달되지 않습니다.
- 즉 SHADOW가 100회, 1,000회 쌓여도 현재 추천에는 0회 반영됩니다.

## 최근 10회 검증 버튼
- 버튼을 누른 시점에만 SHADOW 데이터를 읽습니다.
- 최근 10개 대상 회차마다 그 회차의 실제값을 학습에서 제외합니다.
- 대상 직전 최대16개만 V1.9 SHORT 엔진에 넣어 예측한 뒤 실제 결과와 비교합니다.
- `9/10 = 90.0%` 및 ○/×, 회차별 제외값/실제값/선택 학습길이를 표시합니다.
- 이전 10회 성적도 참고로 표시합니다(데이터가 충분할 때).
- 검증 결과는 다음 픽, 가중치, 학습창 선택, 실전 통계에 절대 반영하지 않습니다.

## 백업/초기화
- 백업 JSON에 실전 최근16과 SHADOW 누적을 함께 저장합니다.
- `SHADOW 검증데이터만 초기화` 버튼은 SHADOW만 지우며 실전 데이터/승률은 유지합니다.
- 전체 데이터 초기화는 둘 다 삭제합니다.

## APK 빌드
GitHub에 소스를 올리면 Actions의 `Build Android APK`가 실행됩니다.
Artifact: `BubbleV19Short16Shadow-debug-apk`

패키지: `com.bubbleladder.autorange80short16shadow`
