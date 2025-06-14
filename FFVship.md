# FFVship

## Usage

```
usage: ./FFVship [-h] [--source SOURCE] [--encoded ENCODED]
                    [-m {SSIMULACRA2, Butteraugli}]
                    [--start start] [--end end] [-e --every every]
                    [-t THREADS] [-g gpuThreads] [--gpu-id gpu_id]
                    [--json OUTPUT]
                    [--list-gpu]
                    Specific to Butteraugli: 
                    [--intensity-target Intensity(nits)]
```

## Arguments

Name | Type | Required | Default
--- | --- | --- | ---
--reference | `Video Path` | Yes
--encoded | `Video Path` | Yes
-m | `Metric` | No | SSIMULACRA2
--start | `Integer` | No | 0
--end | `Integer` | No | None
--every | `Integer` | No | 1
-t | `Integer` | No | Hardware Threads
-g | `int` | No | 8
--intensity-target | `float` | No | `203`
--gpu-id | `int` | No | 0
--json | `output path` | No | None
--list-gpu | None | No | None

## Details

### Reference / Encoded

You specify the video path of files you want to compare using FFVship. FFVship is currently unable to process images and will only work on YUV Video input (which accounts for almost any video in existence).

### start / end / every

When specified, FFVship will compute metrics starting from frame --start up to --end and computing metrics for one frame every --every frames

### -t / -g

-t corresponds to the total number of thread used. Each thread will first decode a frame and then compute metrics on them. However, in order to limit VRAM Usage, it is possible to reduce the maximum number of thread concurrently using the gpu by using -g.

### --gpu-id / --list-gpu

--gpu-id allows to choose a GPU on the system if it has multiple GPUs. A list of GPUs detected on the system and their corresponding IDs can be obtained by running `FFVship --list-gpu`

### --json

This method is made to be able to retrieve per-frame scores from the computation instead of simple statistics. The format of the output json file is as follow:

```
#SSIMULACRA2
[[score_frame_0], [score_frame_1], ...]

#Butteraugli
[[Norm2_score_frame_0, Norm3_score_frame_0, NormINF_score_frame_0], [Norm2_score_frame_1, Norm3_score_frame_1, NormINF_score_frame_1], ... ]

```