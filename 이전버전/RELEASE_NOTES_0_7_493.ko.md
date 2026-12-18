# PROSPI 26 STUDIO 0.7.493

게임 **2.4.0**용 로컬·오프라인 싱글플레이 도구입니다. Assets에서 **Prospi26Studio.Single.exe**를 받으세요. 0.7.323 이상에서는 Studio의 **지금 업데이트**를 이용하셔도 됩니다.

## 0.7.492 이후 바뀐 점

- **DIRECT 선수 편집 › 구종**에서 **CPU 헛스윙**을 저장한 뒤 CPU 실제 헛스윙 LAB이나 인스턴트 투수 카드를 켜지 않고 경기할 때 규칙 전용 훅이 즉시 해제되어 헛스윙 비율이 적용되지 않던 문제를 수정했습니다.
- 공격 이닝으로 바뀔 때는 규칙만 중립으로 비워 두고 수비 이닝에 같은 훅으로 다시 적용합니다. DIRECT 구종에서 **LAB 설정 따름**으로 모두 해제하거나 **모든 기능 OFF**를 누르면 원본 코드로 복원합니다.
- 저장된 DIRECT 구종별 헛스윙 규칙이 있는 상태에서 CPU 실제 헛스윙 LAB을 끄더라도 전역 LAB 설정만 끄고 구종별 규칙은 계속 유지하도록 수정했습니다.
- DIRECT 구종 화면에서 구종 규칙을 저장하면 런타임 갱신 캐시를 바로 비워 변경 내용이 즉시 반영되도록 보완했습니다.
- 이번 수정도 게임을 실행하지 않고 별도 시험 프로세스에서 수비·공격 전환, LAB OFF, 규칙 해제 복원까지 검증했습니다. 실제 경기에서의 타석 결과는 실기 확인 전입니다.

## 사용 안내

- [전체 사용 설명서 386장](https://github.com/PrimeTimerer/ProspiStudio/blob/main/USER_GUIDE_0_7_493.ko.md)
- [PDF 사용 설명서](https://github.com/PrimeTimerer/ProspiStudio/blob/main/manual/PROSPI26_Studio_0.7.493_사용설명서.pdf)
- [0.7.159~0.7.493 변경 기록](https://github.com/PrimeTimerer/ProspiStudio/blob/main/CHANGES_0_7_159_TO_493.ko.md)

## 파일 확인 정보

- 파일 크기 `103,856,666 bytes`
- SHA-256 `761A9A3CD76A64F3AAC54FE6C496238CA9B22CA4F213E39D7D81E55D880C0604`
