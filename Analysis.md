# Topic "Collision detection"

## Research

Collision detection is a process which determines whether a moving object with a collider has come into contact with any other colliders. (Unity Technologies, n.d.) Collision detection is used to provide information to allow interaction between objects and realism in simulations and games. It can be the collisions of an object with the environment or the collisions among multiple sets of objects. (Fabrizio, 2025).

In order to check collisions between objects, I am using the Separating Axis Theorem (SAT). This algorithm is used for detecting intersections between convex shapes. The main idea behind SAT is that two convex objects do not intersect if there is at least one axis onto which their projections do not overlap(Bittle, 2010). SAT is useful for this task because it provides accurate data for the collision between 2 convex meshes. However, it is very expensive computing-wise, because the number of axes that must be tested grows with the number of faces and edges of the shapes involved. For 3D convex objects, SAT requires testing all face normals from both objects, as well as all unique cross‑products between edges of the two shapes (Bittle, 2010). The complexity of this algorithm is O(n*m) per object pair, where n is the number of faces on the first object and m is the number of faces on the second object. 

SAT cannot run alone because the more objects we have to check, the heavier the program becomes. That is why I implemented a spatial hash grid space inside my engine. The grid decreases the number of tests between the objects by dividing the space into cells and maps each cell to a hash table index. Then SAT is checked only between the objects in the same or neighbouring cells. In the paper Optimized Spatial Hashing for Collision Detection of Deformable Objects(Teschner et al., 2003) is shown how spatial hashing can reduce collision detection from O(n*m) to O(n) by ensuring each object only checks against a small local neighbourhood. A cell size that is too large increases the number of objects stored in each cell, while a cell size that is too small increases the number of cells that must be visited.

For this assignment, I am implementing a collision detection system in my custom engine built with OpenGL(LearnOpenGL - Introduction, n.d.), and I will optimise it by including a spatial hash grid so I can decrease the number of SAT tests between the objects(Teschner et al., 2003).

**References:** <br>
* Unity Technologies. (n.d.). Glossary. Unity User Manual (Version 6000.3). Retrieved May 10, 2026, from <br>
https://docs.unity3d.com/6000.3/Documentation/Manual/Glossary.html#collisiondetection

* Fabrizio, J. (2025). EASY REAL-TIME COLLISION DETECTION. Arxiv.org. Retrieved May 10, 2026, from <br>
https://arxiv.org/html/2406.00026v1

* LearnOpenGL - Introduction. (n.d.). Learnopengl.com. Retrieved May 10, 2026, from <br>
https://learnopengl.com/Introduction

* Teschner, M., Heidelberger, B., Müller, M., Pomeranets, D., & Gross, M. (2003). Optimized spatial hashing for collision detection of deformable objects. In Proceedings of Vision, Modeling, and Visualization (VMV 2003) (pp. 563–572). ETH Zurich Computer Graphics Laboratory. Retrieved May 10, 2026, from <br>
https://cgl.ethz.ch/Downloads/Publications/Papers/2003/Tes03/Tes03.pdf

* Bittle, W. (2010). SAT (Separating Axis Theorem). Dyn4j. <br>
https://dyn4j.org/2010/01/sat/#sat-intro

‌