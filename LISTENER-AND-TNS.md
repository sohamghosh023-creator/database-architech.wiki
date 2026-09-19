1. to create listener  with port 1721 via netmgr. so command is - first setup the enviorement > then go to the SQL> promt      type !netmgr > then click on the service naming > then click listeners > then choose listener1 > ok > then in the bottom  left you can see the add address > in the address you can see the host name vm2 or anything you choose > then port number
1721 > then ok > go to the file and save network configration.  then at the linux promt type lsnrctl start listener.
<img width="782" height="642" alt="image" src="https://github.com/user-attachments/assets/9fb4dfda-b289-4106-8baa-b344f61125e8" />
<img width="1246" height="751" alt="image" src="https://github.com/user-attachments/assets/9334ce51-b27e-452a-9e9a-39fc4e37c5fe" />

2. to create TNSnames file with manual method. so command is - [oracle@vm2 ~]$ cd $ORACLE_HOME/network/admin
                                                               [oracle@vm2 admin]$ vi tnsnames.ora
  PROD =
  (DESCRIPTION =
    (ADDRESS =
      (PROTOCOL = TCP)
      (HOST = vm2)
      (PORT = 1721)
    )
    (CONNECT_DATA =
      (SERVICE_NAME = PROD)
    )
  )

run this script in the insert mode the esc :wq! to save it.
and in the linux promt tnsping PROD
<img width="1892" height="547" alt="image" src="https://github.com/user-attachments/assets/076867c3-6816-45a2-8957-58a809de268b" />
3. Perform DB connectivity using service name:
-> Mhen Listener is down.
-> Mhen Listener is up.
  so command is -
<img width="1512" height="685" alt="image" src="https://github.com/user-attachments/assets/60fc3ad0-d301-48f0-ab95-e83197dba8dd" />
<img width="1262" height="772" alt="image" src="https://github.com/user-attachments/assets/55ee4cea-f328-4abd-a0ec-6335b06b7ddd" />
 if the db connectivity not work  Mhen Listener is up then do this 
      sql> ALTER SYSTEM SET LOCAL_LIalter STENER='(ADDRESS=(PROTOCOL=TCP)(HOST=vm2)(PORT=1721))' SCOPE=BOTH;
               sql>alter system register;
    then you ran $sqlplus/oracle@PROD
<img width="1332" height="191" alt="image" src="https://github.com/user-attachments/assets/105376ca-7bd1-4854-812f-77b297365461" />
<img width="1020" height="412" alt="image" src="https://github.com/user-attachments/assets/1f8f6c5e-2a82-4f3a-b54d-35d7ff5f14e9" />
4. 



