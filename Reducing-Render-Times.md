# Introduction
The big issue with the code provided in the guide used to generate many of these images is that it is written as a single threaded application. For 1080p images, I required upwards of 2 hours for very simple renders, an example is the below image that required just above two hours to generate:

<img width="400" height="225" alt="image" src="https://github.com/user-attachments/assets/3333c15b-03de-448b-b266-6d61c5b644b0" />

Since each pixel holds no dependancy with any other pixel in the scene, there is no reason to calculate each ray intersection sequentially. Throughout this project, I seek to compare the performance gains of multi-threading on the CPU and multi-threading on the GPU, amongst other techniques that I find and rectify using profilers.

# CPU Multithreading

The simplest change that can be done is simply by allocating different portions of the scene to different threads on the CPU. I used the very simple technique of equally dividing all the rows of pixels to be rendered into batches, equal to the number of threads available to the host machine. Each of these batches will then be rendered separately by each thread, and then all written to the ppm at the end of rendering.

 On a relatively simple scene, I observed approximately 7.5x speedup in render time, which can be seen below.

Running on Single Threaded Mode: 

<img width="559" height="37" alt="image" src="https://github.com/user-attachments/assets/4efdd355-57d8-4ee9-9c7e-2cd2b1941f89" />

Running on Muti Threaded Mode:

<img width="607" height="41" alt="image" src="https://github.com/user-attachments/assets/2712b1b7-c165-452d-8ab4-ede52386a180" />

This speedup is almost necessary when running on a more complex render. Using the below image as a benchmark I observed the following results,

<img width="400" height="225" alt="image" src="https://github.com/user-attachments/assets/90dd62ed-1173-49f1-b186-11c78db6dd9f" />

The below was an interuptted attempt to render this image at 1080p:

<img width="250" height="41" alt="image" src="https://github.com/user-attachments/assets/37495fb2-1dbe-43e2-bef3-cedadf017ebd" />

Assuming that the rest of the image was going to render at a similar rate, it would've likely taken upwards of 15-20 hours for this to complete. Running the same code with multithreading turned on, on a machine with 6 cores, yielded the below image in a much more tolerable 4 hours, nearly a 4-5xspeedup compared to the single thread variant, not too far off of the expected 6x performance increase. One could theoretically get closer by implementing a smarter method of triggering loading bar updates over my overly simplistic polling method, or by even removing the loading bar entirely, which would free up much of the overhead, however I have chosen to keep it for the sake of simplicity, and decided to optimise in other areas instead.

<img width="235" height="22" alt="image" src="https://github.com/user-attachments/assets/d61b70c0-27c3-468e-8247-33da112ac587" />

While the above technique is very simple to implement it is not optimal. The render time will be bottlenecked by the most difficult to compute block. Suppose we render a scene with nothing but a glass ball in the center of the image. Now suppose that with multithreading mode on, this scene is broken up into four equally sized batches. The middle two batches, corrosponding to the rows that contain the glass ball will naturally be the most time consuming to run, and so will be the slowest to render. This technique will tend to give the hardest rows to a small number of threads, instead of equally distributing them to all the threads. This can be resolved quite easily by interleving the rows in each batch, instead of comprising each batch with a block of rows. 





