## SSIMULACRA2 Arguments

### reference : vnode

Reference clip to get the SSIMULACRA2 score to

### distorted : vnode

Distorted clip to compare reference with.
It must have the same length, the same width, the same height as the reference video.

### gpu_id : integer (default = 0)

This option allows to select the gpu to run vship on. It will perform the GPU Check functions as usual as described in the [Error Page](https://github.com/Line-fr/Vship/wiki/Vship-Error-Managment)

## SSIMULACRA2 return value

The return value is a vnode corresponding to the distorted clip but with an extra prop:

`_SSIMULACRA2`

Accessible using `frame.props` as usual. It simply gives the float SSIMULACRA2 score.

## Performance Discussion

SSIMULACRA2 is not very intensive for the GPU and suffer from a weird dll related bottleneck on Cuda and ROCm < 6.3

Typical performance : 

On ROCm 6.3 : About `220` fps on high end GPU and `Unknown` fps on lower end GPU for 1080p. Or `45` fps on high end GPU for 4K

On CUDA & ROCm < 6.3 : About `110` fps on high end GPU and `35` fps on lower end GPU for 1080p. Or `20` fps on high end GPU for 4K

VRAM Consumption : `24 * 4 * width * height * 4/3` Bytes per vapoursynth threads (Plane_Buffer * sizeof(float) * width*height * scale_overhead)