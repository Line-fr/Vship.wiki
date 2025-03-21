# Butteraugli

## Arguments

Name | Type | Required | Default
--- | --- | --- | ---
[reference][wiki-reference] | `vapoursynth.VideoNode` | Yes
[distorted][wiki-distorted] | `vapoursynth.VideoNode` | Yes
[intensity_multiplier][wiki-intensity_multiplier] | `float` | No | `80`
[distmap][wiki-distmap] | `int` (`0`-`1`) | No | `0`
[gpu_id][wiki-gpu_id] | `int` | No | `0`

### reference

Reference clip to compare distorted clip to. Must be a [Vapoursynth VideoNode][vs-videonode].

### distorted

Distorted clip to compare to reference clip with. It must be a [Vapoursynth VideoNode][vs-videonode] with the same length, width, and height as the reference clip.

### intensity_multiplier

Luminosity of the target screen in nits. A value of 203 is more common and recommended but 80 was chosen to remain compliant with the JXL Butteraugli implementation.

### distmap

When enabled (`1`), method returns the distmap. Otherwise, the method returns the distorted VideoNode. The distmap can be used for additional processing not offered by VSHIP. Below is an example where the method returns the distmap.

```py
# reference, distorted, and distmap are vapoursynth.VideoNode instances
distmap = reference.vship.BUTTERAUGLI(distorted, distmap = 1)
```

`distmap` is a [Vapoursynth VideoNode][vs-videonode] with the following properties:

```
VideoNode
        Format: GrayS
        Width: reference.width
        Height: reference.height
        Num Frames: len(reference)
        FPS: reference_fps
```

`distmap` will also contain the [Butteraugli return values][wiki-butteraugli-return-values].

### gpu_id

ID of the GPU to run VSHIP on. It will perform the GPU Check functions as described in the [Error Management][wiki-error-management] page.

## Butteraugli Return Values

The method will always return a [Vapoursynth VideoNode][vs-videonode] with the following properties on each individual [VideoFrame][vs-videoframe]: `_BUTTERAUGLI_2Norm`, `_BUTTERAUGLI_3Norm`, `_BUTTERAUGLI_INFNorm`. These values return regardless of the [`distmap`][wiki-distmap] argument value provided.

Name | Type | Description
--- | --- | ---
`_BUTTERAUGLI_2Norm` | `float` |  Euclidian norm (norm 2) of the distmap
`_BUTTERAUGLI_3Norm` | `float` | Norm 3 of the distmap
`_BUTTERAUGLI_INFNorm` | `float` | Maximum value of the distmap

## Performance Discussion

Butteraugli does not suffer from bottlenecks that [SSIMULACRA2][wiki-ssimulacra2] suffers from on CUDA and on ROCm versions earlier than 6.3.

### VRAM Consumption

VRAM consumption can be calculated using the following: `34 * 4 * width * height` where width and height refer to the dimensions of the video. Bytes per Vapoursynth thread: `Plane Buffer * sizeof(float) * width * height`.

[wiki-reference]: https://github.com/Line-fr/Vship/wiki/vship.BUTTERAUGLI.md#reference
[wiki-distorted]: https://github.com/Line-fr/Vship/wiki/vship.BUTTERAUGLI.md#distorted
[wiki-intensity_multiplier]: https://github.com/Line-fr/Vship/wiki/vship.BUTTERAUGLI.md#intensity_multiplier
[wiki-distmap]: https://github.com/Line-fr/Vship/wiki/vship.BUTTERAUGLI.md#distmap
[wiki-gpu_id]: https://github.com/Line-fr/Vship/wiki/vship.BUTTERAUGLI.md#gpu_id
[wiki-butteraugli-return-values]: https://github.com/Line-fr/Vship/wiki/vship.BUTTERAUGLI.md#butteraugli-return-values
[wiki-error-management]: https://github.com/Line-fr/Vship/wiki/Vship-Error-Managment

[vs-videonode]: https://www.vapoursynth.com/doc/pythonreference.html#VideoNode
[vs-videoframe]: https://www.vapoursynth.com/doc/pythonreference.html#VideoFrame