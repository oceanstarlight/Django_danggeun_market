# 중간 보고서 — 폴리마켓: Django 기반 동네 중고거래 웹 서비스

| 항목 | 내용 |
|---|---|
| 과목 담당 | 고진형 교수님 |
| 제출자 | 학번: 2605111001 / 이름: 김민규 |
| 완성일 | 2026-11-24 |
| 저장소 | https://github.com/oceanstarlight/Django_danggeun_market |
| 서비스 주소 (Render) | https://django-danggeun-market-vwl5.onrender.com |
| 분석 기준 | git HEAD `ee841ef` (중간 버전) |

> 세부 근거(코드 행 번호·상세 설명)는 [중간 보고서 상세판](report.md)에 있다.

---

## 1. 프로젝트 개요

**폴리마켓(Poly Market)**은 당근마켓을 참고해 만든 **동네 중고거래 웹 서비스**다. 중간 단계의 목표는 중고거래의 기본 흐름인 **회원가입 → 상품 등록 → 찜 → 판매자와의 실시간 채팅**을 하나의 Django 애플리케이션으로 구현하고, 실제 서버(Render)에 배포하는 것이었다.

| 영역 | 구현 내용 |
|---|---|
| 회원 | 회원가입(아이디·이름·생년월일·휴대폰, 중복 검사), 로그인, 로그아웃 |
| 상품 | 목록·검색, 등록, 상세(조회수 증가), 수정, 삭제(작성자만), 이미지 업로드 |
| 찜 | 상세 화면에서 찜 / 찜 취소 토글 |
| 채팅 | 상품별 1:1 채팅방, 내 채팅 목록, WebSocket 실시간 메시지 |
| 메인 | 조회수 상위 5개 "지금 뜨는 중고거래" |
| 운영 | Django Admin, Render 배포, 헬스 체크(`/state/`) |

**개발 일정**: 9월 환경 구축(프로젝트 생성, Supabase 연동) → 10월 기능 구현(인증, 상품, 찜, 채팅) → 10월 말 UI 리디자인 → 11월 초 Render 배포. 커밋 17개, Pull Request 2건으로 협업했다.

---

## 2. 기술 스택과 구조

| 구분 | 기술 |
|---|---|
| Backend | Python 3, Django 5.2 |
| 실시간 통신 | Django Channels + Daphne(ASGI) + WebSocket |
| DB / 파일 | Supabase PostgreSQL / Supabase Storage(`product-images` 버킷) |
| Frontend | Django Template + 공용 CSS 1개 + Vanilla JS |
| 배포 | Render (`build.sh`), WhiteNoise(정적 파일) |

구조는 설정 패키지 `config/`와 단일 앱 `market/`으로 이루어진다. 하나의 ASGI 애플리케이션이 일반 HTTP 요청과 채팅 WebSocket을 함께 처리한다.

```
 브라우저 ── HTTP ──▶ Django 뷰(market/views.py) ──▶ 템플릿
        └─ WebSocket(/ws/chat/<id>/) ──▶ ChatConsumer ──▶ 채널 레이어(InMemory) ──▶ 같은 방 참여자
 Django ORM ──▶ Supabase PostgreSQL        이미지 업로드 ──▶ Supabase Storage (공개 URL 저장)
```

---

## 3. 데이터 모델

| 모델 | 핵심 필드 | 특징 |
|---|---|---|
| `Profile` | `user`(1:1), `birth_date`, `phone` | 휴대폰 번호 `unique` |
| `Product` | `seller`, `title`, `content`, `image_url`, `region`, `price`, `negotiable`, `view_count` | 최신순 정렬, 찜 수·채팅 수 계산 속성 |
| `Wishlist` | `user`, `product` | `(user, product)` 유일 제약 → 중복 찜 방지 |
| `ChatRoom` | `product`, `seller`, `buyer` | `(product, buyer)` 유일 제약 → 구매자·상품당 방 1개 |
| `ChatMessage` | `room`, `sender`, `content`, `created_at` | 시간순 정렬 |

---

## 4. 주요 기능

- **회원가입 / 로그인**: `UserCreationForm`을 확장해 이름·생년월일·휴대폰을 받고, 가입과 동시에 `Profile`을 만들고 바로 로그인시킨다. 로그아웃은 CSRF 토큰이 있는 POST 요청으로만 처리한다.
- **상품 검색**: `Q` 객체로 제목·본문·지역 중 하나라도 검색어를 포함하면 결과에 넣는다.
- **등록 · 수정 · 삭제**: 판매자는 서버에서 `request.user`로 지정하고, 수정·삭제는 작성자가 아니면 `PermissionDenied`로 막는다.
- **이미지 업로드**: `products/{user_id}/{uuid}.{확장자}` 경로로 Supabase Storage에 올리고 공개 URL만 DB에 저장한다.
- **조회수**: `F()` 표현식으로 DB가 직접 1을 더하게 해 동시 요청에도 값이 유실되지 않는다.

