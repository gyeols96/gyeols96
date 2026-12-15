<p align="right"><a href="#ko">한국어</a> · <a href="#en">English</a></p>

<a name="ko"></a>

### 안녕하세요, 조한결입니다 👋

반도체 레이저(VCSEL) R&D 연구원입니다.
연구실과 현장에서 반복되는 일을 직접 찾아 **AI 코딩 도구로 자동화**하고, 회사에 AI를 적용하는 방법을 탐색하고 있습니다.
소프트웨어 전공은 아니지만, "무엇을 왜 만들지"를 정하고 결과가 맞는지 검증하는 일은 직접 합니다.

---

#### 🔬 업무 자동화 (보안상 비공개 · 암호화 저장소)
| 프로젝트 | 하는 일 |
|---|---|
| **VCSEL 자동 측정 시스템** | 레이저 드라이버·광 파워미터·오실로스코프·파이로미터를 PC에서 제어해 LIV(광출력-전류-전압) 스윕, 열 안정성, 웨이퍼 가열 시험을 자동으로 측정하고, 엑셀 리포트와 비교 그래프까지 자동 생성 |
| **출하 검사 측정 도우미** | 제품 구성을 고르면 측정 양식 엑셀을 자동으로 만들고, 측정값을 채운 양식에서 출하 성적서를 자동 작성 |
| **부품 재고 관리** | 바코드 스캐너로 부품 릴 입고·사용을 찍어 누적 장부에 기록하고, 기존 양식 그대로 월별 재고표를 자동 작성 (프로그램판·엑셀판) |
| **라벨 프로그램** | 장비·부품 라벨을 목록 붙여넣기나 자동 번호로 한 번에 생성해 라벨 프린터로 출력. 출하 이력에서 가져오기, 자유 디자인 편집 |
| **QR 생성기** | 제품 정보를 QR로 만들어 라벨 인쇄. 현장 스캐너가 한글을 못 읽는 문제를 인코딩 방식으로 해결 |

> 업무 코드는 회사 자료 보호를 위해 측정 데이터 없이 코드만, 암호화해서 보관합니다. 활동 기록만 공개됩니다.

#### 🎮 개인 프로젝트
| 프로젝트 | 하는 일 |
|---|---|
| **집체크 (zip-check)** | 주소와 등기부 PDF를 넣으면 부동산 매수 전에 확인할 위험(권리 관계, 시세 대비 가격, 건물 용도)을 한 화면 리포트로 정리. "문제 없음"보다 "확인하지 못한 것"을 분명히 보여 주는 것이 원칙 |
| **유스에서 레전드까지** | 15세 유스 선수를 키워 은퇴까지의 축구 인생을 사는 모바일 브라우저 게임 |
| **블로그 글쓰기 보조** | 내 블로그 글의 말투·구성·서식을 분석해 초안을 만들고, 해시태그를 조사해 붙이는 반자동 도구 (발행은 사람이 직접) |
| **Roblox 맵 제작** | Roblox Studio 맵과 Luau 스크립트 (상점, 레이스, 아이템) |

---

#### 🤖 일하는 방식: AI와 함께, 검증은 꼼꼼하게
- **두 AI 교차 검수:** 개발은 Claude Code, 검수는 다른 회사 모델(Gemini)이 맡아 기능마다 PASS/FAIL을 판정하고, 판정과 대응을 기록으로 남깁니다.
- **요구사항부터:** 코딩 전에 예외 상황까지 질문으로 정리한 기획서(spec)와 할 일 목록을 먼저 만듭니다.
- **근거 있는 완료:** "다 됐다"는 말 대신 실행 결과·테스트·화면으로 확인합니다. 숫자가 걸린 계산은 별도 정답 계산기로 대조합니다.
- **보안 우선:** 키·비밀번호는 코드에 넣지 않고, 회사 자료는 올리기 전에 자동 검사를 거칩니다.

#### 🛠 다루는 도구
Python (PySide6 · tkinter · openpyxl · 장비 통신) · TypeScript · Streamlit · Playwright · Luau · Excel VBA · PyInstaller · Git · Claude Code · Gemini

---
---

<a name="en"></a>

### Hi, I'm Hangyeol Cho 👋

I'm an R&D engineer working on semiconductor lasers (VCSELs).
I find repetitive work in the lab and on the production floor and **automate it with AI coding tools**, while exploring how AI can be applied across the company.
I don't have a software degree, but I own the parts that matter most: deciding *what* to build and *why*, and verifying that the results are correct.

---

#### 🔬 Work Automation (private · encrypted repositories)
| Project | What it does |
|---|---|
| **VCSEL Automated Measurement** | Controls laser drivers, optical power meters, oscilloscopes and pyrometers from a PC to run LIV (light-current-voltage) sweeps, thermal-stability and wafer-heating tests automatically, then generates Excel reports and comparison charts |
| **Shipping Inspection Assistant** | Builds measurement-form spreadsheets from a selected product configuration, then writes the shipping inspection certificate from the filled-in form |
| **Parts Inventory Manager** | Logs incoming and consumed parts reels with a barcode scanner into a cumulative ledger and produces the monthly inventory report in the existing format (desktop app and Excel versions) |
| **Label Maker** | Generates equipment/part labels in bulk from a pasted list or auto-numbering and prints them on a label printer; imports from shipping history and supports free-form design |
| **QR Generator** | Encodes product information as QR codes for label printing; solved an issue where shop-floor scanners could not read Korean text by changing the encoding |

> To protect company information, work repositories contain code only (no measurement data) and are stored encrypted. Only the activity history is public.

#### 🎮 Personal Projects
| Project | What it does |
|---|---|
| **zip-check** | Upload an address and a property registry PDF to get a one-page risk report before buying a home (title issues, price vs. recent transactions, building use). Designed to state clearly what it *could not* verify rather than claiming "no problems" |
| **Youth to Legend** | A mobile browser game where you raise a 15-year-old academy player through an entire football career to retirement |
| **Blog Writing Assistant** | Analyzes the tone, structure and formatting of my own blog posts to draft new ones and research hashtags; semi-automatic, with a human pressing *Publish* |
| **Roblox Map Building** | Roblox Studio maps and Luau scripts (shop, races, items) |

---

#### 🤖 How I Work: AI-assisted, rigorously verified
- **Cross-model review:** Claude Code develops, and a model from a different vendor (Gemini) reviews each feature with a PASS/FAIL verdict; verdicts and responses are kept as records.
- **Requirements first:** Before coding, edge cases are worked out through questions into a spec and a to-do list.
- **Evidence-based "done":** Completion is shown with run output, tests and screenshots, not just claimed. Number-critical calculations are cross-checked against an independent reference calculator.
- **Security first:** No keys or passwords in code; company material passes an automated check before any upload.

#### 🛠 Tools
Python (PySide6 · tkinter · openpyxl · instrument communication) · TypeScript · Streamlit · Playwright · Luau · Excel VBA · PyInstaller · Git · Claude Code · Gemini
