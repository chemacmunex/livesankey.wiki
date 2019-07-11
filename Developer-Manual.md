# Architecture

The application is built by using a 3-layer architecture that is represented in Figure 1:

| ![Figure 1](https://github.com/chemacmunex/livesankey/blob/master/docs/images/Architecture.png?raw=true)| 
|:--:| 
| *Figure 1. Architecture Diagram* |

Next, the main components that are involved in the architecture are described:
* The Data layer is based on the following assumptions:
  * The data is stored in a PostgreSQL database hosted in the server.
  * The json file called “Data model” will contain the information from the database that the user wishes to visualize using LiveSankey. This file is also located in the server

* The Business layer is composed of:
  * A web server developed using the Python library called CherryPy hosted in the server.
  * The “Dynamic query construction” component  developed with Python is hosted in the server. It receives the data from the Web Service and composes the query to be executed against the Database.
  * The “Nodes & Link generation” component developed with Python is hosted in the server. It receives the result from the query executed against the database, transforms the data to the format required and sends them to the “Sankey diagram creation” component.
  * The “Sankey diagram creation” component is developed with a modified version of NetworkD3 and hosted in the client (web browser). It receives the data from the “Nodes & Link generation” component and generates the diagram that is dynamically managed later by the “Dynamic Sankey diagram” component. 

* Presentation layer: 
  * The “Column selection form” component is developed with JavaScript and hosted in the client (web browser). It sends the data selected to the server
  * The “Dynamic Sankey diagram” component developed with JavaScript and hosted in the client (web browser) receives the Sankey diagram from the “Sankey diagram creation” component and allows users to dynamically interact with it.

# Code files
The application is composed of the next files:
* At server side:
  * start_server.py: Main script that allows starting the web server.
  * sankey.py: It is responsible for processing the data that is sent to the client to generate the sankey diagram.
  * data_model.json: it should contain the data model that LiveSankey has to depict.

* At client side:
  * sankey_filter.js: It manages the user interface and also sends the HTTP requests to the server.
  * NetworkD3: D3 is a JavaScript library for creating interactive network graphs. It is needed to draw the customized Sankey diagram. The original library has been modified to enhance its functionality and behavior. It is composed of the next files:
    * htmlwidgets.js -> Initializes the functionality. The main function that is used is staticRender(nodes, links) (see Figure 2.a) that boots up the process of generation of the Sankey diagram. Not modified.
    * sankeyNetwork.js -> Most of the modifications have been performed in this file. Its main function is renderValue(). The details of the modifications are described in Anexe II: changes done in the NetworkD3 library.
    * sankey.js -> It converts the json response in JavaScript objects that are, in this way, easily handled by sankeyNetwork.js. It has been slightly modified to allow users to define the horizontal location of nodes through data model.json
  * D3.js -> It is a JavaScript library for visualizing data with HTML, SVG, and CSS. It has not been modified.
  * jQuery.js -> It is a well-known JavaScript framework that simplifies the codification of the different functions implemented in the LiveSankey application.

# Description of the LiveSankey diagram generation process

This section describes the process of generation of the LiveSankey diagram (the sequence diagram shown in Figure 2.a and Figure 2.b summarizes this process).

This process begins at the client side when the users select the different data (select_columns) to visualize at the Home Screen of the LiveSankey application and click on the Generate Diagram button (see LiveSankey - User Manual for more information about these steps) that produces the invocation of the function load_sankey() in sankey_filter.js.

![Figure 2.a](https://github.com/chemacmunex/livesankey/blob/master/docs/images/Process1.png?raw=true)| 
|:--:| 
| *Figure 2.a. Sequence Diagram - Client part* |

Then, a HTTP.POST request is sent to the server process containing the selected data (columns_selected), the selected minimum number of instances with the same value required to show a link (key_limit) and a parameter called nodes_filtered. This last parameter is the one that indicates if the users want to use filters, that is, if they want to highlight one or more nodes. Since this filtering functionality is only available once a diagram is generated, this parameter is sent with a NULL value in this initial diagram generation request. So, nodes_filtered will just contain a value different from NULL when the user has already received the Sankey diagram and then chooses nodes to filter, starting then the optional sequence (shown in the bottom part of Figure 2.a).

Once the server receives the initial request, it processes the request (this part is shown in Figure 2.b and is explained after the details of the client part) and returns the required data. These data are returned as a  JSON file and in a particular format . Basically, this structure is composed of one array of nodes and another one of links. 

When the client receives the data from the server, it draws the diagram using the NetworkD3 library. Concretely, the data are passed to the [staticRender(nodes, links)] and [renderValue(nodes, links)] functions. Then, the HTML elements representing the final Sankey diagram in the browser are created [draw_sankey_diagram()].

Optionally, as aforementioned, the user could do a double click on a node to filter the data. This would imply a new HTTP.POST request with the id of the clicked nodes in the nodes_clicked parameter and a new Sankey diagram is drawn according to the filtered nodes.

With respect to the server process (see Figure 2.b), when the server receives the request, it invokes the function get_data(columns_selected, nodes_filtered) located in the sankey.py file. The goal is getting the array of nodes and links in order to deliver them in a unified JSON format to the client. This process is divided into two main functions:
1. _get_data_dic(columns_selected, nodes_filtered). It obtains from the database the data related to the values in the columns_selected parameter to create a dictionary (data_dic). Internally, the function get_query_result(tablename, colnames, nodes_filtered) could communicate one or more times with the database depending on the data model and the data selected by the user. In case of receiving a value different from null in the nodes_filtered parameter, this function uses the  get_filtering_query(nodes_filtered) function to obtain a subquery (sql_subquery) that complements the main query used by the execute(sql_query) function in order to get the filtered data (filtered_data). 
1. _get_json_nodes_and_links(data_dic, columns_selected, key_limit). It uses the previously created dictionary (data_dic) to generate the nodes and link in JSON format (json_nodes, json_links) that will be sent to the client. This function is divided into 4 subfunctions:
   1. 2.1 get_nodes(data_dic, columns_selected): this function establishes the right order of the nodes based on the table defined by "display_positions_tablename" in data_model.json.
   1. 2.2 get_links_matrix(data_dic, node_pos_dic, columns_selected): it provides the matrix (links_matrix) that defines the links. Each row identifies a source node, each column identifies a target node and the value indicates the number of instances that will be represented by the link.
   1. 2.3 filter_nodes_n_links(nodes_pos_dic, links_matrix, key_limit): it deletes the nodes and links that are below the minimum limit of instances indicated by the key_limit parameter.
   1. 2.4 update_nodes_n_links(nodes_pos_dic, nodes_filtered, links_filtered): it updates the index of each node and each link related to it, deleting the possible gaps produced by the execution of the previous sub function (filter_nodes_n_links(nodes_pos_dic, links_matrix, key_limit)).

|![Figure 2.b](https://github.com/chemacmunex/livesankey/blob/master/docs/images/Process2.png?raw=true)| 
|:--:| 
| *Figure 2.b. Sequence Diagram - Server part* |

# Annex I: JSON response format

The format of the response in JSON from the server is the next:

    {
    "nodes": [
	        {
            "key": string, 
	            "name": string, 
	            "position": number, 
	            "group": string
	        }
    ],
    "links": [
        {
            "source": number, 
            "target": number, 
            "value": number,
            "group": string
        }
    ]
   }

Where:
* nodes is an array of elements composed of:
  * key: unique id of a node.
  * name: visual node name.
  * group: it is used to display with the same color related nodes and links.
  * position: It is used to place the columns in the diagram starting with 0 (left) and increasing by each column located on the right.

* links is an array of elements composed of:
  * source: number that indicates the position of the source node in the “nodes” array.
  * group: it is used to display with the same color related nodes and links.
  * target: number that indicates the position of the target node in the “nodes” array.
  * value: number that indicates the weight of the link (if it is wider or narrower).

Figure 3 shows an example of a JSON response format and Figure 4 shows the Sankey diagram generated using such a response. 

|![Figure 3](https://github.com/chemacmunex/livesankey/blob/master/docs/images/SampleJSON1.png?raw=true)| 
|:--:| 
| *Figure 3. Sample JSON response format* |

|![Figure 4](https://github.com/chemacmunex/livesankey/blob/master/docs/images/DevDiagram1.png?raw=true)| 
|:--:| 
| *Figure 4. Sample Sankey diagram generated with the JSON response of Figure 3* |

# Annex II: changes applied to the NetworkD3 library

Initially, the NetworkD3 library was used to visualize Sankey diagrams using RStudio because it is installed together with the package that has the same name (NetworkD3). This library is implemented with JavaScript and has been exported to be directly used by the web browser.

We have applied to this library a set of changes that now provide the functionalities “Filters”, “Drag & Drop over nodes”, “Information about the number of instances of a node or a link”, “Zoom” and “Drag & Drop over the diagram”  that are explained in the next subsections. 

## Filter

Goal: it allows users to highlight a node and the links related to it as well as decrease the intensity of the colours of the rest of the nodes of the same data level (and their links). 

Concretely, this functionality is added to the sankeyNetwork file to draw two overlapped Sankey diagrams (instead of the original version that only draws one). So, when a user double clicks on a node, a new HTTP.POST request is sent to the server with the information of such node. Then, when the browser receives the response containing the nodes and links affected by the filter, it draws a new diagram over the original diagram, keeping both of them but with the colors of the original showing less opacity to produce the filter effect.

The overlapped nodes are located in a way that only one can be seen. If the user moves vertically a node, the coordinates are replicated in the mirror node which is moved according to them, keeping the effect that simulates that there is only one node.

Figure 5 shows the same Sankey diagram shown in Figure 4 but filtered by “Women” and “Temporary” nodes.

|![Figure 5](https://github.com/chemacmunex/livesankey/blob/master/docs/images/DevDiagram2.png?raw=true)| 
|:--:| 
| *Figure 5. Sankey diagram shown in Figure 4 filtered using “Women” and “Temporary” nodes* |

## Zoom

Goal: it allows users to zoom in to or out of the Sankey diagram. This functionality is particularly useful when the Sankey diagram is composed of numerous levels with several values belonging to each one.

Concretely, this functionality is added to the sankeyNetwork file to allow zooming taking the coordinates of the cursor as origin. To do this, the event “wheel” is captured to avoid the interference of the “double-click” and the “click”event. In case of moving forwards the mouse wheel (zoom in), this functionality takes the original position and stores the transformation of the diagram in the zoomstate variable. In case of moving backwards the mouse wheel(zoom out), the functionality ignores the coordinates of the event and also stores the transformation of the diagram in the zoomstate variable. In both cases the zoomstate variable is checked to be sure that the diagram is not out of the limits.

Figure 6 shows the same Sankey diagram shown in Figure 4 but with a zoom in applied around the top right corner.

|![Figure 6](https://github.com/chemacmunex/livesankey/blob/master/docs/images/DevDiagram3.png?raw=true)| 
|:--:| 
| *Figure 6. Sankey diagram shown in Figure 4 with zoom in applied around the top right corner* |

## Drag & Drop

Goal: it allows users to move the whole diagram when the zoom in functionality is being applied.
Concretely, this functionality is added to the sankeyNetwork file. To do this, the event “mousedown” is captured and, to avoid the interference with the “click”event, it waits until the “mousemove” event is launched. Then, the coordinates of the event are used to compute the transformation of the diagram and this transformation is stored in the “zoomstate” variable.

Figure 7 shows the same Sankey diagram shown in Figure 6 but moved to the bottom left corner. 

|![Figure 7](https://github.com/chemacmunex/livesankey/blob/master/docs/images/DevDiagram4.png?raw=true)| 
|:--:| 
| *Figure 7. Sankey diagram shown in Figure 6 but moved to the bottom left corner* |

## Limits of the diagram

The previous modifications also includes some restrictions in order to protect the diagram from unwanted interactions:
* Both Zoom and Drag & Drop do not allow that the diagram is moved away from the center of the screen more than eighty percent of the initial size. This avoids that the focus of the diagram is lost on the screen. 
* The maximum level of zoom in is restricted to 3 times.

# Annex III: how the data_model.json works

The data_model.json file is read by the server during the application startup and it should contain the data model that LiveSankey has to draw. Note that thanks to this file, LiveSankey tool is generic so that it is able to generate the diagram independently of the input data. So, a well-formed data_model.json file is key to ensure that LiveSankey works properly. Obviously, the generation of this file depends on the particular application case so that the generation of this file is not covered here. However, this annex explains the structure that this file should follow. In addition, for the sake of understandability, a simple example is used. This example assumes that we have a database storing a group of students and the studies they have completed (see next tables). 

| student_id    | gender        | city_of_family_home  |
| ------------- | ------------- |----------------------
| 1             | Male          | New York             |
| 2             | Female        | Baltimore            |


| student_id    | study                                 | year            |
| ------------- | ------------------------------------- |------------------
| 2             | Compulsory Secondary Education        | New York        |
| 2             | Post-Compulsory Secondary Education   | Baltimore       |

The structure that must follow the data_model.json file is shown in Figure 8.

|![Figure 8](https://github.com/chemacmunex/livesankey/blob/master/docs/images/SampleJSON2.png?raw=true)| 
|:--:| 
| *Figure 8.  data_model.json structure* |

It can be seen that the file is divided into two main items, “monovalued” and “multivalued”. 

They are two arrays that contain a set of objects that represent tables from a database and their main difference is the type of table they represent:
* monovalued: the tables represented by this array should be the ones where each row belongs only to a unique instance. So, students table would be an element of this array in our example.
* multivalued: the tables represented by this array should be those where the same instance could appear in several rows. So, studies table would be an element of this array in our example.

Both of them share some attributes:
* tablename: name of the table. So, “student” and “studies” would be the possible values in our example.
* key_colname: name of the column that contains the identifier of the instances in the table specified in “tablename”. So, “student_id” would be the value in our example.

These attributes are exclusive to monovalued:
* values_colname: it is an array of objects where each one represents a different column of the table. Each object is composed of:
  * colname: name of the column in the table. So, one possible value would be “city_of_family_home” in our example.
  * display_name: name to display in the diagram for that column. So, one possible value would be “City of family home” in our example.

These attributes are exclusive to multivalued:
* values_colname: name of the column in the table.  So, “study” would be the value in our example.
* display_name: name to display in the diagram for that column. So, “Studies” would be one possible value in our example.
* sortby_colname: it is an optional attribute. It could contain the name of the column by which to sort the rows if there could be multiple instances. So, “year” could be the value in our example. 
* display_positions_tablename: it is an optional attribute. It could contain the name of the table in the database where it is specified in which position of the Sankey diagram should be represented the different values of the column indicated in "values_colnames". (In the subsection 1 of this Annex this attribute is deeply explained).

Figure 9 shows the data_model.json file of our example.

|![Figure 9](https://github.com/chemacmunex/livesankey/blob/master/docs/images/SampleJSON3.png?raw=true)| 
|:--:| 
| *Figure 9. data_model.json for the example about students and their studies* |

## About the optional attribute “display_positions_tablename attribute”

If we use the data_model.json shown in Figure 9, the Sankey diagram that is generated is shown in Figure 10. It can be observed in this example how the diagram is not as clear as would be desirable. Probably, before seeing the diagram, many people could think that, since some studies must be finished before completing another ones, the Sankey diagram would be able to take this into account. In the current state of our example, this is not implemented by default. 

|![Figure 10](https://github.com/chemacmunex/livesankey/blob/master/docs/images/DevDiagram5.png?raw=true)| 
|:--:| 
| *Figure 10. Sankey diagram without specifying a value in the display_positions_tablename attribute* |

However, we have added a feature to LiveSankey that allows improving the Sankey Diagrams when we have this kind of precedence rules with some possible values of the same column of our data model. To use this feature we need an extra table (whose name is the one that should be included in the optional attribute “display_positions_tablename” ) that should have two columns:
* field_value: it should contain each possible value of the column of the table affected by precedence rules. So, in our example, all the different studies that a student completes.
* field_position: it represents the order (starting by 0) in the precedence rules that LiveSankey will use to represent the different values in the horizontal axis

Next table shows this table (studies_pos) for our example. If we add the name of this table to the attribute “display_positions_tablename” (see Figure 11 with the new data_model.json), LiveSankey would now draw the Sankey diagram shown in Figure 12. It can be observed that this new diagram is much more clear than the original one shown in Figure 10.

| field_value                                                  | field_position  |
| ------------------------------------------------------------ | --------------- |
| _No Register (Pre-University studies)                        | 0               | 
| Higher Studies in Drama Arts                                 | 3               | 
| Intermediate Studies in Art and Design                       | 1               |
| Higher Studies in Art and Design                             | 0               | 
| Post-Compulsory Secondary Education                          | 3               | 
| Compulsory Secondary Education                               | 1               |
| Intermediate Studies in Sport                                | 0               | 
| Higher Studies in Design                                     | 3               | 
| Compulsory Vocational Modules                                | 1               |
| Intermediate Level Vocational Education and Training cycles  | 0               | 
| Higher Level Vocational Education and Training cycles        | 3               | 

|![Figure 11](https://github.com/chemacmunex/livesankey/blob/master/docs/images/SampleJSON4.png?raw=true)| 
|:--:| 
| *Figure 11. data_model.json for the example about students and their studies with a table specified in display_positions_tablename* |

|![Figure 12](https://github.com/chemacmunex/livesankey/blob/master/docs/images/DevDiagram6.png?raw=true)| 
|:--:| 
| *Figure 12. data_model.json for the example about students and their studies with a table specified in display_positions_tablename* |