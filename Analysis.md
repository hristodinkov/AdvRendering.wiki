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

## Implementation

### Separating Axis Theorem (SAT)
When the grid identifies the potential pairs, I run SAT test to determine whether two convex meshes collide. As I mentioned earlier SAT works by projecting both objects onto a set of axes. If any axis shows a gap between projections, the objects do not collide. 

#### 1. Collecting face normals
Each triangle adds one axis
```C++
const auto& normalsA = A.getFaceNormals();
    for (const glm::vec3& normal : normalsA) {
        if (glm::length(normal) > 0.0001f) {
            axes.push_back(glm::normalize(normal));
        }
    }
```
#### 2.Collecting edge cross-product axes
For 3D SAT, edge–edge cross products are required:
```C++
for (const auto& eA : edgesA)
    {
        glm::vec3 a0 = A.worldVertices[eA.first];
        glm::vec3 a1 = A.worldVertices[eA.second];
        glm::vec3 edgeA = a1 - a0;

        for (const auto& eB : edgesB)
        {
            glm::vec3 b0 = B.worldVertices[eB.first];
            glm::vec3 b1 = B.worldVertices[eB.second];
            glm::vec3 edgeB = b1 - b0;

            glm::vec3 axis = glm::cross(edgeA, edgeB);

            if (glm::length(axis) > 0.0001f)
            {
                axes.push_back(glm::normalize(axis));
            }
        }
    }
```
#### 3. Projecting onto each axis
```C++
void ConvexCollider::project(const glm::vec3& axis, float& outMin, float& outMax) const
{
    float first = glm::dot(worldVertices[0], axis);
    outMax = outMin = first;
    
    for (const auto& worldVertex : worldVertices) {
        float p = glm::dot(worldVertex, axis);
        outMin = std::min(outMin, p);
        outMax = std::max(outMax, p);
    }
}
```
#### 4. Checking for separation
If any axis separates the objects, they are not colliding:
```C++
if (maxA < minB || maxB < minA)
    return false;
```
If all axes overlap, there is a collision.

To visually mark if two objects are colliding, I am turning them red. If they are not colliding, they remain green.
```C++
if (SATCollision(A, B)) {
    object.color = glm::vec3(1, 0, 0);
} else {
    object.color = glm::vec3(0, 1, 0); 
}

```
![NoGridCollision](https://github.com/hristodinkov/AdvRendering/blob/main/Graphs%20and%20Images/cubes_noGrid.gif)
<img src="Graphs and Images/cubes_noGrid.gif" width="500" height="500">

### Spatial Hash Grid
To avoid the O(n*m) cost of checking every object against every other object, I implemented a uniform spatial hash grid. Each object is inserted into one or more grid cells based on its world‑space position.
#### Transforming from world to cell coordinates
```C++
SpatialHashGrid::CellCoord SpatialHashGrid::toCell(const glm::vec3 &pos) const {
    return {
        (int) std::floor(pos.x/cellSize),
        (int) std::floor(pos.y/cellSize),
        (int) std::floor(pos.z/cellSize)
    };
}
```
#### Hashing 3D cell coordinates
I use the same prime-based hashing as in Optimized Spatial Hashing for Collision Detection of Deformable Objects.(Teschner et al., 2003)
``` C++
struct CellCoordHash {
        size_t operator()(const CellCoord& c) const {
            return (size_t)(
                c.i * 73856093 ^
                c.j * 19349663 ^
                c.k * 83492791
            );
        }
    };
```
#### Inserting objects into the grid
Each object computes which grid cells its vertices occupy.
Objects in the same or neighbouring cells are considered potential collision pairs.
```C++
for (auto& [coord, objects] : table) {
        for (auto& off : neighborOffsets) {
            CellCoord neighbor = {coord.i+off.i, coord.j+off.j, coord.k+off.k};

            if (!table.contains(neighbor)) {
                continue;
            }

            auto& others = table[neighbor];

            for (auto* A : objects) {
                for (auto* B : others) {
                    if (A<B) {
                        pairs.emplace_back(A,B);
                    }
                }
            }
        }
    }
```
**References:** <br>‌
* Teschner, M., Heidelberger, B., Müller, M., Pomeranets, D., & Gross, M. (2003). Optimized spatial hashing for collision detection of deformable objects. In Proceedings of Vision, Modeling, and Visualization (VMV 2003) (pp. 563–572). ETH Zurich Computer Graphics Laboratory. Retrieved May 10, 2026, from <br>
https://cgl.ethz.ch/Downloads/Publications/Papers/2003/Tes03/Tes03.pdf