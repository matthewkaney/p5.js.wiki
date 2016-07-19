## What are shaders?



## Hello World

In WebGL mode, shaders allow us to customize the way that the shapes that we draw appear on the screen. This means that, in order to use a shader, we have to draw some sort of shape first. To keep it simple, we'll draw a rectangle that covers the entire canvas, like so:

    // Main Sketch File
    function setup() {
      createCanvas(500, 500, WEBGL);
    }
    
    function loop() {
      fill(237, 34, 93);
      // Remember, in WebGL mode, the origin point (0, 0) is at the center of the canvas
      rect(-width/2, -height/2, width, height);
    }

Because we're in WebGL mode, p5.js is already using a built-in shader to tell the GPU to color our rectangle pink. We can easily build our own custom shader to do this. First, create a new file to contain the code for this shader program. Call it **myShader.frag**. This file will contain a single function that should look like this:

    // myShader.frag
    void main() {
      gl_FragColor = vec4(0.929, 0.133, 0.365, 1.0);
    }

To use this program in your sketch, load it with the `loadShader` function, assign your loaded shader to a variable, and then specify that you want to use the loaded shader with the `shader` function, like so:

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

## [SETTING UNIFORMS]