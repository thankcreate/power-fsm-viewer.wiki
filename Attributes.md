Attributes have two scopes:  
File scoped attributes defined by the `// fsm-config: {}`
Node/Edge scoped attributes defined in the FSM declaration as an object propery like {name: 'aEvent', color: 'red'}


```
fsm-config : {
    rankdir: "TB" | "LR" | ...        // direction of graph layout   
    nodeShape: "rect" | ...,          // general node shape. https://graphviz.gitlab.io/_pages/doc/info/shapes.html
    nodeStyle: "rounded" | ...,       // https://graphviz.gitlab.io/_pages/doc/info/attrs.html#k:style
    arrowHead: "normal" | ...,        // https://graphviz.gitlab.io/_pages/doc/info/arrows.html
    arrowTail: "normal" | ...,        // https://graphviz.gitlab.io/_pages/doc/info/arrows.html
    dir:"forward" | ...,              // https://graphviz.gitlab.io/_pages/doc/info/attrs.html#k:dirType
    arrowStyle: "solid" | ...,        // https://graphviz.gitlab.io/_pages/doc/info/attrs.html#k:style
    initialShape: "oval" | ...,       // initial node shape. https://graphviz.gitlab.io/_pages/doc/info/shapes.html
    finalShape: "oval" | ...,         // final node shape. https://graphviz.gitlab.io/_pages/doc/info/shapes.html
    maxRowLetters: 20,                // comments max row letters
    weight: 1,                        // 0-1  the heavier the weight, the shorter, straighter and more vertical the edge is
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