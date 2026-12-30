# FieldLab Pro 3.5.0 Preview 2

[Windows 설치 파일](https://github.com/gamja-a11y/FieldLab/raw/refs/heads/main/downloads/v3.5.0-preview2/FieldLab-Pro-Setup-3.5.0-preview2.exe) · [무설치 7z](https://github.com/gamja-a11y/FieldLab/raw/refs/heads/main/downloads/v3.5.0-preview2/FieldLab-Pro-Portable-3.5.0-preview2.7z) · [예제 ZIP](https://github.com/gamja-a11y/FieldLab/raw/refs/heads/main/downloads/v3.5.0-preview2/FieldLab-Examples-3.5.0-preview2.zip) · [SHA-256](https://github.com/gamja-a11y/FieldLab/raw/refs/heads/main/downloads/v3.5.0-preview2/SHA256SUMS.txt)

Windows x64 · .NET Framework 4.5 이상 · [3.4 안정 버전](https://github.com/gamja-a11y/FieldLab/releases/tag/v3.4.0) · [이전 미리보기](../v3.5.0-preview1/)

## 첫 계산

실행 중인 미리보기를 종료하고 설치 파일을 실행하세요. 기존 3.5 미리보기와 설치 경로 및 설정을 공유합니다. 3.4와 별도 설치됩니다. 무설치본은 폴더 전체를 풀고 FieldLab.exe를 여세요. 설치 파일은 서명되지 않았습니다.

**F9 → 격자 확인 ▾ → 연구 도구 01–12 → 09 → 예제 입력 → 계산** 순으로 선택하세요. 결과 표에서 W_per_sr을 선택하면 각 행의 방사 전력을 비교할 수 있습니다. 예제 ZIP의 Research352에는 입력 파일 12개와 합성 n,k 자료가 있습니다. [한국어 사용설명서](FieldLab_Guide_KO.txt)에서 각 매개변수의 의미와 단위를 확인하세요.

| 번호 | 이번 미리보기에서 계산할 수 있는 범위 |
|---|---|
| 01 | F5 유전체 다층막과 전달행렬 복소 반사·투과 비교 |
| 02 | CPML과 감쇠층에서 F9 전력 수지 및 진공 역진행파 |
| 03 | 2D 원 경계의 점유율, 반경 변화와 검출기 신호 |
| 04 | CSV에서 고정 공진극 2개의 비음수 세기 적합과 .flmat3 저장 |
| 05 | Y/Z 주기 또는 Bloch 측정면의 차수별 순전력 |
| 06 | 영역·단면·한 셀의 복소장 선택 누적 |
| 07 | 균질 PEC 직육면체의 이산 고유주파수, 잔차와 발산 |
| 08 | 직사각 PEC 도파관의 단일 모드 2포트 S 행렬 |
| 09 | 3D 진공 배경에서 닫힌 면 등가 전류로 벡터 원거리장 계산 |
| 10 | 소형 2D Ez 주파수 영역 모델의 수반 최적화와 밀도 저장 |
| 11 | F9에서 z 성분의 Kerr·2차 비선형성과 고조파 |
| 12 | 균일 열물성, 정상·과도 열전도 및 단일 입체 평균 온도 피드백 |

05·06·09·11·12는 현재 CAD의 복사본을 사용합니다. 다른 도구는 별도 입력 모델을 풉니다. 일반 형상 고유모드, 다중 모드 포트, MPI, 임의 결정축 및 다중 열물성은 아직 지원하지 않습니다.

## 검증 범위

MIT Meep 1.29.0과 비교한 소형 2D 평면 60건과 3D 6건이 지정 허용치 이내였습니다. 3D 평면은 Meep 격자를 파장당 16셀로 두면 4건에서 위상 기준을 넘었고 32셀에서 통과했습니다. F9의 별도 무손실 경계 시험에서 최대 |1−R−T|는 파장당 16셀에서 약 1.24%, 24셀에서 약 0.26%였습니다. 이 잔차는 수치 오차를 포함합니다.

Windows 실기 설치·제거와 화면 검사는 남아 있습니다. Ctrl+L로 언어를 선택할 수 있으며 일부 번역은 한국어로 표시됩니다. 연구 설계에서는 입력 단위, 격자 및 관측 시간별 수렴을 확인하세요.

[English](en-US.txt) · [日本語](ja-JP.txt) · [简体中文](zh-CN.txt) · [繁體中文](zh-TW.txt) · [Deutsch](de-DE.txt)

![FieldLab Pro 3.5 P2의 2D 진폭과 복소장 측정 화면](FieldLab-Pro-3.5.0-preview2.png)
