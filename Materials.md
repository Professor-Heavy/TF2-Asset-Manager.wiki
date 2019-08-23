Materials, in 3D game development, are "instructions" on how models should look. In the Source Engine's case, materials are represented through VMF files.

This application is capable of mass manipulating VMF files, to insert a manner of parameters into material files.
Some examples include:
* `$basetexture` = Decides what texture it will use.
* `$color/$color2` = A vector3 color that tints the material that it is applied to. Typically used to tint slightly, and also for hats. The 2 variant is used for VertexLitGeneric shaders only.
* `$phong` = A boolean that allows models to reflect light.
  * `$phongboost` = An integer value that affects the light reflected from the model, giving a brighter reflection if higher. Usually used for metal or glass surfaces.
  * `$phongfresnelranges` = A vector3 matrix. The first value affects how much phong will be applied to faces facing towards the player, the third value affects how much phong will be applied to faces that aim away from the player, whilst the second value is a middle-ground. This is usually used to create a rim-light effect.
* `$envmap` = A string that determines the environment map texture. These textures decide how models will reflect the world around them. envmaps, when not being used for worlds, are sometimes used for effects such as Ubercharge or Australium weapons.