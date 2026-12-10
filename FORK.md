# OpenVINO fork guide

This fork follows [OpenVINO Toolkit](https://github.com/openvinotoolkit/openvino), the open-source toolkit for optimizing and running AI inference. The upstream project owns releases, compatibility guidance, and contributions.

## Inference workflow

```mermaid
flowchart LR
    A["Trained model"] --> B["Convert or load"] --> C["Compile for a target device"] --> D["Run inference"]
```

A trained model is loaded or converted, compiled for a supported device, and run for inference.

## Fork Kanban

| Reference | Review | Suggested next |
| --- | --- | --- |
| [Upstream tutorials and guides](https://docs.openvino.ai/) | [Compare this fork with upstream](https://github.com/openvinotoolkit/openvino/compare/master...hassanraza-ai:master) | Check whether the upstream revision already contains the change you need before opening a fork-specific change. |

Use the [upstream releases](https://github.com/openvinotoolkit/openvino/releases) for packages and release notes.
