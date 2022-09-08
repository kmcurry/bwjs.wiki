Welcome to the bwjs wiki!

# Attributes
Everything in Bridgeworks is an Attribute, i.e., a property of an Object. There are 3 types of Attributes.
1. Primitive: represented by exactly one value, i.e., scalar
2. Vector: represented by > 1 value, ex., a vector of 3 primitives, representing position
3. Container: an Attribute that is an Object containing other Attributes. We call such Objects AttributeContainers.

# AttributeContainers
Some Attributes and all Objects in Bridgeworks are AttributeContainers, i.e., Objects with properties. AttributeContainer is the base class for most other Bridgeworks classes. All AttributeContainers have the following interfaces:
1. register/unregisterAttribute: add or remove a new property for an object
2. add/removeTarget: add or remove an Attribute that derives it's value from this Attribute, aka, the "source". Adding a target defaults to copy-by-value but can be influenced by an operator and/or a converter (TBD: define op and converter)
3. synchronize: ensure targets are correctly mapped and values set after asynchronous operations
4. modified callback: a callback function that is fired when the Attribute's value is changed.

# Evaluators
Evaluators are AttributeContainers that contain functions whose outputs are applied to targeted Attributes. An common example of an Evaluator is a KeyframeInterpolator, which animates Attributes between values according to interpolation functions.

# Nodes
Nodes are AttributeContainers that can be arranged into graphs, aka "scene graphs". Nodes have parents and children. The graph structure has many advantages in 3D, some of which are addressed here. Common Nodes types include: Camera, Light, and Model

# Directives
Directives are AttributeContainers that navigate graphs of Nodes to perform specific actions, using a visitor pattern. The affects of actions can be arbitrarily and systematically controlled at the time the Directive "visits" the Node in the Tree. Some common Directive include a RenderDirective, which draws the Node, and IntersectDirective, which determines if the Node is colliding with anything.


