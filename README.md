# FieldLab Pro

Windows용 2D·3D 전자기장 시뮬레이터입니다. 도체와 유전체를 배치하고 여러 파장의 빛을 동시에 쏜 뒤, 원하는 위치의 전기장과 자기장을 복소수로 확인할 수 있습니다.

**[Windows 설치 파일 다운로드](https://github.com/gamja-a11y/FieldLab/releases/download/v3.3.0/FieldLab-Pro-Setup-3.3.0.exe)** · [예제 11개](https://github.com/gamja-a11y/FieldLab/releases/download/v3.3.0/FieldLab-Examples-3.3.0.zip) · [한국어 사용 설명서](FieldLab_Guide_KO.txt) · [SHA-256](https://github.com/gamja-a11y/FieldLab/releases/download/v3.3.0/SHA256SUMS.txt)

버전 3.3.0 · Windows 10/11 x64 · .NET Framework 4.5 이상 · 한국어

## 처음 실행하기

1. 기존 FieldLab을 종료하고 위의 설치 파일을 실행합니다. 현재 사용자 계정에 설치되며, 이전 버전이 있으면 같은 경로에 업데이트됩니다. 설치 파일에는 디지털 서명이 없습니다.
2. FieldLab을 실행한 후 **F9**를 눌러 3D CAD를 엽니다.
3. **예제 → 회전 결정과 링**을 선택하고 **F5**로 계산을 등록합니다.
4. **F10**으로 대기열을 열고 완료된 결과를 두 번 클릭합니다. 532 nm와 650 nm를 번갈아 선택하고 지도를 클릭하면 해당 셀의 복소장이 표시됩니다.

![회전 결정과 도체 링에 532 nm와 650 nm를 함께 입사시킨 3D 계산 결과](docs/FieldLab-Pro-3.3.0.png)

위 그림은 각 축의 격자 수를 두 배로 늘린 146 × 98 × 74셀 예제입니다. 두 파장 지도의 색 범위는 서로 다릅니다.

## 예제 고르기

예제 ZIP을 먼저 압축 해제하세요. 2D 설계는 주 화면에서, 3D 설계는 F9 창에서 엽니다.

| 해 보고 싶은 실험 | 예제 파일 |
| --- | --- |
| 두 점광원 간섭과 서로 다른 파장 | Interference.fieldlab, TwoWaves.fieldlab |
| 검출기 배열과 측정점 비교 | DetectorArray.fieldlab, Probes.fieldlab |
| 초타원 산란 | Superellipse.fieldlab |
| 이방성 결정과 도체 링의 격자 비교 | Crystal.fl3d, Crystal2x.fl3d |
| 완전도체 이중 슬릿과 비틀린 입체 | Slits.fl3d, Loft.fl3d |
| 텐서 재료와 STL 가져오기 | Coupled.flmat3, Cut.stl |

재료 파일은 **재료 텐서 → 파일 열기**, STL은 **입체 추가 → STL 가져오기**에서 선택합니다. 예제 STL의 단위는 μm입니다.

## 계산할 때 참고하세요

- 주 화면의 F5는 2D 계산입니다. 서로 다른 파장의 동시 시간영역 계산은 F9에서 실행합니다. 최대 64개 광원과 12개 파장을 지원합니다.
- F9는 CPU로 계산합니다. εr와 μr는 실수 대칭 양의 정부호, σ는 대칭부가 양의 준정부호인 실수 3×3 행렬을 사용합니다.
- 대기열 창을 닫아도 앱이 열려 있으면 계산이 계속됩니다. 앱 종료로 중단된 작업은 다음 실행 시 처음부터 다시 계산됩니다.
- 정량 분석에 사용하기 전에 격자 간격, 계산 시간과 외곽 흡수층 두께에 따른 수렴을 확인하세요. Windows 실기 설치 및 조작 검증은 아직 진행하지 않았습니다.

이 저장소에는 설치 파일, 사용 설명서와 예제를 배포합니다. 소스 코드는 공개하지 않습니다.
