Welcome to the WebVR-Aframe-AScene wiki!

<!DOCTYPE html>
<html><body style="background-image:url('background-1.png'); background-repeat:no-repeat;">

This website runs on A-frame technology and requires a Firefox web browser.
    
<!-- Include the A-FRAME three.js Framework -->    
<script src="https://aframe.io/releases/0.5.0/aframe.min.js"></script>
    
<!-- Static Display of animated gif files in background -->    
<img src="animation-1.gif" style="position:absolute; left:0px; top:0px; width:550px; height:300px;"/>

    
<!-- Looped Audio Recording -->    
<audio autoplay loop> <source src="recording-1.m4a" /> </audio>
  
  
<!-- Begin Building your A-FRAME Scene -->    
<a-scene>

<a-curvedimage src="image-1.png" radius="95" theta-length="180" height="164" rotation="0 90 -2" scale="1 1 1" onclick="alert('You clicked the scene!')"
ontouchstart="alert('You tapped the scene!')">
</a-curvedimage>
    
<a-curvedimage src="image-2.png" radius="95" theta-length="180" height="164" rotation="0 -90 -2" scale="1 1 1" onclick="var opinion = prompt('Do you like Web VR? [yes/no]','opinion'); if (opinion=='yes') {alert('Me Too! I love A-frame!');} else {alert('You just wait. A-frame will be a Web standard soon!');}"
ontouchstart="alert('You tapped the scene!')">
</a-curvedimage>
    
<a-sky src="background-2.png"> </a-sky>
   
   
<!-- Base Plane can be Clicked to Launch a JS Program -->
<a-image position="0 -300 0" rotation="-90 0 0" width="400" height="500" color="#ffa" src="image.png" onclick="MyProgram()" ontouchstart="MyProgram()">
</a-image>
    

<!-- Camera sets a cursor for viewers to navigate and click elements -->    
<a-camera position="-5 -5 0" rotation="5 0 0">
<a-cursor color="#a8ced5"></a-cursor>    
</a-camera>


<!-- Stop adding elements to the A-FRAME scene -->    
</a-scene>
  
  
<script>
function MyProgram(){ 
    /* JS Event Handlers, Functions and Behaviors */
   alert('This is your own little world');
}
</script>

<!-- End your Web VR App -->    
    
</body> </html>