# Simple Ray-Tracing Engine

A simple raytracer build using C++ that I have been working on to learn more about the language and image graphics. 

The eventual goal of this project is to be able to benchmark singlethread, multithread, and CUDA performance using a config file.

## Current Stage of Development
Currently I am working on the addition of several different materials that possess varying degrees of difficutly in generating to allow for lots of choices in benchmarking. 

After this, the goal is to create a parsing engine to allow users to feed their own config files to generate worlds, without having to interact with the code. 

## Most Recent Image produced:
<img width="400" height="225" alt="image" src="https://github.com/user-attachments/assets/08d7fbe9-e25b-4f4a-9e5c-680160633e33" />

Using exclusively multi threading on the CPU, render times are still in the hours for any high resolution image.

You can view [timeline](https://github.com/blobmister/raytracing-engine/wiki/Timeline-of-Project) to see the complete evolution of my images.