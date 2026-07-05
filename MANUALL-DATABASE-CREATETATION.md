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
5. make 3 directory control file1, control file2 and adump file location the ll for long list
<img width="1332" height="767" alt="image" src="https://github.com/user-attachments/assets/74246eca-9b44-4351-9dd2-425dbb53d8d5" />
6. next step  in copy the file password orapworclm or orcl then copy this to orapworclz. so command is -
   cp orapworclm orapworclz
<img width="1087" height="82" alt="image" src="https://github.com/user-attachments/assets/cae10082-755a-4dd5-96d1-d0d74f997bd8" />

7. Set your environment then, new sid . then sqlplus and password. then startup nomount;
<img width="1607" height="765" alt="image" src="https://github.com/user-attachments/assets/91f6a2ac-c510-4aa4-abc6-45792c9f7fe8" />
2. then run this script and change orclm to orclz - so command is - vi createdborclz.sql
 [oracle@vbox dbs]$ cat createorclm.sql
CREATE DATABASE orclm
   USER SYS IDENTIFIED BY sys_password
   USER SYSTEM IDENTIFIED BY system_password
   LOGFILE GROUP 1 ('/u01/app/oracle/oradata/ORCLM/redo01.log') SIZE 100M,
           GROUP 2 ('/u01/app/oracle/oradata/ORCLM/redo02.log') SIZE 100M,
           GROUP 3 ('/u01/app/oracle/oradata/ORCLM/redo03.log') SIZE 100M
   MAXLOGFILES 5
   MAXLOGMEMBERS 5
   MAXLOGHISTORY 1
   MAXDATAFILES 100
   CHARACTER SET US7ASCII
   NATIONAL CHARACTER SET AL16UTF16
   EXTENT MANAGEMENT LOCAL
   DATAFILE '/u01/app/oracle/oradata/ORCLM/system01.dbf' SIZE 325M REUSE
   SYSAUX DATAFILE '/u01/app/oracle/oradata/ORCLM/sysaux01.dbf' SIZE 325M REUSE
   DEFAULT TABLESPACE users
      DATAFILE '/u01/app/oracle/oradata/ORCLM/users01.dbf'
      SIZE 500M REUSE AUTOEXTEND ON MAXSIZE UNLIMITED
   DEFAULT TEMPORARY TABLESPACE tempts1
      TEMPFILE '/u01/app/oracle/oradata/ORCLM/temp01.dbf'
      SIZE 20M REUSE
   UNDO TABLESPACE UNDOTBS1
      DATAFILE '/u01/app/oracle/oradata/ORCLM/undotbs01.dbf'
      SIZE 200M REUSE AUTOEXTEND ON MAXSIZE UNLIMITED
8. then give this file permission command. so command is - chmod 775 createdborclz.sql  to show it -ls -ltr
<img width="1211" height="680" alt="image" src="https://github.com/user-attachments/assets/90b0acd1-a620-4263-bd8c-4a2576a9f01a" />

9. then run the command - @/u01/app/oracle/product/19.0.0/dbhome_1/dbs/createdborclz.sql;
<img width="1420" height="546" alt="image" src="https://github.com/user-attachments/assets/3ee0f9f1-6c29-4764-bf05-6fc75b0b3241" />
10. creating database if you find error then check the photo under this line
<img width="1282" height="810" alt="image" src="https://github.com/user-attachments/assets/a03934ba-dc01-4af3-a067-57b29f1b00d5" />
<img width="1471" height="777" alt="image" src="https://github.com/user-attachments/assets/12330cef-5971-4b96-8b46-2d0fd4636da2" />
11. next step is run the catalog command -@?/rdbms/admin/catalog.sql    it creates metadata
<img width="1162" height="787" alt="image" src="https://github.com/user-attachments/assets/587da374-caf5-4178-9b6e-8f4a00ecedcc" />

12. last step is run the catproc command -@?/rdbms/admin/catproc.sql   its creates previlegs
<img width="1195" height="851" alt="image" src="https://github.com/user-attachments/assets/7508db5c-63c9-440e-b0e2-409f0bea40f8" />

