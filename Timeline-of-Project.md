# Timeline of Images
A timeline showing the evolution of images that htis project produced is shown below. Breif descriptions of the implementation are also provided. 

## Sphere gradient based on surface normals
<img width="400" height="225" alt="image" src="https://github.com/user-attachments/assets/464573e3-928d-4bdf-b726-d07dc10925e2" />

A simple sphere rendered by calculating suprphase normals of intersecting rays, and using those normals to create a simple gradient colouring. 

### Anti-Aliasing
To remove the jagged edges of the previous image, a simple anti-aliasing implementation is used, where we sample colours from a small square around each pixel, and uniformly average the colour.
A very large sample radius is used in the below image to make the effect clearer (subsequent images use a more sensible radius of 0.5).


<img width="400" height="225" alt="image" src="https://github.com/user-attachments/assets/cbe46640-1a2e-448b-897d-ef711cfb3c29" />


## Diffusion

<img width="400" height="225" alt="image" src="https://github.com/user-attachments/assets/016f745c-0cc9-49d2-9195-d24940053a93" />

A basic rejection based diffusion algorithm is used to generate this image. When a ray hits the surphace of the sphere, it bounces off in a random direction, and takes on the colour of whatever it hits after that. 

### Shadow Acne
Due to the recursive method of generating a diffuse image, often dark areas are generated due to floating point errors. This is referred to as shadow acne. Below is a diffuse image with shadow acne correction applied.

<img width="400" height="225" alt="image" src="https://github.com/user-attachments/assets/6e0efc54-c671-4206-ac68-ee74d29465d5" />

### Lambertian Distribution
Using a Lambertian distribution to select the random reflection vector, we get slightly nicer behaving shadows

<img width="400" height="225" alt="image" src="https://github.com/user-attachments/assets/4abc2743-75c9-472d-a208-cb6005786a79" />

## Support for materials
### Metallic Materials

Below shows implementations for a lambertian material (which uses similar logic to the above diffuse images), and a metallic material. 

The metallic material uses a simple vector calculation based on the percieved position of reflected images being 'inside' the ball. 

Further, the methodology of calculating the light loss from each reflection in the previous diffuse model has been replaced by a more universal attenuation parameter, which is set on a per material basis as its albedo value. This 'albedo' value is far more flexible, allowing for differing 'tints' on each material (which can be observed below).
 
<img width="400" height="225" alt="image" src="https://github.com/user-attachments/assets/372745c8-dbaa-4524-a550-a9b628f2e7c6" />

#### Metallic fuzzing
Using a simple random vector on a "fuzz" radius we can add a fuzz to the metallic materials. The left ball has a fuzzing factor of 0.3, and the right ball has a fuzzing factor of 1.

<img width="400" height="225" alt="image" src="https://github.com/user-attachments/assets/13ca952f-1e88-48d6-ad6a-0eb0a3840eeb" />

### Glassy Materials
Through a few basic techniques, a relatively convincing glassy material is produced as seem below.

<img width="400" height="225" alt="image" src="https://github.com/user-attachments/assets/a919a617-4340-4466-a51a-dcace2b2a0de" />

The left ball possesses a refractive index if >1, and the right ball possess a refractive index of <1. This results in the right ball experiencing total internal reflection, resulting in a look more akin to an air bubble under water. The left ball does not have this behaviour.


# Defocus Blur + Camera Angles

Finally added the ability to move the camera around, change your FOV, and also used a simple sampling trick to mimick the depth of field observed in real cameras, caused by a physical aperature, allowing me to generate the below image,

<img width="400" height="225" alt="image" src="https://github.com/user-attachments/assets/7494e9b4-d8d5-4a46-a0a3-d026fda263b4" />

