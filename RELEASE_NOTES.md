# LabIngest v0.1.1

LabIngest v0.1.1은 장비별 측정값을 JSON으로 저장한 뒤 QC 보고서를 생성합니다. 같은 이름의 NanoDrop CSV를 수정해도 이전 측정값이 계속 사용되던 문제를 수정했습니다.

## 주요 변경 사항

- **원본 변경 감지** — 기본 실행에서 NanoDrop CSV와 경고 파일(.ndu), Qubit CSV, TapeStation sampleTable CSV를 확인합니다. 원본이나 파서가 바뀌면 해당 JSON을 다시 만듭니다.
- **관리번호별 시료 관리** — 관리번호 폴더의 `sample_manifest.csv`에 시료를 한 번씩 등록하고, `measurement_manifest.csv`에 장비별 측정을 한 건씩 기록합니다. 반복 측정은 같은 `garc_iid`로 연결합니다.
- **보고서 재생성** — 시료명, 부피, 판정이나 메모만 수정했다면 저장된 측정값으로 보고서를 다시 만들 수 있습니다.

## 실행 방법

Windows x64에서 **labingest-0.1.1-windows-x64.zip** 전체를 쓰기 가능한 폴더에 풀고 `Run-Demo.cmd`를 실행하세요. Python을 따로 설치할 필요가 없습니다. 새 입력표 예시는 `data/DEMO/`에 있습니다.

| 작업 | PowerShell 명령 |
|---|---|
| 원본 확인부터 RNA 통합 보고서 생성까지 | `.\labingest.exe DEMO --format combined` |
| 보고서 없이 JSON만 준비 | `.\labingest.exe DEMO --format combined --parse-only` |
| 저장된 JSON으로 보고서 재생성 | `.\labingest.exe DEMO --format combined --parsed-only` |

## 기존 사용자 안내

- 기존 장비별 입력표도 지원합니다. 새 `measurement_manifest.csv`를 추가하면 관리번호 폴더의 두 입력표를 사용하므로 모든 장비의 연결 정보를 함께 옮기세요.
- `--parsed-only`는 원본 변경을 확인하지 않습니다. 장비 파일을 추가하거나 수정했다면 기본 명령을 실행하세요. 통합 보고서에는 입력표와 TapeStation PNG가 계속 필요합니다.
- 실행 파일은 코드 서명되지 않았습니다. ZIP의 SHA-256은 함께 제공하는 `SHA256SUMS.txt`에서 확인할 수 있습니다.
