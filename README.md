# 에듀테크 캔디 팝업 (2026 경남 에듀테크 시연 및 설명회 · 12/14~15)
- 구성: index.html + data.js(업체·배정·배치도·저장소) + intro.js(업체 소개) + sync.js(서버) + app.js(선생님 화면) + admin.js(운영실) + consult.js(상담 예약·매칭) + pick.js(키워드로 찾기) + chat.js(직접 적어 찾기) + qr.js(QR 생성)
- 서버: Firebase `gne-edutech-expo` (coolhot1274 계정, Spark 무료, Firestore 서울). 선생님=익명 로그인, 운영실=같은 주소 `#admin` 또는 교육청 로고 5번 탭 → 비밀번호(파일은 저장소 밖 `_private/`)
- 테스트: 주소 끝에 `?test=1` → 부스 카드에 '테스트: 바로 받기' 버튼. 실제는 부스 QR(`?s=A-8.코드`) 또는 QR 아래 4자리 코드.
- 운영실: 통계 / 상담 코너(요청 큐·시간표) / 체험 쪽지 / 설문 / 연락 희망 / 업체 리포트 / 부스 배정 / 이벤트 설정 / 추첨 / QR 인쇄 / 테스트(서버 기록 비우기)
- 로컬 실행: `python3 -m http.server` 후 http://127.0.0.1:8000/
