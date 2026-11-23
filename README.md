# **CPU-RayTracer**

An offline renderer written in C++, implementing Monte Carlo path tracing.

## **Result**
Test CPU: AMD Ryzen 7 7800X3D (8 cores, 16 threads)

#### **Thread Scaling**
- Resolution = 500x500
- SPP = 200
- Max Ray Depth = 6
- Average of 4 runs

<p>
  <img src="result/graph/multi-threading.png"/>
</p>

| Threads | Avg. Render Time [s] | Speedup | Efficiency |
|:-:|:-:|:-:|:-:|
| 1  | 89.48 | 1.00×  | 100% |
| 2  | 46.66 | 1.92×  | 96%  |
| 4  | 24.16 | 3.70×  | 93%  |
| 8  | 13.13 | 6.82×  | 85%  |
| 16 | 8.64  | 10.36× | 65%  |

#### **Metallic-Roughness Comparison**
- Resolution = 1000x1000
- SPP = 4000
- Max Ray Depth = 6

<p>
  <img src="result/metallic.png"/>
  <img src="result/roughness.png"/>
</p>

**Render Time**
- Average: 11m 18s (678.206 [s])
- Total: 1h 30m 26s (5425.647 [s])

## **Features**
### **Rendering**
- Multi-threaded rendering (dynamic row scheduling)
- Stratified pixel sampling
- NEE (Next Event Estimation)
- MIS (Multiple Importance Sampling) using the power heuristic

### **Materials**
- Diffuse
  - Lambertian BRDF
- Metal
  - Metallic-Roughness
    - Diffuse — Lambertian BRDF
    - Specular — GGX microfacet BRDF
      - Smith masking-shadowing
      - GGX VNDF sampling (Visible Normal Distribution Function)
      - Schlick Fresnel approximation

### **Textures**
- Constant color
- Image
  - Base Color
  - Normal
  - ORM
    - R: Occlusion (Not used)
    - G: Roughness
    - B: Metallic

### **Geometry**
- Sphere, rectangle, and cube
  - Uniform surface sampling (sphere, rectangle)
- BVH acceleration (Bounding Volume Hierarchy)
  - Longest-axis selection
  - Median splitting

## **Configuration**
### **Rendering**
`renderConfig.json` defines the rendering parameters.
``` json
{
    "Renderer": {
        "Resolution": [1000, 1000],
        "Sampling"  : {
            "SamplesPerPixel": 1000,
            "MaxRayDepth"    : 6
        }
    }
}
```
- Resolution — Output image [width, height]
- SamplesPerPixel — Number of samples per pixel
- MaxRayDepth — Maximum path depth

### **World (Scene)**
The default world configuration is located in the `resources/worlds` directory.

The world is defined in JSON and contains the following components:
- Camera
  - Position (vec3)
  - Look (vec3)
  - FovY (float)
- Materials
  - Name (string)
  - BxDF
    - Type (string)
      1. "Lambertian"
      2. "Metal"
    - Roughness (float)
  - Textures
    - Type (string)
      1. "BaseColor"
      2. "Normal"
      3. "ORM"
    - Source (string)
      1. "Constant"
      2. "Image"
    - Color (vec3)
    - File (string)
- Objects
  - Name (string)
  - Geometry
    - Type (string)
      1. "Sphere"
      2. "Rectangle"
      3. "Cube"
    - Radius (float)
  - Transform
    - Position (vec3)
    - Rotation
      - Axis (vec3)
      - Angle (float)
    - Scale (vec3)
  - Material (string)
- Lights
  - Object (string)
  - Color (vec3)
  - Intensity (float)

## **Third-Party Libraries**
1. [Image — stb](https://github.com/nothings/stb)
2. [Json — rapidjson](https://github.com/Tencent/rapidjson)

## **References**
### **Books**
1. [Ray Tracing in One Weekend: The Book Series](https://raytracing.github.io/)
2. [Physically Based Rendering: From Theory to Implementation](https://www.pbr-book.org/)

### **Papers**
1. [Sampling the GGX Distribution of Visible Normals](https://jcgt.org/published/0007/04/01/)