![Blinn Phong Shader](https://github.com/rookboom/SharpShaders/raw/master/wiki/Golfball.jpg)

```fsharp
module BlinnPhong =
    [<ReflectedDefinition>]
    let intensity (scene:SceneConstants) (mat:MaterialConstants) worldPos normal =
        let lightVec = worldPos - scene.Light
        let lightDir = normalize lightVec
        let diffuse = 
            let lightFallOff = 
                let lightVecSquared = (lightVec |> dot lightVec)
                scene.LightRangeSquared/lightVecSquared
                |> saturatef
            normal 
            |> dot -lightDir
            |> mul mat.Diffuse
            |> mul lightFallOff
            |> saturatef
        let specular = scene.Eye - worldPos
                        |> normalize
                        |> subtractFrom lightDir
                        |> normalize
                        |> dot normal
                        |> saturatef
                        |> pow mat.Shine
                        |> mul mat.Specular
                        |> saturatef

        let lightColor = float3(1.0f,1.0f,1.0f)
        scene.AmbientLight + (diffuse + specular)*lightColor
        |> saturate

    [<ReflectedDefinition>]
    type Shader(scene:SceneConstants,
                obj:ObjectConstants,
                mat:MaterialConstants, 
                diffuseTexture:Texture, 
                linearSampler:SamplerStateDescription) =

        [<VertexShader>]
        member m.vertex(input:VSInput) =
            let worldPos = input.Position * obj.World
            PSInput(input.Position * obj.WorldViewProjection,
                    worldPos.xyz,
                    input.Normal * float3x3(obj.World),
                    input.UV)    

        [<PixelShader>]
        member m.pixel(input:PSInput) =
            let tex = diffuseTexture.Sample(linearSampler, input.UV)
            let surface = intensity scene
                                    mat
                                    input.PositionWS
                                    (normalize input.Normal)
                                    
            let color = tex.rgb * surface 
            float4(color, 1.0f)
```