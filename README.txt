TIDY 앱 — 깃허브 자동 빌드용 폴더
================================
www/index.html                 게임 본체 (게임을 고치면 이 파일만 바꿔서 올리기)
capacitor.config.json          앱 이름(TIDY), 앱 ID
assets/                        앱 아이콘·시작 화면 원본
.github/workflows/build.yml    깃허브가 APK·IPA를 만드는 설정

깃허브에 올리면 Actions 탭에서 자동으로 빌드되고,
완료된 실행 화면 맨 아래 Artifacts 에서
TIDY-android (APK) / TIDY-ios (IPA) 를 내려받을 수 있음.
※ .github 폴더는 숨김 폴더라 안 보일 수 있음 (Mac: Cmd+Shift+. / Windows: 보기 → 숨긴 항목)
