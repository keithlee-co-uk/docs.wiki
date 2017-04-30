## Limited to a specific Network
reference [Allow remote access](https://www.cyberciti.biz/tips/postgres-allow-remote-access-tcp-connection.html)  
`sudo vi /etc/postgresql/9.4/main/pg_hba.conf`  
and added the lines  
```
# IPv4 on Docker network
host    all             all             192.168.22.0/24         trust
```

----
## Alternatively

`sudo vi /etc/postgresql/9.4/main/postgresql.conf`  
and update the line  
`listen_addresses='localhost'`  
with the relevant host IP address