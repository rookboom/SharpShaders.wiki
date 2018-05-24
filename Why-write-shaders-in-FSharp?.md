There are a couple of reasons why it would be desirable to write shader code in F#:

- [Higher order functions](#higher-order-functions)
- [Targeting multiple platforms](#targeting-multiple-platforms)
- [Code Sharing](#code-sharing)
- [Unit Testing](#unit-testing)
- [Syntactic sugar](#syntactic-sugar)
- Because it's [FUN](http://en.wikipedia.org/wiki/Fun)!

#### Higher order functions
It is often useful to pass functions as arguments to other functions. Although there have been [valiant attempts](http://code4k.blogspot.ca/2011/11/advanced-hlsl-using-closures-and.html) at coercing HLSL into allowing the use of higher order functions, it is a bit cumbersome to write. In contrast, it is very natural to pass functions as parameters in F#. [For example.](wiki/Higher-order-functions)

#### Targeting multiple platforms
In game programming, we seldom have the luxury of developing for a single platform. We need to write code that will run on anything from an iPhone to a PC. Some cross platform game engines, allow you to write shader code in a proprietary language which gets translated to either HLSL for DirectX based platforms, or GLSL for OpenGL based platforms. There are good reasons for creating a language from scratch, but it certainly is quite an endeavor. You need to create a lexer and a parser to translate the text in to meaningful expressions. Only then can you start translating these expressions into other languages such as HLSL or GLSL. Thanks to a language feature called *Quotations*, translating F# to another language turns out to be much simpler than one might expect. Having said that, because of time and resource constraints, *SharpShaders* is only focussing on translating F# to HLSL for the moment.

#### Code sharing
Another benefit of using F# as a shading language, is that F# code can be executed on the Cpu. Certain helper functions might be usefull both on the Cpu and on the Gpu. Writing them once in F# removes code duplication and results in less code to maintain.

#### Unit Testing
If you are obsessive compulsive about things like unit testing and code coverage, then shader code will probably be a bit of a thorn in your side. It would be extremely hard to unit test shader code that is executed on the GPU. While certainly possible, the amount of effort involved in pulling this off would probably outway the benefits. If the shaders however are written in F#, which can be executed on the CPU, this becomes trivial. As long as we have faithful implementations of standard shader operations such as *dot*, *cross*, *saturate*, we can run our test code on the CPU and have reasonable confidence that our shaders are behaving according to our expectations.

#### Syntactic sugar
F# is a succinct, expressive and efficient functional and object-oriented language for .NET which helps you write simple code to solve complex problems - Microsoft Research*

F# allows you express computations in a very natural, declaritive way without polluting the code with superfluous syntax. Take for example a typical shader computation for calculating the output color. In English one might say:  
>The output color is the *normalized* input normal *dot* the negative light direction, *multiplied* with the diffuse material color and *saturated* to keep the values within permitted bounds. 

Written as a function in HLSL, we have to explicitly declare the input and output types, add brackets and semicolons to help the compiler understand what we want to do. Worse though, we have to write the logic almost completely in reverse, which makes the code harder to understand:  

```fsharp

float4 color(float3 normal, float3 lightDirection, float4 materialDiffuse)
{
	return saturate(mul(materialDiffuse.rgb,dot(-lightDirection,normalize(normal)));
}

```

In F# we only have to declare types where the compiler is not able to infer it due to ambiguity. Furthermore, we can preserve the logical order by using the pipelining operator:
```fsharp

    let color normal lightDirection (materialDiffuse:float4) =  
            normal   
            |> normalize  
            |> dot -lightDirection
            |> mul materialDiffuse.rgb
            |> saturate

```

Of course since F# is integrated into Visual Studio, it also has several other benefits such as  

- Syntax highlighting
- Code completion
- Jump to method/struct declaration
- etc
 

	