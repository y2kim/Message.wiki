INDEX.JSP 
INPUT.JSP 
[입력]
OUTPUT.JSP  
[출력]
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
