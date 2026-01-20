Project 4: SQL Filtering for Security Analysis (AND, OR, NOT)

Overview

This project demonstrates the use of SQL filtering techniques to investigate potential security incidents and retrieve employee information required for system updates. SQL operators such as AND, OR, and NOT were applied to analyze login attempts and employee records in support of security monitoring and access control.

Tools & Technologies
	•	SQL
	•	Relational databases
	•	Security log analysis
	•	Access control concepts

🛡️ Retrieve After-Hours Failed Login Attempts

A potential security incident occurred after business hours. Failed login attempts after 18:00 required investigation.

SELECT *
FROM log_in_attempts
WHERE login_time > '18:00'
AND success = FALSE;

This query filters for unsuccessful login attempts that occurred outside normal business hours, which may indicate unauthorized access attempts.

🛡️ Retrieve Login Attempts on Specific Dates

Suspicious login activity occurred on 2022-05-09 and the day before. 

SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-09'
OR login_date = '2022-05-08';

This query retrieves login attempts from either date to support incident investigation.

🛡️ Retrieve Login Attempts Outside of Mexico

Login attempts originating outside of Mexico were flagged for review.

SELECT *
FROM log_in_attempts
WHERE NOT country LIKE 'MEX%';

The NOT operator excludes login attempts from Mexico, accounting for variations such as MEX and MEXICO.

🛡️ Retrieve Employees in Marketing

The IT team needed to update systems for employees in the Marketing department located in the East building.

SELECT *
FROM employees
WHERE department = 'Marketing'
AND office LIKE 'East%';

This query ensures only Marketing employees in the East building are returned.

🛡️ Retrieve Employees in Finance or Sales

Employees in the Finance and Sales departments required a separate security update.

SELECT *
FROM employees
WHERE department = 'Finance'
OR department = 'Sales';

The OR operator returns employees from either department.

🛡️ Retrieve All Employees Not in IT

A security update was required for employees outside the Information Technology department.

SELECT *
FROM employees
WHERE NOT department = 'Information Technology';

This query excludes IT employees from the results.

Summary

In this project, SQL filters were applied to retrieve targeted security and employee data from the log_in_attempts and employees tables. The use of AND, OR, and NOT operators enabled effective investigation of login activity and supported access control and system maintenance decisions.

Skills Demonstrated
	•	SQL filtering and querying
	•	Security log investigation
	•	Access control analysis
	•	Incident support documentation
