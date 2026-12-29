# PROSPI 26 STUDIO 0.7.511

모션 LAB **내 폼 파일**에서 보관 파일을 직접 삭제하거나 수정해 열리지 않던 항목을 목록에서 바로 정리할 수 있게 고쳤고, 로컬 0.7.510에 반영된 승인 번호 기반 **AI 연결·채팅·단계별 자동화** 개편을 함께 담았습니다. 게임 **2.4.0 PC판 오프라인 싱글플레이**용입니다.

기존 사용자는 업데이트 안내에서 **지금 업데이트**를 누르세요. 처음 설치할 때는 [Prospi26Studio.Single.exe](https://github.com/PrimeTimerer/ProspiStudio/releases/download/v0.7.511-public/Prospi26Studio.Single.exe)를 받거나 아래 **Assets**에서 같은 파일을 선택하세요. 실행 전 세이브는 따로 백업해 두세요.

[보관 파일 정리 407장](https://github.com/PrimeTimerer/ProspiStudio/blob/v0.7.511-public/USER_GUIDE_0_7_511.ko.md#407-모션-lab-보관-파일이-없거나-바뀐-항목-정리하기-07511) · [AI 연결·채팅·자동화 406장](https://github.com/PrimeTimerer/ProspiStudio/blob/v0.7.511-public/USER_GUIDE_0_7_511.ko.md#406-ai-연결채팅자동화-쓰기-07510) · [누적 변경 기록](https://github.com/PrimeTimerer/ProspiStudio/blob/v0.7.511-public/CHANGES_0_7_159_TO_511.ko.md) · [PDF 설명서](https://github.com/PrimeTimerer/ProspiStudio/blob/v0.7.511-public/manual/PROSPI26_Studio_0.7.511_사용설명서.pdf)

## 바뀐 것 (0.7.510~0.7.511)

- **0.7.511 모션 LAB 보관 파일이 없거나 바뀐 항목 정리**
  - 보관 폴더에서 파일을 직접 삭제하거나 수정해 열리지 않는 항목에 **보관 파일 없음/변경됨** 표시와 **목록에서 지우기** 버튼을 추가했습니다.
  - 해당 항목을 클릭했을 때도 오류 안내 아래에 **게임에서 쓰기(등록 끄기)**, **선수에게만 쓰기(빼기)**, **파일 관리(지우기)** 카드를 표시해, 등록이나 선수 연결이 남아 있어도 바로 해제하고 지울 수 있습니다.
  - 등록 끄기만 누를 때는 게임 카탈로그가 없어도 해제되도록 보완했고, 해시가 바뀐 사용자 파일은 지우지 않고 남기며 결과 안내에 남긴 파일 이름을 표시합니다.
  - 정상 보관 파일의 화면과 동작, 기존 삭제 안전 장치(게임 실행 중 게임 파일 삭제 금지, 등록·선수 연결 확인, SHA-256 검증)는 그대로 유지했습니다.
- **0.7.510 AI 연결·채팅·단계별 자동화 (로컬 0.7.510 포함 공개)**
  - 기존 14개 개별 stdio MCP 도구와 읽기 전용 제어를 유지하면서, **시작 → AI 연결**에 6자리 승인 번호 기반 OAuth 연결·만료·즉시 회수와 Antigravity·OpenCode 포함 6개 앱 자동 설정 카드를 추가했습니다.
  - 승인된 연결별 채팅(`studio_chat_receive`/`reply`), 화면 조회·조작, 1~16단계 미리보기·실행(`studio_automation`), 선택형 로컬 루프백 HTTP OAuth(`127.0.0.1:52426`, 기본 꺼짐), 선택형 1회성 CLI 자동응답, 빌드 동기화 249종 명령 색인을 추가했습니다.
  - 게임 훅, CT, 내장 팩, 에셋 엔진(337개 파일), 세이브 형식은 변경하지 않았습니다.

## 검증 범위

- 자동 검증: `tsc --noEmit`, UI 프로덕션 빌드, Release 빌드 경고·오류 0건, `--motion-form-files-policy`(보관 파일 삭제·변경·타자폼 보관 전용 삭제 회귀 3건 추가), 게시기 237개 정책, 단일 실행 파일 44개 정책, 콜드·웜 시작 프로브, 최종 이중 검증 39건을 모두 통과했습니다.
- 실제 사용자 프로필의 WebView 화면 클릭 정리와 외부 AI 앱 실연결 응답은 실기 확인 전입니다.

## 파일 확인 정보

- 파일명 `Prospi26Studio.Single.exe`
- 파일 크기 `132,812,826 bytes`
- SHA-256: `E15B77AFFE2C20949BC8DBD60183DE94DBE439F4FA7D3FC3019DFD79AF73D851`
