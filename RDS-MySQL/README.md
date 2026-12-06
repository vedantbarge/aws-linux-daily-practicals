# MySQL – Daily Hands-on Practice

This repository contains my daily hands-on practice with MySQL. I am learning database management, SQL queries, table operations, database backup and restore, and user management.

I am also practising MySQL with AWS RDS and Linux EC2.

---

## Day 1 – Database and Table Management

### Objective
To learn basic MySQL database operations and practise creating and managing tables.

### Practical Steps

1. Connected to the MySQL database.
2. Checked available databases.
3. Created and selected a database named `db1`.
4. Created an employee table.
5. Inserted employee records into the table.
6. Practised updating and deleting records.
7. Used ALTER TABLE to add, modify and remove columns.
8. Practised Primary Key constraints.
9. Used aggregate functions to calculate employee salary details.
10. Practised finding the second-highest salary.

### Commands Used

**1. Database Management**

```sql
SHOW DATABASES;

CREATE DATABASE db1;

USE db1;

SELECT DATABASE();
```

**2. Create Employee Table**

```sql
CREATE TABLE employee (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    department VARCHAR(50),
    salary INT
);
```

**3. Insert Records**

```sql
INSERT INTO employee VALUES
(1, 'Rahul', 'IT', 25000),
(2, 'Amit', 'HR', 30000),
(3, 'Vijay', 'Sales', 22000);
```

**4. Display Records**

```sql
SELECT * FROM employee;
```
**5. Update Records**

```sql
UPDATE employee
SET salary = 35000
WHERE id = 1;
```
**6. Delete Records**

```sql
DELETE FROM employee
WHERE id = 3;
```
**7. Alter Table**

```sql
ALTER TABLE employee
ADD COLUMN address VARCHAR(100);

ALTER TABLE employee
DROP COLUMN address;
```
**8. Aggregate Functions**

```sql
SELECT COUNT(*) FROM employee;

SELECT SUM(salary) FROM employee;

SELECT AVG(salary) FROM employee;

SELECT MAX(salary) FROM employee;

SELECT MIN(salary) FROM employee;
```
**9. Find Second-Highest Salary**

```sql
SELECT MAX(salary)
FROM employee
WHERE salary < (
    SELECT MAX(salary)
    FROM employee
);
```
### What I Learned

- How to create and manage databases and tables.
- How to insert, update and delete records.
- How to modify table structure using ALTER TABLE.
- How to use Primary Key constraints.
- How to calculate salary details using aggregate functions.
- How to find the second-highest salary using a subquery.

### Screenshots

Screenshots are available in the `screenshots` folder.

**Status: Completed**

---

## Day 2 – Database Backup, Restore and Automatic Backup

### Objective

To practise database backup and restore operations using mysqldump and schedule automatic database backups using Linux Crontab.

### Practical Steps

1. Connected to the AWS RDS MySQL database from a Linux EC2 instance.
2. Used mysqldump to take a database backup.
3. Saved the backup into a `.backup` file.
4. Checked the backup file in Linux.
5. Practised restoring the database using the backup file.
6. Used Crontab to schedule automatic database backups.
7. Checked the scheduled backup job.

### Commands Used

**1. Take Database Backup**

```bash
mysqldump -h <RDS-ENDPOINT> db1 > /file1.backup -u admin -ppassword
```

**2. Check Backup File**

```bash
ls -l /file1.backup
```
**3. Restore Database**

```bash
mysql -h <RDS-ENDPOINT> db < /file1.backup -u admin -ppassword
```

**4. Open Crontab**

```bash
crontab -e
```
**5. Schedule Automatic Backup**

Example: Run the backup every day at midnight.

```bash
0 0 * * * mysqldump -h <RDS-ENDPOINT> db1 > /file1.backup -u admin -ppassword
```

**Note:** For actual scheduled backups, do not put passwords directly in the Crontab command. Use a protected MySQL option file such as `.my.cnf` with restricted permissions.

**6. Check Backup Files**

```bash
ls -lh /root/
```

### What I Learned

- How to take a MySQL database backup using mysqldump.
- How to restore a database from a backup file.
- How to connect to AWS RDS MySQL from Linux EC2.
- How to schedule automatic backup jobs using Crontab.
- How to check scheduled jobs and backup files.

### Screenshots

Screenshots are available in the `screenshots` folder.

**Status: Completed**

---

## Day 3 – MySQL User Management 
### Objective

To learn how to create MySQL users and manage database permissions.

### Topics to Practise

- Check current MySQL user.
- View existing users.
- Create a new user.
- Grant database permissions.
- Check user privileges.
- Revoke permissions.
- Give specific permissions such as SELECT, INSERT, UPDATE and CREATE.
- Remove a MySQL user.

**Status: Planned**

---

## Technologies and Tools Used

- MySQL
- AWS RDS
- Amazon EC2
- Linux
- SQL
- Linux Crontab

---
**Status: Completed**

## Repository Purpose

This repository is my daily practical learning record. I will continue adding new MySQL topics, commands and screenshots as I gain more experience with database administration and AWS services.
