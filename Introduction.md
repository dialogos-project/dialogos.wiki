Introduction
============

Overview
--------

<table>
<col width="74%" />
<col width="25%" />
<tbody>
<tr class="odd">
<td align="left"><p>Automaton GraphGraph Dialog ModelNodesEdgesDevices

Dialog OS is a dialog management tool which provides a unique environment for developing, testing, and deploying spoken-dialog applications.

Dialog models are represented as finite state automatons. In this way, a simple dialog is depicted as a graph consisting of nodes (dialog states), as well as directed edges (transitions), binding each node. The automaton begins with a Start node, and depending on user reactions and input, the dialog will follow appropriate transition edges to reach the next node representing the next state in the dialog. Each state is typically associated with a system response or an input request, and the dialog schema is encoded by the order of dialog states.

Dialog OS contains built-in components for speech recognition and synthesis, as well as modules for controlling a LEGO Mindstorm robot. The system also makes use of an interface for communicating with external modules of various sorts. These modules can include other speech recognition engines, displays, databases (such as an SQL database), or other communication devices.</p></td>
<td align="left"></td>
</tr>
</tbody>
</table>

Developing a Dialog Model
-------------------------

Dialogue Model

Dialog OS provides a graphical user interface in which you can create new dialog states simply by adding nodes to the canvas and connecting them via built-in edges.

A dialog model consists of the following components:

1.  A list of internal plugins and external devices which can interact with the system.

2.  A graph representing the control flow of the dialog. This graph may contain any number of subgraphs containing partial dialogs.

3.  A list of variables which add flexibility in transfering information from state to state. Variables can store user input, which can be accessed at a later point.

Each of these components are described in detail in the following sections.

### Workspace

<table>
<col width="63%" />
<col width="36%" />
<tbody>
<tr class="odd">
<td align="left"><p>NodesEdgesGraph

The most important aspect of the model is the representation of a dialog sequence as a cascaded finite-state automaton. It is depicted as a graph containing multiple nodes binded by various edges. There are different types of nodes available, each of which perform specific tasks.

Each node in the graph is rendered as a colored rectangular box. A new node can be created by right-clicking or control-clicking on the canvas and selecting a node type from the drop-down list, or dragging a node to the canvas from the Drag-and-Drop toolbar. Each node also has one or more small arrows extending below it, specifying the exit from that particular state. A description of the exit appears by holding the mouse cursor over the arrow.

A description of each node can be found in ?.</p></td>
<td align="left"></td>
</tr>
</tbody>
</table>

<table>
<col width="68%" />
<col width="31%" />
<tbody>
<tr class="odd">
<td align="left">To bind two nodes, simply click and drag an arrow from one node onto the another. Potential target nodes will light up when an arrow is dragged over it. After releasing the mouse button, a directed edge in the form of a colored line will be created between the two. Each exit arrow can only link to a single node, however a node may have several different exit arrows linking to itself or to various other nodes.</td>
<td align="left"></td>
</tr>
</tbody>
</table>

Nodes and edges can be deleted quickly by clicking on each one individually with the mouse and selecting Edit-\>Delete, or pressing delete from the keyboard.

When Dialog OS starts up or a new document is created, a window opens which automatically includes a Start node. Each graph only has one Start node marking the beginning of the dialog sequence. The size of the workspace can be adjusted by selecting Graph-\>Canvas Size and entering values for the width and height of the canvas.

![Workspace Settings](images/en/CanvasOptions.jpg)

#### Toolbar

![](images/MenuBar.jpg)

A toolbar is provided above the workspace iwhich provides quick access to certain editing options and dialog deployment tools.

The Select, Scroll, and Delete options of the toolbar will automatically switch the workspace into Editing Mode. With the Select option, you can select and modify existing nodes, as well as create new ones. The Scroll option allows you to quickly scroll through the workspace, while the Delete option makes it easy to delete many nodes at once.

The Run, Debug, and Wizard of Oz options, on the other hand, enable you to effortlessly execute and test your dialog model. Detailed instructions of these functions can be found in the respective sections ?, ? und ?.

One final option in the toolbar is Show Gridwhich snaps each node to a grid for better alignment. In addition, you can automatically align nodes to an axis using the Shift button and selecting an alignment scheme, such as horizontally or vertically.

#### Procedures

<table>
<col width="25%" />
<col width="74%" />
<tbody>
<tr class="odd">
<td align="left"></td>
<td align="left">To the left side of the workspace you will find an hierarchical index of all procedures and subgraphs of the current dialog model. The top of the tree is the filename of the dialog model. Clicking on it will bring you to the main dialog graph. Clicking on the procedure and subgraph names will likewise open a new window with each respective graph.</td>
</tr>
</tbody>
</table>

