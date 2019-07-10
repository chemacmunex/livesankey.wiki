# Architecture

The application is built by using a 3-layer architecture that is represented in Figure 1:

![](https://github.com/chemacmunex/livesankey/blob/master/docs/images/Architecture.png?raw=true)

Next, the main components that are involved in the architecture are described:
* The Data layer is based on the following assumptions:
* * The data is stored in a PostgreSQL database hosted in the server.
* * The json file called “Data model” will contain the information from the database that the user wishes to visualize using LiveSankey. This file is also located in the server

* The Business layer is composed of:
* * A web server developed using the Python library called CherryPy hosted in the server.
* * The “Dynamic query construction” component  developed with Python is hosted in the server. It receives the data from the Web Service and composes the query to be executed against the Database.
* * The “Nodes & Link generation” component developed with Python is hosted in the server. It receives the result from the query executed against the database, transforms the data to the format required and sends them to the “Sankey diagram creation” component.
* * The “Sankey diagram creation” component is developed with a modified version of NetworkD3 and hosted in the client (web browser). It receives the data from the “Nodes & Link generation” component and generates the diagram that is dynamically managed later by the “Dynamic Sankey diagram” component. 

* Presentation layer: 
* * The “Column selection form” component is developed with JavaScript and hosted in the client (web browser). It sends the data selected to the server
* * The “Dynamic Sankey diagram” component developed with JavaScript and hosted in the client (web browser) receives the Sankey diagram from the “Sankey diagram creation” component and allows users to dynamically interact with it.
