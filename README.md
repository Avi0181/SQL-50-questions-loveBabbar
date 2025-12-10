# SQL-50-questions-loveBabbar
1)  select FIRST_NAME as WORKER_NAME from worker;

2)  select UPPER(FIRST_NAME) from WORKER; 

3)  select distinct Department from worker;

4)  select substring(First_name,1,3) from worker;

5)  select instr(first_name, 'B') from worker where first_name = 'Amitabh';

6)  select rtrim(first_name) from worker;

7) select ltrim(first_name)from worker;

8) select distinct department, length(department) from worker;

9)
select replace(first_name, 'a','A') from worker;

10)
select concat(first_name, ' ', last_name) from worker;

11)
select * from worker order by first_name asc;

12)
select * from worker order by first_name asc, department desc;

13)
select * from worker
where first_name in ('satish', 'vipul');

14)
select * from worker 
where first_name not in ('satish', 'vipul');

15)
select * from worker 
where department like 'admin%';

16)
select * from worker 
where first_name like '%a%';

17)
select * from worker 
where first_name like '%a';

18)
select * from worker 
where first_name like '%h'
and length(first_name) = 6;


18) 
select * from worker
where first_name like '_____h';

19)
select * from worker 
where salary between 100000 and 500000;

20)
select * from worker 
where year(joining_date) = 2014 and month(joining_date) = 02;

21)
select count(worker_id) from worker 
where department = 'admin';

22)
select concat(first_name, '_', last_name)as full_name from worker
where salary between 50000 and 100000;

23)
select department, count(worker_id) from worker
group by department
order by count(worker_id);

24)
select * from worker 
left join title
on worker.worker_id = title.worker_ref_id
where worker_title = 'manager';

25)
select worker_title, count(worker_ref_id) as  c
from title
group by worker_title
having c > 1;

26)
select * from worker
where not worker_id % 2= 0;

27)
select * from worker
where  worker_id % 2= 0;

28)
create table worker_1 like worker;
insert into worker_1 select * from worker;
select * from worker_1;

29)
select w.* from worker as w
inner join title as t
on w.worker_id = t.worker_ref_id;

30)
select * from worker as w
left join worker_1
on w.worker_id = worker_1.worker_id
where worker_1.worker_id is null;

31)
select curdate(), now();

32)
select * from worker 
order by salary desc limit 5;

33)
select * from worker 
order by salary desc limit 4,1;

34);

35)
select w1.* from worker as w1 , worker w2 
where w1.salary =  w2.salary and w1.worker_id != w2.worker_id;

36)
select max(salary) from worker 
where salary not in (select max(salary) from worker);

37)
select * from worker 
union all 
select * from worker 
order by worker_id;

38)
select w.worker_id from worker as w
left join bonus as b
on w.worker_id = b.worker_ref_id
where b.worker_ref_id is null;

39)
select * from worker
where (worker_id ) / (select count(worker_id) from worker)<= 0.5;

40)
SELECT department FROM worker
GROUP BY department
HAVING COUNT(first_name) < 4;

41);
select count(first_name) as count, department from worker
group by department;

42);
select * from worker
where worker_id = (select max(worker_id) from worker);

43);
select * from worker
where worker_id = (select min(worker_id) from worker);

44);
select * from worker
order by worker_id desc
limit 5;

45);
select w.department, w.first_name, w.salary from 
(select max(salary) as maxsal, department from worker group by department) as temp
inner join worker as w on temp.department = w.department and temp.maxsal = w.salary;


46);
select distinct salary from worker w1
where 3>= (select count(distinct salary) from worker w2 where w1.salary <= w2.salary) order by w1.salary desc;

47);
select distinct salary from worker w1
where 3>= (select count(distinct salary) from worker w2 where w1.salary >= w2.salary) order by w1.salary desc;

48);
select distinct salary from worker w1
where n>= (select count(distinct salary) from worker w2 where w1.salary <= w2.salary) order by w1.salary desc;

49);
select department, sum(salary) from worker 
group by department;

50);
select first_name, salary from worker 
where salary = (select max(salary) from worker);