```python
Product.objects.filter(id=product.id).update(view_count=F("view_count") + 1)
```

- **찜 토글**: `get_or_create()`의 `created` 값으로 버튼 하나에서 찜 / 취소를 처리한다. 본인 상품은 찜할 수 없다.
- **실시간 채팅**: `ChatConsumer`가 연결 시 로그인·참여자 여부를 검사하고, 받은 메시지를 DB에 저장한 뒤 같은 방 그룹으로 전송한다. 브라우저는 받은 메시지를 `textContent`로 넣어 XSS를 막는다.

```
입력 → WebSocket send → receive_json → ChatMessage 저장 → group_send → 각 참여자 onmessage → 화면 추가
```

---

## 5. 화면 구성

공용 스타일시트 하나에 색상·모서리·그림자 같은 디자인 토큰을 모았고, 데스크톱 3단 → 태블릿 2단 → 모바일 1단으로 바뀌는 반응형 그리드를 적용했다.

<table class="shots">
<tr>
<td><img src="images/01_main.png" alt="메인 화면"><br>메인 (조회수 TOP 5)</td>
<td><img src="images/02_product_list.png" alt="상품 목록"><br>상품 목록 · 검색</td>
</tr>
<tr>
<td><img src="images/06_product_detail_login.png" alt="상품 상세"><br>상품 상세 (찜 · 채팅 버튼)</td>
<td><img src="images/09_product_form.png" alt="상품 등록"><br>상품 등록</td>
</tr>
<tr>
<td><img src="images/07_chat_list.png" alt="채팅 목록"><br>채팅 목록</td>
<td><img src="images/08_chat_room.png" alt="채팅방"><br>실시간 채팅방</td>
</tr>
<tr>
<td><img src="images/05_signup.png" alt="회원가입"><br>회원가입</td>
<td><img src="images/11_mobile_list.png" alt="모바일" class="narrow"><br>모바일(390px) 목록</td>
</tr>
</table>

---

## 6. 배포

Render에 배포했다. `build.sh`가 **패키지 설치 → `collectstatic` → `migrate`** 순서로 실행되고, WhiteNoise가 정적 파일을 제공한다. `SECRET_KEY`와 DB·Supabase 접속 정보는 환경 변수로 분리했고, `/state/` 헬스 체크 경로를 추가했다.

---

## 7. 한계점과 기말 계획

| 구분 | 확인된 문제 |
|---|---|
| 버그 | `LOGIN_URL` 미설정으로 로그인 필요 페이지 접근 시 404, `requirements.txt`에 Pillow 누락 |
| 기능 부족 | 이미지 1장, 카테고리·거래상태 없음, 채팅 읽음 표시·재연결 없음, 채팅 목록이 최근 대화순이 아님 |
| 구조 | 모든 로직이 `views.py` 한 파일(491행)에 집중, 테스트 없음, 상품 카드마다 COUNT 쿼리(N+1) |
| 설정 | `DEBUG = False` 하드코딩, 공통 base 템플릿 없음, `staticfiles/` 커밋, 의존성 파일 인코딩·중복 문제 |

**기말 계획**

1. 앱 분리와 서비스 레이어 도입, 위 버그·설정 정리, 테스트 작성
2. Tailwind CSS + HTMX로 디자인 전면 개편
3. 동네·카테고리·거래상태·다중 이미지·거래 후기·알림·신고/차단·채팅 개선
4. Gemini AI 기능 4종: 설명 생성, 사진 인식, 사기 탐지, 가격 협상 답장 초안

---

## 8. 결론

중간 단계에서 폴리마켓은 Django와 Channels로 회원·상품·찜·실시간 채팅까지 중고거래의 핵심 흐름을 구현하고 Render 배포까지 마쳤다. `F()` 표현식, 유일 제약, HTTP·WebSocket 양쪽의 권한 검사, `textContent`를 이용한 XSS 방지 같은 기본 원칙을 지켰다. 반면 설정 버그, 테스트 부재, 한 파일에 몰린 로직 같은 과제도 확인했고, 이를 기말 단계에서 해결하기로 했다.
