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

# Code files
The application is composed of the next files:
* At server side:
* * start_server.py: Main script that allows starting the web server.
* * sankey.py: It is responsible for processing the data that is sent to the client to generate the sankey diagram.
* * data_model.json: it should contain the data model that LiveSankey has to depict.

* At client side:
* * sankey_filter.js: It manages the user interface and also sends the HTTP requests to the server.
* * NetworkD3: D3 is a JavaScript library for creating interactive network graphs. It is needed to draw the customized Sankey diagram. The original library has been modified to enhance its functionality and behavior. It is composed of the next files:
* * * htmlwidgets.js -> Initializes the functionality. The main function that is used is staticRender(nodes, links) (see Figure 2.a) that boots up the process of generation of the Sankey diagram. Not modified.
* * * sankeyNetwork.js -> Most of the modifications have been performed in this file. Its main function is renderValue(). The details of the modifications are described in Anexe II: changes done in the NetworkD3 library.
* * * sankey.js -> It converts the json response in JavaScript objects that are, in this way, easily handled by sankeyNetwork.js. It has been slightly modified to allow users to define the horizontal location of nodes through data model.json
* * D3.js -> It is a JavaScript library for visualizing data with HTML, SVG, and CSS. It has not been modified.
* * jQuery.js -> It is a well-known JavaScript framework that simplifies the codification of the different functions implemented in the LiveSankey application.

# Description of the LiveSankey diagram generation process

This section describes the process of generation of the LiveSankey diagram (the sequence diagram shown in Figure 2.a and Figure 2.b summarizes this process).

This process begins at the client side when the users select the different data (select_columns) to visualize at the Home Screen of the LiveSankey application and click on the Generate Diagram button (see LiveSankey - User Manual for more information about these steps) that produces the invocation of the function load_sankey() in sankey_filter.js.

![](https://github.com/chemacmunex/livesankey/blob/master/docs/images/Process1.png?raw=true)

Then, a HTTP.POST request is sent to the server process containing the selected data (columns_selected), the selected minimum number of instances with the same value required to show a link (key_limit) and a parameter called nodes_filtered. This last parameter is the one that indicates if the users want to use filters, that is, if they want to highlight one or more nodes. Since this filtering functionality is only available once a diagram is generated, this parameter is sent with a NULL value in this initial diagram generation request. So, nodes_filtered will just contain a value different from NULL when the user has already received the Sankey diagram and then chooses nodes to filter, starting then the optional sequence (shown in the bottom part of Figure 2.a).

Once the server receives the initial request, it processes the request (this part is shown in Figure 2.b and is explained after the details of the client part) and returns the required data. These data are returned as a  JSON file and in a particular format . Basically, this structure is composed of one array of nodes and another one of links. 

When the client receives the data from the server, it draws the diagram using the NetworkD3 library. Concretely, the data are passed to the [staticRender(nodes, links)] and [renderValue(nodes, links)] functions. Then, the HTML elements representing the final Sankey diagram in the browser are created [draw_sankey_diagram()].

Optionally, as aforementioned, the user could do a double click on a node to filter the data. This would imply a new HTTP.POST request with the id of the clicked nodes in the nodes_clicked parameter and a new Sankey diagram is drawn according to the filtered nodes.

With respect to the server process (see Figure 2.b), when the server receives the request, it invokes the function get_data(columns_selected, nodes_filtered) located in the sankey.py file. The goal is getting the array of nodes and links in order to deliver them in a unified JSON format to the client. This process is divided into two main functions:
1. _get_data_dic(columns_selected, nodes_filtered). It obtains from the database the data related to the values in the columns_selected parameter to create a dictionary (data_dic). Internally, the function get_query_result(tablename, colnames, nodes_filtered) could communicate one or more times with the database depending on the data model and the data selected by the user. In case of receiving a value different from null in the nodes_filtered parameter, this function uses the  get_filtering_query(nodes_filtered) function to obtain a subquery (sql_subquery) that complements the main query used by the execute(sql_query) function in order to get the filtered data (filtered_data). 
1. _get_json_nodes_and_links(data_dic, columns_selected, key_limit). It uses the previously created dictionary (data_dic) to generate the nodes and link in JSON format (json_nodes, json_links) that will be sent to the client. This function is divided into 4 subfunctions:
1. 1. 2.1 get_nodes(data_dic, columns_selected): this function establishes the right order of the nodes based on the table defined by "display_positions_tablename" in data_model.json.
1. 1. 2.2 get_links_matrix(data_dic, node_pos_dic, columns_selected): it provides the matrix (links_matrix) that defines the links. Each row identifies a source node, each column identifies a target node and the value indicates the number of instances that will be represented by the link.
1. 1. 2.3 filter_nodes_n_links(nodes_pos_dic, links_matrix, key_limit): it deletes the nodes and links that are below the minimum limit of instances indicated by the key_limit parameter.
1. 1. 2.4 update_nodes_n_links(nodes_pos_dic, nodes_filtered, links_filtered): it updates the index of each node and each link related to it, deleting the possible gaps produced by the execution of the previous sub function (filter_nodes_n_links(nodes_pos_dic, links_matrix, key_limit)).

![](https://github.com/chemacmunex/livesankey/blob/master/docs/images/Process2.png?raw=true)

# Annex I: JSON response format

The format of the response in JSON from the server is the next:

`{`
    `"nodes": [`
	        `{`
            `"key": string, `
	            `"name": string, `
	            `"position": number, `
	            `"group": string`
	        `}`
    `],`
    `"links": [`
        `{`
            `"source": number, `
            `"target": number, `
            `"value": number,`
            `"group": string`
        `}`
    `]`
`}`

