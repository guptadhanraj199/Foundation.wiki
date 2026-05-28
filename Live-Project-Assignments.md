**PARAMETER & PASSWORDFILE:**

* Create pfile from spfile to location '/home/oracle/init<sid.ora>'
<img width="695" height="162" alt="image" src="https://github.com/user-attachments/assets/f21b6cf9-8217-47d9-8569-926537c281b0" />
<img width="722" height="467" alt="image" src="https://github.com/user-attachments/assets/a4553494-8b45-40e2-a4a1-7d07546b488f" />

* Create password file with sys password as oracle1
not done doubt in this

* Create parameterfile in different location /u01 & start the DB to up and running condition.
<img width="647" height="507" alt="image" src="https://github.com/user-attachments/assets/7a15ffa6-72c9-4a79-9bcb-c6a3eeb054fb" />


* How to check all parameters associated with database?
<img width="920" height="706" alt="image" src="https://github.com/user-attachments/assets/6914d9d2-e67f-4ce4-949d-98c2b6d7a170" />

* How to change specific parameters with Scope=both/spfile/memory?
alter system set processes= 400 scope=both;
alter system set processes= 400 scope=spfile;
alter system set processes= 400 scope=memory;

<img width="578" height="111" alt="image" src="https://github.com/user-attachments/assets/56b82330-1341-41fc-a413-d14c5e28e2fa" />

* How to check which parameter files required DB bounce for the changes to get reflected?
select name,value,issys_modifiable from v$parameter where issys_modifiable='FALSE';
<img width="942" height="652" alt="image" src="https://github.com/user-attachments/assets/240ca48c-cd75-4b25-b0c5-4c26d3010b79" />

* How to check which parameter files which can be change dynamically ?
select name,value,issys_modifiable from v$parameter where issys_modifiable='IMMEDIATE';
<img width="940" height="607" alt="image" src="https://github.com/user-attachments/assets/15b33415-09e1-463e-a55b-d82557a9a48a" />

* How to check which parameter files cannot be changed?
select name,value,issys_modifiable from v$parameter where issys_modifiable='FALSE'
IMMEDIATE → can be changed immediately with ALTER SYSTEM
DEFERRED → changes apply only to new sessions
FALSE → cannot be changed dynamically; requires database restart

<img width="946" height="632" alt="image" src="https://github.com/user-attachments/assets/a5bd18f9-42b8-4f97-9850-9ebdc3150f23" />

**PROCESS & SESSION:**

* How to check total/active/inactive session?
Total Sessions
select count(*) as total_session from v$session;
Inactive Sessions
code: select count(*) as inactive_session from v$session where status='INACTIVE';
Active Sessions
<img width="945" height="245" alt="image" src="https://github.com/user-attachments/assets/948497b5-4de3-40ac-80f0-d56bdf35dbf4" />

* How to identify and kill inactive session?
SQL> select sid,username,status,machine,program from v$session where status='INACTIVE';

SQL> select sid,serial#,username,status,program from v$session where status='INACTIVE' and username is not null;

<img width="945" height="245" alt="image" src="https://github.com/user-attachments/assets/948497b5-4de3-40ac-80f0-d56bdf35dbf4" />

* How to kill multiple inactive session via script?
* Commands to check blocking session?

* How to increase process parameters?
alter system set processes=500 scope=spfile;

<img width="686" height="292" alt="image" src="https://github.com/user-attachments/assets/12382b95-545a-4905-850f-48039a77e4b4" />

**ARCHIVELOG**

* How to set recovery file destination to '/u01/app/oracle/FRA'
* How to set recovery file destination Size to 8900MB.
* How to enable archivelog?
alter database noarchivelog;
<img width="725" height="647" alt="image" src="https://github.com/user-attachments/assets/e15ff9f4-e5a2-49f6-80a2-7899e41cf7b3" />

* How to disable archivelog?
alter database archivelog;
<img width="725" height="647" alt="image" src="https://github.com/user-attachments/assets/d44c6c7b-9ac2-4140-bdd1-b48dda4a27ed" />

* How to Check size of archive generation per day ?
* How to check FRA Usage?




