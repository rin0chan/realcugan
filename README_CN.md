# RealCUGAN-ncnn-webassembly
本项目使用Web Assembly技术，基于ncnn运行Real-CUGAN模型。目前只能使用CPU进行计算，在浏览器本地完成图片处理。

[Real-CUGAN](https://github.com/bilibili/ailab/tree/main/Real-CUGAN) 是一个使用百万级动漫数据进行训练的，结构与Waifu2x兼容的通用动漫图像超分辨率模型。它支持2x\3x\4x倍超分辨率，其中2倍模型支持4种降噪强度与保守修复，3倍/4倍模型支持2种降噪强度与保守修复。

代码实现上深度参考了nihui大佬的[realcugan-ncnn-vulkan](https://github.com/nihui/realcugan-ncnn-vulkan)和[ncnn-webassembly-nanodet](https://github.com/nihui/ncnn-webassembly-nanodet)

# 使用
本仓库已经包含构建后的静态文件，可以直接部署 `web/` 目录。

目前不支持iOS，Android请在独立浏览器内打开，PC推荐使用最新版本的Chrome或Firefox。

# Cloudflare部署
## Pages
1. 在Cloudflare Pages连接本仓库。
2. Build command留空。
3. Build output directory填写 `web`。

`web/_headers` 已经配置了浏览器线程版WASM所需的响应头：

```txt
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

## Workers Static Assets
本仓库也包含 `wrangler.toml` 和 `src/worker.js`。如果使用Workers部署，运行：

```shell
npx wrangler deploy
```

Worker会从 `web/` 服务静态文件，并通过 `run_worker_first = true` 为所有响应补上同样的COOP/COEP头。

# How to build
 1. 安装[emscripten](https://github.com/emscripten-core/emscripten)
 ```shell
 git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
./emsdk install 3.1.13
./emsdk activate 3.1.13

source emsdk/emsdk_env.sh # 或者添加到.zshrc等地方
```
2. 构建项目:
```shell
git clone https://github.com/hanfengsan/realcugan-ncnn-webassembly.git
cd realcugan-ncnn-webassembly

git submodule update --init --recursive
sh build.sh

go run local_server.go
```
然后打开: http://localhost:8000

如果子模块没有拉出 `fmt/` 或 `ncnn/`，可以手动执行：

```shell
git clone https://github.com/fmtlib/fmt.git fmt
git clone https://github.com/Tencent/ncnn.git ncnn
```

新版 `fmt` 需要包含 `fmt/format.h` 才能使用 `fmt::format`，本仓库已经做了这个兼容修复。
