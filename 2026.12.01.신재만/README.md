# 2026.12.01 신재만 · 14주차 멀티탭 점검과 전기요금 분석

## 실행

[최종 프로그램](14%EC%A3%BC%EC%B0%A8%20%EB%A9%80%ED%8B%B0%ED%83%AD%20%EC%9C%84%ED%97%98%EB%8F%84%20%ED%8C%90%EC%A0%95%EA%B8%B0_%EC%A0%84%EA%B8%B0%20%EC%9A%94%EA%B8%88%20%EB%B6%84%EC%84%9D%EA%B8%B0.html) HTML을 다운로드해 Chrome이나 Edge에서 엽니다. 안전점검에서 정격·기기·이상 징후를 입력하고, 전기요금에서 사용시간 또는 가구 월간 kWh로 비교합니다.

## 보고서 바로 열기

- [교수님 면담 보고서 — GitHub 파일 페이지](https://github.com/ShinJaeMan03/team2-classification/blob/main/2026.12.01.%EC%8B%A0%EC%9E%AC%EB%A7%8C/14%EC%A3%BC%EC%B0%A8%20%EA%B5%90%EC%88%98%EB%8B%98%20%EB%A9%B4%EB%8B%B4%20%EB%B3%B4%EA%B3%A0%EC%84%9C.html)

- [원본 대비 개선 보고서 — GitHub 파일 페이지](https://github.com/ShinJaeMan03/team2-classification/blob/main/2026.12.01.%EC%8B%A0%EC%9E%AC%EB%A7%8C/14%EC%A3%BC%EC%B0%A8%20%EC%9B%90%EB%B3%B8%20%EB%8C%80%EB%B9%84%20%EA%B0%9C%EC%84%A0%20%EB%B3%B4%EA%B3%A0%EC%84%9C.html)

GitHub 파일 페이지에서 **Download raw file**을 누르면 HTML을 저장할 수 있습니다. 저장한 파일을 Chrome 또는 Edge에서 열면 보고서 서식대로 볼 수 있습니다.

## 포함 파일

- 최종 프로그램과 비교용 HTML 3종
- 교수님 면담 보고서와 원본 대비 개선 보고서
- 가상 테스트 자료 powerstrip_realistic.csv와 생성 코드 make_realistic_data.js
- 프로젝트 검증 기록과 이 README

## 반영 사항

- 안전점검의 6단계, 불꽃 표시, 입력값과 판정 기준, 관찰 징후가 위험에 영향을 주는 이유를 표시합니다.
- 간편·상세 입력, 제품 라벨 그림, 기기 직접 입력 예시와 기기별 연결 후보를 추가했습니다. 배치 변경 예시는 해당 멀티탭의 최대 부하를 비교합니다.
- 한전 주택용 저압·고압 누진제와 계절 구간을 적용하고, 평소 대비 사용시간 변경에 따른 전력량과 요금을 계산합니다. XLSX·PNG에는 전후 요금, 차이와 주요 변화 요인이 노란색으로 표시됩니다.
- 모바일 Chrome에서 폼, 안전점검, 연결 전후, 요금 계산과 저장을 검증했습니다. 실제 화재 예측 정확도는 측정하지 않았습니다.

## 자료 출처

- 화재안전 기준과 실험 근거 · [한국화재보험협회](https://www.kfpa.or.kr/webzine/202510/disaster8.html), [손상 멀티콘센트 연구](https://doi.org/10.7731/KIFSE.3a53bb12), [사용환경과 절연저항 연구](https://doi.org/10.14346/JKOSOS.2019.34.5.22), [과전류 연구](https://doi.org/10.14346/JKOSOS.2019.34.3.8)
- 요금표 · [한국전력공사 주택용 전기요금표](https://www.data.go.kr/data/15090700/fileData.do)
- 관측 전력량 예시 · [REFIT 정제 데이터](https://doi.org/10.15129/9ab14b0e-19ac-4279-938f-27f643078cec), [UCI 가구 전력 데이터](https://doi.org/10.24432/C58K54). 예시에 사용한 요약값은 최종 HTML에 들어 있습니다.
- 자료 범위 검토 · [대전광역시 시설 센서](https://www.data.go.kr/data/15167152/fileData.do). 시설 경보 기록은 가정용 멀티탭 분류 학습에 사용하지 않았습니다.

첨부한 참고 원본 ZIP·PDF·HWPX는 제공처 링크를 사용합니다. 제출 폴더에는 프로그램, 보고서, 팀이 생성한 테스트 데이터와 코드가 들어 있습니다.

## 검증 범위와 주의

브라우저 화면, 요금 계산 예시, XLSX·PNG 내보내기 등 확인 내역은 검증 기록에 정리했습니다. 실제 화재 예측 정확도는 검증하지 않았으며, CSV는 실제 화재 자료가 아닌 가상 테스트 데이터입니다. 프로그램은 수업·시연용으로만 사용하고, 위험 징후가 있으면 실제 사용을 중단하고 점검받으세요.
