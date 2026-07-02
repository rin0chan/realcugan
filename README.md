# RealCUGAN-ncnn-webassembly
[中文](https://github.com/hanFengSan/realcugan-ncnn-webassembly/blob/main/README_CN.md)

This project uses Web Assembly technology to run the Real-CUGAN model based on ncnn. 

[Real-CUGAN](https://github.com/bilibili/ailab/tree/main/Real-CUGAN) is an AI super resolution model for anime images, trained in a million scale anime dataset, using the same architecture as Waifu2x-CUNet. It supports 2x\3x\4x super resolving. For different enhancement strength, now 2x Real-CUGAN supports 5 model weights, 3x/4x Real-CUGAN supports 3 model weights.

The code implementation deeply refers to [realcugan-ncnn-vulkan](https://github.com/nihui/realcugan-ncnn-vulkan) and [ncnn-webassembly-nanodet](https://github.com/nihui/ncnn-webassembly-nanodet).

# Usage
This repository includes prebuilt static assets. Deploy the `web/` directory directly.

iOS: is not currently supported.

Android: please open in a browser app.

PC/Mac/Linux: recommend using the latest version of Chrome or Firefox.

# Cloudflare deployment
## Pages
1. Connect this repository in Cloudflare Pages.
2. Leave the build command empty.
3. Set the build output directory to `web`.

`web/_headers` already includes the response headers required by threaded WASM:

```txt
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

## Workers Static Assets
This repository also includes `wrangler.toml` and `src/worker.js`. To deploy with Workers:

```shell
npx wrangler deploy
```

The Worker serves static assets from `web/` and uses `run_worker_first = true` to add the same COOP/COEP headers to every response.

# How to build
 1. Install [emscripten](https://github.com/emscripten-core/emscripten):
 ```shell
 git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
./emsdk install 3.1.13
./emsdk activate 3.1.13

source emsdk/emsdk_env.sh # or add it to .zshrc etc.
```
2. build:
```shell
git clone https://github.com/hanfengsan/realcugan-ncnn-webassembly.git
cd realcugan-ncnn-webassembly

git submodule update --init --recursive
sh build.sh

go run local_server.go
```
open in brower: http://localhost:8000

If `fmt/` or `ncnn/` is not checked out by the submodule command, fetch them manually:

```shell
git clone https://github.com/fmtlib/fmt.git fmt
git clone https://github.com/Tencent/ncnn.git ncnn
```

Recent `fmt` versions require `fmt/format.h` for `fmt::format`; this fork already includes that compatibility fix.
