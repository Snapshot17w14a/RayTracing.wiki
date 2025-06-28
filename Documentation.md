# Ray Tracing - A Compute shader implementation in Unity

## Description
Ray tracing (RT) the the rendering technique used by modern games to provide a more realistic look. RT has a lot of advantages over the traditional raster rendering most game use to this day. RT makes the workflow much easier, no need to bake lighting which takes tons of time, allows for real time editing of lights and soft shadows essentially for free. While RT sounds like the better option it comes with some drawbacks, it is very performance heavy, each pixel on the screen needs to send out rays and calculate all the bounces until it reaches a bounce limit, or flies into a light source or the atmosphere. This takes lots of time to calculate, thankfully the hardware we have nowadays is up to the task, most graphics cards have dedicated hardware to handle these ray calculations.

## Justification
Understanding the inner workings of a ray tracer is valuable as it will eventually be the preferred rendering technique for games, this is proven by some games that already demand a GPU that has dedicated hardware support for RT or it will refuse to even start. 

>![image](https://github.com/user-attachments/assets/68e29091-6571-47a9-b7f6-9862bdefe0da)

>System requirements for Indiana Jones and the Great Circle - Notice the "GPU Hardware Ray" under Additional Notes

## Research
I saw a great series by Sebastian Lague about RT and decided to base my project on his. I watched both his videos to get a general understanding of how I can create something similar. His project used glsl, but I was determined to use Compute shaders and hlsl so I looked at another video of his that implemented a very simple ray tracer in hlsl and started from there.

## References
- Sebastian Lague (Apr 1, 2023) Coding Adventure: Ray Tracing - **Video** https://www.youtube.com/watch?v=Qz0KTGYJtUk
- Sebastian Lague (Jun 12, 2024) Coding Adventure: More Ray Tracing! - **Video** https://www.youtube.com/watch?v=C1H4zIiCOaI
- Sebastian Lague (Mar 14, 2019) Coding Adventure: Compute Shaders - **Video** https://www.youtube.com/watch?v=9RHGLZLUuwc
- Branch Education (Aug 17, 2024) How does Ray Tracing Work in Video Games and Movies? - **Video** https://www.youtube.com/watch?v=iOlehM5kNSk
- Scratchapixel (n.d.) A Minimal Ray-Tracer - **Article** https://www.scratchapixel.com/lessons/3d-basic-rendering/minimal-ray-tracer-rendering-simple-shapes/ray-sphere-intersection.html
- Scratchapixel (n.d.) Generating Camera Rays with Ray-Tracing - **Article** https://www.scratchapixel.com/lessons/3d-basic-rendering/ray-tracing-generating-camera-rays/generating-camera-rays.html
- Scratchapixel (n.d.) Ray-Tracing: Rendering a Triangle - **Article** https://www.scratchapixel.com/lessons/3d-basic-rendering/ray-tracing-rendering-a-triangle/ray-triangle-intersection-geometric-solution.html

# The Process

## Initial Setup
I initially started with an HDRP project, which immediately caused problems as I wanted to use the ```[ImageEffectAllowedInSceneView]``` attribute to render the raytracer's output to the scene camera for easy editing, but that is not possible in HDRP, after reverting to the Built-In renderer it was time to get started. My first milestone was to render spheres to the texture and then blit it to the camera's output. I started by defining a ```RayTracedObject``` this is the base script that describes an object that will be sent to the GPU for rendering. Next was creating a manager script that handles the buffers, textures and dispatching the compute shader. This was relatively simple, but the scene camera view caused a lot of headaches in the process as the script had to be marked with the ```[ExecuteAlways]``` attribute, this meant that the script was executed during edit mode too. Once this framework was in place i could move onto rendering spheres.

## Sub-Pixel Ray
The first major challenge was creating the rays that will be sent out from the camera. For this I read the dimensions of the input texture, which was the screen size, this game me a float2 with the screen space coordinates of the given pixel. With the coordinates I could transform them into clip space coordinates and then finally with the camera's inverse projection matrix into a direction for the ray to travel. Now all I needed to do was multiply the direction by the camera's local to world matrix and I had a direction vector. With this I could create a ray for each pixel with the camera's position as the starting point, the previously calculated ray direction which goes through the cameras near plane and diverges with distance.
```hlsl
Ray ConstructPixelRay(uint3 id, uint index)
{
    uint pixelID = id.x * width + id.y;
    float random = RandomUInt(pixelID + _IterationCount + index);
    
    Ray ray;
    ray.origin = _CameraPosition;
    
    float2 uv = (id.xy + float2(random.xx)) / float2(width, height) * 2.0 - 1.0;
    
    float4 clipUV = float4(uv, 0, 1);
    float4 rayView = mul(_CameraInverseProjection, clipUV);
    rayView /= rayView.w;
    
    float3 rayDirection = normalize(mul(_CameraToWorld, float4(rayView.xyz, 0)).xyz);
    
    ray.direction = rayDirection;
    
    return ray;
}
```

## Rendering Spheres
Now that I had rays to shoot into the world, I started on sphere rendering by consulting an article about ray sphere intersections, and implementing it in hlsl. The math for this was relatively simple, using Pythagorean's theorem the intersection can be calculated, thus i could render spheres to the screen.
``` hlsl
HitInfo SphereRayIntersect(Ray ray, Sphere sphere)
{
    HitInfo hitInfo = (HitInfo)0;
    float3 offsetRayOrigin = ray.origin - sphere.position;
    
    float a = dot(ray.direction, ray.direction);
    float b = 2 * dot(offsetRayOrigin, ray.direction);
    float c = dot(offsetRayOrigin, offsetRayOrigin) - sphere.radius * sphere.radius;
    
    float d = b * b - 4 * a * c;
    
    if (d >= 0)
    {
        float distance = (-b - sqrt(d)) / (2 * a);
        
        if (distance >= 0)
        {
            hitInfo.isHit = true;
            hitInfo.distance = distance;
            hitInfo.position = ray.origin + ray.direction * distance;
            hitInfo.normal = normalize(hitInfo.position - sphere.position);
            hitInfo.material = sphere.material;
        }
    }
    
    return hitInfo;
}
```
> Intersection logic from article on Scratchapixel. (Scratchapixel, n.d.)

![image](https://github.com/user-attachments/assets/be1ed3c8-01ba-44d2-8c19-e5ce69deb784)
