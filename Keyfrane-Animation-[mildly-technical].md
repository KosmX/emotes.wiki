# How does the keyframe animation work, its drawbacks, and its integration in Minecraft?
 *This is not a tutorial, but to master it, you must know how it works*  


## The player model
The player model has 8 parts:
* Head
* Body
* right/left arm
* legs
* held items  

*In the future new parts may be added*  
Each part is independent of the others and __has 6 (or 8) degrees of freedom__:
* 3 position
* 3 rotation
* 2 bends and bend axis

__Each property has its keyframe timeline__

## Timeline
Each timeline is independent, in the guide we'll work with only one.  
---

![image](https://user-images.githubusercontent.com/15692868/173551869-fc51792c-c450-4276-bf12-b70a87a16326.png)  
You can understand it as a mathematical function that takes the time parameter and returns the property value at that time  

The curve is interesting for us, we want to shape that as we want.  

Creating arbitrary mathematical functions for one specific curve is extremely difficult and not practical.  
Instead, we use *keyframes* as a guide for the curve, and the animation program will connect these *somehow*.  


### Keyframe connection
The most trivial connection is linear:  
![image](https://user-images.githubusercontent.com/15692868/173553346-5e80c334-a2e3-455d-b5a6-457a390e3eb9.png)

Just connect the dots with straight lines!  
But this will make our animation very robot-like, and we may want something else.  
In real life, to make something start moving suddenly we need infinite force for only an instant. (Dirac-delta)  

### Easing
To make things life-like, we use specific easing functions:
[Easings.net](https://easings.net/#)  
Or Bezier curves (not yet supported in Emotecraft)  
![image](https://user-images.githubusercontent.com/15692868/173554924-4b5cee66-f6b9-4679-bd85-27070f2df7dd.png)


