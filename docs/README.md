# PRJ-0023 영수증·명함 OCR 앱 — 모바일 산출물

## 제공 파일
- `PRJ-0023_UI-설계서_v1.0.docx`
- `PRJ-0023_기능정의서_v1.0.docx`
- `PRJ-0023_API-설계서_v1.0.docx`
- `PRJ-0023_디자인-시스템_v1.0.docx`
- `PRJ-0023_모바일-인터랙티브-프로토타입-디자인-시안용.html`
- `PRJ-0023_모바일-화면-미리보기.html`

## 실행 방법
압축을 푼 뒤 `docs/PRJ-0023_모바일-화면-미리보기.html` 또는 프로토타입 HTML을 브라우저에서 엽니다. 별도 패키지 설치가 필요 없습니다. 모바일 폭에서는 하단 탭, 넓은 화면에서는 좌측 메뉴를 표시합니다.

## 기존 저장소와 기능 매핑
- `ocr_app.engine.read_text` — 이미지 OCR(Tesseract)
- `ocr_app.parse.parse_receipt` — 영수증 필드 추출 및 누락/합계 불일치 경고
- `ocr_app.parse.parse_namecard` — 명함 필드 추출 및 누락 경고
- `ocr_app.export.receipts_csv` — 영수증 CSV
- `ocr_app.export.cards_csv` — 명함 CSV
- `ocr_app.cli.main` — 현재 CLI 진입점 및 `--lang`, `--out`

## 구현 범위 주의
현재 GitHub 프로젝트는 Python CLI입니다. 모바일 카메라 촬영, REST API, 서버 OCR, 계정, 영구 보관함은 구현되어 있지 않습니다. HTML은 화면 이동, 샘플 결과 입력, 필드 수정, 세션 내 저장, CSV 다운로드가 동작하는 프론트엔드 컨셉입니다. 실제 OCR 버튼은 샘플 결과를 불러오는 데모 동작이며 업로드 이미지의 실제 OCR 결과가 아닙니다. 파일은 서버로 전송되지 않습니다.

저장소 README 및 테스트 코드에 따르면 테스트 8개가 확인되어 있고, 개발 검증 환경에 Tesseract 한글(kor) 데이터가 없어 한글 사진 OCR은 시험하지 못했습니다. 실제 사진의 인식률은 보장하지 않습니다.

원본 저장소: https://github.com/jeong-jihyun/receipt-namecard-ocr-app
