<img width="300" height="225" src="https://github.com/rookboom/SharpShaders/raw/master/wiki/Marbled.jpg" alt="Marbled">
<img width="300" height="225" src="https://github.com/rookboom/SharpShaders/raw/master/wiki/lumpy.jpg" alt="Lumpy">
<img width="300" height="225" src="https://github.com/rookboom/SharpShaders/raw/master/wiki/crinkled.jpg" alt="Crinkled">

```fsharp
module Marble =
    [<ReflectedDefinition>]
    type Shader(scene:BlinnPhong.SceneConstants,
                obj:BlinnPhong.ObjectConstants,
                mat:BlinnPhong.MaterialConstants,
                permutation:Texture,
                gradients:Texture,
                pointSampler:SamplerStateDescription) =

        let perlin (pos:float3) =
            let perm2d(pos:float2) = 
                permutation.Sample(pointSampler, pos)

            let P = fmod(floor(pos), 256.0f) / 256.0f
            let p = pos - floor(pos)
            let one = 1.0f / 256.0f
            let f = p * p * p * (p * (p * 6.0f - 15.0f) + 10.0f)

            // Find the random noise values at the 8 corners of the surrounding unit cube

            let AA = perm2d(P.xy) + P.z
            // AND ADD BLENDED RESULTS FROM 8 CORNERS OF CUBE
            let corner = cornerNoise p
            let left =  float4(corner (AA.x)     0.0f 0.0f 0.0f,
                               corner (AA.x+one) 0.0f 0.0f 1.0f,
                               corner (AA.y)     0.0f 1.0f 0.0f,
                               corner (AA.y+one) 0.0f 1.0f 1.0f)
            let right = float4(corner (AA.z)     1.0f 0.0f 0.0f,
                               corner (AA.z+one) 1.0f 0.0f 1.0f,
                               corner (AA.w)     1.0f 1.0f 0.0f,
                               corner (AA.w+one) 1.0f 1.0f 1.0f)
            // Think of the cube vertices as two quads, one at x=0 and one at x=1
            // Reduce the cube to a single quad by interpolating in x
            let topDown = lerp(left, right, f.x)
            // The quad vertices form two line sections, one at y = 0 and one at y = 1
            // Reduce the quad to a single line section by interpolating in y
            let frontBack = lerp(topDown.xy, topDown.zw, f.y)
            // Then reduce the line section to a point by interpolating in z
            lerpf(frontBack.x, frontBack.y, f.z) 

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

        [<VertexShader>]
        member m.vertex(input:Diffuse.VSInput) =
            let worldPos = input.Position * obj.World
            PSInput(input.Position * obj.WorldViewProjection,
                    worldPos.xyz,
                    input.Position.xyz,
                    input.Normal * float3x3(obj.World ))   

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