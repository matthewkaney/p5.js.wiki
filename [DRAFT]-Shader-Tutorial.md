## What are shaders?



## Hello World

In WebGL mode, shaders allow us to customize the way that the shapes that we draw appear on the screen. This means that, in order to use a shader, we have to draw some sort of shape first. To keep it simple, we'll draw a rectangle that covers the entire canvas in p5.js pink, like so:

    // Main Sketch File
    function setup() {
      createCanvas(500, 500, WEBGL);
    }
    
    function loop() {
      fill(237, 34, 93);
      // Remember, in WebGL mode, the origin point (0, 0) is at the center of the canvas
      rect(-width/2, -height/2, width, height);
    }

Behind the scenes, when we call the `fill()` function, p5 is actually using one of its built-in shaders to draw the rectangle with a solid color. We can easily write a shader program to do this ourselves. To do this, we'll need to write our fragment shader in a separate file (let's call it **myShader.frag**) and then load it into our sketch. The `loadShader` function loads the actual shader file(s) and then the `shader` function specifies that we want to use a specific shader object (in this case, saved in the variable `myShader`) to do our rendering.

    // Main Sketch File
    var myShader;
    
    function setup(){
      createCanvas(500, 500, WEBGL);
      myShader = loadShader('myShader.frag');
    }
    
    function draw(){
      shader(myShader);
      rect(-width/2, -height/2, width, height);
    }

Right now, our shader program is very simple. It consists of the following function:

    // myShader.frag
    void main() {
      gl_FragColor = vec4(0.929, 0.133, 0.365, 1.0);
    }

This main function will be called once for each pixel of our shape. Each time it is called, the shader expects it to set the value of a special variable called `gl_FragColor`. This variable expects a 4-dimensional vector, here used to store the RGB and Alpha values for the color of the pixel that's to be drawn. The `vec4` function can be used to construct such a vector, and since we're only drawing a fixed color, we can pass in specific color values. In shaders, colors are represented as a number from 0 to 1, so here we must divide our color values from before by 255.

*A word of caution:* Unlike Javascript, which allows you to store many different types of variables as a generic "var", GLSL is very picky about what kinds of data are stored in your variables. So, if you create a 3d vector, you have to specify that it's a "vec3", and if you then try to assign it to a 4d vector everything breaks. This also means that GLSL treats integers and floating-point number (that is, numbers with decimal places) totally differently. Often you'll want to work with floats, which means that you have to explicitly include the decimal place (so, "1.0" in our example above, rather than simply "1").



## [SETTING UNIFORMS]