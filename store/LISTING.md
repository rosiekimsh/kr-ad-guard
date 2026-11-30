# Chrome 웹 스토어 등록 자료 (복사해서 붙여넣기용)

개발자 대시보드(https://chrome.google.com/webstore/devconsole)에서 새 항목을 만들고 `kr-ad-guard-v<버전>.zip`을 올린 뒤, 아래 내용을 해당 칸에 붙여 넣습니다. 결제(등록비 5달러)와 계정 인증은 직접 진행해야 합니다.

---

## 1. 스토어 등록정보

**이름 (최대 75자)**
```
도박배너 차단기 (KR Ad Guard)
```

**요약 (최대 132자)**
```
한국 사이트의 불법 도박·성인 배너 광고를 내 기기 안의 OCR로 찾아 숨깁니다. 서버·계정·추적 없음, 쓸수록 똑똑해집니다.
```

**카테고리**: 도구 (Tools)

**언어**: 한국어(기본), 영어 추가

**자세한 설명 (한국어)**
```
한국 웹사이트에 자주 나오는 불법 도박·성인·무허가 의약품 배너 광고를 자동으로 찾아 숨겨 주는 확장 프로그램입니다.

■ 이렇게 동작합니다
• 배너의 모양·링크·페이지 문맥을 분석하고, 필요하면 배너 이미지를 내 기기 안에서 OCR(한국어)로 읽어 점수를 매깁니다.
• 불법 광고로 판단되면 그 배너만 숨깁니다. 일반 글자와 사진은 건드리지 않습니다.
• '오늘 그만보기'가 달린 광고 팝업은 자동으로 닫아 줍니다.

■ 쓸수록 똑똑해집니다 (모두 내 기기 안에서)
• 확실히 차단한 배너는 지각 해시(숫자)로 기억해, 같은 배너는 다음에 OCR 없이 즉시 숨깁니다.
• 못 막은 배너는 [배너 직접 지우기]로 클릭 한 번이면 지우고, 같은 이미지는 다시 나오지 않습니다.
• 잘못 숨겨진 이미지는 [이 페이지 복구]를 누르면 정상으로 학습됩니다.

■ 개인정보
• 운영자 서버가 없습니다. 방문 기록·페이지 내용·이미지는 어디로도 전송되지 않습니다.
• 분석·광고·추적 도구가 없고, 원격 코드를 내려받아 실행하지 않습니다.
• 구글·네이버(포털)·카카오·은행·정부 사이트 등 신뢰할 수 있는 사이트에서는 자동으로 동작하지 않으며, 사이트별로 켜고 끌 수 있습니다.

■ 알아 두세요
• 글자가 거의 없거나 글씨체가 심하게 꾸며진 배너는 놓칠 수 있습니다. 이때는 [배너 직접 지우기]를 쓰세요.
• 소스코드와 개인정보처리방침: https://github.com/rosiekimsh/kr-ad-guard
```

**자세한 설명 (영어)**
```
Hides illegal gambling, adult and unlicensed-medicine banner ads on Korean websites using on-device Korean OCR. No server, no account, no tracking.

HOW IT WORKS
• Analyzes banner shape, link and page context, and reads the banner image with on-device OCR when needed.
• Hides only the offending banner — regular text and photos are left alone.
• Automatically presses "Don't show today" on ad popups.

GETS BETTER AS YOU USE IT (all on your device)
• Confirmed banners are remembered as perceptual hashes (numbers only), so the same banner is hidden instantly next time.
• Click any missed banner with "Remove a banner manually" and it never shows again.
• If something legitimate is hidden, "Restore this page" teaches the extension to leave it alone.

PRIVACY
• No operator server. Browsing history, page content and images are never sent anywhere.
• No analytics, ads or tracking. No remote code.
• Trusted sites (Google, Naver portal, Kakao, banks, government…) are skipped by default; you can toggle per site.

Source code & privacy policy: https://github.com/rosiekimsh/kr-ad-guard
```

---

## 2. 개인정보 보호 탭

**단일 목적(Single purpose) 설명**
```
한국 웹사이트에 표시되는 불법 도박·성인·무허가 의약품 배너 광고를 찾아 화면에서 숨깁니다.
```

**권한별 사유(Permission justification)**

| 권한 | 입력할 사유 |
|---|---|
| 호스트 권한 `<all_urls>` / 콘텐츠 스크립트 | 광고 배너는 어떤 사이트에서든 나타날 수 있어, 방문한 페이지에서 배너 이미지를 찾아 숨기고 해당 이미지를 불러와 분석하려면 모든 사이트 접근이 필요합니다. 페이지 내용은 기기 밖으로 전송되지 않습니다. |
| `storage` | 설정, 학습한 배너의 해시 목록, 분석 결과 캐시를 기기에 저장합니다. |
| `offscreen` | OCR 엔진(WebAssembly, 확장 안에 포함)을 백그라운드 문서에서 실행해 배너 이미지의 글자를 읽습니다. |
| `webNavigation` | iframe으로 삽입된 광고를 찾아 상위 페이지에서 그 프레임만 숨기고, 프레임별 숨긴 개수를 합산합니다. |
| `contextMenus` | 이미지 우클릭 메뉴에 '도박 배너로 신고(이 기기에서 숨기기)'를 추가합니다. |

**원격 코드 사용 여부**: 아니요. 모든 JavaScript와 WebAssembly(OCR 엔진, 한국어 학습 모델)는 확장 패키지에 포함되어 있고 외부에서 내려받아 실행하지 않습니다. (CSP에 `wasm-unsafe-eval`이 있는 이유: 패키지에 포함된 Tesseract WebAssembly 실행)

**데이터 사용 공개(Data usage)** — 해당 체크박스
- 수집하는 사용자 데이터: **아무것도 체크하지 않음** (개발자에게 전송하는 데이터가 없음). 다만 '웹 방문 기록/웹사이트 콘텐츠'를 기기 안에서 처리하므로, 대시보드가 묻는 경우 *"기기 안에서만 처리하며 전송·저장하지 않음"* 으로 답합니다.
- 아래 3개 인증 문구에 모두 체크
  - 승인된 사용 사례 외에는 사용자 데이터를 판매·전송하지 않음
  - 단일 목적과 무관한 용도로 사용·전송하지 않음
  - 신용도 판단·대출 목적으로 사용·전송하지 않음

**개인정보처리방침 URL**
```
https://github.com/rosiekimsh/kr-ad-guard/blob/main/PRIVACY.md
```

---

## 3. 그래픽 자료

| 항목 | 규격 | 상태 |
|---|---|---|
| 아이콘 | 128×128 PNG | 있음 (`extension/icons/i128.png`) |
| 스크린샷 | 1280×800 또는 640×400, 1~5장 | **직접 촬영 필요** |
| 작은 프로모션 타일 | 440×280 | 필수 (제작 필요) |
| 마키 프로모션 타일 | 1400×560 | 선택 |

**스크린샷 추천 구성 (실제 불법 사이트 광고는 쓰지 마세요)**
1. 팝업 화면: 켜기/끄기, 민감도, '이 페이지에서 N개 숨김' 보이는 장면
2. '배너 직접 지우기' 사용 중 (파란 테두리 표시)
3. 학습 목록(내보내기·가져오기) 영역
4. 정상 사이트에서 '이 사이트에서 사용' 스위치
- 불법 광고 이미지가 화면에 들어가면 심사에서 문제될 수 있으니, 직접 만든 예시 배너 이미지나 일반 광고로 촬영하세요.

---

## 4. 제출 전 체크리스트
- [ ] `scripts/package.sh`로 만든 zip의 루트에 `manifest.json`이 있는지 (확인됨)
- [ ] 버전이 이전에 올린 것보다 높은지 (스토어는 같은 버전 재업로드 불가)
- [ ] 개인정보처리방침 URL이 공개 상태로 열리는지
- [ ] 스크린샷·프로모션 타일 준비
- [ ] 심사 후 공개 범위: **공개(Public)** 또는 링크 있는 사람만(Unlisted) 선택 — 친구에게만 줄 거면 *Unlisted*가 편합니다
- [ ] 심사 거절 시: 거절 사유 메일의 정책명을 확인하고 위 '권한별 사유'를 보강해 재제출

## 5. 참고
- 모든 사이트 접근 권한 때문에 심사가 길어질 수 있습니다(며칠~수 주). 거절되면 사유를 알려 주세요.
- 스토어 정책·입력 항목은 바뀔 수 있으니 대시보드의 현재 안내를 우선하세요.
- 스토어 버전으로 갈아탈 때: 개발자 모드로 로드한 기존 버전을 지우고 스토어 버전을 설치하면 학습 목록이 초기화됩니다. 갈아타기 전에 팝업에서 **학습 목록 내보내기**를 한 뒤 새 버전에서 **가져오기**를 하세요.
