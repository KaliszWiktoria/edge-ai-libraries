<!--
SPDX-FileCopyrightText: (C) 2026 Intel Corporation
SPDX-License-Identifier: Apache-2.0
-->

# Configuring and Running Pipelines

## Editing Pipeline Parameters

In the Pipeline Builder, you can view and configure the elements of the pipeline. For example, you can change
the *model* and *device* parameters in Object Detection and Object Classification elements.

![Edit Pipeline Properties](../../_assets/ViPPET-UI-Pipelines-Edit-Prop-light.png)

## Running Pipelines on CPU

You can run the pipeline and save the output video using CPU-based encoding. Once the pipeline starts,
CPU utilization should visibly increase. The generated output video is then available for inspection.

![Run Pipeline](../../_assets/ViPPET-UI-Pipelines-Run-light.png)

## Running Pipelines on GPU

You can run the pipeline on a GPU to evaluate potential performance improvements. This requires updating the device
settings in the detection and classification components. After configuring the pipeline, run it and record
the output. During execution, GPU utilization should visibly increase.

With output saving enabled, the pipeline might not achieve maximum performance. You can then rerun the pipeline
with output saving disabled to measure the impact of I/O overhead.

![Pipeline Builder Results](../../_assets/ViPPET-UI-PB-Results-light.png)

## Switching Variants

If you have multiple variants of the same pipeline, you can easily switch between them to compare
performance across different configurations.
To switch variants, select the desired variant from the dropdown menu next to the pipeline name.
This allows you to quickly evaluate how different models or hardware settings affect the pipeline's
performance without needing to create separate pipelines for each configuration.

![Switch Variant](../../_assets/ViPPET-UI-Pipelines-Variant-Switch-light.png)

## Media Decode Pipeline

The **Media Decode** pipeline measures video decode without inference, scaling,
recording, or rendering. It provides two explicit variants: **GPU** uses
`vah264dec` and VDBox, and is listed first so performance tests select it by
default; **CPU** uses software `avdec_h264` and pins streams to the E and LPE
cores. On MTL-07, those are logical CPUs 12-21. Each stream runs as a separate
DLSPS 2.0 instance. **Keep pipeline output** is off by default because encoding
the output would limit measured decode throughput.

### Hybrid CPU and VDBox Decode

To compare both decoders in one density test, select **Media Decode / GPU** and
set the VDBox stream count, then add **Media Decode / CPU** and set the CPU stream
count. On MTL-07, earlier results reached 66 VDBox streams plus 101 CPU streams
(167 total). Click **Run performance test**; results report FPS for every stream.
See [Performance Testing](../benchmarking/performance-testing.md) for the other
test options.

### CPU Pinning in the Pipeline Definition

CPU pinning set with the core-pinning icon in the pipeline editor is saved with
the variant. It is available in advanced mode only; runs started in simple mode
ignore it. Through the API, set `cpu_pinning` alongside `nodes` and `edges` in
`pipeline_graph`; for predefined YAML variants, set it alongside
`pipeline_description`:

```yaml
- name: Decode
  cpu_pinning: [12, 13, 14, 15]
  pipeline_description: >-
    filesrc location=/videos/input/people.mp4 ! decodebin3 ! queue !
    gvafpscounter starting-frame=2000 !
    fakesink name=default_output_sink sync=false async=false
```

Core ids are hardware-specific; use the CPU topology from `GET /api/v1/devices`.
Every stream runs on all listed cores.
Variant pinning overrides test-level `pinned_cpu_cores` for that variant only.
Omitting the field when updating a variant preserves its pinning; sending an
empty list clears it.
