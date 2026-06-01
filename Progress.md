# CareBuddy 개발 진행 현황

> Voice-First AI Healthcare Triage Assistant
> 최종 업데이트: 2026-06-02 (2차 세션: 트리아지 개편 + 웹 안정화 + 다국어 · PR 머지 반영)

CareBuddy는 음성 기반 AI 헬스케어 트리아지 어시스턴트로, 사용자 증상을 청취해 **EMERGENCY / VISIT_HOSPITAL / HOME_CARE** 3단계로 분류합니다. 진단 도구가 아닌 트리아지 보조 도구이며, 최종 트리아지 결과에 비-진단 디스클레이머가 포함됩니다.

> ℹ️ 본 문서는 실제 소스코드 검증 + 라이브 E2E 기반입니다. (과거 문서가 미구현 기능을 "완료"로 적어 어긋난 적이 있어, 코드 기준으로 관리합니다.)

---

## 0. 요약

**스택**: SQLite · LM Studio(채팅 `gemma-2-9b`, 임베딩 `nomic-embed-text`) · Naver 지도(Local Search + NCP Reverse Geocoding) · edge-tts(`ko-KR-SunHiNeural`, 백엔드) / 웹은 브라우저 Web Speech API · FAISS · Caddy 자동 HTTPS 배포(wantitnest.co.kr)

