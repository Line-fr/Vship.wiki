## Butteraugli Argument

### reference : vnode

Reference clip to get the butteraugli score to

### distorted : vnode

Distorted clip to compare reference with.
It must have the same length, the same width, the same height as the reference video.

### intensity_multiplier : float (default = 80)

luminosity of the target screen to get metric for in nits. A value of 203 is more common but 80 was chosen to be compliant with jxl

### distmap : 0|1 (default 0)

enables returning the diffmap for further processing. When distmap is off, the vnode returned is distorted (with extra props)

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

Distmap will contain the extract props for getting the metrics value as usual.

### gpu_id : integer (default = 0)

This option allows to select the gpu to run vship on. It will perform the GPU Check functions as usual as described in the [Error Page](https://github.com/Line-fr/Vship/wiki/Vship-Error-Managment)

## Butteraugli return value

As discussed before, it can be, depending on argument the distmap or the distorted vnode. But it will always come with 3 new props:

`_BUTTERAUGLI_2Norm` `_BUTTERAUGLI_3Norm` `_BUTTERAUGLI_INFNorm`

Accessible using `frame.props` as usual. These corresponds to what their name means:

`_BUTTERAUGLI_2Norm` corresponds to the euclidian norm (norm 2) of the distmap

`_BUTTERAUGLI_3Norm` corresponds to the norm 3 of the distmap

`_BUTTERAUGLI_INFNorm` corresponds to the maximum value of the distmap

They are all computed on the gpu no matter the arguments, you cannot disable computing one of them and this would bring no time gain anyway

## Performance Discussion

Butteraugli is very intensive for the GPU and do not suffer from the weird bottleneck that SSIMU2 suffer from on Cuda and ROCm < 6.3

Typical performance is about `80` fps on high end GPU and `20` fps on lower end GPU for 1080p. Or `18` fps on high end GPU for 4K

VRAM Consumption : `34 * 4 * width * height` Bytes per vapoursynth threads (Plane Buffer * sizeof(float) * width*height)
