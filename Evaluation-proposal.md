# Evaluation proposal
I would like to create a 3D convex collision detection system inside my own custom engine built with OpenGL. For this project, I will be using the Separating Axis Theorem (SAT) for the collision detection between convex 3D meshes.
To improve the performance, I will also implement a grid-based spatial structure to efficiently determine which object pairs are likely to collide.
When two objects collide, they will be visually indicated by changing colour (e.g., turning red), similar to trigger colliders in Unity. No physics or collision resolution will be implemented.
To test my feature, I will make a few tests where I collide two convex primitives, two convex shapes. During the tests, objects will become red when they collide and will remain white if there is no collision.
I will also test the performance of my system by comparing it with and without the grid spatial structure. I will measure the tests with the number of SAT tests per frame and how slow my engine becomes when I add 10,50,100 objects inside the scene in frames per second.
My baseline for this project will be the collision detection without any spatial partitioning.<br>

**Sources:**<br>
SAT theory and implementation details:
  
dyn4j SAT article — https://dyn4j.org/2010/01/sat/

Convex collision detection concepts and examples: 
 
LearnOpenGL collision detection chapters
https://learnopengl.com/In-Practice/2D-Game/Collisions/Collision-detection

General collision detection techniques: 
 
Awesome Collision Detection list — https://github.com/jslee02/awesome-collision-detection