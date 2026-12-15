# 이미지 출처 및 라이선스 (Image Attribution)

이 공개 저장소(`KakaoTalkTheme-RESCENE-BamBamBam`, `v4.0.0`)는 한국 전통 **나전칠기(흑칠·주칠·전복 자개 줄음질/끊음질)** 양식으로 걸그룹 리센느(RESCENE)의 〈밤밤밤 (BamBamBam)〉 가사와 5인 정체성을 재해석한 비공식 팬 제작 카카오톡 테마입니다. 실제 인물 사진이나 실사 초상은 포함하지 않았습니다.

## A. 나전칠기 양식화 화판 아트워크 (AI 생성 · 실사 인물 없음)
- 생성 도구: Gemini Nano Banana (`image-generator`)
- 공예 양식: 고려·조선 나전칠기 흑칠 옻칠 바탕(`#07080C`) + `끊음질` 뇌문 테두리 + `줄음질` 전복 자개 상감
- 생성 원화 2종:
  - `final_chat_panel.jpg`: 사공 없는 5인 한복 뒷모습 자개 나룻배·청사초롱·향연문·노송·초승달·자개 유성·3송이 국화 꽃불(`밤·밤·밤`)·5별빛 (대화방 `chatBgImage`, Android 시작 화면 `splashImage`)
  - `final_passcode_panel.jpg`: 동일 `끊음질` 뇌문 테두리의 자개 한옥 누각·연못·쌍학·유성·초승달 (암호 잠금 화면 `passcodeBgImage`)

## B. 리센느 공식 모노그램 로고 (Wikimedia Commons)
- `File:Logo of RESCENE.jpg`
  - 저작자: THE MUZE ENTERTAINMENT
  - 라이선스: Public domain (단순 기하학적 로고)
  - 원본 페이지: https://commons.wikimedia.org/wiki/File:Logo_of_RESCENE.jpg
  - 사용 슬롯: 테마 아이콘(`themeIcon`), 기본 프로필(`defaultProfile`), 3번 오픈채팅 탭(`tabOpenChats`), 4단계 암호 인장(`passcodeBullet4`), Android 시작 화면(`splashImage`)

## C. 절차적 전복 자개 공예 UI 에셋 (4× 슈퍼샘플링 PIL 렌더링)
- 리센느 5인 공식 상징색(`Black #07080C`, `Watercourse #48DFC0`, `Pelorous #6CD8F5`, `Portica #ECD25B`, `Biloba Flower #BA92DB`)으로 튜닝한 전복 자개 간섭 발색 셰이더
- 목록 배경(`mainBgImage`), `끊음질` 다이아몬드 격자 하단 탭바(`tabBarBgImage`), 키패드 눌림 자개 물결(`passcodeKeypadPressed`), 〈밤밤밤〉 가사 4단계 자개 암호(`1 유성 → 2 달빛 → 3 3송이 꽃불 → 4 RS 5별빛`)
- 말풍선 알파 마스크·stretch inset(`26px 19px`)·Android 9-patch 기준: `KakaoTalkThemeStudio` 공식 규격(`FroGrizzly/KakaoTalkTheme-RESCENE-LitMet` 동일 실루엣)
