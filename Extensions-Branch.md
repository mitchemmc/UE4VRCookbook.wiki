# Extensions
## What is the Extensions Branch?
I regularly get asked questions in a format similar to "I have followed X in the book, now how do I accomplish Y". Instead of explaining which can be difficult for me to do over email or forums I like to implement a solution and then share how I went about getting to that solution and what it looked like.

With the in mind the extensions branch contains the implementation of extensions to parts of the book that I have made in response to community questions. 

## Access
To access the extensions branch head to the **Code** tab in the GitHub and switch the branch to **Extensions**.

You can then download or clone the branch.

## Current Extensions

### NavMesh Teleport Volume
**Description**: The teleport volume in the book is a simple box on which the player can teleport on.
This extension simply adds the ability for the navigation mesh to project onto the navigation mesh.
This means that the simple box can interact more easily with complex geometry such as landscapes.

**Location**: CH5_Teleportation
 