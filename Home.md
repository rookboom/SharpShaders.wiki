**SharpShaders** is a library that allows you to write GPU shader code in F#.

<img width="160" height="120" src="https://github.com/rookboom/SharpShaders/raw/master/wiki/ColoredCube.jpg" alt="ColoredCube">
<img width="160" height="120" src="https://github.com/rookboom/SharpShaders/raw/master/wiki/Golfball.jpg" alt="Golfball">
<img width="160" height="120" src="https://github.com/rookboom/SharpShaders/raw/master/wiki/Marbled.jpg" alt="Marbled">
<img width="160" height="120" src="https://github.com/rookboom/SharpShaders/raw/master/wiki/lumpy.jpg" alt="Lumpy">
<img width="160" height="120" src="https://github.com/rookboom/SharpShaders/raw/master/wiki/crinkled.jpg" alt="Crinkled">

[Why write shaders in F#?](wiki/Why-write-shaders-in-F%23%3F) 

[Shader translation using code quotations](wiki/Code-quotations) 
####Examples

- [Basic Gouraud Shader](wiki/The-basics)
- [Blinn Phong Shader](wiki/Blinn-Phong)
- [Bump Shader using Perlin noise](wiki/Perlin-Noise)

####Future Work

- Runtime code compilation
  - It should be possible to edit an F# shader and immediately see the result at runtime (if the changed shader compiles of course)
- Dynamic Shader Linking
  - The *Dynamic* attribute on shader functions should indicate that this function can be swapped at runtime
```fsharp
[<Dynamic>]
let marble = ...
[<Dynamic>]
let lumpy = ...
[<Dynamic>]
let crinkled = ...

let mutable surface = marble

[<PixelShader>]
member m.crinkled(input:PSInput) =
    surface input
```
  At runtime the surface shader can be swapped:
  ``` fsharp
  ps.surface <- ps.crinkled
  ```