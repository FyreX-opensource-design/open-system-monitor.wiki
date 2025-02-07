for GPU monitoring on Linux, you need certain packages depending on your GPU:

For NIVIDA, you need `nivida-smi`, which comes with the Linux driver

for AMD, you need `rocm-smi`, `radeontop` based code isn't implemented yet.

for intel GPUs, including Alchemy and Battlemage, you need `intel_gpu_top`, which comes from `intel_gpu_tools`.