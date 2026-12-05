# 404_world — CH01 통합 업로드 패키지

CH01 · Handover: 카카오톡 v02 (인스타그램 연결 추가) + 인사 조회 v04 + 관리청 홈페이지 v02 + 인스타그램 v01.

## 업로드
압축을 풀고 내부의 `CH01`, `agency`, `assets`, `01`, `index.html`, `README.md`를 기존 GitHub 저장소 **최상위**에 업로드합니다. ZIP 자체 또는 압축 해제한 바깥 폴더를 업로드하지 마세요. 기존 같은 경로의 파일은 덮어쓰고 다른 회차는 삭제하지 마세요. Pages 설정은 기존대로 유지합니다.

## 경로
- `CH01/kakaotalk/` — 윤호의 가상 휴대전화 (v02)
- `CH01/personnel/` — 내부 인사 조회 (v04, 단일 HTML)
- `assets/` — 휴대전화 공용 CSS/JS 및 아이콘
- `01/01-01/` — 이전 카카오톡 링크 호환용 리디렉션
- `index.html` — 네 장면으로 연결하는 메인 페이지

카카오톡은 실제 계정에 연결되지 않습니다. 인사 조회는 작품 속 가상 데이터로 이름만 박성화 검색 시 3건, 센티넬 및 20~29세 조건 추가 시 0건입니다. 공개 저장소에 미공개 원고나 개인정보를 업로드하지 마세요.

## 관리청 홈페이지
- `agency/` — 메인 및 보도자료 검색
- `agency/news/001.html` — 공식 출범 보도자료 (공식 7인)
- `CH01/agency/` — 1화 호환 링크
- 사진은 기존 로컬 PNG 7장을 사용합니다.

## 인스타그램
- `CH01/instagram/` — 윤호의 게시물 (관리청과 동일한 yunho.png 재사용)
- 카카오톡 휴대전화 홈 화면의 Instagram 아이콘에서 이동 가능.
- 실제 계정 연결 없음. 좋아요, 저장, 댓글 열기만 가상 조작.

## CH02 dispatch
- `CH02/dispatch/`: simulated phone notification; optional sound after user gesture.
- `CH02/images/02-03_compatibility.png`: evaluation result.
