# FieldLab Pro 3.5.0 Preview 1

Windows 10/11 x64 · .NET Framework 4.5+ · [3.4.0 안정 버전](https://github.com/gamja-a11y/FieldLab/releases/tag/v3.4.0)

|파일|사용법|
|---|---|
|[설치 프로그램 · Setup](https://github.com/gamja-a11y/FieldLab/raw/refs/heads/main/downloads/v3.5.0-preview1/FieldLab-Pro-Setup-3.5.0-preview1.exe)|현재 사용자에게 설치합니다. 3.4와 다른 폴더에 저장됩니다.|
|[무설치 7z · Portable](https://github.com/gamja-a11y/FieldLab/raw/refs/heads/main/downloads/v3.5.0-preview1/FieldLab-Pro-Portable-3.5.0-preview1.7z)|7z를 지원하는 도구로 전체를 풀고 FieldLab.exe를 실행합니다.|
|[예제 ZIP · Examples](https://github.com/gamja-a11y/FieldLab/raw/refs/heads/main/downloads/v3.5.0-preview1/FieldLab-Examples-3.5.0-preview1.zip)|Examples34에는 이중 슬릿, Preview35에는 경계와 분산 재료 등 8개 시험 파일이 있습니다.|
|[SHA-256](https://github.com/gamja-a11y/FieldLab/raw/refs/heads/main/downloads/v3.5.0-preview1/SHA256SUMS.txt)|받은 파일의 해시를 파일명별로 대조하세요.|

[한국어 설명서](../../docs/3.5/FieldLab_Guide_KO.txt) · [Quick start in 6 languages](../../docs/3.5/README.md)

## 시작하기

1. Examples34의 Slits.fieldlab을 열고 F5로 계산한 후 측정 도구로 원하는 위치를 클릭합니다. 광원 도구에서 일반 클릭은 첫 광원을 이동하고 Shift+클릭은 광원을 추가합니다.
2. Ctrl+L로 표시 언어를 바꿉니다. 일부 메뉴와 상세 보고서는 한국어로 표시됩니다.
3. F9의 격자 확인에서 경계조건과 Drude/Lorentz 항을 설정할 수 있습니다. 격자·시간에서 중간 저장 간격을 선택한 뒤 중단된 작업은 F10에서 재시도합니다. 새 옵션은 조합에 제약이 있습니다.

## 확인한 범위

F5의 진공·단일 경계·유전체 판에 대한 소형 평면 기준 60건을 통과했습니다. 이중 슬릿에서는 16개 검출기의 120쌍 중 4쌍이 격자에 따라 순서가 바뀌었고 8쌍은 판정을 유보했습니다. 정량 연구 전에 격자와 계산 시간에 따른 수렴을 따로 확인하세요.

3D에서는 진공 전기 쌍극자에 대한 F6와 F9의 복소장 비율 2건, F9 유전체 경계의 TE·TM 수직·30° 입사 4건이 사전에 정한 소형 검사 기준을 통과했습니다. F9의 네 경계 사례에서 |1−R−T|의 최댓값은 약 1.24%였습니다. 무손실 경계의 수치 잔차이므로 흡수율로 해석하지 마세요.

디지털 서명이 없는 미리보기입니다. Windows에서의 실제 설치와 제거, 독립 Meep 대조는 검증 전입니다. 기존 설계는 복사본으로 시험하세요.

## English

For the portable edition, extract the entire 7z archive and open FieldLab.exe. The installer uses a separate location from 3.4. Press Ctrl+L to select a language. Some dialogs are still in Korean. This unsigned preview has not been tested on a physical Windows PC or compared with MIT Meep. Work on copies of your projects.
