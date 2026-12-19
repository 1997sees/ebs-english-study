# EBS · 영어 말씀·단어 공부

교회 말씀을 영어로 읽고 영어 기도·신언을 입으로 자연스럽게 하기 위한 공부 앱의
독립 웹페이지(GitHub Pages) 버전입니다.

- **앱 주소**: https://1997sees.github.io/ebs-english-study/
- **데이터·학습 기록**: 구글 시트 `1QfvHcQDAZrHsgRPlyjMtP6X7duK6pyQ1_YH9M4WkXXU`
  (`words` · `passages` · `phrasals` · `prayers` · `grammar` · `progress` · `activity` · `learners`)
- **연동 방식**: Apps Script 웹앱의 JSON API
  (`https://script.google.com/macros/s/AKfycbxx1xJg_FyvXzkHnH-qvCybiAtoEk--bDwgi4i7PKMk_5ZMxT1bUvsANe9OWky55rLF/exec`)
  — 이 페이지의 `google.script.run` 어댑터가 POST `text/plain` JSON으로 `getData` · `saveProgress` ·
  `saveDaily` · `addLearner` · `addWord` · `addPrayer`를 호출합니다. 기존 구글 웹앱 주소도 그대로 동작합니다.
- **아이콘**: `apple-touch-icon.png`(180) · `icon-192.png` · `icon-512.png` · `favicon.png`(64)
  (무테 크레파스 EBS 성경책 아이콘 — 2026-12-20 여백 0% 풀블리드: 검은 성경책 표지가
  아이콘 사방 끝·스퀴클 모서리까지 꽉 채움, 아래쪽 크림색 책 페이지가 가장자리에 빼꼼 보임)
- **홈 화면에 추가**: 아이폰 사파리에서 주소를 열고 공유 → `홈 화면에 추가` → 이름 `EBS`.
  이미 추가해 둔 아이콘은 예전 모양이 캐시될 수 있으니 지우고 다시 추가하면 새 아이콘으로 바뀝니다.

## 화면

- 무테 크레파스 손그림 테마: 크림 화이트 바탕(`#FDF7F4`), 소프트 차콜(`#3B3836`),
  코랄 로즈(`#D96A73`), 버터 옐로(`#F6D983`), 라벤더(`#E6DDF5`), 세이지 민트(`#7FA678`)
- 헤더에 앱 아이콘 썸네일 + 시트 동기화 상태만 표시(2026-12-20 상단 `EBS` 제목 제거)
- 오늘 탭: 다정한 인사(`Good morning/afternoon/evening, 성은 님`) + 손그림 해·구름,
  알록달록 파스텔 퀵 메뉴 타일(단어·말씀·기도·찬송·문법·단어장), 파스텔 히어로 배너,
  알록달록한 '오늘 할 일' 줄, 파스텔 면 분할 카드(말씀·사역·기도·문법)
- 하단 탭바: 몽글몽글 손그림 미니 아이콘(버터 해·세이지 책·핑크 하트·연필 등)
- 기능은 구글 웹앱(v4.7)과 동일: 오늘 말씀·단어 60개·4종 혼합 퀴즈·간격 반복(SRS)·듣기(TTS)·
  발음 점검·사역 문법/신언 해설·구동사 60개·기도로 읽기·섀도잉·한 줄 신언 연습

앱 화면·아이콘 어디에도 십자가 형상(✝️·그림·도형)과 🃏, `회복역` 표기는 쓰지 않습니다.
