# Chapter 9.5: Network Security - Web Security (수업노트)

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

슬라이드 번호는 PDF 페이지 기준(`p.N`). 시험 범위인 Web security 부분(p.63~91)만 정리.

## 1. Top 3 웹 취약점 (OWASP) *(p.64)*

| 취약점 | 한 줄 요약 |
|---|---|
| **XSS** (Cross-site scripting) | 나쁜 사이트가 피해자에게 **스크립트**를 보내 정직한 사이트의 정보를 훔침 |
| **CSRF** (Cross-site request forgery) | 나쁜 사이트가 피해자의 **인증정보(쿠키)를 이용해** 정상 사이트로 요청을 보내게 함 |
| **SQL Injection** | 브라우저가 악성 입력을 보내고, 입력 검사가 부실해서 악성 SQL 쿼리가 실행됨 (Ch.5에서 다룸) |

## 2. Static vs Dynamic Web *(p.65~66)*

- **Static web page**: 서버가 저장된 `index.html`을 그대로 돌려줌
- **Dynamic web application**: 서버(`index.php`, `default.asp`)가 **DB에 쿼리**를 보내고 결과로 HTML을 **만들어서** 돌려줌 → 사용자 입력이 페이지/쿼리에 섞이면서 XSS, SQLi가 생김

## 3. XSS *(p.67~82)*

**XSS**: 공격자가 웹 애플리케이션이 생성하는 페이지에 **스크립트 코드를 주입**할 수 있는 취약점. *(p.68)*

### 기본 원리 *(p.69~72)*
- 입력 문자열을 받아 다음 페이지에 그대로 출력하는 페이지가 있다고 하자
- HTML 태그를 넣으면 태그로 렌더링되고, JavaScript를 넣으면 **실행됨**
- 예: `Default.aspx?id=<script>alert('you have been hacked');</script>`

### XSS 종류 *(p.73)*

| 종류 | 설명 |
|---|---|
| **Reflected XSS** (type 1) | 공격 스크립트가 피해 사이트 페이지의 일부로 **사용자에게 반사되어** 돌아옴 (URL에 담아 클릭 유도) |
| **Stored XSS** (type 2) | 공격자가 악성 코드를 웹앱이 관리하는 자원(**DB, 게시판**)에 **저장**해 둠 → 방문자 모두 감염 |
| DOM-based XSS | (시간상 생략) |

### Reflected XSS 시나리오 *(p.74~77)*
1. 공격자가 이메일 주소 수집 → 악성 링크가 담긴 메일 발송
2. 사용자가 링크 클릭 → 은행 사이트가 사용자 입력(스크립트)을 **echo**
3. 은행 사이트 맥락에서 스크립트가 실행돼 비밀번호/보안카드/OTP 등을 입력받아 **공격 서버로 전송**
- 사례: **PayPal (2006)** - 정상 PayPal URL에 코드 주입 → 피싱 사이트로 리다이렉트
- 사례: **Adobe PDF viewer (≤7.9)** - `file.pdf#s=javascript:...` 처럼 URL **fragment**에 JS를 넣으면 PDF가 호스팅된 도메인 맥락에서 실행

### Stored XSS 사례 *(p.78~80)*
- **Samy worm (MySpace)**: `<script>` 등은 필터링됐지만 **CSS 안의 JavaScript**(`background:url('javascript:...')`), `java\nscript` 같은 우회로 주입 → 방문자를 감염시키고 Samy를 친구로 추가, **24시간에 수백만 명**
- **이미지를 이용한 Stored XSS**: `pic.jpg`에 HTML을 넣으면 IE가 Content-Type을 무시하고 **HTML로 렌더링** → 이미지 업로드 사이트에 스크립트를 "이미지"로 업로드

### XSS 방어 *(p.81~82)*
- 모든 파라미터(헤더, 쿠키, 쿼리 스트링, 폼 필드, hidden 필드)를 **허용 기준(spec)으로 검증**
- 위험한 내용을 찾아 지우는 필터링(**negative**/signature 정책)은 인코딩 우회가 너무 많아서 불완전
- **Positive security policy**(허용할 것만 명시)를 권장
- **클라이언트 데이터는 절대 믿지 말 것**, 특수문자는 제거/인코딩 (비표준 UTF-8 등 인코딩 주의)

## 4. CSRF *(p.83~91)*

**CSRF**: 사용자가 로그인된 상태에서 공격자 사이트가 사용자의 브라우저로 하여금 피해 사이트에 요청을 보내게 해서, **피해 사이트가 그 요청을 사용자 본인이 보낸 것으로 믿게** 만드는 공격.

### Classic CSRF *(p.84~85)*
1. 사용자가 피해 사이트에 로그인 (세션 쿠키 보유)
2. 사용자가 공격자 사이트(또는 다른 사이트의 공격자 iframe)를 로드
3. 공격자 페이지가 피해 사이트로 HTTP 요청을 보냄 → 브라우저가 **쿠키(`SessionID`)를 자동으로 붙여서** 정상 요청처럼 처리됨

### CSRF 방어 *(p.86~91)*

| 방어 | 내용 |
|---|---|
| **Secret Validation Token (CSRF token)** | 요청에 `<input type=hidden value=23a3af01b>` 같은 **추측 불가능한 비밀값** 포함, 매 요청마다 달라짐 |
| **Referer Validation** | 요청 헤더의 `Referer`로 어느 사이트에서 온 요청인지 확인, **허용된 사이트에서 온 것만** 허용 |
| Custom HTTP Header | `X-Requested-By: XMLHttpRequest` (시간상 생략) |

- Secret token 변형: Session identifier, Session-independent token, Session-dependent token, **HMAC of session identifier** *(p.87)*
- **Referer**: 이 요청 직전에 방문한 페이지 기록. A→B로 링크를 타면 B는 A에서 왔음을 앎 *(p.89)*
- **Lenient Referer validation**: Referer가 없으면 통과 → 없을 때 막지 못함 *(p.90)*
- **Strict Referer validation**: Referer가 없으면 거부 → 안전하지만 정상 요청에서도 Referer가 빠지는 경우가 있음 *(p.90)*
- Referer 문제: **프라이버시 정보 유출**(내부 URL 노출), 공격자가 Referer를 **위변조/삭제** 가능 *(p.91)*
