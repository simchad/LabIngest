# Getting Started

장비마다 측정 순서가 달라도 시료별로 순도, 농도, 총량, RNA 지표를 비교할 수 있습니다. LabIngest는 장비에서 내보낸 파일을 PC에서 읽고, 시료 입력표를 기준으로 측정값을 연결해 HTML 보고서를 만듭니다.

## 첫 보고서 만들기

1. **[labingest-0.1.1-windows-x64.zip](https://github.com/simchad/LabIngest/releases/download/v0.1.1/labingest-0.1.1-windows-x64.zip)** 전체를 쓰기 가능한 폴더에 압축 해제합니다. Python은 따로 설치할 필요가 없습니다.
2. **`Run-Demo.cmd`** 를 두 번 클릭합니다. 가상 시료 3개의 보고서가 브라우저에 열립니다.
3. 실제 파일을 준비할 때는 **`START.html`** 과 `data/DEMO/`의 입력표를 참고하세요. 결과는 `output/reports/<관리번호>/`에 저장됩니다.

## 가상 시료로 보는 통합 결과

| Sample | 260/280 | 260/230 | Qubit (ng/μL) | 부피 (μL) | 총량 (ng) | RINe | 28S/18S | 판정 |
|:--|--:|--:|--:|--:|--:|--:|--:|:--|
| Demo-A | 2.010 | 2.100 | 82.0 | 20 | 1,640.0 | 9.0 | 1.9 | 적합 |
| Demo-B | 1.950 | 2.000 | 42.0 | 15 | 630.0 | 7.6 | 1.5 | 확인필요 |
| Demo-C | 1.670 | 1.500 | 55.0 | 20 | 1,100.0 | 4.2 | 0.6 | 부적합 |

Demo-A는 서로 다른 Qubit 런에서 80과 84 ng/μL로 측정된 예입니다. 두 측정에 같은 내부 ID를 지정하면 평균 82.0 ng/μL와 부피 20 μL를 사용해 총량 1,640.0 ng을 계산합니다.

## 지원하는 보고서

- **Sample QC Report** — NanoDrop 순도, Qubit 원시료 농도, TapeStation RINe와 28S/18S를 한 표에 정리합니다. 장비 경고와 관찰 내용을 모으고 런별로 Ladder와 전기영동 이미지를 표시합니다.
- **Sample QC (NanoDrop) Report** — NanoDrop의 순도와 흡광 기반 농도, 시료 부피, 총량 및 판정을 표시합니다.

압축을 푼 폴더에서 PowerShell을 열고 `DEMO`를 관리번호로 바꿔 실행할 수 있습니다.

```powershell
.\labingest.exe DEMO --format combined
.\labingest.exe DEMO --format nanodrop
```

원본 측정값은 관리번호 폴더의 `parsed/`에 JSON으로 저장됩니다. 기본 실행은 원본 변경을 확인하고 필요한 파일만 다시 변환합니다. HTML은 브라우저의 인쇄 기능으로 PDF로 저장할 수 있습니다.

## 시료와 측정 연결

관리번호 폴더에 두 입력표를 둡니다. 예를 들어 Demo-A를 Qubit으로 두 번 측정했다면 시료표에는 한 행, 측정표에는 해당 Qubit 측정 두 행을 기록합니다.

| 파일 | 입력할 내용 |
|---|---|
| `sample_manifest.csv` | 시료마다 고유한 `garc_iid`, 표시명, 부피, 판정, 메모 |
| `measurement_manifest.csv` | 측정마다 시료의 `garc_iid`, 장비, application, 장비별 측정 식별 정보 |

NanoDrop은 원본 파일명과 측정 번호, Qubit은 Run ID와 Sample Order, TapeStation은 런 폴더와 Well 및 Sample Description을 사용합니다. 기존 장비별 입력표는 관리번호 폴더에 `measurement_manifest.csv`가 없을 때만 읽습니다.

## JSON 변환과 보고서 생성 분리

보고서 없이 측정값만 준비하려면 `--parse-only`를 사용하세요. 시료 정보만 바꿨다면 `--parsed-only`로 보고서를 다시 만들 수 있습니다.

```powershell
.\labingest.exe DEMO --format combined --parse-only
.\labingest.exe DEMO --format combined --parsed-only
```

`--parsed-only`는 장비 원본 변경을 확인하지 않습니다. 원본을 추가하거나 수정했다면 기본 명령으로 실행하세요. 시료 입력표와 TapeStation PNG도 그대로 보관하세요.

## 사용 전 확인

- 통합 서식은 RNA용입니다. 예제의 판정 기준, 장비 정보와 기관 표기를 사용 환경에 맞게 검토하세요.
- 측정 파일은 로컬에서 처리됩니다. 보고서에는 시료명과 그림이 포함됩니다. 공개 이슈에는 가상 데이터로 재현한 예시만 첨부해 주세요.

## Contributors

| 참여자 | 역할 |
|:--|:--|
| [Hyunchae Sim (@simchad)](https://github.com/simchad) | 프로젝트 기획과 유지관리, 실험실 업무 흐름 및 보고서 설계 |
| [OpenAI Codex](https://openai.com/codex/) | AI 개발 지원 · 장비별 파서와 보고서 구현, 회귀 테스트, 배포 자동화 및 문서 작성 |

Copyright 2026 Hyunchae Sim · [Apache License 2.0](../LICENSE)
