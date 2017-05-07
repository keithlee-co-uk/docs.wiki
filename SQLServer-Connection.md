## Choices
There seem to be two options for connecting to SQLServer with Python
* pymssql
* pyodbc
I chose pymssql because pyodbc is still a pain to install.
## Installing
allow the use of the https protocol  
`sudo apt-get install freetds-dev freetds-bin`  

then use pip to install the python driver  
`pip install pymssql`