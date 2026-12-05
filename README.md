# 404 · Scene archive

공개용 GitHub Pages 배포 파일. 실제 카카오톡/iOS 서비스 또는 계정과 무관한 소설용 화면입니다.

1. 저장소 이름 `404-world`로 새 공개 저장소를 만든 뒤, 이 폴더 안의 파일 및 하위 폴더를 루트에 업로드합니다.
2. Settings → Pages → Deploy from a branch → main → / (root) → Save.
3. 배포 후 회차 자료 주소: `https://<GitHub ID>.github.io/404-world/01/01-01/`.
4. 잠금화면을 위로 스와이프하거나 안내 문구를 클릭 → 홈 → 카카오톡 → ATZ. 대화방 메뉴에서 참여자 확인, 하단 바에서 홈으로 이동.

`assets/phone.css`, `assets/phone.js`는 공용 UI. 각 장면의 `scene.json`이 원본 데이터이며 `scene.js`는 브라우저의 file:// 미리보기에서도 작동하도록 생성한 데이터 파일입니다. JSON 수정 후 다음 명령으로 동기화하세요:

```bash
python -c "import json,pathlib; p=pathlib.Path('01/01-01'); (p/'scene.js').write_text('window.SCENE = '+json.dumps(json.loads((p/'scene.json').read_text(encoding='utf-8')),ensure_ascii=False)+';\n',encoding='utf-8')"
```

새 회차는 `02/02-01/`처럼 추가합니다. 공개 저장소에는 공개 확정 자료만 업로드합니다. noindex는 접근 제한이 아니며, 미공개 원고/스포일러/실제 개인정보를 넣지 마세요. 앱은 카카오톡만 동작하고 나머지는 장식입니다. 실제 로그인/인증/메시지 송신 없음.
