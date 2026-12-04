create database companydbi;
use companydbi;
create table employees (employee_id int primary key,employee_name varchar(50) not null,
age bigint,dep varchar(50),salary bigint,email varchar(50)not null);
insert into employees values( 101,"manova",20,"dev",20000,"mano@"),
                             (102,"madhu",21,"testing",25000,"madhu@"),
                             (103,"sam",22,"support",30000,"sam@"),
                             (104,"ram",23,"dev",35000,"ram@"),
                             (105,"raj",22,"testing",35000,"raj@");
select * from employees;
select * from employees where salary >=30000;       
select dep,avg(salary) as total_salary from employees group by dep;   
select dep,count(salary) as total_salary from employees group by dep;
select dep,min(salary) as total_salary from employees group by dep;  
select dep,max(salary) as total_salary from employees group by dep;  
select dep,sum(salary) as total_salary from employees group by dep;
select dep,count(salary) as total_salary from employees group by dep having count(*)>=2;  
select dep,avg(salary) as total_salary from employees group by dep having avg(salary)>=30000;
select dep,max(salary) as total_salary from employees group by dep having max(salary)>=20000;
select upper(employee_name) as result from employees;
select lower(employee_name) as result from employees;
select length(employee_name) as result from employees;
select concat(employee_name,"-",dep) as result from employees;
select substring(employee_name,1,3) as result from employees;
select lower(employee_name) as result from employees;
select left(employee_name,3) as result from employees;
select right(employee_name,3)  as result from employees;
select replace(employee_name,"a","A")  as result from employees;
select replace(employee_name,"madhu","mitha")  as result from employees ;
select repeat(employee_name,3) as result from employees ;
select insert (employee_name,3,2,"hi") as result from employees;
select locate("a",employee_name) as result from employees;
select lpad("hi" ,7,"0") as result from employees;



  


              
                             # DAILY-PRATICE
