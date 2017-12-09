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

