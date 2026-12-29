# labingest v0.1.0

여러 장비로 측정한 RNA 시료의 QC 결과를 한 보고서로 만드는 첫 Windows 배포본입니다.

## 주요 기능

- NanoDrop 단독 보고서와 NanoDrop · Qubit · TapeStation 통합 보고서 생성
- NanoDrop CSV의 JSON 저장 및 재사용, Qubit과 TapeStation CSV 읽기
- 내부 시료 ID와 보고용 시료명 분리, 반복 측정 평균 및 총량 계산
- 장비 경고와 관찰 내용 통합, Ladder와 Well 순서에 따른 전기영동 그림 배치
- 공통 장비 정보와 RNA 판정 기준을 CSV로 관리

## 실행

Windows x64에서 **labingest-0.1.0-windows-x64.zip** 전체를 압축 해제하세요. `START.html`에 실행 안내가 있습니다. `Run-Demo.cmd`로 가상 시료 3개의 결과를 바로 확인할 수 있습니다. EXE와 같은 폴더에 있는 설정과 서식이 필요합니다.

## 확인 사항

- NanoDrop 원본 변경은 자동 감지하지 않습니다. 같은 이름의 CSV를 수정했다면 `parsed/`의 해당 JSON을 관리번호 폴더 밖으로 옮긴 뒤 다시 실행하세요.

- Windows용 명령줄 도구이며 실행 파일에 코드 서명은 적용하지 않았습니다.
- 통합 보고서는 RNA를 지원합니다. PDF는 브라우저 인쇄 기능으로 저장합니다.
- 예제 설정에서 Qubit 하한은 50 ng/μL이고 RINe 하한은 비어 있습니다. 실제 적용 전에 기준을 검토하세요.
- ZIP 무결성은 함께 제공하는 SHA256SUMS.txt와 비교할 수 있습니다.
