![erd](https://user-images.githubusercontent.com/80368511/160230098-21f7c03b-cabe-43e2-b119-307560302b76.PNG)

create table code_type (
	code_type varchar(20) primary key,
    code_type_name varchar(100),
    parent_code_type varchar(20)    
);
