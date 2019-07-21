Customized attributes have two scopes:  
File scoped attributes defined by the `// fsm-config: {}`
Node/Edge scoped attributes defined in the FSM declaration as an object propery like {name: 'aEvent', color: 'red'}

# File scope:
```
fsm-config : {
    rankdir: "TB" | "LR" | ...        // direction of graph layout   
    nodeShape: "rect" | ...,          // general node shape. rect, oval, diamond, etc
    nodeStyle: "rounded" | ...,       // general node style
    arrowHead: "normal" | ...,        // arrow head shape
    arrowTail: "normal" | ...,        // arror tail shape
    dir:"forward" | ...,              // the direction of events edge arrow
    arrowStyle: "solid" | ...,        // arrow style of events 
    initialShape: "oval" | ...,       // initial node shape
    finalShape: "oval" | ...,         // final node shape
    maxRowLetters: 20,                // comments max row letters
    weight: 1,                        // 0-1 weight ++ => edge shorter ++, straighter ++, vertical ++
    font: "Arial" | ...,               
    fontSize: 12,
    color: "whitesmoke" | ...,        
    fontColor: "whitesmoke" | ...,
    bgColor: "transparent",
    nodeDot: "" | {color="red"...},    // the dot style attribute of nodes, support all attributes of Graphviz
    edgeDot: "" | {color="red"...},    // the dot style attribute of edges, support all attributes of Graphviz
    graphDot: "" | {rankdir="TB"...},  // the dot style attribute of the graph, support all attributes of Graphviz
}
```
Shape of node:  https://graphviz.gitlab.io/_pages/doc/info/shapes.html
Style of node:  https://graphviz.gitlab.io/_pages/doc/info/attrs.html#k:style

Shape of arrow(head/tail): https://graphviz.gitlab.io/_pages/doc/info/arrows.html
Style of arrow: https://graphviz.gitlab.io/_pages/doc/info/attrs.html#k:style
Direction of arrow: https://graphviz.gitlab.io/_pages/doc/info/attrs.html#k:dirType



# Node/Edge scope
