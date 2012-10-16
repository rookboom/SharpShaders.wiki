When marshaling data between the the managed world and the CPU/GPU, it is very important to have the correct field packing. Data that is intended to be used for shader constants need to conform to the [rules](http://msdn.microsoft.com/en-us/library/windows/desktop/bb509632(v=vs.85).aspx)defined for HLSL constants. For instance:

```fsharp
    [<Struct; StructLayout(LayoutKind.Explicit, Size=48)>]
    type SceneConstants_Explicit =
        [<FieldOffset(0)>]  val Eye             : float3
        [<FieldOffset(16)>] val Light  : float3
        [<FieldOffset(32)>] val AmbientLight    : float3
        [<FieldOffset(44)>] val LightRangeSquared  : float32
        with
        new(eye, light, ambientLight, lightRange) = { 
            Eye = eye
            Light = light
            AmbientLight = ambientLight
            LightRangeSquared = lightRange }
```

Specifying field offsets explicitly is tedious and error prone. By using Aspect Oriented Programming we can create a rule that will enforce this packing. SharpShaders includes the *ConstantPacking* aspect that can be applied to structures that need to be marshaled to the GPU. At compile time the *FieldOffsetAttribute*s will automatically be added to the fields of the struct and the size of the struct will be explicitly set.

```fsharp
    [<Struct; ConstantPacking>]
    type SceneConstants(eye:float3, light:float3, ambientLight:float3, lightRangeSquared:float32) =
        member m.Eye = eye
        member m.Light = light
        member m.AmbientLight = ambientLight
        member m.LightRangeSquared = lightRangeSquared
```

We have chosen [PostSharp](http://www.sharpcrafters.com/) as our AOP framework. As such, in order to use this attribute, a professional PostSharp license is required. Aspect oriented programming opens a whole new set of tools for the managed programmer. PostSharp is well worth the cost and will pay for itself within in very little time. 