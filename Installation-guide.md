# Installation guide

In order to use LiveSankey generation diagram, user needs to install the CherryPy web application framework. Once installed, the application may be deployed just by using the start_server.py file that is provided with the code file. To do that, just execute the command:

`python3 start_server.py`

Additionally, there is an important file that the user should modify in order to adapt the configuration to the corresponding database. This file is secret.py. The lines to be modified in this file are the next:

`conn_db = "database"<br/>
conn_user = "postgres"<br/>
conn_pass = "" `

In these variables, the user must indicate the url for connecting with the database, the database user and the database password.


