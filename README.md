# FieldLab Pro 3.4.0 · 안정 버전

**English** · [Stable 3.4.0](https://github.com/gamja-a11y/FieldLab/releases/tag/v3.4.0) | [Preview 16](docs/P16.md) fixes stale version labels and supports absolute error against dark reference fields. [Preview 15](docs/P15.md) adds F6 JSON and log–log plots. The 2D vacuum control reached order 2.00447 at 32–64 PPW. An archived 3D aperture study reached 1.900 at 50–100 PPW. All 44 corrected Meep comparisons met the joint error and symmetry screen.

Windows용 2D·3D 전자기장 시뮬레이터입니다. 도체와 유전체를 배치하고 여러 파장의 빛을 동시에 입사시킨 뒤, 원하는 위치의 전기장과 자기장을 복소수로 확인할 수 있습니다.

**[Windows 설치 파일 다운로드](https://github.com/gamja-a11y/FieldLab/releases/download/v3.4.0/FieldLab-Pro-Setup-3.4.0.exe)** · [예제 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.4.0/FieldLab-Examples-3.4.0.zip) · [한국어 사용 설명서](FieldLab_Guide_KO.txt) · [SHA-256](https://github.com/gamja-a11y/FieldLab/releases/download/v3.4.0/SHA256SUMS.txt)

Windows 10/11 x64 · .NET Framework 4.5 이상 · 한국어

## [3.5.0 Preview 16 · 버전 표시 및 0 기준장 수정](https://github.com/gamja-a11y/FieldLab/releases/tag/v3.5.0-preview16)

[설치 파일](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview16/FieldLab-Pro-Setup-3.5.0-preview16.exe) · [무설치 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview16/FieldLab-Pro-Portable-3.5.0-preview16.zip) · [예제](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview16/FieldLab-Examples-3.5.0-preview16.zip) · [변경 안내](docs/P16.md) · [SHA-256](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview16/SHA256SUMS.txt)

6개 언어의 창 제목과 도움말 표기를 바로잡았습니다. F6에서 0에 가까운 기준장의 절대 RMS를 계산하고 상대 오차는 비워 둡니다.

## [3.5.0 Preview 15 · 격자 수렴 보고서](https://github.com/gamja-a11y/FieldLab/releases/tag/v3.5.0-preview15)

[설치 파일](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview15/FieldLab-Pro-Setup-3.5.0-preview15.exe) · [무설치 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview15/FieldLab-Pro-Portable-3.5.0-preview15.zip) · [예제](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview15/FieldLab-Examples-3.5.0-preview15.zip) · [사용법과 검증표](docs/P15.md) · [SHA-256](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview15/SHA256SUMS.txt)

F6 기준장 비교에서 첫 격자부터 오차와 실행 정보를 JSON으로 저장하고 로그–로그 그래프를 만들 수 있습니다. F10에서도 두 파일을 자동으로 저장합니다.

[44건 비교표](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview15/Meep44-P15.csv) · [격자별 수치](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview15/Aperture-P15.csv) · [전체 JSON](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview15/Benchmarks-P15.json) · [변경 이력과 한계](CHANGELOG.md) · [인용 정보](CITATION.cff)

<details>
<summary>이전 미리보기 및 사용 안내 · Earlier releases and guides</summary>

## [3.5.0 Preview 14 · 고해상도 수렴 시험과 기준장 오차 범위](https://github.com/gamja-a11y/FieldLab/releases/tag/v3.5.0-preview14)

[Windows 설치 파일](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview14/FieldLab-Pro-Setup-3.5.0-preview14.exe) · [무설치 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview14/FieldLab-Pro-Portable-3.5.0-preview14.zip) · [예제 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview14/FieldLab-Examples-3.5.0-preview14.zip) · [한국어 사용법](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview14/FieldLab_Guide_KO.txt) · [SHA-256](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview14/SHA256SUMS.txt) · [사용법과 검증 결과](docs/P14.md)

F6에서 최대 100 PPW로 진공 평면파 또는 2D 설계를 비교할 수 있습니다. 기준장 CSV에 점별 오차 한계를 넣으면 절대 RMS와 관측 차수의 범위도 확인할 수 있습니다. [검증 예제 그래프](docs/Bounds-P14.png)

## [3.5.0 Preview 13 · 기준장 오차와 수렴 차수](https://github.com/gamja-a11y/FieldLab/releases/tag/v3.5.0-preview13)

[Windows 설치 파일](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview13/FieldLab-Pro-Setup-3.5.0-preview13.exe) · [무설치 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview13/FieldLab-Pro-Portable-3.5.0-preview13.zip) · [예제 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview13/FieldLab-Examples-3.5.0-preview13.zip) · [한국어 사용법](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview13/FieldLab_Guide_KO.txt) · [SHA-256](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview13/SHA256SUMS.txt) · [사용법과 검증 결과](docs/P13.md)

F6의 **기준장 오차와 수렴 차수**에서 진공 평면파 해 또는 직접 불러온 복소장 CSV와 계산 결과를 비교하세요. 파일 잠금 때문에 실행 파일이 교체되지 않을 때 설치 목록만 새 버전으로 바뀌던 문제도 수정했습니다. [실행 화면](docs/Order-P13.png)

## [3.5.0 Preview 12 · 복소장 격자 수렴](https://github.com/gamja-a11y/FieldLab/releases/tag/v3.5.0-preview12)

[Windows 설치 파일](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview12/FieldLab-Pro-Setup-3.5.0-preview12.exe) · [무설치 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview12/FieldLab-Pro-Portable-3.5.0-preview12.zip) · [예제 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview12/FieldLab-Examples-3.5.0-preview12.zip) · [한국어 사용법](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview12/FieldLab_Guide_KO.txt) · [SHA-256](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview12/SHA256SUMS.txt) · [사용법과 검증 결과](docs/P12.md)

F6 연구실에서 **복소장 격자 수렴**을 열면 현재 2D 설계를 3~8개 해상도에서 계산합니다. 같은 위치의 Ez 또는 Hz를 비교해 진폭과 위상이 격자에 따라 얼마나 바뀌는지 확인하고 CSV와 PNG로 저장할 수 있습니다. [예제 결과 화면](docs/Grid-P12.png)

## [3.5.0 Preview 11 · PEC 공진 재검증과 비틀림 마스크 간격](https://github.com/gamja-a11y/FieldLab/releases/tag/v3.5.0-preview11)

[Windows 설치 파일](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview11/FieldLab-Pro-Setup-3.5.0-preview11.exe) · [무설치 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview11/FieldLab-Pro-Portable-3.5.0-preview11.zip) · [예제 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview11/FieldLab-Examples-3.5.0-preview11.zip) · [한국어 사용법](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview11/FieldLab_Guide_KO.txt) · [SHA-256](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview11/SHA256SUMS.txt) · [사용법과 검증 결과](docs/P11.md)

기존 298·310 THz 피크를 재현하고 PEC 벽의 수치 모드를 추적했습니다. 새 격자에서 관측한 주 모드는 250.146 THz, Q 35.473입니다. 복합 마스크와 비틀린 형상의 최소 간격을 계산하고 역설계 제약에 적용할 수 있습니다.

## [3.5.0 Preview 10 · 근접 공진 Q 검증과 CAD 곡면 간격](https://github.com/gamja-a11y/FieldLab/releases/tag/v3.5.0-preview10)

[Windows 설치 파일](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview10/FieldLab-Pro-Setup-3.5.0-preview10.exe) · [무설치 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview10/FieldLab-Pro-Portable-3.5.0-preview10.zip) · [예제 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview10/FieldLab-Examples-3.5.0-preview10.zip) · [한국어 사용법](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview10/FieldLab_Guide_KO.txt) · [SHA-256](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview10/SHA256SUMS.txt) · [사용법과 검증 결과](docs/P10.md)

- 07에서 근접 모드의 Q를 해석해와 대조하고 격자를 네 단계로 세분했습니다. 3D PEC 예제의 Q 상대오차는 0.0265%, 0.0270%입니다. 측면 개구가 있는 예제는 Meep과의 차이가 0.0566%, 0.0416%였습니다.
- Preview 9의 298.331·309.929 THz 쌍은 독립 검증에서 재현되지 않았습니다. 새 개방 예제는 같은 구조에서 광원을 바꿔 391.759·398.182 THz 쌍을 추적합니다.
- 10에서 기본 CAD 곡면과 STL 사이 간격을 물체별로 표시하고 두 역설계 경로의 후보 검사에 적용합니다. 복합 마스크 등 외접 상자를 쓰는 경우를 표에서 구분합니다.

F9 → 격자 확인 → 연구 도구 → 07 또는 10 → **＋ P10**으로 시작하세요. 3D Yee 예제는 OpenCL FP64 GPU가 필요합니다. 예제는 Examples34/Research360에 있습니다.

## [3.5.0 Preview 9 · 공진 모드 추적과 STL 간격 검사](https://github.com/gamja-a11y/FieldLab/releases/tag/v3.5.0-preview9)

[Windows 설치 파일](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview9/FieldLab-Pro-Setup-3.5.0-preview9.exe) · [무설치 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview9/FieldLab-Pro-Portable-3.5.0-preview9.zip) · [예제 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview9/FieldLab-Examples-3.5.0-preview9.zip) · [한국어 사용법](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview9/FieldLab_Guide_KO.txt) · [SHA-256](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview9/SHA256SUMS.txt) · [사용법과 검증 결과](docs/P9.md)

- 07의 4모드 상한을 제거했습니다. 여러 검출점과 세 측정 구간을 사용해 근접 모드의 Q를 비교합니다. 07-five.flstudy에는 5개 모드, 07-grid.flstudy에는 4단계 격자 추적 예제가 있습니다.
- 10에서 STL의 공유 모서리·꼭짓점 겹침과 물체 사이의 최소 간격을 검사합니다. 518,400개 삼각형으로 자유곡면 역설계와 STL 재입력을 시험했습니다. 기본 형상의 간격은 회전된 외접 상자로 보수적으로 검사합니다.

F9 → 격자 확인 → 연구 도구 → 연구 열기에서 Examples34/Research359를 선택하세요.

## [3.5.0 Preview 8 · 다중 공진 모드 분리와 자유곡면·STL 역설계](https://github.com/gamja-a11y/FieldLab/releases/tag/v3.5.0-preview8)

[Windows 설치 파일](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview8/FieldLab-Pro-Setup-3.5.0-preview8.exe) · [무설치 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview8/FieldLab-Pro-Portable-3.5.0-preview8.zip) · [예제 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview8/FieldLab-Examples-3.5.0-preview8.zip) · [한국어 사용법](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview8/FieldLab_Guide_KO.txt) · [SHA-256](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview8/SHA256SUMS.txt) · [사용법과 검증 결과](docs/P8.md)

- 07에서 공진 신호를 2–4개 감쇠 모드로 분리하고 주파수, Q, 시간 구간에 따른 변화와 격자 경고를 확인할 수 있습니다. 07-four.flstudy는 4개 모드, 07-close.flstudy는 Q가 불안정한 예제입니다.
- 10에서 64개 제어점의 자유형 변형과 STL 꼭짓점별 이동을 함께 최적화합니다. 예제의 검출점 전기장 제곱 평균은 기본 격자에서 8.91%, 세분 격자에서 8.70% 증가했습니다.
- 최적화한 장면은 .fl3d로, 물체별 외형은 바이너리 STL로 저장할 수 있습니다.

F9 → 격자 확인 → 연구 도구 → 연구 열기에서 Examples34/Research358을 선택하세요.

## [3.5.0 Preview 7 · GPU + MPI, 3D 공진 Q와 CAD 형상 역설계](https://github.com/gamja-a11y/FieldLab/releases/tag/v3.5.0-preview7)

[Windows 설치 파일](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview7/FieldLab-Pro-Setup-3.5.0-preview7.exe) · [무설치 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview7/FieldLab-Pro-Portable-3.5.0-preview7.zip) · [예제 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview7/FieldLab-Examples-3.5.0-preview7.zip) · [한국어 사용법](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview7/FieldLab_Guide_KO.txt) · [SHA-256](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview7/SHA256SUMS.txt) · [사용법과 검증 결과](docs/P7.md)

- 06에서 분산 손실 매질을 OpenCL GPU와 MS-MPI로 함께 계산합니다. 단일 PC에서 2·3·4·8개 프로세스로 CPU와 비교했습니다. 여러 물리 노드는 아직 검증하지 않았습니다.
- 07에서 3D CAD 공진기의 광원을 끈 뒤 남는 신호로 지배적인 모드의 Q를 추정합니다. 측정 구간에 따른 Q 변화와 적합 오차를 함께 확인하세요.
- 10에서 여러 물체의 위치·크기·회전·형상 계수를 함께 최적화합니다. 세 물체 예제의 검출점 전기장 제곱 평균은 기본 격자에서 37.84%, 세분 격자에서 8.64% 증가했습니다.

F9 → 격자 확인 → 연구 도구 → 연구 열기에서 Examples34/Research357을 선택하세요. GPU + MPI에는 FP64 OpenCL과 Microsoft MPI 런타임이 필요합니다.

## [3.5.0 Preview 6 · 분산 GPU, 누설 모드와 다중 물체 역설계](https://github.com/gamja-a11y/FieldLab/releases/tag/v3.5.0-preview6)

[Windows 설치 파일](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview6/FieldLab-Pro-Setup-3.5.0-preview6.exe) · [무설치 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview6/FieldLab-Pro-Portable-3.5.0-preview6.zip) · [예제 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview6/FieldLab-Examples-3.5.0-preview6.zip) · [한국어 사용법](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview6/FieldLab_Guide_KO.txt) · [SHA-256](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview6/SHA256SUMS.txt) · [사용법과 검증 결과](docs/P6.md)

- 06에서 Drude·Lorentz 손실 매질을 GPU로 계산하고 CPU와 비교할 수 있습니다. GTX 1660 SUPER의 48×32×26 예제에서 약 6.1배 빨랐습니다. 작은 격자에서는 CPU가 더 빨랐습니다.
- 07에서 누설 모드의 분포와 감쇠를 확인합니다. 원형 단면의 감쇠 오차는 TE 0.68%, TM 3.30%였습니다. 별도 1차원 공진기 예제에서 Q 오차는 0.048%였습니다.
- 10에서 여러 물체의 유전율을 함께 최적화합니다. 두 물체 예제를 F9에서 재계산하자 검출 영역 전기장 제곱 평균이 기본 격자에서 15.84%, 세분 격자에서 14.23% 증가했습니다.

F9 → 격자 확인 → 연구 도구 → 연구 열기에서 Examples34/Research356의 예제를 선택하세요.

## [3.5.0 Preview 5 · CPML, 개방 경계 모드와 CAD 역설계](https://github.com/gamja-a11y/FieldLab/releases/tag/v3.5.0-preview5)

[Windows 설치 파일](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview5/FieldLab-Pro-Setup-3.5.0-preview5.exe) · [무설치 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview5/FieldLab-Pro-Portable-3.5.0-preview5.zip) · [예제 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview5/FieldLab-Examples-3.5.0-preview5.zip) · [한국어 사용법](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview5/FieldLab_Guide_KO.txt) · [SHA-256](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview5/SHA256SUMS.txt)

**F9 → 격자 확인 → 연구 도구**에서 06·07·10을 선택하고 **＋ P5**로 예제를 열거나 **P5 CAD**로 현재 설계를 가져오세요. GPU·MPI의 CPML 및 전도성 손실, 개방 경계 유도 모드, CAD 물체별 3D 역설계를 추가했습니다. MPI는 한 PC에서만 검증했으며 여러 PC 간 실행은 미검증입니다. [사용법·검증 결과·제한](docs/P5.md)

## [3.5.0 Preview 4 · GPU, MPI 및 전벡터 광학](https://github.com/gamja-a11y/FieldLab/releases/tag/v3.5.0-preview4)

[Windows 설치 파일](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview4/FieldLab-Pro-Setup-3.5.0-preview4.exe) · [무설치 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview4/FieldLab-Pro-Portable-3.5.0-preview4.zip) · [예제 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview4/FieldLab-Examples-3.5.0-preview4.zip) · [한국어 사용법](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview4/FieldLab_Guide_KO.txt) · [SHA-256](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview4/SHA256SUMS.txt)

**F9 → 격자 확인 → 연구 도구**에서 06·07·09·10·11 중 하나를 선택하고 **＋ P4 → 계산**을 누르세요. 06은 GPU·MPI와 CPU 비교, 07은 임의 유전체 단면의 전벡터 모드, 09는 구 산란 격자 수렴, 10은 3D 시간영역 수반법, 11은 회전 가능한 χ²·χ³ 텐서 실습입니다. [사용법·검증 결과·제한](docs/P4.md)

## [3.5.0 Preview 3 · 연구 실습 01–12](https://github.com/gamja-a11y/FieldLab/releases/tag/v3.5.0-preview3)

[Windows 설치 파일](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview3/FieldLab-Pro-Setup-3.5.0-preview3.exe) · [무설치 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview3/FieldLab-Pro-Portable-3.5.0-preview3.zip) · [예제 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview3/FieldLab-Examples-3.5.0-preview3.zip) · [한국어 사용법](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview3/FieldLab_Guide_KO.txt) · [SHA-256](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview3/SHA256SUMS.txt)

**F9 → 격자 확인 → 연구 도구 → 예제 → ＋ P3**에서 12개 확장 실습을 열 수 있습니다. 한 셀 두께의 완전도체 판을 통과하던 신호를 수정했습니다. 금의 광학 물성 피팅, 회절 효율, 부분 저장과 복구, T자 분기 S 행렬, Mie 비교와 두 파장 역설계를 추가했습니다. F11 홀로그래피도 사용할 수 있습니다. [사용법과 검증 한계](docs/P3.md)

## [3.5.0 Preview 2 HF1 · 컴퓨터 홀로그래피](https://github.com/gamja-a11y/FieldLab/releases/tag/v3.5.0-preview2-hf1)

[Windows 설치 파일](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview2-hf1/FieldLab-Pro-Setup-3.5.0-preview2-hf1.exe) · [무설치 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview2-hf1/FieldLab-Pro-Portable-3.5.0-preview2-hf1.zip) · [예제 ZIP](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview2-hf1/FieldLab-Examples-3.5.0-preview2-hf1.zip) · [한국어 사용법](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview2-hf1/FieldLab_Guide_KO.txt) · [SHA-256](https://github.com/gamja-a11y/FieldLab/releases/download/v3.5.0-preview2-hf1/SHA256SUMS.txt)

**F11**을 눌러 532 nm 나선형 물체파나 이미지로 홀로그램을 만들고, 재생광을 바꿔 복원 세기와 위상을 비교하세요. F9의 완전도체 계산을 수정하고 평면파 산란 및 열 피드백 수렴 지표를 추가했습니다. [실습과 검증 범위](docs/HF1.md)

## [3.5.0 Preview 2 · 연구 도구 01–12](https://github.com/gamja-a11y/FieldLab/tree/main/downloads/v3.5.0-preview2)

[Windows 설치 파일](https://github.com/gamja-a11y/FieldLab/raw/refs/heads/main/downloads/v3.5.0-preview2/FieldLab-Pro-Setup-3.5.0-preview2.exe) · [무설치 7z](https://github.com/gamja-a11y/FieldLab/raw/refs/heads/main/downloads/v3.5.0-preview2/FieldLab-Pro-Portable-3.5.0-preview2.7z) · [예제 ZIP](https://github.com/gamja-a11y/FieldLab/raw/refs/heads/main/downloads/v3.5.0-preview2/FieldLab-Examples-3.5.0-preview2.zip) · [SHA-256](https://github.com/gamja-a11y/FieldLab/raw/refs/heads/main/downloads/v3.5.0-preview2/SHA256SUMS.txt)

**F9 → 격자 확인 ▾ → 연구 도구 01–12**에서 시작하세요. 처음에는 09를 선택하고 **예제 입력 → 계산**을 눌러 보세요. 쌍극자의 각도별 방사 전력을 계산합니다.

- 05·06·09·11·12는 현재 CAD의 복사본을 사용할 수 있습니다. 나머지는 전용 모델입니다. 연구 입력을 `.flstudy`로 저장하고 결과를 CSV로 내보낼 수 있습니다.
- [한국어 사용설명서](downloads/v3.5.0-preview2/FieldLab_Guide_KO.txt) · [English](downloads/v3.5.0-preview2/en-US.txt) · [日本語](downloads/v3.5.0-preview2/ja-JP.txt) · [简体中文](downloads/v3.5.0-preview2/zh-CN.txt) · [繁體中文](downloads/v3.5.0-preview2/zh-TW.txt) · [Deutsch](downloads/v3.5.0-preview2/de-DE.txt)
- 3.4와 별도 설치되며 기존 3.5 미리보기와 설치 위치를 공유합니다. 이전 미리보기와 병행하려면 무설치본을 새 폴더에 푸세요. Windows 실기 시험과 서명, 일부 번역이 남아 있습니다. [지원 범위와 검증 결과](downloads/v3.5.0-preview2/README.md)

## [3.5.0 Preview 1 미리보기](https://github.com/gamja-a11y/FieldLab/tree/main/downloads/v3.5.0-preview1)

[설치 프로그램](https://github.com/gamja-a11y/FieldLab/raw/refs/heads/main/downloads/v3.5.0-preview1/FieldLab-Pro-Setup-3.5.0-preview1.exe) · [무설치 7z](https://github.com/gamja-a11y/FieldLab/raw/refs/heads/main/downloads/v3.5.0-preview1/FieldLab-Pro-Portable-3.5.0-preview1.7z) · [예제 ZIP](https://github.com/gamja-a11y/FieldLab/raw/refs/heads/main/downloads/v3.5.0-preview1/FieldLab-Examples-3.5.0-preview1.zip) · [SHA-256](https://github.com/gamja-a11y/FieldLab/raw/refs/heads/main/downloads/v3.5.0-preview1/SHA256SUMS.txt)

**[시작 안내 · Quick start](docs/3.5/README.md)** · [한국어](docs/3.5/FieldLab_Guide_KO.txt) · [English](docs/3.5/en-US.txt) · [日本語](docs/3.5/ja-JP.txt) · [简体中文](docs/3.5/zh-CN.txt) · [繁體中文](docs/3.5/zh-TW.txt) · [Deutsch](docs/3.5/de-DE.txt)

- **무설치본**은 7z를 지원하는 압축 도구로 폴더 전체를 푼 뒤 FieldLab.exe를 실행하세요. 설치본과 같은 17개 파일이 들어 있습니다.
- **Ctrl+L**로 언어를 바꿉니다. 인터넷 연결 없이 사용할 수 있으며 일부 하위 화면은 한국어로 표시됩니다.
- **톱니바퀴 → F5 교차 검증**에서 진공, 평면 경계, 유전체 판의 계산 결과를 해석해와 비교합니다.
- **F9**에서 면별 CPML·PEC·PMC·주기·Bloch 경계, 유전체 경계 평균화, Drude/Lorentz 항과 중간 저장을 시험할 수 있습니다. 일부 기능은 함께 사용할 수 없습니다.
- 미리보기는 3.4와 다른 폴더에 설치됩니다. 기존 설계는 사본을 사용하세요. 서명, Windows 실기 시험, 독립 Meep 비교가 남아 있습니다. **아래 안내는 안정 버전 3.4.0 기준입니다.**

## 3.3에서 업데이트하기

작업을 저장하고 FieldLab을 완전히 종료한 뒤 위 설치 파일을 실행하세요. 기존 3.3을 삭제할 필요 없이 같은 사용자 계정의 같은 폴더에 설치됩니다. 설치 파일에는 디지털 서명이 없습니다.

기존 설계를 3.3에서도 계속 쓰려면 원본을 보관하고 **다른 이름으로 저장**하세요. 새 마스크가 들어간 설계는 3.4.0에서 여세요.

[3.4.0 업데이트 내역](https://github.com/gamja-a11y/FieldLab/releases/tag/v3.4.0) · [이전 버전 3.3.0](https://github.com/gamja-a11y/FieldLab/releases/tag/v3.3.0) · [3.3 사용 설명서](https://github.com/gamja-a11y/FieldLab/blob/v3.3.0/FieldLab_Guide_KO.txt)

## 3.4의 새 기능

- **외부 구조 가져오기** · 2D 화면에서 **Ctrl+I**로 CSV, TXT, NumPy NPY 또는 PNG를 엽니다. 재료 번호나 색상별로 최대 24개 값을 구분합니다. 픽셀 간격을 nm로 입력하고 축 방향과 격자가 놓치는 픽셀을 확인하세요. **F9**에서 두께를 주어 3D로 돌출할 수 있습니다.
- **광학 자료 검색** · **Ctrl+M**에서 [refractiveindex.info](https://refractiveindex.info/)의 광학 데이터 3,413건을 검색합니다. 한 물질에 여러 자료가 있으므로 저자와 유효 파장 범위를 확인하세요. 계산에는 기준 파장에서 정한 물성을 사용합니다. 다파장 계산에서도 파장별 분산은 반영되지 않습니다.
- **내 재료** · 원하는 이름으로 상대 유전율 εr, 상대 투자율 μr, 전도도 σ 또는 굴절률 n과 소광계수 κ를 입력해 저장합니다. 3D에서도 선택한 입체에 등방성 재료를 적용할 수 있습니다. **2D 창**을 누르면 원래 작업 화면으로 돌아갑니다.

## 이중 슬릿으로 시작하기

1. 주 화면 왼쪽 위의 예제 목록에서 **3.4 · 마스크와 내 재료**를 선택합니다.
2. **F5**로 계산하고 **진폭** 또는 **위상**을 선택합니다. **측정 도구(1)**로 지도를 클릭하면 해당 위치의 복소장을 확인할 수 있습니다.
3. **선택 도구(2)**로 위쪽 슬릿 앞의 유전체를 클릭합니다. **Ctrl+M → + 내 재료**에서 물성을 바꾸고 다시 계산해 두 결과를 비교하세요.

![이중 슬릿을 통과한 전기장의 진폭 분포와 선택 지점의 복소장](docs/FieldLab-Pro-3.4.0.png)

예제 ZIP의 `Slits.csv`와 `Slits.npy`에는 같은 구조가 들어 있습니다. 가져올 때 X·Y 간격을 각각 50 nm로 지정하고 0은 무시, 1은 완전도체, 2는 εr = 2.25인 무손실 유전체로 설정하세요. `Slits.fieldlab`은 완성된 2D 설계, `Slits.flx`는 계산 결과, `Slits.fl3d`는 3D 설계입니다. 자세한 설정은 `QuickStart_KO.txt`에서 확인할 수 있습니다.

## 3D에서 두 파장 비교하기

1. **F9**를 눌러 3D CAD를 엽니다.
2. **예제 → 회전 결정과 링**을 선택하고 **F5**로 계산을 등록합니다.
3. **F10**으로 대기열을 열고 완료된 결과를 두 번 클릭합니다. 532 nm와 650 nm를 번갈아 선택하고 지도를 클릭하면 해당 셀의 복소장이 표시됩니다.

![회전 결정과 도체 링에 532 nm와 650 nm를 함께 입사시킨 3D 계산 결과](docs/FieldLab-Pro-3.3.0.png)

위 그림은 각 축의 격자 수를 두 배로 늘린 146 × 98 × 74셀 예제입니다. 두 파장 지도의 색 범위는 서로 다릅니다.

## 3.3 예제 11개

예제 ZIP의 `FieldLab-Examples-3.3.0` 폴더를 여세요. 2D 설계는 주 화면에서, 3D 설계는 F9 창에서 엽니다.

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

</details>
