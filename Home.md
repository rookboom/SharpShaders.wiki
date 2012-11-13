**SharpShaders** is a library that allows you to write GPU shader code in F#.

<img width="160" height="120" src="https://github.com/rookboom/SharpShaders/raw/master/wiki/ColoredCube.jpg" alt="ColoredCube">
<img width="160" height="120" src="https://github.com/rookboom/SharpShaders/raw/master/wiki/Golfball.jpg" alt="Golfball">
<img width="160" height="120" src="https://github.com/rookboom/SharpShaders/raw/master/wiki/Marbled.jpg" alt="Marbled">
<img width="160" height="120" src="https://github.com/rookboom/SharpShaders/raw/master/wiki/lumpy.jpg" alt="Lumpy">
<img width="160" height="120" src="https://github.com/rookboom/SharpShaders/raw/master/wiki/crinkled.jpg" alt="Crinkled">

####[Why write shaders in F#?](wiki/Why-write-shaders-in-F%23%3F) 
- [Targeting multiple platforms](wiki/Why-write-shaders-in-F%23%3F)
- [Code Sharing](wiki/Why-write-shaders-in-F%23%3F)
- [Unit Testing](wiki/Why-write-shaders-in-F%23%3F)
- [Syntactic sugar](wiki/Why-write-shaders-in-F%23%3F)
- Because it's [FUN](http://en.wikipedia.org/wiki/Fun)!

####[The Secret Sauce: Code Quotations](wiki/Code-quotations) 
####Examples

- [Basic Gouraud Shader](wiki/The-basics)
- [Blinn Phong Shader](wiki/Blinn-Phong)
- [Higher order functions](wiki/Perlin-Noise)

####Future Work

- Runtime code compilation
  - It should be possible to edit an F# shader and immediately see the result at runtime (if the changed shader compiles of course)
- Geometry, Hull, Domain, Compute Shaders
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
member m.pixel(input:PSInput) =
    surface input
```
  At runtime the surface shader can be swapped:
  ``` fsharp
  ps.surface <- ps.crinkled
  ```