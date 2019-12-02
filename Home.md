# Welcome to the HonoursProject wiki! 
This project wiki contains all relevant information on my Asynchronous Compute project. This project was carried out with a practical element, as well as a 55-page dissertation. This wiki page contains information on the project, and it's results.


## Development
The development of this project was carried out over approximately 2 months. The initial concept was to create a test environment for AC (asynchronous compute). As such, a computationally, and graphically demanding rendering technique was needed, in this case, a particle system was chosen. This would then be reworked into three distinct versions that the application could switch between at a moment's notice. The first would run entirely mainly from the CPU, with all compute work being done there, and only render work on the GPU. The second would offload the compute work to the compute shader, which would in itself produce a performance increase. The final version would take this compute shader version, and alter the work submission to fit the AC model. 

## Final Version
After development concluded, testing was carried out. The main objective was to investigate the best conditions for AC to give the largest performance increase. From this, it was found that the best increase was when work was even, in terms of the compute, copy, and render work. It was also noted that the best performance was gain on systems that were largely inefficient by current standards. 


