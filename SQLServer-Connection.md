## Choices
There seem to be two options for connecting to SQLServer with Python
* pymssql
* pyodbc
I chose pyodbc because of Microsoft [providing support](https://blogs.technet.microsoft.com/dataplatforminsider/2016/12/09/sql-server-python-whats-new/) for this driver.

## Installing
Installing using pip requires some c header files before it will compile pyodbc.  
`sudo apt-get install unixodbc-dev`  
then use  
`pip install pyodbc`