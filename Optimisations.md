# Introduction
The big issue with the code provided in the guide used to generate many of these images is that it is written as a single threaded application. For 1080p images, I required upwards of 2 hours for very simple renders, an example is the below image that required just above two hours to generate:

<img width="400" height="225" alt="image" src="https://github.com/user-attachments/assets/3333c15b-03de-448b-b266-6d61c5b644b0" />

Since each pixel holds no dependancy with any other pixel in the scene, there is no reason to calculate each ray intersection sequentially. Throughout this project, I seek to compare the performance gains of multi-threading on the CPU and multi-threading on the GPU, amongst other techniques that I find and rectify using profilers.

# CPU Multithreading

The simplest change that can be done is simply by allocating different portions of the scene to different threads on the CPU. On a relatively simple scene, I observed approximately 7.5x speedup in render time, which can be seen below.

Running on Single Threaded Mode: 

<img width="559" height="37" alt="image" src="https://github.com/user-attachments/assets/4efdd355-57d8-4ee9-9c7e-2cd2b1941f89" />

Running on Muti Threaded Mode:

<img width="607" height="41" alt="image" src="https://github.com/user-attachments/assets/2712b1b7-c165-452d-8ab4-ede52386a180" />

The difference is even more substantial when running on a more complex render. The below was an interuptted attempt to render a 1080p image containing several dozen balls:

<img width="250" height="41" alt="image" src="https://github.com/user-attachments/assets/37495fb2-1dbe-43e2-bef3-cedadf017ebd" />

Assuming that the rest of the image was going to compile at a similar rate, it would've likely taken upwards of 15-20 hours for this to complete.




