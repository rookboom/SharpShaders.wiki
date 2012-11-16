Not that long ago, the only way to write shader code was by getting down to the metal and program in assembly. The advent of high level shading languages such as Cg, HLSL and GLSL significantly lowered the barrier of entry for shader programming and opened up a world of opportunity for the MUL, ADD and MAD averse. While this was certainly a giant leap, these languages still very much resemble C, which by now is becoming ancient. Modern game engines all in some way make use of higher level languages to increase productivity, even if it means sacrificing some performance. Unity3D for instance supports Javascript and C#. The CryEngine 3 makes use of Lua and also has a .NET scripting plugin called CryMono. So what could shader code look like if written in a modern language? 

```fsharp
type Shader(scene:SceneConstants,  
            obj:ObjectConstants,  
            mat:MaterialConstants) =  
[<VertexShader>]  
member m.vertex(input:VSInput) =
    PSInput(input.Position * obj.WorldViewProjection,  
            input.Normal * float3x3(obj.World))    
[<PixelShader>]  
member m.pixel(input:PSInput) =
    input.Normal 
    |> normalize
    |> dot -scene.LightDirection
    |> mul mat.Diffuse
    |> saturate
    |> withAlpha 1.0f

```
At runtime, this would be translated to the following HLSL:
```c

	PSInput vertex(VSInput input)
	{
	    PSInput o;
	    o.PositionHS = mul(input.Position,WorldViewProjection);
	    o.Normal = mul(input.Normal,(float3x3)(World));
	    return o;
	};
	
	float4 pixel(PSInput input) : SV_TARGET
	{
	    float3 temp = saturate(mul(Diffuse,dot(-(LightDirection),normalize(input.Normal))));  
	    return float4(temp,1);
	};

```
