<p align="center">
  <img src="labingest.png" width="460" alt="LabIngest">
</p>

<p align="center">
  <strong>RNA 시료 하나에 장비 세 대의 측정 결과를 한 줄로.</strong><br>
  NanoDrop · Qubit · TapeStation
</p>

<p align="center">
  <a href="https://github.com/simchad/LabIngest/releases/download/v0.1.0/labingest-0.1.0-windows-x64.zip"><strong>Windows x64 다운로드</strong></a> ·
  <a href="https://github.com/simchad/LabIngest/releases/tag/v0.1.0">릴리스 노트</a> ·
  <a href="https://github.com/simchad/LabIngest/issues">문제 신고</a>
</p>

## LabIngest

장비마다 측정 순서가 달라도 시료별로 순도, 농도, 총량, RNA 무결성 지표를 비교할 수 있습니다. LabIngest는 장비에서 내보낸 파일을 PC에서 읽고, 시료 입력표를 기준으로 측정값을 연결해 HTML 보고서를 만듭니다.

## 첫 보고서 만들기

1. **[labingest-0.1.0-windows-x64.zip](https://github.com/simchad/LabIngest/releases/download/v0.1.0/labingest-0.1.0-windows-x64.zip)** 전체를 쓰기 가능한 폴더에 압축 해제합니다. Python은 따로 설치할 필요가 없습니다.
2. **`Run-Demo.cmd`** 를 두 번 클릭합니다. 가상 시료 3개의 보고서가 브라우저에 열립니다.
3. 실제 파일을 준비할 때는 **`START.html`** 과 `data/DEMO/`의 입력표를 참고하세요. 결과는 `output/reports/<관리번호>/`에 저장됩니다.

> Windows용 명령줄 도구입니다. 실행 파일은 코드 서명 전이며 [SHA-256 체크섬](https://github.com/simchad/LabIngest/releases/download/v0.1.0/SHA256SUMS.txt)을 제공합니다. GitHub의 **Code → Download ZIP**은 이 소개 페이지의 파일만 내려받습니다.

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

장비 파일은 관리번호별 JSON으로 저장됩니다. 원본이 바뀌면 해당 파일만 다시 변환합니다. HTML은 브라우저의 인쇄 기능으로 PDF로 저장할 수 있습니다.

## 사용 전 확인

- 통합 서식은 RNA용입니다. 예제의 판정 기준, 장비 정보와 기관 표기를 사용 환경에 맞게 검토하세요.
- 측정 파일은 로컬에서 처리됩니다. 보고서에는 시료명과 그림이 포함됩니다. 공개 이슈에는 가상 데이터로 재현한 예시만 첨부해 주세요.

## Contributors

| 참여자 | 역할 |
|:--|:--|
| [Hyunchae Sim (@simchad)](https://github.com/simchad) | 프로젝트 기획과 유지관리, 실험실 업무 흐름 및 보고서 설계 |
| [OpenAI Codex](https://openai.com/codex/) | AI 개발 지원 · 장비별 파서와 보고서 구현, 회귀 테스트, 배포 자동화 및 문서 작성 |

Copyright 2026 Hyunchae Sim · [Apache License 2.0](https://github.com/simchad/LabIngest/blob/main/LICENSE)
