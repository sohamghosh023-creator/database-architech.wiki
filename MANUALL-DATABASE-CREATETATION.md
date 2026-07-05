1. login to your database, then open another tab and go to dbs location,
  conmmand is -cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
the you can see init.ora file, open init.ora file. so command is- cat init.ora
<img width="1787" height="742" alt="image" src="https://github.com/user-attachments/assets/6a26ebc0-d71e-46e7-94e1-c98613af695f" />
<img width="1447" height="702" alt="image" src="https://github.com/user-attachments/assets/1723a718-6c0e-4ee1-a643-f8476472e0d9" />

2.to add anew database name.so command is - vi /etc/oratab
 then i for insart option and copy the orcl:/u01/app/oracle/product/19.0.0/dbhome_1:N and paste this anothor #

<img width="1351" height="737" alt="image" src="https://github.com/user-attachments/assets/34630f97-dab5-419e-97c0-a25e20262e18" />

<img width="1217" height="267" alt="image" src="https://github.com/user-attachments/assets/b04e0db1-f3fd-44cf-8d7b-edb0f62c1328" />

3. next type this command -cat init.ora   then copy thw file and paste in vi editor so command is - vi initorclz.ora

<img width="1207" height="715" alt="image" src="https://github.com/user-attachments/assets/a8a5ebec-94db-4ae8-a76c-f5fa68808be3" />
   then modify db_name , then audit file location, db_domain name ,db_recovary-file,diagonostic dest, control file location and last compatable , those parameters will have to change for your manual database
<img width="1911" height="691" alt="image" src="https://github.com/user-attachments/assets/15f1f3a9-b082-41e2-81a9-c1eff6808268" />
4. to check its modified or not so command is -cat initorclz.ora
<img width="1896" height="747" alt="image" src="https://github.com/user-attachments/assets/ba75a2fd-7d7b-440e-99b8-6f142d017e21" />
5.





















1. Set your enviroment then, new sid . then sqlplus and password. then startup no moiunt;
<img width="1607" height="765" alt="image" src="https://github.com/user-attachments/assets/91f6a2ac-c510-4aa4-abc6-45792c9f7fe8" />
2. create database -@/u01/app/oracle/product/19.0.0/dbhome_1/dbs/createdborclm.sql