# UndergraduatedManagement wiki

이 프로젝트는 학사관리 홈페이지를 스프링으로 제작한 웹 프로젝트입니다.
프로젝트에는 다음과 같은 기능이 있습니다.
* ① 학기별 이수 학점 조회 
* ② 이수 구분별 학점 조회 
* ③ 수강 신청하기 
* ④ 수강 신청 조회 
* ⑤ 로그인

# Java Source

## 1. kr.ac.hansung.controller

### CourseController
* 데이터베이스에 접근하여 강의관련된 데이터를 불러오는 페이지들은 이 Controller에 있는 메소드들에 매핑되어 페이지 정보가 전달됩니다.

### HomeController
* root디렉터리로 url 요청이 왔을 경우 home.jsp 페이지로 매핑시켜주는 매소드가 작성된 Controller입니다.

### LoginController
* login 페이지로 매핑 시켜주는 클래스로 @RequestParam을 이용하여 로그인 에러 처리와 로그아웃처리를 했습니다.

## 2. kr.ac.hansung.dao

### CourseDAO
* 강의에 대한 정보를 Database로 가져오는 비지니스로직을 수행하는 클래스입니다. 쿼리로 데이터 베이스에 요청한 후 RowMapper 인터페이스를 익명클래스로 구현하여 Course, DivisionCourse, SemesterCourse에 Setter를 이용하여 값을 넣어주고 반환하는 형식으로 되어있습니다.

## 3. kr.ac.hansung.model

### Coruse
* 강의에 대한 정보를 담는 모델로서 lombok 을 이용하여 @Getter, @Setter, @NoArgsContructor, @ToString annotation을 이용하여
 클래스의 가독성을 높히고 @Pattern, @NotNull, @Size등을 이용하여 컨트롤러에서 @Valid annotation을 사용 했을 때 검증할 수 있도록 구현했습니다.

### DivisionCourse
* 교과 분류에 대한 학점의 합을 저장하는 모델로서 분류와 총학점에 대한 정보를 담습니다. @Getter, @Setter, @NoArgsContructor, @ToString annotation을 사용하여 작성했습니다.

### SemesterCourse
* 학기 구분으로 총학점을 갖는 모델로서 @Getter, @Setter, @NoArgsContructor, @ToString annotation을 사용하여 작성하였습니다.

## 4. kr.ac.hansung.service
### CourseService
* 비지니스 로직계층을 수행하는 CourseDAO에서 데이터를 받아 Controller에게 전달하는 작업을 수행하는 모델입니다.
***
# WEB Source
## resource
### css
* 페이지의 정적인 디자인을 제공하는 css 파일들이 들어있습니다. main.css는 페이지들의 전체적인 css 구성이며, style.css는 로그인페이지를 위한 css입니다.
## WEB-INF
### props
* jdbc.properties는 데이터베이스에 연동하기 위한 DataSource에 들어갈 값들을 저장한 property placeholder 입니다.

### appServlet
1. dao-context
* 데이터베이스에 대한 dataSource빈을 생성하고 kr.ac.hansung.dao 패키지에 있는 컨트롤러들을 스캔하여 생성해달라는 설정들이 되어있습니다. ContextConfigLocation설정은 web.xml에 있습니다.
2. security-context
* 로그인에 대한 처리를 어떻게 할 것인가에 대한 내용이 들어있는 설정 파일로 현재 파일은 database 기반으로 로그인이 되고 login, logout url을 제외하고 현재 매핑되어진 모든 url은 isAuthenticated()로 access 제한이 걸려있습니다.
3. service-context
* component-scan을 이용하여 kr.ac.hansung.service 패키지를 찾아서 서비스 모델을 빈을 만들어줍니다.
4. servlet-context
* 서블릿에 대한 설정파일로 annotation-driven 태그를 사용하여 어노테이션 사용을 하도록 했고 ViewResolver를 이용하여 url을 통해 올바른 경로에 있는 페이지로 갈 수 있도록 prefix, suffix를 입력해주었습니다.
### views
1. applyCourse.jsp
* 수강신청을 하는 페이지로서 버퍼링과 jstl을 이용할 수 있도록 태그 라이브러리 선언하여 작성하였습니다. 컨트롤러의 @Valid annotation을 만나 검증을 통하고 검증이 실패하면 버퍼링을 통해 다시 form을 채워주고 수강신청이 성공했을 경우 JavaScript를 이요하여 alert창을 띄워주도록 하였습니다.
2. details.jsp
* 학기별 조회를 한 이후 상세보기를 통해 들어오면 보여주는 페이지입니다. jstl tag library를 이용하여 반복적인 작업을 간결하게 풀어냈습니다.
3. divisionCourse.jsp
* 구분에 따라 총학점을 보여주는 페이지로 details와 유사하게 페이지가 구성되어있습니다.
4. home.jsp
* 로그인을 했을 경우 보여지는 첫 페이지로 학기별 이수학점 조회, 이수 구분별 학점 조회, 수강신청, 수강신청조회, 로그아웃 메뉴가 있습니다.
5. login.jsp
* 로그인이 되어있지 않을 경우 redirection되는 페이지로 로그인 form이 제공되어져 있습니다.
6. searchCourse.jsp
* 수강신청이 된 데이터를 불러오는 페이지로 수강신청을 하지 않았으면 수강신청 목록이 없다고 나오도록 구성했습니다.
7. semesterCourse.jsp
* 학기별 이수학점 조회 페이지로 학기 별로 총학점이 나오고 상세보기를 통해 학기별 상세 이수 내용을 확인할 수 있습니다.
## web.xml
* 웹서버에 대한 설정들이 되어있는 xml파일로 filter, servlet, ContextLoader등의 설정이 되어있습니다. 현재 프로젝트에서는 1개의 서블릿, 컨텍스트로더리스너, 2개의 필터 ( 로그인, 한글 UTF-8 인코딩 ) 이 설정되어있습니다.

프로젝트 버전
*<java-version>1.8
*<springframework-version>4.3.10.RELEASE
*<spring-security-version>4.2.3.RELEASE

라이브러리 
*<!-- spring-jdbc -->
*<!-- commons-dbcp2 -->
*<!-- mysql-connector-java -->
*<!-- lombok -->
*<!-- hibernate-validator -->
*<!-- spring-security-config -->
*<!-- spring-security-web -->
*<!-- spring-security-core -->