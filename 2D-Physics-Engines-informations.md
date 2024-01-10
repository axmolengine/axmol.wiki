## 2D Physics Engines informations:

- **Chipmunk2D** engine (Cpp Test: Chipmunk2D - Basic) 
  - Use class PhysicsSpriteChipmunk2D 
  
- **Box2D** engine (Cpp Test: Box2D - Basic)
  - Use class PhysicsSpriteBox2D 
  
- **Box2D-optimized** (This project is currently in alpha)
  - axmol add Box2D-optimized for your own tests 
  - Use cmake option: OPT_BOX2D_OPTIMIZED=ON to enable it on "axmol\thirdparty\CMakeLists.txt")

  
- **Axmol 2D physics integration API** (Cpp Test: Node: Physics)
  - It using Chipmunk2D as internal 2D physics engine
  - Tricks 'n' Tips 
    - Problems with `setContentSize()` see also Issue #1573
      
      NOTE: The content size of a sprite cannot be changed after the physics object is set on a node.  This means you should not call  `setContentSize()` with a different size (directly or indirectly) *after* you have set the physics body on the node.  You can scale the node `setScale`, rotate it, or anything else, just do not change the content size once a physics body is attached.  For animating sprites, this also means sprite frames in an animation must all be the same size.


- **Outdated/Abandom/Cocos2d-x**:
  - class PhysicsSprite: Be only part of the axmol for backwards compatibility with Cocos2d-x.
Use AX_ENABLE_BOX2D_INTEGRATION 1 (using Box2D) or AX_ENABLE_CHIPMUNK_INTEGRATION 1 (using Chipmunk2D)

## Chipmunk2D-/Box2D - Testbeds:
The goals where: 
- Using the original source files of the testbeds as possible. 
- Let the original source files be the original sources as much as possible.
- Give "a small view" to the Testbed examples.
- Please remind: Not all 'Box2D - TestBed' demos working full at the moment (because of different keyboard implementation, mouse buttons has some lags also).
