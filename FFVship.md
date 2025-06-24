# FFVship

## Usage

```
usage: ./FFVship [-h] [--source SOURCE] [--encoded ENCODED]
                    [-m {SSIMULACRA2, Butteraugli}]
                    [--start start] [--end end] [-e --every every]
                    [--encoded-offset offset]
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
-t | `Integer` | No | 1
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

### encoded-offset

When source and encoded are not aligned, we may need to offset the computing window. How this work is that --start and --end are used to express which frames are going to be computed in the **Source**. encoded file is going to see --start+offset --end+offset encoded. Note that end and start are automatically truncated to match the length. Example:

```
--start 0 --end 5 --encoded-offset 1
Source_frames : 0, 1, 2, 3
Encoded_frames : 1, 2, 3, 4
```

Note that --start 0 --end 4 would have been equivalent there. It also accepts negative offsets

```
--start 0 --end 5 --encoded-offset -1
Source_frames : 1, 2, 3, 4
Encoded_frames : 0, 1, 2, 3
```

Note that --start 1 --end 5 would have given the same result here.

### -t / -g

-t corresponds to the number of decoding process used. It is recommended to increase this value to -t 2 or -t 3 if your CPU has too much cores for the decoding process to fully use it (if it not already saturating your GPU). -g correponds to the number of stream in the GPU, -g 3 is usually considered enough, it can be lowered to reduce VRAM or increased a bit to help the GPU parallelize frames better if it fails to being fully used.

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