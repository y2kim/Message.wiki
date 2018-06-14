INDEX.JSP 
[index.jsp , output.jsp 넘어가는 페이지 2개의 버튼이 있음]
INPUT.JSP 
[입력 후 index 페이지로 이동]
OUTPUT.JSP  
[출력 페이지와 뒤로가기 페이지 있음  출력은 한 페이지당 5개의 분량의 메세지 보여줌  ]
-----------
FRONTCONTROLLER.java
-----------
MESSAGEDAO.java 
[insert , select 구문을 만들어주세요]
MESSAGEDTO.java
-------------
db 관련   
create table message (
seq num primary key,
title  varchar(30) not null,
content varchar(500) not null,
wrtier varchar(30) not null
);

create sequence msg_seq start with 1 increment by 1 nomaxvalue nocache;
