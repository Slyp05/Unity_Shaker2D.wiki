# Description

Shaker 2D is a simple component to be used in Unity to add 2D translational or rotational shake to an object.

It is based on informations from this video: https://www.youtube.com/watch?v=tu-Qe66AvtY

# Content

* Shaker2D.cs which define the class
* Shaker2DEditor.cs which define a custom editor for the component

# How To Use

Shake can be translational on X, Y or rotational.  
It is applied to the object local position and rotation using a perlin noise generator.  
It is based on a trauma system, the more trauma you add, the more shake will be produced (exponentially).  

Simply add the component to a GameObject, configure the inspector, and then call the method **AddTrauma** from another component.

# Author / License

This is entirely created by Lucas Sarkadi.

It's under a Creative Commons Zero v1.0 Universal licence, meaning it's free to use in any project with no need to ask permission or credits the author.


