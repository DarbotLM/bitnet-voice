---
title: VibeVoice ASR on Windows
---

# VibeVoice ASR on Windows

[DarbotLM/bitnet-voice](https://github.com/DarbotLM/bitnet-voice) builds two local
CPU speech recognition tools. Use `asr_infer.exe` for one recording or
`asr_stream_server.exe` to process multiple recordings with the same loaded models.

## Build the tools

Install Git, CMake, Ninja and LLVM-MinGW for Windows x64. Put their binary
directories on PATH, then run these commands in PowerShell.

```powershell
git clone --recurse-submodules https://github.com/DarbotLM/bitnet-voice.git
Set-Location bitnet-voice
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ "-DCMAKE_POLICY_VERSION_MINIMUM=3.5" -DBUILD_SHARED_LIBS=OFF -DLLAMA_CURL=OFF "-DCMAKE_EXE_LINKER_FLAGS=-static"
cmake --build build --target asr_infer asr_stream_server --parallel 6
```

## Transcribe a WAV file

Download both files from [Microsoft VibeVoice-ASR-BitNet](https://huggingface.co/microsoft/VibeVoice-ASR-BitNet/tree/main)
to `models/vibeasr` inside the checkout. The following command uses both of
their filenames. Replace `recording.wav` with the path to your recording.

```powershell
$encoder = 'models/vibeasr/vibeasr-vae-encoder-i8_s.gguf'
$decoder = 'models/vibeasr/vibeasr-lm-i2_s-embed-q6_k.gguf'
.\build\bin\asr_infer.exe --vae-model $encoder --lm-model $decoder --audio recording.wav -t 4 --greedy
```

To reuse the loaded models, start `asr_stream_server.exe` with the same model
arguments and omit `--audio`. Wait for `---READY---`, then send one file path
per line. Each response ends with `---END---`. Send `EXIT` to stop the server.

## Use Gen-Audio

Set `$env:GEN_AUDIO_BITNET_HOME = (Get-Location).Path` in the BitNet checkout,
then start [Gen-Audio](https://github.com/DarbotLM/gen-audio) from the same shell.
In Studio, open **Closed captions**, select **BitNet**, and choose
**Check with BitNet Voice**. Local Cargo builds also discover the runtime
in a sibling `bitnet-voice` checkout.

See the [project README](https://github.com/DarbotLM/bitnet-voice#readme) for
model formats, benchmarks and other platforms.
