Spring과 MySQL을 사용해서 만든 수강신청 프로그램이다.
jdbc.properties와 dao-context.xml 을 이용하여 DB를 연결하고 
DAO를 이용해 DB데이터를 가져와 Service object가 Controller에게데이터를 넘겨주고 controller는 JSP에 model을 넘겨주어서
동작하게 만든 프로그램이다.
Servlet-context.xml은 controller이 return해주는 값에 prefix 와suffix 를 붙여 jsp에 전달이 되게 해준다.
Controller의 /list는 교과목의 상세내역을 볼때 쓰인다.
Controller의 /dosemester 는 학기별 이수학점을 조회할때 쓰인다.
Controller의 /register 는 수강신청을 할때 쓰인다.
Controller의 /doregisterview 는 수강신청한 과목을 볼때 쓰인다.
Controller의 /dosection 는 이수별로 학점을 조회할때 쓰인다.
