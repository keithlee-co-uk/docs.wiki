## Choices
There seem to be two options for connecting to SQLServer with Python
* pymssql
* pyodbc
I chose pyodbc because of Microsoft [providing support](https://blogs.technet.microsoft.com/dataplatforminsider/2016/12/09/sql-server-python-whats-new/) for this driver.

## Installing
allow the use of the https protocol  
`sudo apt-get install apt-transport-https`  

create file `/etc/apt/sources.list.d/mssql_driver.list` and add the following  
```
deb https://packages.microsoft.com/debian/8/prod jessie main
```
and add repo. key with  
`sudo curl https://packages.microsoft.com/keys/microsoft.asc | apt-key add -`

Install the driver and dependances  
`sudo apt-get install msodbcsql` 
other items suggested were  
`unixodbc-dev-utf16 mssql-tools`  
but neither of these seemed available
then use pip to install the python driver  
`pip install pyodbc`