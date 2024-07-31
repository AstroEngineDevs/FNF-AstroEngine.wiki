# Convert Shadertoy To GLSL Shader

Hello Guys! we are going to convert some shadertoy shader to Haxe/GLSL Shader!
I didn't try this at mod folders/lua so idk this works.

You should know about [GLSL](https://thebookofshaders.com/) Shaders. If you're not, it will be hard.

First, you need to find shader at [this](https://www.shadertoy.com/) site.
If you find the Shader, Copy the code and Paste to your favorite text editor.

So, this is my code. (shadertoy)
void mainImage( out vec4 fragColor, in vec2 fragCoord )
{
    float amp = 0.0125;
    vec2 uv = fragCoord/iResolution.xy;
    vec4 tex;
    tex.r = texture(iChannel0, vec2(uv.x-amp,uv.y)).r;
    tex.g = texture(iChannel0, uv).g;
    tex.b = texture(iChannel0, vec2(uv.x+amp,uv.y)).b;
    tex.a = texture(iChannel0, uv).a;
    fragColor = tex;
}
this shader is shifts the color of the screen.

now i'll tell you how to convert this.
first, you need to add #pragma header at the first line of the shader.
haxe will fill the their functions to there.

1. Covert Variables
iTime
you need to add uniform float name;
at before the mainImage() function. (you can write any of name in name)
and change all of iTimes to .

uv
If you see vec2 uv or fragCoord/iResolution.xy, change that code to openfl_TextureCoordv
It is just like that.
texture
The texture() function needs to be like texture2D()
iChannel#
This is about samplers (that shows images or something.)
If theres only iChannel0, or sampler, change all of that to bitmap.
If theres not one of them. they can be defined with BitmapData.

2. Maybe end?
you need to add this in the bottom of the line.
void main()
{
	mainImage(gl_FragColor, gl_FragCoord);
}
I Think That's End.
Congrats If your shader working.

Converted Code:
#pragma header

void mainImage( out vec4 fragColor, in vec2 fragCoord )
{
    float amp = 0.0125;
    vec2 uv = openfl_TextureCoordv;
    vec4 tex;
    tex.r = texture2D(bitmap, vec2(uv.x-amp,uv.y)).r;
    tex.g = texture2D(bitmap, uv).g;
    tex.b = texture2D(bitmap, vec2(uv.x+amp,uv.y)).b;
    tex.a = texture2D(bitmap, uv).a;
    fragColor = tex;
}

void main() {
    mainImage(gl_FragColor, gl_FragCoord);
}
also you can replace amp to add or remove the glitch.