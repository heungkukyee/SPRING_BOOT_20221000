# 자바웹 프로그래밍(2) - Spring Boot 게시판 제작

Spring Boot를 활용해 개인 포트폴리오 웹페이지를 제작하고, 데이터베이스 연동부터 회원 관리, 게시판, 모집 신청 및 실시간 알림, 동시성 제어까지 단계적으로 구현한 자바웹프로그래밍(2) 프로젝트이다. 각 주차의 학습 내용과 연습문제 해결 과정, 수정 코드 및 실행 결과를 정리하였다.

- **GitHub:** [SPRING_BOOT_20221000](https://github.com/heungkukyee/SPRING_BOOT_20221000)
- **사용 OS:** macOS 27
- **개발 환경:** Java 21, Spring Boot 4.1.1
- **데이터베이스:** MySQL
- **기타:** Postman

## 주차별 학습 및 연습문제 현황

| 주차 | 주요 학습 내용 | 연습문제 구현 내역 | 상태 |
| :---: | :--- | :--- | :---: |
| 2주차 | 개발환경 설정 및 테스트 | URL 맵핑과 컨트롤러 추가 | ✅ |
| 3주차 | 포트폴리오 작성 | 프로필 수정 & lighthouse 원인 분석 | ✅ |
| 4주차 | 데이터베이스 연동 | 사용자 추가 및 출력 | ✅ |
| 5주차 | 로그인/로그아웃 & 비밀번호 암호화 | 로그인 상태 유지 & 비밀번호 확인 검증 | ✅ |
| 6주차 | 권한(ROLE) 접근 제어 & 관리자 페이지 분리 | 관리자 보호 & 매니저 권한 추가 & 회원목록 메뉴 숨기기 | ✅ |
| 7주차 | 휴강(졸업작품 전시회) | - | - |
| 8주차 | 회원 관리 REST API(JSON) & Postman | 회원 검색 & 오류 처리 모으기 | ✅ |
| 9주차 | 중간고사 | - | - |
| 10주차 | 게시판 만들기 (CRUD) & 본인 글만 수정·삭제 | 조회수 & 내가 쓴 글 모아 보기 | ✅ |
| 11주차 | 페이징 검색 & 댓글 | 내가 쓴 글 페이징 & 작성자로 검색 | ✅ |
| 12주차 | 파일 업로드 & 장바구니와 트랜잭션 | 신청 취소 & 신청자가 있는 모집글 삭제 정리 | ✅ |
| 13주차 | WebSocket 남은 자리 실시간 신청 & 댓글 알림 | 신청 취소 실시간 & 댓글 알림 | ✅ |
| 14주차 | 동시성 제어 & 선착순 신청 | 잠금 순서 통일 | ✅ |
| 15주차 | 기말고사 | - | - |

---

## 1. 주차별 학습 내용 정리

### 2주차 - 개발환경 설정 및 테스트

VS Code에서 Java와 Spring Boot 확장 기능을 설정하고 Maven 프로젝트를 생성하는 방법을 학습하였다. `DemoApplication.java`의 `@SpringBootApplication`과 `SpringApplication.run()`을 사용해 내장 Tomcat 서버를 실행하고, 브라우저에서 로컬 웹페이지에 접속하였다. MVC 패턴에서 Controller가 URL 요청을 처리하고 Model에 데이터를 담아 View로 전달하는 흐름을 익혔으며, Thymeleaf의 `th:text`로 서버 데이터를 HTML에 출력하는 방법을 실습하였다. 또한 `templates`와 `static` 디렉터리의 역할 및 GitHub에 실습 코드를 업로드하는 기본 과정을 학습하였다.

---

### 3주차 - 포트폴리오 작성하기 - 프론트엔드

Bootstrap 5 기반의 TemplateMo First Portfolio 템플릿을 Spring Boot 프로젝트에 적용하여 개인 포트폴리오 페이지를 제작하였다. HTML은 `templates`에, CSS·JavaScript·이미지·폰트 등의 리소스는 `static`에 배치하고 Thymeleaf의 `@{...}`를 활용해 자원 경로를 연결하는 방법을 익혔다. 반응형 레이아웃, 네비게이션 앵커, Bootstrap Icons를 활용해 화면의 메뉴 및 기술 소개 영역을 수정하고, `public` 디렉터리를 이용해 정적 상세 페이지를 제공하는 방식도 학습하였다. Chrome 개발자 도구의 Lighthouse를 활용해 데스크톱과 모바일에서 페이지 성능을 측정하고, 성능 점수와 렌더링 지표를 비교하였다.

---

### 4주차 - 데이터베이스 연동 및 테스트

MySQL과 Spring Data JPA를 연동하고, `application.properties`에서 데이터베이스 연결 설정을 관리하는 방법을 학습하였다. JPA가 Java 객체와 데이터베이스 테이블을 매핑하는 ORM 방식과, `@Entity`, `@Table`, `@Id`, `@GeneratedValue` 등의 애노테이션 역할을 익혔다. 프로젝트를 Controller, Service, Repository, Domain 계층으로 분리하고 `JpaRepository`의 기본 메서드를 활용해 데이터를 조회하였다. Controller에서 조회 결과를 Model에 담아 Thymeleaf의 `th:each`로 여러 사용자 정보를 반복 출력하는 과정까지 구현하였다.

---

### 5주차 - 로그인·로그아웃 및 비밀번호 암호화

Spring Security를 적용해 로그인과 로그아웃을 구현하고, 인증과 인가가 서로 다른 개념임을 학습하였다. `SecurityFilterChain`에서 URL별 접근 규칙, 폼 로그인 및 로그아웃 경로를 설정하고, 공개 페이지와 로그인 필요 페이지를 구분하였다. 회원가입 시 비밀번호는 BCrypt의 단방향 해시로 저장하고 로그인 시에는 `UserDetailsService`의 회원 조회와 PasswordEncoder의 비교 기능을 이용하는 과정을 익혔다. 세션과 쿠키의 역할, CSRF 보호, 폼 입력 DTO를 분리해 권한 조작을 방지하는 방법 및 데이터베이스 접속 정보를 별도 비밀 설정 파일로 관리하는 방법도 학습하였다.

---

### 6주차 - 권한 관리 및 관리자 페이지

Spring Security에서 역할 기반 접근 제어(RBAC)를 적용하고 USER, MANAGER, ADMIN 권한의 역할을 구분하는 방법을 학습하였다. `Principal`과 `SecurityContextHolder`를 활용해 현재 로그인한 사용자의 정보를 확인하고, `hasRole()`, `hasAnyRole()`로 URL 접근 규칙을 지정하였다. Thymeleaf의 `sec:authorize`로 메뉴를 표시하거나 숨기는 것만으로는 보안이 완성되지 않으므로, URL 규칙과 `@EnableMethodSecurity` 및 `@PreAuthorize`를 사용한 서비스 메서드 제어를 함께 적용하는 방식을 익혔다. 관리자 회원 목록에서 권한 변경과 회원 삭제 기능을 구현하고, 권한 변경 후에는 다시 로그인해야 세션에 변경된 권한이 반영되는 점을 확인하였다.

---

### 7주차 - 휴강

졸업작품 전시회로 인한 휴강

---

### 8주차 - REST API와 JSON (강의안 7주차)

기존 `@Controller`가 Thymeleaf를 통해 HTML 화면을 반환하는 방식과 `@RestController`가 JSON 데이터를 반환하는 REST API의 차이를 학습하였다. HTTP 메서드 GET, POST, PATCH, DELETE로 회원 조회·등록·권한 변경·삭제를 구현하고 `ResponseEntity`를 통해 200, 201, 204, 400, 401, 403, 404 등의 상태 코드를 구분하였다. 회원 엔티티를 그대로 JSON으로 반환할 때 비밀번호 해시가 노출될 수 있기 때문에 `MemberResponse` 응답 DTO로 필요한 정보만 제공하는 방법을 익혔다. Postman의 Basic 인증으로 API를 테스트하고, 브라우저의 `fetch()`로 같은 API를 호출해 화면을 새로고침하지 않고 회원 목록을 갱신하는 방식을 학습하였다.

---

### 9주차 - 중간고사

중간고사

---

### 10주차 - 게시판 CRUD와 본인 확인 (강의안 9주차)

게시글의 작성(Create), 조회(Read), 수정(Update), 삭제(Delete)를 구현하고, Spring Data JPA의 `save()`, `findAll()`, `findById()`, `delete()`와 연결하는 방법을 학습하였다. `Post` 엔티티와 회원 엔티티의 관계를 `@ManyToOne`으로 설정하여 게시글이 실제 작성자 회원과 연결되도록 구성하였다. 게시판 목록과 상세 페이지는 비로그인 사용자도 조회할 수 있도록 하고, 작성·수정·삭제 요청은 로그인한 사용자에게만 허용하는 접근 규칙을 적용하였다. 서버에서 글 작성자와 현재 로그인한 계정을 비교해 본인만 글을 수정할 수 있도록 하고, 글 삭제는 본인 또는 관리자에게만 허용하도록 구현하였다.

---

### 11주차 - 페이징·검색과 댓글 (강의안 10주차)

데이터가 많아졌을 때 모든 게시글을 한 번에 조회하지 않고 `Pageable`, `Page`, `PageRequest`로 10개씩 조회하는 페이징 방식을 학습하였다. `Page` 객체가 제공하는 현재 페이지 번호, 전체 글 수, 전체 페이지 수 등을 화면에 표시하고 검색 조건을 유지한 채 페이지를 이동하도록 구성하였다. JPQL의 LIKE 조건과 `@Param`을 사용해 제목 및 내용의 검색어를 바인딩하는 방법을 익혔다. 댓글 엔티티를 게시글과 회원에 연결하여 댓글 등록·조회·삭제를 구현하고, `CascadeType.REMOVE`를 활용한 게시글·댓글 연관 데이터 삭제 및 글·댓글을 작성한 회원의 삭제를 제한하는 참조 무결성 처리도 학습하였다.

---

### 12주차 - 파일 업로드와 신청 바구니·트랜잭션 (강의안 11주차)

기존 게시글에 정원, 신청 인원, 포스터 파일 정보를 추가해 일반 게시글과 모집글을 구분하고 남은 자리를 계산하는 기능을 학습하였다. `MultipartFile` 및 `multipart/form-data`를 사용하여 포스터 이미지를 업로드하고, 확장자 허용 목록·파일 시그니처 검증·UUID 파일명·업로드 용량 제한 등 파일 업로드 시의 보안 방법을 익혔다. `HttpSession`에 `LinkedHashSet`으로 모집글 번호를 저장하여 신청 바구니를 구현하고, 실제 신청 내역은 Enrollment 엔티티를 통해 데이터베이스에 저장하도록 구성하였다. 여러 모집글 신청이 하나의 작업으로 처리되도록 `@Transactional`을 적용하여 일부 신청이 실패할 때 전체 작업을 롤백하고, 변경 감지(Dirty Checking)로 엔티티의 변경 값을 반영하는 원리도 학습하였다.

---

### 13주차 - WebSocket 실시간 알림 (강의안 12주차)

기존 HTTP 요청·응답 방식과 달리 서버가 연결된 브라우저에 먼저 데이터를 전달할 수 있는 WebSocket을 학습하였다. STOMP의 발행·구독 구조와 브로커를 활용하여 `/topic/seats`를 구독한 모든 사용자에게 남은 자리를 전달하고, `/user/queue/notifications`로 특정 로그인 사용자에게 개인 알림을 전달하도록 구현하였다. 트랜잭션 중간에 메시지를 전송하면 이후 롤백되어도 이미 전송된 데이터는 취소되지 않는다는 문제를 이해하였다. 이를 해결하기 위해 `ApplicationEventPublisher`로 이벤트를 발행하고 `@TransactionalEventListener`가 트랜잭션 커밋 이후에만 메시지를 전송하도록 적용하여 실제 DB 상태와 화면 표시가 일치하도록 구성하였다.

---

### 14주차 - 동시성 제어와 선착순 신청 (강의안 13주차)

여러 사용자가 같은 모집글에 동시에 신청할 때 발생하는 경쟁 상태(Race Condition), 갱신 분실(Lost Update), 교착 상태(Deadlock)를 학습하였다. 낙관적 잠금은 저장 시점에 버전을 비교하고, 비관적 잠금은 행을 읽을 때 잠금을 획득하여 다른 트랜잭션의 변경을 기다리도록 한다는 차이를 이해하였다. `PostRepository.findByIdForUpdate()`에 `@Lock(LockModeType.PESSIMISTIC_WRITE)`를 적용하여 정원 검사와 신청 인원 변경을 순차적으로 처리하고, Enrollment의 `member_id`, `post_id` 복합 UNIQUE 제약으로 동일 회원의 중복 신청을 DB 단계에서도 방지하였다. `EnrollmentApiController`에서 신청 API를 제공하고, `IllegalStateException`을 공통 예외 처리기에서 409 Conflict로 응답하도록 구성하여 정원 마감 및 중복 신청을 정상적인 거절로 처리하는 방식을 학습하였다. 마지막으로 여러 모집글을 동시에 신청할 때에는 모든 트랜잭션의 잠금 순서가 동일해야 교착 상태가 줄어든다는 점을 동시 신청 실험으로 확인하였다.

---

### 15주차 - 기말고사

기말고사

---

## 2. 주차별 연습문제 정리

### 2주차 연습문제 - URL 매핑과 컨트롤러 추가

#### 연습문제 완료 내역 및 구현 방법

**URL 매핑과 컨트롤러 추가하기 — 완료**

기존 `hello.html`에서 두 번째 페이지로 이동할 수 있도록 `/hello2` 경로를 연결하고, [DemoController.java](demo/src/main/java/com/example/demo/controller/DemoController.java)에 `@GetMapping("/hello2")`를 추가하였다. `hello2()`에서 `model.addAttribute()`로 `name`, `hi`, `today`, `weather`, `good`의 다섯 가지 속성을 설정한 뒤 `hello2`라는 뷰 이름을 반환하도록 구현하였다. [hello2.html](demo/src/main/resources/templates/hello2.html)의 `th:text`에서 각 속성을 받아 순서대로 출력하였다.


#### 연습문제 구현 결과

다섯 개 속성이 모두 화면에 표시되며 홈페이지 메인으로 돌아갈 수 있는 링크도 확인하였다.

**두 번째 Hello 페이지 실행 결과**

![두 번째 Hello 페이지 실행 결과](task/week2/%EB%B6%99%EC%97%AC%EB%84%A3%EC%9D%8C%202026-09-21%2021.20.19.png)

**수정 코드 캡처**

**DemoController의 hello2 매핑 및 5개 속성**

![DemoController의 hello2 매핑 및 5개 속성](task/week2/%EB%B6%99%EC%97%AC%EB%84%A3%EC%9D%8C%202026-09-21%2021.21.36.png)

**hello2.html의 Thymeleaf 출력 코드**

![hello2.html의 Thymeleaf 출력 코드](task/week2/%EB%B6%99%EC%97%AC%EB%84%A3%EC%9D%8C%202026-09-21%2021.21.07.png)

---

### 3주차 연습문제 - 포트폴리오 수정 및 Lighthouse 원인 분석

#### ① 포트폴리오 프로필 및 기술 영역 수정

[index.html](demo/src/main/resources/templates/index.html)의 기존 서비스 소개 영역을 웹, 백엔드, 인공지능, 언리얼 시네마틱(UE5)으로 변경하고 각 분야의 설명과 아이콘을 수정하였다. [detailed_web.html](demo/src/main/resources/public/detailed_web.html)에 프론트엔드·백엔드·데이터베이스·버그 수정과 관련된 기술 스택 및 설명을 정리하였으며, 웹 영역의 Discover More 링크에서 상세 페이지로 이동하도록 구현하였다.


##### 연습문제 구현 결과

**포트폴리오 기술·경험 영역 수정 결과**

![포트폴리오 기술·경험 영역 수정 결과](task/week3/%EB%B6%99%EC%97%AC%EB%84%A3%EC%9D%8C%202026-09-24%2014.27.17.png)

**웹 상세 페이지 기술 스택**

![웹 상세 페이지 기술 스택](task/week3/%EB%B6%99%EC%97%AC%EB%84%A3%EC%9D%8C%202026-09-24%2014.20.31.png)

---

#### ② Lighthouse 성능 확인 및 원인 분석 — 완료

데스크톱과 모바일 모드에서 Lighthouse 보고서를 각각 생성하여 성능을 비교하였다. 두 환경의 성능 점수가 16점 차이 났으며, 특히 모바일에서는 최초 콘텐츠가 화면에 표시되는 FCP와 가장 큰 콘텐츠가 렌더링되는 LCP가 느리게 측정되었다.

| 지표 | 데스크톱 | 모바일 |
| --- | ---: | ---: |
| Performance | 88 | 72 |
| Accessibility | 88 | 88 |
| Best Practices | 96 | 100 |
| SEO | 91 | 91 |
| FCP (First Contentful Paint) | 0.8s | 2.4s |
| LCP (Largest Contentful Paint) | 2.1s | 12.2s |
| TBT (Total Blocking Time) | 0ms | 0ms |
| CLS (Cumulative Layout Shift) | 0 | 0 |
| Speed Index | 1.2s | 2.6s |

**성능 저하 지표:** 모바일 FCP와 LCP가 가장 뚜렷하게 악화되었다. 특히 LCP가 12.2초로 측정되어 초기 화면의 큰 이미지나 주요 콘텐츠의 로딩 속도를 개선할 필요가 있음을 확인하였다. 화면 캡처에서 확인 가능한 측정 결과를 근거로 분석했으며, 리소스별 상세 병목 원인은 추가 진단이 필요하다.

**데스크톱 Lighthouse 측정 결과**

![데스크톱 Lighthouse 측정 결과](task/week3/lighthouse_desktop.png)

**모바일 Lighthouse 측정 결과**

![모바일 Lighthouse 측정 결과](task/week3/lighthouse_mobile.png)

---

### 4주차 연습문제 - 사용자 추가 및 출력

#### 연습문제 완료 내역 및 구현 방법

**사용자 추가 및 출력하기 — 완료**

[TestDB.java](demo/src/main/java/com/example/demo/model/domain/TestDB.java)에 기존 `id`, `name` 외에 `age`(Integer)와 `gender`(String)를 추가하여 데이터베이스 테이블 구조를 확장하였다. MySQL에서 INSERT 문으로 다섯 명의 사용자 데이터를 등록하고, [TestService.java](demo/src/main/java/com/example/demo/model/service/TestService.java)의 `getAllTestDBs()`에서 `testRepository.findAll()`을 호출하도록 작성하였다. `DemoController.getAllTestDBs()`는 조회 목록을 `data4`라는 Model 속성으로 전달하며, [testdb.html](demo/src/main/resources/templates/testdb.html)은 `th:each`로 아이디·이름·나이·성별을 표로 출력한다.

#### 연습문제 구현 결과

MySQL에 입력한 다섯 명의 정보가 웹페이지의 사용자 목록에 동일하게 출력되었다.

**MySQL 사용자 5명 조회 결과**

![MySQL 사용자 5명 조회 결과](task/week4/%EB%B6%99%EC%97%AC%EB%84%A3%EC%9D%8C%202026-09-24%2015.01.22.png)

**User List 웹페이지 출력 결과**

![User List 웹페이지 출력 결과](task/week4/%EB%B6%99%EC%97%AC%EB%84%A3%EC%9D%8C%202026-09-24%2015.01.34.png)

**수정 코드 캡처**

**TestDB 엔티티에 나이와 성별 추가**

![TestDB 엔티티에 나이와 성별 추가](task/week4/%EB%B6%99%EC%97%AC%EB%84%A3%EC%9D%8C%202026-09-24%2014.49.02.png)

**INSERT 문으로 사용자 데이터 5건 등록**

![INSERT 문으로 사용자 데이터 5건 등록](task/week4/%EB%B6%99%EC%97%AC%EB%84%A3%EC%9D%8C%202026-09-24%2015.01.08.png)

---

### 5주차 연습문제 - 로그인 상태 유지 및 비밀번호 확인

#### ① 로그인 상태 유지(Remember-me) — 완료

[SecurityConfig.java](demo/src/main/java/com/example/demo/config/SecurityConfig.java)의 로그아웃 설정 뒤에 `.rememberMe()`를 추가하고 토큰 유효기간을 `60 * 60 * 24 * 7`초(7일)로 설정하였다. 로그인 화면의 Remember-me 선택과 서버 설정을 연결하고, 로그아웃 시 `JSESSIONID`와 `remember-me` 쿠키를 삭제하도록 설정하였다.

##### 연습문제 구현 결과

**개발자 도구에서 JSESSIONID 및 remember-me 쿠키 확인**

![개발자 도구에서 JSESSIONID 및 remember-me 쿠키 확인](task/week5/%EB%B6%99%EC%97%AC%EB%84%A3%EC%9D%8C%202026-10-11%2016.58.34.png)

**수정 코드 캡처**

**SecurityConfig의 로그아웃 및 Remember-me 설정**

![SecurityConfig의 로그아웃 및 Remember-me 설정](task/week5/task1.png)

---

#### ② 비밀번호 확인 검증 — 완료

[MemberController.java](demo/src/main/java/com/example/demo/controller/MemberController.java)의 `signup()`에서 `Objects.equals(memberForm.getPassword(), memberForm.getPasswordConfirm())`로 두 입력값을 비교하였다. 불일치할 경우 `memberService.signup()`을 호출하기 전에 오류 메시지를 Model에 담고 회원가입 화면으로 돌아가도록 하였다. 기존 BCrypt 저장 및 중복 아이디 검증 로직과 함께 동작하도록 하였다.

##### 연습문제 구현 결과

서로 다른 비밀번호를 입력하면 회원가입을 진행하지 않고 오류 메시지가 출력된다.

**비밀번호 불일치 오류 메시지**

![비밀번호 불일치 오류 메시지](task/week5/%EB%B6%99%EC%97%AC%EB%84%A3%EC%9D%8C%202026-10-11%2016.56.26.png)

**수정 코드 캡처**

**MemberController 회원가입 비밀번호 확인 검증 코드**

![MemberController 회원가입 비밀번호 확인 검증 코드](task/week5/task2.png)

---

### 6주차 연습문제 - 관리자 보호, MANAGER 권한 및 회원목록 메뉴 제어

#### ① 관리자 본인 보호 — 완료

[MemberService.java](demo/src/main/java/com/example/demo/model/service/MemberService.java)의 `changeRole()`, `deleteMember()`에서 `checkNotSelf(member)`를 호출하도록 추가하였다. 현재 인증된 사용자 아이디를 대상 회원의 아이디와 비교하고, 동일할 때 `IllegalArgumentException`을 발생시켜 관리자가 자기 자신의 권한을 변경하거나 계정을 삭제할 수 없도록 구현하였다.

##### 연습문제 구현 결과

**관리자 자기 자신의 권한 변경·삭제 차단**

![관리자 자기 자신의 권한 변경·삭제 차단](task/week6/%EB%B6%99%EC%97%AC%EB%84%A3%EC%9D%8C%202026-10-11%2017.12.15.png)

**수정 코드 캡처**

**MemberService의 checkNotSelf 및 권한 변경·삭제 검사**

![MemberService의 checkNotSelf 및 권한 변경·삭제 검사](task/week6/task1.png)

---

#### ② MANAGER 권한 추가 — 완료

`MemberService`에서 부여 가능한 역할 목록에 MANAGER를 추가하고, [SecurityConfig.java](demo/src/main/java/com/example/demo/config/SecurityConfig.java)의 `/testdb`, `/testdb/**` 접근 규칙을 `hasAnyRole("ADMIN", "MANAGER")`로 제한하였다. 이에 따라 USER 계정은 회원 목록에 직접 접근해도 403 응답을 받으며, ADMIN과 MANAGER에게만 열람 권한이 부여된다.

##### 연습문제 구현 결과

**일반 USER의 /testdb 접근 시 403 화면**

![일반 USER의 /testdb 접근 시 403 화면](task/week6/%EB%B6%99%EC%97%AC%EB%84%A3%EC%9D%8C%202026-10-11%2017.36.08.png)

**수정 코드 캡처**

**SecurityConfig의 ADMIN·MANAGER 접근 제한**

![SecurityConfig의 ADMIN·MANAGER 접근 제한](task/week6/task2.png)

---

#### ③ 추가 도전: 회원목록 메뉴 숨기기 — 완료

[index.html](demo/src/main/resources/templates/index.html)에서 `sec:authorize="hasAnyRole('ADMIN', 'MANAGER')"`를 사용하여 회원목록 메뉴를 표시하도록 변경하였다. 일반 USER에게는 메뉴를 숨기고, ADMIN 또는 MANAGER인 경우에만 표시하도록 구성하였으며 실제 서버 접근 권한도 함께 관리하였다.

##### 연습문제 구현 결과

**USER 로그인 시 회원목록·관리자 메뉴 숨김**

![USER 로그인 시 회원목록·관리자 메뉴 숨김](task/week6/%EB%B6%99%EC%97%AC%EB%84%A3%EC%9D%8C%202026-10-11%2017.41.05.png)

**ADMIN 로그인 시 회원목록·관리자 메뉴 표시**

![ADMIN 로그인 시 회원목록·관리자 메뉴 표시](task/week6/%EB%B6%99%EC%97%AC%EB%84%A3%EC%9D%8C%202026-10-11%2017.41.33.png)

**수정 코드 캡처**

**Thymeleaf sec:authorize의 역할별 메뉴 표시**

![Thymeleaf sec:authorize의 역할별 메뉴 표시](task/week6/%EC%B6%94%EA%B0%80%EB%8F%84%EC%A0%84.png)

---

### 8주차 연습문제 - 회원 검색 API 및 예외 처리

#### ① 회원 검색 API — 완료

[AdminApiController.java](demo/src/main/java/com/example/demo/controller/AdminApiController.java)의 목록 조회 메서드에 선택적 `keyword` 파라미터를 추가하여 `GET /api/admin/members?keyword=검색어` 요청을 처리하였다. [MemberService.java](demo/src/main/java/com/example/demo/model/service/MemberService.java)의 `searchMembers()`에서 검색어가 없으면 전체 회원을 반환하고, 검색어가 있으면 앞뒤 공백을 제거한 뒤 [MemberRepository.java](demo/src/main/java/com/example/demo/model/repository/MemberRepository.java)의 `findByUsernameContainingOrNameContainingOrderByIdAsc()`를 호출하였다. 조회된 Member 객체들을 `MemberResponse`로 변환하여 아이디 또는 이름으로 검색할 수 있도록 구현하였다.

회원 검색 & 오류 처리 모으기 -> AdminApiController의 연습문제2 오류처리 모으기를 14주차 ApiExceptionHandler로 이동했다.

##### 연습문제 구현 결과: 검색 로직 코드

**회원 검색 API 구현 코드**

**AdminApiController의 keyword 요청 처리**

![AdminApiController의 keyword 요청 처리](task/week8/%ED%9A%8C%EC%9B%90%EA%B2%80%EC%83%89%20api.png)

**MemberRepository의 아이디·이름 부분 검색**

![MemberRepository의 아이디·이름 부분 검색](task/week8/%ED%9A%8C%EC%9B%90%EA%B2%80%EC%83%89%20api2.png)

**MemberService의 검색어 검증 및 전체/검색 조회 분기**

![MemberService의 검색어 검증 및 전체/검색 조회 분기](task/week8/%ED%9A%8C%EC%9B%90%EA%B2%80%EC%83%89%20api3.png)

---

#### ② 오류 처리 한 곳에 모으기 — 구현

`@RestControllerAdvice`와 `@ExceptionHandler(IllegalArgumentException.class)`를 이용하여 잘못된 요청에서 HTTP 400과 JSON 오류 메시지를 반환하는 예외 처리기를 작성하였다. 초기 실습에서는 `AdminApiController` 전용 Advice를 작성하였고, 14주차 실습 준비 단계에서 [ApiExceptionHandler.java](demo/src/main/java/com/example/demo/controller/ApiExceptionHandler.java)로 옮겨 REST 컨트롤러 전체에 적용되도록 확장하였다. 관리자 API의 회원 등록, 권한 변경 및 회원 삭제에서 반복되던 try-catch 구문을 제거하고, 공통 예외 처리기에서 오류를 처리하도록 개선하였다. 14주차에는 `IllegalStateException`에 대한 409 Conflict 처리도 공통 처리기에 추가하였다.

##### 연습문제 구현 결과

잘못된 권한 변경, 필수값을 입력하지 않은 회원 등록, 존재하지 않는 회원을 대상으로 한 요청에서 HTTP 400과 오류 메시지가 반환되는 것을 캡처하였다.

**API 화면에서 권한 변경·회원 등록 오류 응답 400 확인**

![API 화면에서 권한 변경·회원 등록 오류 응답 400 확인](task/week8/%EC%98%A4%EB%A5%98%20%EB%AA%A8%EC%9C%BC%EA%B8%B02.png)

**Postman에서 회원이 존재하지 않는 경우 400 확인**

![Postman에서 회원이 존재하지 않는 경우 400 확인](task/week8/%EC%98%A4%EB%A5%98%20%EB%AA%A8%EC%9C%BC%EA%B8%B03.png)

**수정 코드 캡처**

**초기에 작성한 AdminApiExceptionHandler 코드**

![초기에 작성한 AdminApiExceptionHandler 코드](task/week8/%EC%98%A4%EB%A5%98%EC%B2%98%EB%A6%AC%20%EB%AA%A8%EC%9C%BC%EA%B8%B0.png)

---

### 10주차 연습문제 - 조회수와 내가 쓴 글 모아 보기

#### ① 조회수 — 완료

[PostRepository.java](demo/src/main/java/com/example/demo/model/repository/PostRepository.java)에 `@Modifying`과 JPQL을 활용한 `incrementViewCount()`를 추가해 DB에서 `viewCount = viewCount + 1`을 직접 수행하도록 하였다. [PostService.java](demo/src/main/java/com/example/demo/model/service/PostService.java)의 `read()`에 `@Transactional`을 적용하고 조회수를 증가시킨 뒤 게시글을 조회하도록 작성하였다. [BoardController.java](demo/src/main/java/com/example/demo/controller/BoardController.java)의 상세 조회에서 기존 `findById()` 대신 `read()`를 호출하여 상세 조회 시마다 조회수가 증가하도록 구현하였다.

##### 연습문제 구현 결과

**게시판 목록에 조회수 반영 확인**

![게시판 목록에 조회수 반영 확인](task/week10/%EC%A1%B0%ED%9A%8C%EC%88%98.png)

**수정 코드 캡처**

**PostRepository의 JPQL 조회수 증가**

![PostRepository의 JPQL 조회수 증가](task/week10/%EC%A1%B0%ED%9A%8C%EC%88%982.png)

**PostService의 트랜잭션 조회 처리**

![PostService의 트랜잭션 조회 처리](task/week10/%EC%A1%B0%ED%9A%8C%EC%88%983.png)

**BoardController 상세 조회에서 read 호출**

![BoardController 상세 조회에서 read 호출](task/week10/%EC%A1%B0%ED%9A%8C%EC%88%984.png)

---

#### ② 내가 쓴 글 모아 보기 — 완료

초기에는 `PostRepository`에 `findByAuthor_UsernameOrderByIdDesc()`를 작성하여 작성자의 로그인 아이디로 게시글을 조회하고 최신 글부터 표시하였다. `PostService.findMyPosts()`를 추가한 뒤 `BoardController`의 `/board/my`에서 `Principal.getName()`으로 현재 로그인한 사람의 아이디를 가져와 본인의 글만 조회하도록 하였다. 기존 목록 템플릿을 재사용하며 `listTitle`을 "내가 쓴 글"로 전달하였다. 이후 11주차에는 이 기능을 페이지 단위 조회로 확장하였다.

##### 연습문제 구현 결과

**로그인한 관리자가 작성한 게시글만 모아 보기**

![로그인한 관리자가 작성한 게시글만 모아 보기](task/week10/%EB%AA%A8%EC%95%84%EB%B3%B4%EA%B8%B0.png)

**수정 코드 캡처**

**PostRepository의 작성자 아이디 조회 메서드(당시 버전)**

![PostRepository의 작성자 아이디 조회 메서드(당시 버전)](task/week10/%EB%AA%A8%EC%95%84%EB%B3%B4%EA%B8%B01.png)

**PostService의 내가 쓴 글 조회(당시 버전)**

![PostService의 내가 쓴 글 조회(당시 버전)](task/week10/%EB%AA%A8%EC%95%84%EB%B3%B4%EA%B8%B02.png)

**BoardController의 /board/my 매핑(당시 버전)**

![BoardController의 /board/my 매핑(당시 버전)](task/week10/%EB%AA%A8%EC%95%84%EB%B3%B4%EA%B8%B03.png)

---

### 11주차 연습문제 - 내가 쓴 글 페이징 및 작성자 검색

#### ① 내가 쓴 글 페이징 — 완료

[PostRepository.java](demo/src/main/java/com/example/demo/model/repository/PostRepository.java)의 작성자 조회 메서드를 `Page<Post> findByAuthor_Username(String username, Pageable pageable)`로 확장하였다. [PostService.java](demo/src/main/java/com/example/demo/model/service/PostService.java)의 `findMyPosts()`에서 `PageRequest.of(Math.max(page, 0), PAGE_SIZE, Sort.by(Sort.Direction.DESC, "id"))`로 페이지당 10개의 글을 최신순으로 조회하였다. [BoardController.java](demo/src/main/java/com/example/demo/controller/BoardController.java)는 `posts`, `page`, `pageUrl`, `listTitle`을 Model에 전달하고, 기존 [list.html](demo/src/main/resources/templates/board/list.html)이 내 글의 페이지 링크를 유지하도록 하였다.

---

##### 연습문제 구현 결과

관리자가 작성한 총 116개의 게시글이 페이지당 10개씩 총 12페이지로 분리되었으며, 두 번째 페이지에서 목록이 표시되는 것을 확인하였다.

**내가 쓴 글 목록의 2/12 페이지 실행 결과**

![내가 쓴 글 목록의 2/12 페이지 실행 결과](task/week11/%ED%8E%98%EC%9D%B4%EC%A7%954.png)

**수정 코드 캡처**

**PostRepository의 Pageable 기반 내 글 조회**

![PostRepository의 Pageable 기반 내 글 조회](task/week11/%ED%8E%98%EC%9D%B4%EC%A7%951.png)

**PostService의 PageRequest 생성 및 정렬**

![PostService의 PageRequest 생성 및 정렬](task/week11/%ED%8E%98%EC%9D%B4%EC%A7%952.png)

**BoardController의 페이지 정보와 URL 전달**

![BoardController의 페이지 정보와 URL 전달](task/week11/%ED%8E%98%EC%9D%B4%EC%A7%953.png)

---

#### ② 작성자로 검색 — 완료

`PostRepository`에 `SELECT p FROM Post p WHERE p.author.name LIKE %:name%` 조건을 사용하는 `searchByAuthorName()`을 추가하였다. `PostService.findPage()`에서 검색 유형이 `writer`인 경우 작성자 이름 검색을 호출하고, 그 외에는 기존 제목·내용 검색을 사용하도록 분기하였다. `BoardController.list()`는 `type`, `keyword`, `page`를 넘기며, 목록 화면에서 검색 범위를 선택하고 페이지 이동 시 기존 검색 조건을 유지하도록 구현하였다.

##### 연습문제 구현 결과

작성자 검색란에 "영우"를 입력했을 때 작성자 이름에 해당 문자열이 포함된 게시글 3개가 검색되었다.

**작성자 이름으로 검색한 게시판 결과**

![작성자 이름으로 검색한 게시판 결과](task/week11/%EC%9E%91%EC%84%B1%EC%9E%90%EA%B2%80%EC%83%894.png)

**수정 코드 캡처**

**PostRepository의 작성자 이름 JPQL**

![PostRepository의 작성자 이름 JPQL](task/week11/%EC%9E%91%EC%84%B1%EC%9E%90%EA%B2%80%EC%83%891.png)

**PostService의 검색 범위별 분기**

![PostService의 검색 범위별 분기](task/week11/%EC%9E%91%EC%84%B1%EC%9E%90%EA%B2%80%EC%83%892.png)

**BoardController의 keyword·type·page 처리**

![BoardController의 keyword·type·page 처리](task/week11/%EC%9E%91%EC%84%B1%EC%9E%90%EA%B2%80%EC%83%893.png)

---

### 12주차 연습문제 - 신청 취소 및 삭제 정리

#### ① 신청 취소 — 완료

[CartController.java](demo/src/main/java/com/example/demo/controller/CartController.java)에 `POST /cart/enrollments/{id}/cancel`을 추가하였다. [EnrollmentService.java](demo/src/main/java/com/example/demo/model/service/EnrollmentService.java)의 `cancel()`에서 신청 내역의 회원과 현재 로그인한 계정을 비교하여 본인만 취소할 수 있도록 하였으며, `@Transactional(isolation = Isolation.READ_COMMITTED)` 안에서 모집글을 잠그고 신청 내역의 존재 여부를 재확인하였다. 신청 내역을 삭제한 후 `post.setAppliedCount(post.getAppliedCount() - 1)`로 신청 인원을 감소시키고, 별도의 `save()` 없이 변경 감지를 사용하여 DB에 반영하였다.

##### 연습문제 구현 결과

**신청 바구니에서 신청 취소 완료 메시지**

![신청 바구니에서 신청 취소 완료 메시지](task/week12/%EC%8B%A0%EC%B2%AD%EC%B7%A8%EC%86%8C.png)

**수정 코드 캡처**

**PostRepository의 모집글 비관적 잠금 조회**

![PostRepository의 모집글 비관적 잠금 조회](task/week12/%EC%8B%A0%EC%B2%AD%EC%B7%A8%EC%86%8C1.png)

**EnrollmentService의 취소 권한 확인 및 인원 감소**

![EnrollmentService의 취소 권한 확인 및 인원 감소](task/week12/%EC%8B%A0%EC%B2%AD%EC%B7%A8%EC%86%8C2.png)

**CartController의 신청 취소 매핑·완료 메시지**

![CartController의 신청 취소 매핑·완료 메시지](task/week12/%EC%8B%A0%EC%B2%AD%EC%B7%A8%EC%86%8C3.png)

---

#### ② 신청자가 있는 모집글 및 회원 삭제 정리 — 완료

[EnrollmentRepository.java](demo/src/main/java/com/example/demo/model/repository/EnrollmentRepository.java)에 `existsByPost()`와 `existsByMember()`를 추가하여 연관된 신청 내역의 존재 여부를 검사하였다. [PostService.java](demo/src/main/java/com/example/demo/model/service/PostService.java)의 `delete()`는 모집글 행을 잠그고 신청 내역이 존재하면 `false`를 반환하며, [BoardController.java](demo/src/main/java/com/example/demo/controller/BoardController.java)가 상세 화면에 삭제 제한 안내를 표시하도록 구성하였다. 신청자가 없는 게시글은 삭제할 수 있으며, DB 커밋 성공 후 `TransactionSynchronization.afterCommit()`에서 `FileStore.delete()`로 포스터 파일을 삭제하도록 하였다. [MemberService.java](demo/src/main/java/com/example/demo/model/service/MemberService.java)의 회원 삭제에는 신청 내역이 존재할 경우 삭제를 거부하는 조건을 추가하였다.


##### 연습문제 구현 결과

신청자가 존재하는 모집글을 삭제하려 했을 때 서버 오류 대신 "신청자가 있는 모집글은 삭제할 수 없습니다."라는 안내가 표시되었다. 포스터 삭제와 회원 삭제 제한은 수정 코드 캡처에서 구현을 확인하였다.

**신청자가 있는 모집글 삭제 제한 안내**

![신청자가 있는 모집글 삭제 제한 안내](task/week12/%EC%82%AD%EC%A0%9C%EC%A0%95%EB%A6%AC.png)

**수정 코드 캡처**

**EnrollmentRepository의 신청 내역 존재 검사**

![EnrollmentRepository의 신청 내역 존재 검사](task/week12/%EC%82%AD%EC%A0%9C%EC%A0%95%EB%A6%AC1.png)

**PostService의 모집글 삭제 제한 및 커밋 후 파일 삭제**

![PostService의 모집글 삭제 제한 및 커밋 후 파일 삭제](task/week12/%EC%82%AD%EC%A0%9C%EC%A0%95%EB%A6%AC2.png)

**BoardController의 삭제 실패 시 안내 처리**

![BoardController의 삭제 실패 시 안내 처리](task/week12/%EC%82%AD%EC%A0%9C%EC%A0%95%EB%A6%AC3.png)

**MemberService의 신청 내역이 있는 회원 삭제 제한**

![MemberService의 신청 내역이 있는 회원 삭제 제한](task/week12/%EC%82%AD%EC%A0%9C%EC%A0%95%EB%A6%AC4.png)

---

### 13주차 연습문제 - 신청 취소 실시간 알림 및 댓글 알림

#### ① 신청 취소 실시간 알림 — 완료

[EnrollmentService.java](demo/src/main/java/com/example/demo/model/service/EnrollmentService.java)의 `cancel()`에서 신청 인원을 감소시킨 뒤 `SeatMessage.from(post)`를 이벤트로 발행하여 남은 자리 정보도 갱신되도록 하였다. 추가로 모집글 작성자 아이디, 취소한 회원의 이름, 모집글 제목과 번호를 포함한 `Notification` 이벤트를 발행하였다. [RealtimeNotifier.java](demo/src/main/java/com/example/demo/model/service/RealtimeNotifier.java)가 트랜잭션 커밋 후 메시지를 전송하며, [realtime.js](demo/src/main/resources/static/js/realtime.js)에서 구독한 메시지를 받아 화면을 갱신하고 개인 토스트 알림을 표시한다.


##### 연습문제 구현 결과

**모집글 작성자에게 신청 취소 알림 표시**

![모집글 작성자에게 신청 취소 알림 표시](task/week13/%EC%B7%A8%EC%86%8C%EC%8B%A4%EC%8B%9C%EA%B0%84.png)

**수정 코드 캡처**

**신청 취소 시 Notification 이벤트 발행 코드**

![신청 취소 시 Notification 이벤트 발행 코드](task/week13/%EC%B7%A8%EC%86%8C%EC%8B%A4%EC%8B%9C%EA%B0%841.png)

---

#### ② 댓글 알림 — 완료

[CommentService.java](demo/src/main/java/com/example/demo/model/service/CommentService.java)에 `ApplicationEventPublisher`를 주입하고 `write()`에 `@Transactional`을 적용하였다. 댓글 저장 후 게시글 작성자가 존재하고 댓글 작성자와 게시글 작성자의 로그인 아이디가 다를 때에만 `Notification` 이벤트를 발행하였다. 작성자가 자신의 글에 댓글을 남긴 경우는 알림을 보내지 않고, 트랜잭션이 성공적으로 커밋된 경우에만 게시글 작성자에게 실시간 알림이 전달되도록 구성하였다.


##### 연습문제 구현 결과

**다른 사용자가 댓글을 작성했을 때 글쓴이에게 표시된 토스트 알림**

![다른 사용자가 댓글을 작성했을 때 글쓴이에게 표시된 토스트 알림](task/week13/%EB%8C%93%EA%B8%80%EC%95%8C%EB%A6%BC.png)

**수정 코드 캡처**

**CommentService의 이벤트 발행 객체 주입**

![CommentService의 이벤트 발행 객체 주입](task/week13/%EB%8C%93%EA%B8%80%EC%95%8C%EB%A6%BC1.png)

**댓글 저장 후 본인 댓글 제외 및 Notification 발행**

![댓글 저장 후 본인 댓글 제외 및 Notification 발행](task/week13/%EB%8C%93%EA%B8%80%EC%95%8C%EB%A6%BC2.png)

---

### 14주차 연습문제 - 잠금 순서 통일 및 동시 신청 검증

#### 연습문제 완료 내역 및 구현 방법

**신청기 개선하기 - 잠금 순서 통일 — 완료**

기존 [EnrollmentService.java](demo/src/main/java/com/example/demo/model/service/EnrollmentService.java)의 `confirm()`은 전달된 `postIds` 순서대로 비관적 잠금을 획득하였다. 따라서 한 트랜잭션이 F → G 순서로 잠그고 다른 트랜잭션이 G → F 순서로 잠그는 경우, 서로 상대방의 잠금 해제를 기다리게 되어 교착 상태가 발생할 수 있었다.

Java의 `TreeSet`을 활용하여 모든 모집글 번호를 오름차순으로 정렬하고, 정렬된 번호 순서대로 잠금을 획득하도록 수정하였다. `TreeSet`은 중복 번호도 제거하므로 기존 반환값을 실제 처리한 모집글 수인 `sortedPostIds.size()`로 변경하였다.

두 요청 모두 F → G라는 동일한 순서로 모집글을 잠그므로, 이전과 달리 서로 다른 행의 잠금을 획득한 채 대기하는 순환 대기 상황을 방지할 수 있다. 기존의 `@Transactional`, 비관적 잠금, UNIQUE 제약 및 커밋 후 이벤트 발행 로직은 그대로 유지하였다.

#### 연습문제 구현 결과

동시 신청 실험은 [rush.html](demo/src/main/resources/static/rush.html)에서 진행하였다. 모집글 F(127번), G(128번)는 각각 정원 30명으로 설정되어 있으며, 서로 다른 회원 30명이 두 모집글을 동시에 신청하도록 구성하였다. 짝수 번째 회원은 모집글 번호를 거꾸로 보내도록 체크하여 요청 잠금 순서가 달라지는 상황을 재현하였다. 수정 전후의 비교를 위해 테스트 데이터를 초기화한 뒤 같은 조건에서 실험하였다.

| 검증 항목 | 수정 전 | 수정 후 |
| --- | ---: | ---: |
| 성공 (HTTP 200) | 18건 | **30건** |
| 거절 (HTTP 409) | 0건 | 0건 |
| 서버 오류 (HTTP 500) | 12건 | **0건** |
| 소요 시간 | 964ms | 823ms |

수정 전에는 30명의 요청 중 12건에서 서버 오류가 발생했지만, 수정 후에는 같은 실험 조건에서 30건 모두 성공하였다. 소요 시간은 각 1회 실험에서 측정된 값이며, 이 실험의 핵심 검증 항목은 성공 건수와 서버 오류 제거이다.

**수정 전: 성공 18건, 서버 오류 12건**

![수정 전: 성공 18건, 서버 오류 12건](task/week14/%EC%88%98%EC%A0%95%20%EC%A0%84.png)

**수정 후: 성공 30건, 서버 오류 0건**

![수정 후: 성공 30건, 서버 오류 0건](task/week14/%EC%88%98%EC%A0%95%20%ED%9B%84.png)

**DB 최종 확인**

![SQL ③ 확인 쿼리로 신청 인원과 실제 신청 내역 수가 일치하고 중복 신청이 발생하지 않았는지 추가 확인](task/week14/%EB%B6%99%EC%97%AC%EB%84%A3%EC%9D%8C%202026-12-12%2022.34.12.png)

F와 G 모집글 모두 정원 30명, 신청 인원 30명, 실제 신청 내역 30건, 중복 0건을 확인하여 연습문제 요구사항을 충족하였다.

**실험 전 모집글 D·E·F·G의 정원과 게시글 번호 확인**

![실험 전 모집글 D·E·F·G의 정원과 게시글 번호 확인](task/week14/%EB%B6%99%EC%97%AC%EB%84%A3%EC%9D%8C%202026-12-12%2021.20.59.png)

**수정 코드 캡처**

**TreeSet을 사용한 잠금 순서 정렬 & 잠금 순서 통일**

![TreeSet을 사용한 잠금 순서 정렬 & 잠금 순서 통일](task/week14/%EB%B6%99%EC%97%AC%EB%84%A3%EC%9D%8C%202026-12-12%2021.13.50.png)

**정렬된 모집글 개수 반환 & 반환값 변경 적용**

![정렬된 모집글 개수 반환 & 반환값 변경 적용](task/week14/%EB%B6%99%EC%97%AC%EB%84%A3%EC%9D%8C%202026-12-12%2021.14.46.png)

---

## 학습 정리

이번 프로젝트에서는 단순히 화면을 구현하는 것에서 시작해 데이터베이스, 인증 및 접근 제어, REST API, 게시판, 신청 서비스까지 기능을 단계적으로 확장하였다. 기능이 하나씩 추가될 때마다 기존 Controller, Service, Repository를 재사용하는 방법을 익혔고, 요청의 검증은 화면뿐 아니라 서버에서도 반드시 이루어져야 한다는 점을 확인하였다. 신청 기능에서는 트랜잭션을 적용하여 데이터의 일관성을 관리하고, 실시간 메시지는 트랜잭션 커밋 이후 전송하도록 구성하였다. 마지막 동시성 실습에서는 비관적 잠금과 UNIQUE 제약뿐 아니라 여러 행을 잠그는 순서를 통일하는 것까지 중요하다는 점을 실제 테스트를 통해 확인하였다.

향후에는 현재 기능을 유지하면서 포트폴리오 및 게시판 화면의 프론트엔드 디자인과 사용성을 개선하고, 미완성 기술 상세 페이지 및 관리자 API의 중복 예외 처리 코드도 정리할 예정이다.
