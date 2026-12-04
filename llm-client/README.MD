# LLM Client

This folder contains the LLM Client.

## Requirements

1. Vibecoding here should be avoided to allow users to learn and code this from scratch.
1. The RKLLM library and all relevant models should be supported.

## Features

1. An engaging UI, something nice and pleasing, that uses the existing Flipper components (such as the keyboard). It would be nice to get talking dolphin animations from Flipper (if they exist) for the text boxes to be used for the chat functionality.
1. Voice input is a "nice to have", but it can be quite difficult due to to the jargon common in the field.
1. Optimization: This app needs to be focused on "making the model run" using the fastest library available. It must be minimal on RAM use to allow the model the space it needs to run. It must also integrate well into the Flipper OS.
1. Support for all listed models in their fastest engine.
1. Support for all tool calling, including shell and kali, searching a device knowledge base RAG, web searching, networking, GPIO, modules, flipper zero, and escalate. Please see <https://espressocheese-flipper-one-assistant-docs.static.hf.space/tools.html> for more details.

### Model List

Here are the different models supported, note that they are grouped by available memory on the Flipper One. Note: some models run on NPU, and some on CPU. The default models should run faster (either less active params, runs on NPU, or both). Note Chinese models are not currently supported yet. You can run a lower tier model if you want (ex. if you have 16 GB and decide to run model for 8 GB tier), but this is generally not recommended due to improved performance on higher tier models.

#### 4 GB Models

Here are the options for the "default model" (the faster one you talk to initially):

1. LFM3-1.7b: <https://huggingface.co/espressocheese/flipper-one-assistant-lfm3-1.7b> This is entirely a CPU-based model with no support for NPU yet.
1. UNSURE: Gemma 4 E2B: <https://huggingface.co/espressocheese/flipper-one-assistant-gemma-4-e2b> This one may not fit on the 4 GB Flipper at 4 bit quantization. This would hopefully run on the NPU, if it fits.

Here is the option for the "escalation model". It will run on the CPU, and is intended for experimental purposes:

1. EXPERIMENTAL: Dory: <https://huggingface.co/espressocheese/flipper-one-assistant-dory-1.0-4b> Expect slower responses. Accuracy is unknown at this point.

#### 8 GB Models

Here are the options for the "default model":

1. LFM 2.5-1.2B: <https://huggingface.co/espressocheese/flipper-one-assistant-lfm2.5-1.2b> This model is ultra light, estimated to be able to run on the NPU.
1. Granite 4.1 3B: <https://huggingface.co/espressocheese/flipper-one-assistant-granite-4.1-3b> This model is a little heavier, but it still runs on the NPU.
1. Gemma 4 E2B: <https://huggingface.co/espressocheese/flipper-one-assistant-gemma-4-e2b> Run location is TBD.

Here are the options for the "escalation model":

1. EXPERIMENTAL: Dory: <https://huggingface.co/espressocheese/flipper-one-assistant-dory-1.0-4b> Expect slower responses. Accuracy is unknown at this point.
1. Gemma E4B: <https://huggingface.co/espressocheese/flipper-one-assistant-gemma-4-e4b> Runs on the CPU because there's not enough memory to run on NPU.

#### 16 GB Models

Here are the options for the "default model":

1. Gemma 4 E2B: <https://huggingface.co/espressocheese/flipper-one-assistant-gemma-4-e2b> Runs well on NPU for fast inference.
1. Gemma 4 E4B: <https://huggingface.co/espressocheese/flipper-one-assistant-gemma-4-e4b> Is slower than E2B, but delivers better performance.

Here are the options for "escalation models":

1. Inkling 2 Mini: <https://huggingface.co/espressocheese/flipper-one-assistant-inkling-2-mini-gguf> An extremely experimental model, but considered popular, therefore worth trying.
1. Gemma 4 A4B: Will be added as unlooped alternative to Inkling 2 Mini.
