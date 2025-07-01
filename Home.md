Welcome to the wiki page of the `Godot-QuarkPhysics` extension. Here, you will find information on how to use the physics engine, its core principles, and API documentation.

QuarkPhysics is a 2D physics engine designed for games. Its goal is to provide a practical approach to simulating rigid bodies, soft bodies, and various physics models together. It currently supports rigid body dynamics and many soft body dynamics you may need, with fluid dynamics coming soon.

## FAQ
<details>
<summary> Why should I prefer QuarkPhysics over Godot’s built-in physics engine or any other 2D rigid body physics engine? </summary>
<em> While QuarkPhysics offers reasonable support for using <b>rigid body dynamics</b> in your 2D games, it particularly provides advanced features and optimizations for <b>soft body dynamics</b>. In the near future, it will also add <b>fluid dynamics</b>, completing its mission to become a multi-dynamic 2D physics engine. Therefore, if you need basic rigid body behaviors for your 2D game requirements but also want to use diverse dynamics that will make your games stand out, QuarkPhysics will be an excellent choice. </em>
</details>
<details>
<summary> How much can I trust the future and development of the QuarkPhysics project? </summary>
<em> The QuarkPhysics project has a mission and roadmap it adheres to. Let's consider a worst-case scenario: what if this roadmap is successfully completed, and no one is left to develop the project further? The main QuarkPhysics repository will always remain usable. In that situation, speaking specifically for this plugin, only minor contributions would be needed to fix any breaking changes that might occur in future Godot versions. Any user familiar with the Godot plugin system could even fix these minor issues. So, contrary to what most people might think, this project isn't one that's forced into an endless development cycle. However, once the roadmap is complete, there could certainly be fantastic new version ideas that would significantly boost its current performance and stability, with new branches created for these ideas. If these great branches are completed, they'll be released as new major versions. If not, the current version of QuarkPhysics you're already using will still be here for you. </em>
</details>
<details>
<summary> Can I convert a project made with Godot's built-in physics engine to QuarkPhysics with just a setting change? </summary>
<em>No, it's not possible to convert a project to QuarkPhysics with just a setting change. Since QuarkPhysics isn't a traditional rigid body physics engine, it couldn't be made compatible with Godot's PhysicsServer system or achieve sufficient integration. Therefore, you'll need to adapt your project from scratch by using QuarkPhysics Nodes, objects, and API. But don't worry, working with QuarkPhysics's Godot integration is quite simple, enjoyable, and intuitive.</em>
</details>
<details>
<summary> Godot has Jolt as an alternative physics engine. Is that an alternative to QuarkPhysics? </summary>
<em>No. Jolt is a good 3D physics engine and serves as an alternative to Godot’s built-in 3D physics. QuarkPhysics, on the other hand, is a 2D physics engine with a different focus and architecture.</em>
</details>


## Fundamentals
Here, you will find the core working principles of the physics engine, along with tutorials for the most common use cases.

1. [Getting Started: Creating a Physics World](https://github.com/erayzesen/godot-quarkphysics/wiki/Getting-Started:-Creating-a-Physics-World.) 
2. [Creating a New QBodyNode and a New QMeshNode](https://github.com/erayzesen/godot-quarkphysics/wiki/Creating-a-New-QBodyNode-and-a-New-QMeshNode)
3. [What's QMeshNode and How it Works?](https://github.com/erayzesen/godot-quarkphysics/wiki/What's-QMeshNode-and-How-it-Works%3F)
4. [QBodyNode and Base Features](https://github.com/erayzesen/godot-quarkphysics/wiki/QBodyNode-and-Base-Features)
5. [Creating and Using QRigidBodyNode](https://github.com/erayzesen/godot-quarkphysics/wiki/Creating-and-Using-QRigidBodyNode#)
6. [Creating and Using QSoftBodyNode](https://github.com/erayzesen/godot-quarkphysics/wiki/Creating-and-Using-QSoftBodyNode)
7. [Creating and Using QAreaBodyNode](https://github.com/erayzesen/godot-quarkphysics/wiki/Creating-and-Using-QAreaBodyNode)
8. [Creating and Using QPlatformerBodyNode](https://github.com/erayzesen/godot-quarkphysics/wiki/Creating-and-Using-QPlatformerBodyNode)
9. [Creating and Using QParticleObject](https://github.com/erayzesen/godot-quarkphysics/wiki/Creating-and-Using-QParticleObject)
10. [Creating and Using QRaycastObject](https://github.com/erayzesen/godot-quarkphysics/wiki/Creating-and-Using-QRaycastObject)
11. [Creating and Using QJointObject](https://github.com/erayzesen/godot-quarkphysics/wiki/Creating-and-Using-QJointObject)
12. [Creating and Using QSpringObject](https://github.com/erayzesen/godot-quarkphysics/wiki/Creating-and-Using-QSpringObject) 
13. [Creating and Using QAngleConstraintObject](https://github.com/erayzesen/godot-quarkphysics/wiki/Creating-and-Using-QAngleConstraintObject)
14. [Create Your Custom QMeshNode with Code](https://github.com/erayzesen/godot-quarkphysics/wiki/Create-Your-Custom-QMeshNode-with-Code)
 





