##VisualScript files (.vsl)
VisualScript files define the connected network of nodes that form the graphs of the language. VisualScript files are defined in the ASCII format.

###File Structure
VisualScript files are defined as a newline (\n) separated sequence of keywords. The supported keywords are as follows:
- **name**: An identification name for the graph
- **p**: A node prototype
- **i**: A sequence of node instantiations
- **e**: A graph edge

_All lines beginning in `#` are treated as comments and are ignored._

###Breakdown of a typical file structure
```vsl
#version 1
name TestGraph
p Addition value a b
p StaticValue value
p Print msg
i 0 1 1 2
e 1:0 0:1
e 2:0 0:2
e 0:0 3:0
e 0:-1 3:-1
```
Lets break this down section by section.

`#version 1`: This is a special comment, while not strictly required by the format it is generally a good idea to include the specification format to assist with proper data migration.

`p Addition value a b`: This is the first node prototype definition. This is defining a node of type `Addition` which has three inputs/outputs named `value`, `a`, and `b` respectively. The indices of these parameters is important as it is later used to define which input/output edges are attached to.

`i 0 1 1 2`: This is the node instantiation line. This line defines which nodes should be instantiated. The indices of which node is being instantiated are defined by their ordering in the prototype definitions. In this case we are instantiating one `Addition` node (prototype index 0), two `StaticValue` nodes (prototype index 1), and one `Print` node (prototype index 2). The index of these instances is used to define the edges so don't forget them.

`e 1:0 0:1`: This is a basic edge definition. The syntax of this line is `e output_node:output_index input_node:input_index`, where this edge is connecting the output at `output_index` of `output_node` to the input at `input_index` of `index_node`.

`e 0:-1 3:-1`: This last edge definition is using a special set of input/output indices (`-1`). Defining an edge between two negative indices is used to define an execution path.