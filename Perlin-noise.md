<img width="300" height="225" src="https://github.com/rookboom/SharpShaders/raw/master/wiki/Marbled.jpg" alt="Marbled">
<img width="300" height="225" src="https://github.com/rookboom/SharpShaders/raw/master/wiki/lumpy.jpg" alt="Lumpy">
<img width="300" height="225" src="https://github.com/rookboom/SharpShaders/raw/master/wiki/crinkled.jpg" alt="Crinkled">

This sample is an implementation of Perlin noise as presented by [Ken Perlin](http://http.developer.nvidia.com/GPUGems/gpugems_ch05.html) and [Simon Green](http://http.developer.nvidia.com/GPUGems2/gpugems2_chapter26.html) in GPU Gems Volumes 1 and 2 respectively.

Notable in this sample is the use of higher order functions. Each of the examples above uses bump mapping to perturb the surface normal in some way. Different functions can be passed as arguments to the bump mapping function to get the desired effects.
```fsharp
module Marble =
    [<ReflectedDefinition>]
    type Shader(...) =

        let perlin (pos:float3) =
            ...
            ...

        let stripes x f =
            let PI = 3.14159265f;
            let t = 0.5f + 0.5f * sin(f * 2.0f*PI * x);
            t * t - 0.5f;

        let turbulance(pos:float3) =
            let absNoise =  perlin >> abs
            let mutable t = -0.5f
            let mutable f = 1.0f
            for i in 1..7 do
                let n = absNoise(pos*f)
                t <- t + n/f
                f <- f*2.0f
            t

        let bump F pos normal =
            let f0 = F(pos)
            let epsilon = 0.01f
            let dx = float3(epsilon,0.0f,0.0f)
            let dy = float3(0.0f,epsilon,0.0f)
            let dz = float3(0.0f,0.0f,epsilon)
            let fx = F(pos + dx)
            let fy = F(pos + dy)
            let fz = F(pos + dz)
            let dF = float3(fx-f0,fy-f0,fz-f0)/epsilon
            normal - dF|> normalize
            
        let surface F (input:PSInput) =
            let localPos = input.PositionOS

            let normal = bump F localPos (normalize input.Normal)
            let intensity = BlinnPhong.intensity scene mat input.PositionWS normal
            float4(intensity, 1.0f)

        [<PixelShader>]
        member m.lumpy(input:PSInput) =
            let lumpy(pos:float3) = 
                0.03f*perlin(pos*8.0f)
            surface lumpy input

        [<PixelShader>]
        member m.marbled(input:PSInput) =
            let marbled(pos:float3) = 
                0.01f*stripes (pos.x + 2.0f*turbulance(pos)) 1.6f
            surface marbled input

        [<PixelShader>]
        member m.crinkled(input:PSInput) =
            let crinkled(pos:float3) = 
                -0.1f*turbulance pos
            surface crinkled input

```