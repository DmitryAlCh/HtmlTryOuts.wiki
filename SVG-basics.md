###Some ideas on SVG.
**There are couple of ways to add SVG in HTML**<br>
1 directly inserting SVG inside Html markup:

    <svg id="mySvg" height="300" width="300" xmlns="http://www.w3.org/2000/svg">
     <path id="myPath" d="M150 50 L250 250 L50 250 Z" stroke-width="2" stroke="black"></path>
    </svg>    
    
2 indirectly inserting, as an object:

    <body>
    <object id="mySvg" data="myImage.svg" type="image/svg+xml"></object>
    </body>

Booth ways will allow to interact with SVG's elements   
we can also use `<img>` tag, but it won't be interactive   

**Use `document.getElementById("myPath")` to get it**

    var svg=document.GetElementById("myPath");

easiest manipulations are `style` manipulations, these are common for all DOM elements:

    svg.style.stroke="orange";
    svg.style.fill="blue";

more complicated way using `setAttribute` method:

    svg.setAttribute("stroke","green");
    svg.setAttribute("fill","gold");
?These work in strange way, it changes in object attributes, but does not redraw the object 
As for editing the path element `d` itself, `setAtrribute` works fine:

    svg.setAttribute("d","M10 10 L10 280 L140 280 Z);


      

