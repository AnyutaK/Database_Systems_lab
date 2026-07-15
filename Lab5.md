

**1. Retrieve the birth date and address of the employee(s) whose name is ‘John B. Smith’. Retrieve the name and address of all employees who work for the ‘Research’ department.**  



SELECT Bdate, Address 

FROM EMPLOYEE 

WHERE Fname = 'John' AND Minit = 'B' AND Lname = 'Smith';



SELECT E.Fname, E.Lname, E.Address 

FROM EMPLOYEE E, DEPARTMENT D

WHERE E.Dno = D.Dnumber AND D.Dname = 'Research';



**2. For every project located in ‘Stanford’, list the project number, the controlling  department number, and the department manager’s last name, address, and birth date.**  



SELECT P.Pnumber, P.Dnum, E.Lname, E.Address, E.Bdate

FROM PROJECT P, DEPARTMENT D, EMPLOYEE E

WHERE P.Dnum = D.Dnumber 

&nbsp; AND D.Mgr\_ssn = E.Ssn 

&nbsp; AND P.Plocation = 'Stafford';



###### OR 



SELECT P.Pnumber, P.Dnum, E.Lname, E.Address, E.Bdate

FROM PROJECT P

JOIN DEPARTMENT D ON P.Dnum = D.Dnumber

JOIN EMPLOYEE E ON D.Mgr\_ssn = E.Ssn

WHERE P.Plocation = 'Stanford';



**3. For each employee, retrieve the employee’s first and last name and the first and last name of his or her immediate supervisor.**  



SELECT E.Fname AS Employee\_Fname, E.Lname AS Employee\_Lname, 

S.Fname AS Supervisor\_Fname, S.Lname AS Supervisor\_Lname

FROM EMPLOYEE E

LEFT JOIN EMPLOYEE S ON E.Super\_ssn = S.Ssn;



**4. Make a list of all project numbers for projects that involve an employee whose last name is ‘Smith’, either as a worker or as a manager of the department that controls the project.**  



SELECT Pnumber FROM PROJECT 

WHERE Pnumber IN (

&nbsp;   SELECT Pno FROM WORKS\_ON W 

&nbsp;   JOIN EMPLOYEE E ON W.Essn = E.Ssn 

&nbsp;   WHERE E.Lname = 'Smith'

)

UNION

SELECT Pnumber FROM PROJECT P 

JOIN DEPARTMENT D ON P.Dnum = D.Dnumber

JOIN EMPLOYEE E ON D.Mgr\_ssn = E.Ssn

WHERE E.Lname = 'Smith';



**5. Show the resulting salaries if every employee working on the ‘ProductX’ project is given a 10 percent raise.**  



SELECT E.Fname, E.Lname, (E.Salary \* 1.10) AS Raised\_Salary

FROM EMPLOYEE E, WORKS\_ON W, PROJECT P

WHERE E.Ssn = W.Essn 

AND W.Pno = P.Pnumber 

AND P.Pname = 'ProductX';



**6. Retrieve a list of employees and the projects they are working on, ordered by department and, within each department, ordered alphabetically by last name, then first name.**  



SELECT D.Dname, E.Lname, E.Fname, P.Pname

FROM DEPARTMENT D

JOIN EMPLOYEE E ON D.Dnumber = E.Dno

JOIN WORKS\_ON W ON E.Ssn = W.Essn

JOIN PROJECT P ON W.Pno = P.Pnumber

ORDER BY D.Dname, E.Lname, E.Fname;



###### OR

&nbsp;

SELECT E.Fname, E.Lname, P.Pname

FROM EMPLOYEE E, WORKS\_ON W, PROJECT P

WHERE E.Ssn = W.Essn AND W.Pno = P.Pnumber

ORDER BY E.Dno, E.Lname, E.Fname;



**7. Retrieve the name of each employee who has a dependent with the same first name and is the same sex as the employee.**  



SELECT E.Fname, E.Lname

FROM EMPLOYEE E

JOIN DEPENDENT D ON E.Ssn = D.Essn

WHERE E.Fname = D.Dependent\_name AND E.Sex = D.Sex;



**8. Retrieve the names of employees who have no dependents.**  



SELECT Fname, Lname 

FROM EMPLOYEE

WHERE Ssn NOT IN (SELECT Essn FROM DEPENDENT);



**9. List the names of managers who have at least one dependent.**  



SELECT E.Fname, E.Lname

FROM EMPLOYEE E, DEPARTMENT D, DEPENDENT DEP

WHERE E.Ssn = D.Mgr\_ssn AND E.Ssn = DEP.Essn;



###### OR



SELECT DISTINCT E.Fname, E.Lname

FROM EMPLOYEE E

JOIN DEPARTMENT D ON E.Ssn = D.Mgr\_ssn

WHERE E.Ssn IN (SELECT Essn FROM DEPENDENT);



**10. Find the sum of the salaries of all employees, the maximum salary, the minimum salary, and the average salary.**  



SELECT SUM(Salary) AS Total\_Salary, 

&nbsp;      MAX(Salary) AS Max\_Salary, 

&nbsp;      MIN(Salary) AS Min\_Salary, 

&nbsp;      AVG(Salary) AS Avg\_Salary

FROM EMPLOYEE;



**11. For each project, retrieve the project number, the project name, and the number of employees who work on that project.**  



SELECT P.Pnumber, P.Pname, COUNT(W.Essn) AS Num\_Employees

FROM PROJECT P, WORKS\_ON W

WHERE P.Pnumber = W.Pno

GROUP BY P.Pnumber, P.Pname;



**12. For each project on which more than two employees work, retrieve the project number, the project name, and the number of employees who work on the project.**



SELECT P.Pnumber, P.Pname, COUNT(W.Essn) AS Employee\_Count

FROM PROJECT P

JOIN WORKS\_ON W ON P.Pnumber = W.Pno

GROUP BY P.Pnumber, P.Pname

HAVING COUNT(W.Essn) > 2;

&nbsp; 

**13. For each department that has more than five employees, retrieve the department number and the number of its employees who are making more than 40,000.**  



SELECT Dno, COUNT(\*) 

FROM EMPLOYEE 

WHERE Salary > 40000 

&nbsp; AND Dno IN (

&nbsp;   SELECT Dno FROM EMPLOYEE 

&nbsp;   GROUP BY Dno 

&nbsp;   HAVING COUNT(\*) > 5

&nbsp; )

GROUP BY Dno;



