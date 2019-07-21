Customized attributes have two scopes:  
* File scoped attributes are defined by the `// fsm-config: {}`  
* Node/Edge scoped attributes are defined in the FSM declaration as object properties like {name: 'aEvent', color: 'red'}

# File scope:
```
fsm-config : {
    "rankdir": "TB" | "LR" | ...        // direction of graph layout: TB, BT, LR, RL   
    "nodeShape": "rect" | ...,          // general node shape: rect, oval, diamond, etc
    "nodeStyle": "rounded" | ...,       // general node style: sold, dotted, bold, etc
    "arrowHead": "normal" | ...,        // arrow head shape: normal, box, dot, etc
    "arrowTail": "normal" | ...,        // arror tail shape: normal, box, dot, etc
    "dir:"forward" | ...,              // the direction of edges: forward, both, etc
    "arrowStyle": "solid" | ...,        // arrow style of edges: sold, dotted, bold, etc
    "initialShape": "oval" | ...,       // initial node shape 
    "finalShape": "oval" | ...,         // final node shape
    "maxRowLetters": 20,                // max letters of a comment row in node
    "weight": 1,                        // 0-1 weight ++ => edge straighter ++
    "font": "Arial" | ...,               
    "fontSize": 12,
    "color": "whitesmoke" | ...,        
    "fontColor": "whitesmoke" | ...,
    "bgColor": "transparent",           // bgColor of the whole graph canvas
    "nodeDot": "" | {color="red"...},   // the dot style attributes of nodes
    "edgeDot": "" | {color="red"...},   // the dot style attributes of edges
    "graphDot": "" | {rankdir="TB"...}, // the dot style attributes of the graph
}
```
Shapes of nodes:  https://graphviz.gitlab.io/_pages/doc/info/shapes.html  
Styles of nodes:  https://graphviz.gitlab.io/_pages/doc/info/attrs.html#k:style  

Shapes of arrows (head/tail): https://graphviz.gitlab.io/_pages/doc/info/arrows.html  
Styles of arrows: https://graphviz.gitlab.io/_pages/doc/info/attrs.html#k:style  
Directions of arrows: https://graphviz.gitlab.io/_pages/doc/info/attrs.html#k:dirType  

Note that the format of the `// fsm-config:{"key":"value"}` should follow standard JSON (**double quotes**, not single)  

You can use multiple lines to set the fsm-config.


# Node/Edge scope
```
let fsm = {
    events | transitions:[{
        name: "eventName"
        arrowHead?: string
        arrowTail?: string,
        dir?: string,
        style?: string,
        color?: string,
        fontcolor?: string,
        dot?: {color: "red", edgetooltip: "haha", ...}
    }],
    states: [{
        name: "stateName",
        shape?: string,
        style?: string,
        color?: string,
        fontcolor?: string,
        comments?: string | string[]   // each item of array is a row
        dot?: {width: 2, margin: 0.2, ...}
    }]
}
```
The dot property is just a more advanced way to assign standard Graphviz attributes to the node.  
```
[name:'aState', dot: {color: "red"}]  
[name:'aState', color: "red"}]  
```
The above two ways of describing color have the same effect, but dot attributes can provide more features that are not listed here.
All dot features of Graphviz can be found here: https://graphviz.gitlab.io/_pages/doc/info/attrs.html  
