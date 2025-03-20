vspapi->registerFunction("BUTTERAUGLI", "reference:vnode;distorted:vnode;intensity_multiplier:float:opt;distmap:int:opt;gpu_id:int:opt", "clip:vnode;", butter::butterCreate, NULL, plugin);

## Butteraugli Argument

### reference : vnode

Reference clip to get the butteraugli score to

### distorted : vnode

Distorted clip to compare reference with.
It must have the same length, the same width, the same height as the reference video.

### intensity_multiplier : float (default = 80)

luminosity of the target screen to get metric for in nits. A value of 203 is more common but 80 was chosen to be compliant with jxl

### distmap : 0|1 (default 0)

enables returning the diffmap for further processing

`distmap = reference.vship.BUTTERAUGLI(distorted, distmap = 1)`

distmap has the following type:

```
VideoNode
        Format: GrayS
        Width: reference.width
        Height: reference.height
        Num Frames: len(reference)
        FPS: reference_fps
```

### gpu_id : integer (default = 0)

This option allows to select the gpu to run vship on. It will perform the GPU Check functions as usual as described in the [Error Page](https://github.com/Line-fr/Vship/wiki/Vship-Error-Managment)


