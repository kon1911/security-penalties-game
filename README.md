# 시큐리티 승부차기

정보보안 문제를 풀며 공격수 또는 골키퍼 역할로 승부차기 경기를 진행하는 브라우저 게임입니다.

- 라이브 게임: https://security-penalties-game.blondebutton16.chatgpt.site/
- 저장소: https://github.com/kon1911/security-penalties-game
- 실행: `index.html`을 최신 브라우저에서 열면 됩니다. 별도 빌드 도구나 외부 라이브러리는 필요하지 않습니다.

## 게임 기능

- 공격수와 골키퍼 역할 선택
- 쉬움, 보통, 어려움 난이도별 정보보안 퀴즈
- 한 경기에서 난이도별 문제 중 10개 출제
- 문제 답변에 반응하는 슈팅과 골키퍼 선방 애니메이션
- 경기장, 관중, 조명, 카메라 효과
- 제한 시간, 일시정지, 최고 기록 저장
- 키보드 1·2·3 입력과 움직임 줄이기 설정

## 파일

- `index.html`: 편집 가능한 게임 소스
- `dist/index.html`: 정적 배포용 페이지
- `.openai/hosting.json`: Sites 배포 프로젝트 설정