#### Drag-and-Drop

<table>
<col width="81%" />
<col width="18%" />
<tbody>
<tr class="odd">
<td align="left">To the right side of the workspace you will find the Drag-and-Drop toolbar for quickly and easily inserting new nodes onto your canvas. Simply click on one of the available node types, press and hold while dragging your mouse to the canvas. After releasing your mouse button, the new node will be positioned on the canvas at the point to which it was dragged. The types of nodes present in the Drag-and-Drop toolbar correspond to all nodes available by right-clicking on the canvas and selecting a node from the Context Menu.</td>
<td align="left"></td>
</tr>
</tbody>
</table>

### Variables

Variables

Variables and built-in functions add flexibility to graphs or subgraphs by making it possible to save and access information from different data structures. Variables declared within a graph can be accessed by any node within that graph. In this way, data from external input can be stored and accessed, and dynamic output generated at runtime can be sent to the user.

Each variable has a name, which must be distinct within a graph or subgraph, type, and an optional default value. A list of all variables within a graph can be found by selecting it from the menu Graph-\>Variables. From here, variables may be added, deleted, or edited.

![Variable List](images/Variables.png)

Dialog OS comes with a set of [built-in functions](#chBuiltInFuncs) for building more complex expressions in your dialog model. In addition, you can define your own functions by selecting Graph-\>Functions from the menu. For a more detailed description on building custom functions, see section ?.

For a description of all data types, expressions, and functions, please see section ?.

### Grammars

Grammars

Grammars are used whenever a Speech Recognition node is used in the dialog model (cf.?). The node must select a grammar for recognition and all possible utterances must be predefined in the grammar. The set of formal rules used to describe possible utterances is also a grammar. All grammars can be viewed and edited from within the grammar manager by selecting Graph-\>Grammar.

The grammar format used to define a format is *Augmented BNF* (ABNF). ABNF is a plain text format similar to the traditional BNF and JGSF. An ABNF grammar is comprised of a head, where meta data is saved, and a body containing rules to which user input is compared. An example grammar is given below:

    #ABNF 1.0 ISO-8859-1
    language English;
    root <answer>;
    public $answer = $yes | $no;
    $yes = ( yes | yep ) [ please | thanks ] | right | correct;
    $no = ( no | nope | wrong );

Each grammar must have exactly one base rule (*root*, here: `answer`) defined, establishing which statements the user can make. Each rule can recursively call other rules. Alternative expressions can be separated into partial statements using the pipe symbol '|' and surrounding the beginning and end with parentheses. Optional alternative statements are designated using the square brackets, '[' and ']' around partial phrases. If you wish, you can also declare the language of the grammar (here: `language` `English`). However, if you do not specify the language, you will have to do so in each Speech Recognition node.

Settings
--------

### Dialogue

Several different choices for settings are listed in the Dialog menu item. Alongside the features Devices (cf. ?) and Native Code, there are options for Lego Mindstorms NXT, Speech Recognition and Speech Synthesis modules.

For Speech Recognition and Speech Synthesis, there are options for choosing the language and a corresponding voice for your dialog model.

<table>
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left"></td>
<td align="left"></td>
</tr>
</tbody>
</table>

### Nodes

<table>
<col width="63%" />
<col width="36%" />
<tbody>
<tr class="odd">
<td align="left"><p>Nodes Settings

The Nodes menu offers different functions for controlling the appearance of one or more nodes. For example, you can change the color of nodes by selecting Nodes-&gt;Color and choosing from a preset list or from a color scale. You can also align nodes by click-dragging and selecting a set of nodes, choosing Nodes-&gt;Align from the menu, and picking an alignment scheme, such as along a vertical or horizontal line.

Additionally, you can group several nodes together by selecting Nodes-&gt;Group.This has the effect of applying a change to one node over all nodes in the group, simplifying the editing process. To ungroup nodes, simply select Nodes-&gt;Ungroup. You can also convert several nodes into a subgraph by selecting Nodes-&gt;Collate.

You can search for one or more nodes using the Nodes-&gt;Find option and entering the node name, node type, or variables used by the node as search criteria.

Lastly, you can set breakpoints for use with the debugger (cf. ?) to pause at a specific node during runtime. Simply click on a node and select Nodes-&gt;Set Breakpoint from the menu to add a new breakpoint on a node, or Nodes-&gt;Clear Breakpoint to remove it.</p></td>
<td align="left"></td>
</tr>
</tbody>
</table>
