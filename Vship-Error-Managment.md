Though Error managment is optional since the error message given by Vship should already give advice to the user. But sometimes, it can useful to some developpers to have nice and consistent error messages.

### Related Code : [VshipExceptions.hpp](https://github.com/Line-fr/Vship/blob/main/src/util/VshipExceptions.hpp)

## Error Format:

Due to the Vapoursynth plugin nature of Vship, only Vapoursynth.Error can be sent to python. As such, actual error description and format will be contained within the string.

```
VshipException
{Error Enum Name}: {message related to error type}
 - At line {line} of {file}
```

## Error types:

### OutOfVRAM : 

This issue shows that a VRAM allocation (hipMalloc) failed which indicates that your VRAM is full. The common way around it is lowering `vapoursynth.core.num_threads` corresponding to the VRAM requirements described in vship.BUTTERAUGLI and vship.SSIMULACRA2

The VRAM amount of a gpu can be obtained in advance running vship.GpuInfo(gpu_id=?)