3개 레포 모두 `main` 머지 완료. (1차: backend #12, mobile #14, dataset #1 · 2차: backend #13, mobile #15)

| 영역 | 상태 | 핵심 |
|------|------|------|
| 백엔드 | 🟢 통합 완료 | 인증·프로필·가디언·세션·병원(Naver,위치인식)·LLM채팅·의료 RAG(FAISS 16,359 docs)·이중언어. **구조화 슬롯 수집 트리아지 + 진료과 추천**. 라이브 E2E |
| 모바일 | 🟢 통합 완료 | **앱 전체 한/영 UI** + 핸즈프리 음성 자동화 + 웹 안정화 + 진료과 병원 검색 연결 |
| 데이터셋 | 🟢 적재 완료 | MedQuAD 16,359 docs FAISS 적재·검증. ICD-10은 5행 placeholder |
| 통합 | 🟢 핵심 흐름 라이브 동작 | 회원가입→상담(슬롯수집+RAG+이중언어)→트리아지(병명·진료과)→병원(진료과 매칭)→가디언 |

---

## 1. 기능 요구사항(FR) 현황

| FR | 기능 | 상태 | 비고 |
|----|------|:---:|------|
| 001 | 회원가입(동의·생년 포함) | ✅ | 라이브 |
| 002 | 로그인 (JWT HS256) | ✅ | |
| 003 | 토큰 갱신 | ✅ | 회전 없음(만료까지 유효) |
| 004 | 로그아웃 | ✅ | `/auth/logout` + Redis 블록리스트 |
| 005 | 가디언 설정 | ✅ | `/users/me/guardians` CRUD, 소유권 403 |
| 006 | 실행 TTS 인사 | ✅ | 자동 재생 |
| 007 | STT 자동 활성 | ✅ | TTS 종료 후 자동 청취(웹은 권한/브라우저 의존) |
| 008 | 실시간 자막 | ✅ | 부분 결과 표시 |
| 009 | 스트리밍 TTS | 🟡 | 청크 스트리밍 아님(웹은 Web Speech API 단위 재생) |
| 010 | 텍스트 폴백 | ✅ | |
| 011 | 퀵리플라이 | ✅ | |
| 012 | 구조화 증상 수집 | ✅ | **필수 슬롯 5종(주요 증상·발병/지속·심한 정도·동반 증상·기저질환/약) 시스템 주도 수집** |
| 013 | 3단계 트리아지 | ✅ | 슬롯 완비 시 분류, 라이브 |
| 014 | 비-진단 디스클레이머 | ✅ | **최종 결과에만**(언어별 ko/en) |
| 015 | 응급 키워드 감지 | ✅ | 클라+서버 |
| 016 | 가디언 알림 | 🟡 | 엔드포인트 동작, SMS는 stub |
| 017/018/019 | 병원검색/카드/내비 | ✅ | Naver + 역지오코딩 + **진료과 키워드 매칭**, 라이브 |
| 020 | 데이터 저장 동의 | 🟡 | 저장됨, 강제 게이팅 미적용 |
| 021 | 세션 저장 | 🟡 | 텍스트만(getSession 메시지 반환 수정), 오디오 미저장 |
| 022 | 세션 히스토리 | ✅ | 페이지네이션 응답 |
| 023 | 세션 삭제 | ✅ | 204, CASCADE, 소유권 |
| 024/025 | 의료 RAG | ✅ | FAISS 16,359 docs + 최종 유사 병명 검색 |

**다국어/트리아지 핵심 동작**:
- **앱 전체 UI**가 언어 토글(KO/EN)에 따라 즉시 전환.
- **대화는 사용자 언어 그대로** LLM에 전달(번역 오역 방지), RAG 검색 쿼리만 영어로 번역.
- **심한 정도는 1~10 척도**(설명 포함)로 질문.
- 최종 결과에 **가장 유사한 병명(한글 모드면 한글)** + **추천 진료과** 안내(참고용·비진단), 추천 진료과는 병원 검색 키워드로 사용.

---

## 2. 백엔드 (`carebuddy-backend/`)

**엔드포인트** (`/api/v1`): `auth/{register,login,refresh,logout}` · `users/me` (+`/guardians[/{id}]`) · `sessions` (`POST`,`GET`(페이지네이션),`GET/{id}`(메시지 포함),`DELETE/{id}`,`/{id}/messages`,`/{id}/notify-guardians`) · `hospitals/nearby`(`department` 키워드 지원) · `tts/synthesize` · `health`

- **채팅 파이프라인(개편)**: 응급 키워드 fast-path → (비응급) ①대화 응답 생성(사용자 언어) + ②**구조화 평가 호출**(필수 슬롯 충족 여부 + 트리아지 레벨 판정). 시스템이 *빠진 슬롯*을 직접 질문(빈 응답 시 템플릿 폴백). 모든 슬롯 충족(또는 턴 캡 `MAX_TURNS_BEFORE_TRIAGE`)에서 분류.
- **최종 결과**: 누적 증상으로 `retrieve_top_condition`(FAISS) → `recommend_care`로 한글 병명 + 추천 진료과(`MEDICAL_DEPARTMENTS` 16종) 산출 → `explanation`에 참고 안내, `recommended_department` 필드로 응답.
- **의료 RAG**: `app/medical/retriever.py`(FAISS 지연로딩, `retrieve_medical_context` + `retrieve_top_condition`).
- **병원**: `hospital_service.py` — Naver Local Search + NCP Reverse Geocoding. 응급=`응급실`, 추천 진료과 있으면 해당 키워드, 없으면 `병원`. mapx/mapy WGS84(÷1e7).
- **트리아지 엔진**: `app/triage/engine.py` — `build_triage_messages`(directive 주입), `assess_conversation`(슬롯/레벨 구조화 판정), `recommend_care`(병명·진료과), 슬롯 토픽/폴백 질문(한·영), `clean_reply`(메타태그 방어적 제거).
- **DB**: SQLite(`aiosqlite`). 모델 User/Session/Message/Guardian.

---

## 3. 모바일 (`carebuddy-mobile/`)

Flutter + Riverpod + GoRouter + Dio. 백엔드 계약 일치.

- **앱 전체 다국어화**: `lib/core/l10n/app_strings.dart`(`AppStrings` ko/en + `stringsProvider`), 전 화면·위젯 적용. 프로필에서 KO/EN 토글 시 즉시 전환.
- **음성 자동화**: 인사말 자동 TTS → 마이크 자동 활성 → 실시간 자막 → 응답 후 재청취 루프. **TTS 종료 후 자동 마이크(가드 버그 수정)**, 발화 종료 텀 2초, **음성 버튼 상시 표시**.
- **상담 상태**: 새 세션마다 상태 초기화(이전 트리아지가 입력 막던 버그 해결), 과거 대화 내용 표시(getSession 수정 연동).
- **병원**: 트리아지 결과의 `recommendedDepartment`를 `/hospitals/nearby?department=`로 전달해 진료과 매칭.
- **웹 안정화(Flutter 3.41)**:
  - 토큰 저장: 웹은 `shared_preferences`(flutter_secure_storage_web 1.2.1 크래시 회피), 모바일은 flutter_secure_storage.
  - TTS: 웹은 브라우저 **Web Speech API 직접 사용**(`tts_web.dart`, 음성 목록 로드 후 언어 일치 음성 선택; flutter_tts_web 4.2.5 `onBoundary` 크래시 회피), 모바일은 flutter_tts.
- `flutter analyze` 통과(기존 info/warning 외 신규 에러 0).

---

## 4. 데이터셋 (`carebuddy-dataset/`)

- `cleaned_data/medquad_clean.jsonl` — 16,359행 → 백엔드 FAISS 적재 완료(인덱스 72MB). `metadata.question`에서 병명 추출.
- `cleaned_data/icd10_clean.csv` — **5행 placeholder**(원천 코퍼스 확보 필요)

---

## 5. 배포 (원격 데모)

- 정적 `flutter build web --release --no-web-resources-cdn`(CanvasKit 로컬 서빙) → **Caddy** 자동 HTTPS 리버스 프록시.
- `https://wantitnest.co.kr` — 프론트 정적 서빙 + `/api/*`,`/health` → 백엔드(:8000). 서비스워커 비활성(캐시 회피).
- 백엔드 Docker(api/db/redis), LM Studio는 호스트(`host.docker.internal:1234`).

---

## 6. 알려진 보류 항목 (의도 / 후속)

| 항목 | 성격 |
|------|------|
| 채팅 지연 | 턴당 LLM 2회 호출(대화+평가) + 최종 시 추가 호출(번역·병명·진료과)로 더 느려짐. 레버: 더 작은 모델 / GPU / 호출 통합 |
| FR-016 SMS | stub — Twilio 등 외부 연동 필요 |
| FR-021 오디오 저장 | 텍스트만 |
| FR-020 동의 강제 | 저장만, 게이팅 미적용 |
| FR-003 토큰 회전 | refresh 시 기존 토큰 유지 |
| FR-009 스트리밍 TTS | 청크 스트리밍 아님 |
| 웹 STT | speech_to_text 웹은 브라우저/마이크 권한·제스처 의존(불안정) |
| 병명·진료과 정확도 | 코퍼스 + 로컬 모델 번역 한계 → "참고용·비진단" 표기 |
| ICD-10 데이터 | 5행 placeholder |

---

## 7. SRS 대비 주요 편차

| 항목 | SRS | 실제 |
|------|-----|------|
| 언어 | 영어 전용 | 한/영 이중언어(UI 포함) |
| LLM | OpenAI GPT | LM Studio 로컬(gemma-2-9b) |
| 지도 | Google Maps | Naver |
| TTS | ElevenLabs | edge-tts(백엔드) / 웹 Web Speech API |
| STT | 서버 Whisper | 모바일/브라우저 온디바이스 |
| DB | PostgreSQL | SQLite |
| JWT | RS256 | HS256 |
| 지연 | ≤4초 | 로컬 모델·다중 호출로 더 김 |

---

## 8. 머지된 PR

- backend `#12` — 트랙 A 계약정렬 + Naver 지도 + 의료 RAG + 이중언어 + 인증/디스클레이머
- mobile `#14` — 언어 토글 + 핸즈프리 음성 자동화
- dataset `#1` — frontmatter 변환 사전작업
- backend `#13` — **구조화 슬롯 수집 트리아지 + 진료과 기반 병원 매칭**(심한 정도 1~10, 디스클레이머 최종에만, 대화 원문 유지, 한글 병명·진료과, getSession 메시지/페이지네이션 수정)
- mobile `#15` — **전체 다국어 UI + 웹 TTS/저장소 수정 + 음성 루프·진료과 병원 연결**

## 9. 다음 후보 (우선순위 제안)

1. 음성 자동화 실기기 테스트(웹 STT 한계 고려)
2. 채팅 지연 개선(호출 통합 / 더 작은 모델 / GPU)
3. 병명·진료과 매칭 품질 개선(코퍼스 확장, 번역 보정)
4. SMS 실연동, 동의 강제, 오디오 저장
5. ICD-10 원천 데이터 확보 → KB 확장
6. SRS 문서를 실제 스택에 맞게 개정
