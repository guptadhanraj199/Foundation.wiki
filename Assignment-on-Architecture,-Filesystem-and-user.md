# how to check SGA size. 
 
<img width="678" height="322" alt="image" src="https://github.com/user-attachments/assets/7a338a90-1011-4300-8ca5-30f61b2aaaa3" />

# how to check database up/running 

<img width="927" height="417" alt="image" src="https://github.com/user-attachments/assets/5f7f88a8-572b-4846-968c-48d1ebf6448b" />

# how to check process up/running

<img width="935" height="650" alt="image" src="https://github.com/user-attachments/assets/796df45e-4c25-404f-aa16-463ec9c6febc" />

# how to check Tablespace size

<img width="1052" height="562" alt="image" src="https://github.com/user-attachments/assets/c0baf4a1-8f09-4a30-ad5a-34366fda0176" />

# how to resize datafile

<img width="940" height="588" alt="image" src="https://github.com/user-attachments/assets/6e720cf5-b751-448f-82fc-605be7e7e2d5" />

# how to offline database

<img width="758" height="720" alt="image" src="https://github.com/user-attachments/assets/d0e4cfcc-9759-4097-9cd9-2338687d0919" />

# how to change processes parameter value

<img width="932" height="498" alt="image" src="https://github.com/user-attachments/assets/aef25334-14c5-45fa-96e4-c7f45e7878d3" />

# how to check archive location

<img width="920" height="446" alt="image" src="https://github.com/user-attachments/assets/03619e28-e797-46fd-b18c-104bfbfd9b0f" />

# how to check datafile location

<img width="922" height="663" alt="image" src="https://github.com/user-attachments/assets/818f8145-b3b8-4db4-95a2-29882b4c5cb9" />

# how to check control file location

<img width="935" height="438" alt="image" src="https://github.com/user-attachments/assets/c8497fe8-587b-4be9-90de-9efcacaf18b0" />

# how to check password file location

<img width="870" height="575" alt="image" src="https://github.com/user-attachments/assets/96c2b1f7-ed3c-4451-b01a-4880af2c6229" />

# how to check alert log file location

<img width="855" height="645" alt="image" src="https://github.com/user-attachments/assets/5301dfbb-a698-42ba-a001-1af3e518d321" />

# how to check redolog file location

<img width="881" height="394" alt="image" src="https://github.com/user-attachments/assets/e59e44c0-041a-4e3d-b5bb-7e242f5da1c0" />

# how to drop tablespace and including datafile

<img width="956" height="633" alt="image" src="https://github.com/user-attachments/assets/19808600-bb5f-4364-89cd-1e4c9ee76ea3" />

# how to create pfile from spfile and spfile from pfile

<img width="940" height="612" alt="image" src="https://github.com/user-attachments/assets/95580e88-cb4a-473b-99d0-d62666f8a2af" />

# how to check maxsize of the datafile

<img width="1127" height="555" alt="image" src="https://github.com/user-attachments/assets/547cb4a0-c73a-4cef-b970-9e2bd116caf2" />

# how to check bigfile Tablespace

<img width="1127" height="706" alt="image" src="https://github.com/user-attachments/assets/ed7ccc41-2f18-46ba-b51e-dc8d485e21b5" />

# how to create temporary tablespace

# how to create undo tablespace

# how to start database nomount
<img width="641" height="273" alt="image" src="https://github.com/user-attachments/assets/1ce343af-d1b8-496a-b65e-c77ff41040de" />

# how to start database mount
<img width="735" height="337" alt="image" src="https://github.com/user-attachments/assets/693602b9-d718-4be7-ae50-69c252395ad8" />

# how to switch logfile

<img width="1023" height="327" alt="image" src="https://github.com/user-attachments/assets/a642e3a7-a23e-49be-9e85-f23ec882c12a" />

# create tablespace myprod and datafile myprod01.dbf

<img width="1041" height="300" alt="image" src="https://github.com/user-attachments/assets/bd5e861e-ab69-4a77-bdf6-1c52f142a18e" />

# create user SHA

<img width="546" height="235" alt="image" src="https://github.com/user-attachments/assets/1927e05f-0ddd-4447-bafb-ee6529e1ae08" />


# give quota 2GB to sha

<img width="518" height="172" alt="image" src="https://github.com/user-attachments/assets/fadcce79-b1f2-4923-8a8e-6a90dd28ef38" />

# increase the quota size 

<img width="560" height="210" alt="image" src="https://github.com/user-attachments/assets/ea5786e5-3041-48b6-bbc6-dbb3175379aa" />

25. Create tablespace myprod and datafile myprod01.dbf
create tablespace myprod datafile '/u01/app/oracle/oradata/SHADB/myprod01.dbf' size 10M;

<img width="483" height="137" alt="image" src="https://github.com/user-attachments/assets/801e96da-8cc5-4a7f-91e9-d64eebb01f42" />

26. Create user SHA
<img width="505" height="162" alt="image" src="https://github.com/user-attachments/assets/bf7d4788-409e-4536-9181-2b9b7c3979a1" />

27. Give quota 2GB to user SHA
<img width="497" height="165" alt="image" src="https://github.com/user-attachments/assets/1553f388-27d2-460e-b4e3-f02f02c29fe8" />

28. Increase the quota size 2GB to 5GB
<img width="587" height="138" alt="image" src="https://github.com/user-attachments/assets/46cae4c7-b547-448f-9911-25fcd38a8329" />

29. Give system permission to user SHA
<img width="533" height="152" alt="image" src="https://github.com/user-attachments/assets/36581731-865d-41b9-bf1f-76f8a7c52195" />


30. Drop the user SHA
<img width="533" height="152" alt="image" src="https://github.com/user-attachments/assets/10b26c6f-17bd-429d-b9b7-1c2ba996bc1d" />

31. Create another user with your first name and Set myprod as default tablespace
<img width="948" height="122" alt="image" src="https://github.com/user-attachments/assets/93b0e0cf-62ce-4d67-b8fe-80d8a90b026f" />

<img width="948" height="141" alt="image" src="https://github.com/user-attachments/assets/cd47a0b8-403d-402c-bbd8-00810e570aa2" />

32. Give system privileges permission to user
<img width="661" height="102" alt="image" src="https://github.com/user-attachments/assets/e44e186d-820f-41a8-addd-aaf9f938131d" />


33. Give select, Insert privileges of Employees table to your name user
<img width="702" height="125" alt="image" src="https://github.com/user-attachments/assets/cd46a88d-599e-461d-b98b-6273b8610fc0" />

34. Change the password of your name user
35. How to unlock user
36. How to check user login time
37. how to check user last login time
38. How to check users object privileges
39. How to check users system privileges
40. How to check active and inactive session




























