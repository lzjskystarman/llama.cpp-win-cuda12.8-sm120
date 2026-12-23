# llama.cpp Windows x64 · CUDA 12.8 · `sm_120a`

非官方、未签名的 llama.cpp Windows 预编译构建，面向使用 CUDA 12.x 的 NVIDIA Blackwell 显卡（例如 RTX 5060 Laptop，计算能力 12.0）。

> Unofficial, unsigned Windows x64 build of llama.cpp compiled with CUDA Toolkit 12.8.0 for Blackwell `sm_120a`. It is not affiliated with or endorsed by the llama.cpp maintainers or NVIDIA.

## 为什么有这个构建

在整理本包时（2026-12-23），llama.cpp 官方 Release 的 Windows CUDA 下载项是 CUDA 12.4 与 CUDA 13.x 两条路线。CUDA 12.8 是首个原生支持 Blackwell 的 CUDA，而 CUDA 13.x 有更高的驱动门槛。本包为已经能使用 CUDA 12.8、但不想切换到 CUDA 13.x 的 Windows/Blackwell 用户提供一个未经源码修改的替代构建。

这不是对“CUDA 13 有 bug”的确认，也没有与官方 CUDA 13.x 构建做性能或稳定性对比。若官方最新构建已经满足需求，优先使用官方构建。

- 项目主页：<https://github.com/ggml-org/llama.cpp>
- 上游 Release：<https://github.com/ggml-org/llama.cpp/releases>

## 下载与快速开始

从本仓库的 **Releases** 下载 `llama-7d7f028-windows-x64-cuda12.8-sm120.zip`。压缩包包含完整构建输出、本说明、上游许可证和逐文件校验值；不包含模型文件。

```powershell
# 可选：核对下载的压缩包，值同时写在仓库的 SHA256SUMS.txt 中
Get-FileHash .\llama-7d7f028-windows-x64-cuda12.8-sm120.zip -Algorithm SHA256

Expand-Archive .\llama-7d7f028-windows-x64-cuda12.8-sm120.zip -DestinationPath .
cd .\llama-7d7f028-windows-x64-cuda12.8-sm120

# 查看版本及 CUDA 设备
.\llama-cli.exe --version
.\llama-bench.exe --list-devices

# 模型自备；--n-gpu-layers 可按显存调整，也可先用 --help 查看当前版本支持的参数
.\llama-cli.exe -m C:\models\your-model.gguf --n-gpu-layers 99
```

请先完整解压，不要把单个 `.exe` 拿出目录运行：这是 `BUILD_SHARED_LIBS=ON` 的构建，可执行文件依赖同目录的 `*-impl.dll`、`llama.dll`、`ggml*.dll` 等文件。

## 运行环境要求

| 项目 | 要求 |
|---|---|
| 操作系统 | Windows x64 |
| GPU | NVIDIA Blackwell，`sm_120` 系列；本包直接为 RTX 5060 Laptop 编译和验证 |
| NVIDIA 驱动 | 必须支持 CUDA 12.8 与 `sm_120`；本机验证驱动为 **591.86**，未测试更低版本 |
| CUDA 运行时 | 需要 CUDA 12.8 的 `cudart64_12.dll`、`cublas64_12.dll`、`cublasLt64_12.dll` |
| MSVC 运行时 | 需要 x64 的 `MSVCP140.dll`、`VCRUNTIME140.dll`、`VCRUNTIME140_1.dll`、`VCOMP140.dll`（最新版 Microsoft Visual C++ x64 Redistributable 通常已包含） |
| 模型 | 自备 GGUF 模型，本仓库不包含任何模型权重 |

### 随包与未随包的运行库

- **已随包：** `cudart64_12.dll`，取自 CUDA Toolkit 12.8.0，文件版本 `6.14.11.12080`。
- **未随包：** `cublas64_12.dll` 和 `cublasLt64_12.dll`。`ggml-cuda.dll` 直接导入 `cublas64_12.dll`，后者还依赖 `cublasLt64_12.dll`；它们来自 CUDA Toolkit 12.8，体积很大，本包不复制它们。
- 在本机验证时，`D:\app\cudatoolkit\bin` 位于 `PATH`，因此 cuBLAS 从已安装的 CUDA Toolkit 12.8.0 解析。其他机器请安装 CUDA Toolkit 12.8，或确保匹配版本的上述 DLL 位于 `PATH` 或可执行文件旁。只复制本包到一台没有 CUDA Toolkit/cuBLAS 的机器上，可能出现缺少 DLL 的错误。
- `nvcuda.dll` 来自 NVIDIA 显示驱动；MSVC 运行库也不随包分发。

## 构建来源与可追溯性

| 项目 | 值 |
|---|---|
| 上游仓库 | `ggml-org/llama.cpp` |
| 对应上游提交 | `7d7f0287530bc8981690f361d8c1627dbae1c99a` |
| 提交时间 | 2026-11-08 14:49:06 UTC |
| 提交标题 | `mtmd: refactoring: remove clip.h, consolidate code into mtmd (#31865)` |
| 源码状态 | 未修改上游源码；从 GitHub `master` 源码快照构建 |
| 构建时间 | 2026-11-09 16:12（UTC+08:00）左右 |
| 二进制自报版本 | `0.9.0-dev (build 0, commit unknown)` |

说明：源码快照中没有 `.git`，所以二进制无法自报 commit。上面的提交由源码文件时间戳（与该提交时间一致）以及以下文件的本机 Git blob SHA 与 GitHub 上游该提交逐一比对确认：`CMakeLists.txt`、`include/llama.h`、`src/llama.cpp`、`src/llama-model.cpp`、`ggml/src/ggml-cuda/CMakeLists.txt`。发布标签 `cuda12.8-sm120-7d7f028` 指向本发布文档及校验值的提交，不表示上游存在同名标签。

## 实际工具链

以下信息来自 Visual Studio Installer 查询、`nvcc --version`、CUDA Toolkit `version.json`、CMake 缓存及编译产物，而不是仅根据安装界面推断。

| 工具 | 实际版本 |
|---|---|
| CUDA Toolkit | **12.8.0**（`version.json`: `cuda.version = 12.8.0`；不是 12.8.1 或 12.8.2） |
| NVCC | `V12.8.61`，`Build cuda_12.8.r12.8/compiler.35404655_0` |
| CUDA 路径 | `CUDA_PATH=D:\app\cudatoolkit`（自定义目录） |
| 编译器 | **MSVC 19.44.35229.0**；工具集目录 `MSVC\14.44.35207` |
| Visual Studio | Visual Studio Build Tools 2026 `18.11.12328.437`（安装版本 `18.11.3`） |
| CMake | `4.3.1-msvc1`（Build Tools 自带） |
| Ninja | `1.13.2` |
| Windows SDK | 已安装头文件版本 `10.0.26100.0` |
| 构建配置 | `Release`，x64，Ninja 生成器，动态 C/C++ 运行库（`/MD`） |

安装界面勾选的“使用 C++ 的桌面开发”、CMake 工具、Windows SDK、AddressSanitizer 和 vcpkg 等组件并不都参与最终二进制。实际参与构建的是上表列出的工具链；Release 产物未启用 AddressSanitizer，构建缓存也未使用 vcpkg。

## 关键构建配置

下列值摘自构建目录的 `CMakeCache.txt` 与 `build.ninja`。

| CMake 变量 | 值 | 含义 |
|---|---|---|
| `CMAKE_BUILD_TYPE` | `Release` | 优化发布构建 |
| `CMAKE_GENERATOR` | `Ninja` | 命令行 Ninja 构建 |
| `CMAKE_CUDA_COMPILER` | `D:/app/cudatoolkit/bin/nvcc.exe` | CUDA 12.8.0 |
| `CMAKE_CUDA_ARCHITECTURES` | `120` | 实际 NVCC 参数为 `--generate-code=arch=compute_120a,code=[compute_120a,sm_120a]` |
| `GGML_CUDA` | `ON` | 启用 CUDA 后端 |
| `GGML_CUDA_FA` | `ON` | 启用 CUDA Flash Attention 构建选项 |
| `GGML_CUDA_GRAPHS` | `ON` | 启用 CUDA graphs |
| `GGML_CUDA_FORCE_CUBLAS` / `GGML_CUDA_FORCE_MMQ` | `OFF` / `OFF` | 不强制特定矩阵乘法路径 |
| `GGML_CUDA_COMPRESSION_MODE` | `size` | 压缩嵌入的 CUDA 代码 |
| `BUILD_SHARED_LIBS` | `ON` | 生成并依赖 DLL |
| `GGML_BACKEND_DL` | `OFF` | 后端不是运行时单独加载的插件集合 |
| `GGML_NATIVE` | `ON` | CPU 后端针对构建机 CPU 优化，详见限制 |
| `GGML_OPENMP` / `GGML_LLAMAFILE` | `ON` / `ON` | 启用 OpenMP 与相关 CPU 内核 |
| `LLAMA_BUILD_TOOLS` / `LLAMA_BUILD_SERVER` / `LLAMA_BUILD_TESTS` / `LLAMA_BUILD_EXAMPLES` | 均为 `ON` | 因而包内含工具、服务端和测试可执行文件 |

参考重建步骤（根据缓存还原的等价配置，不是上游脚本；未在干净环境重新执行）：

```powershell
# 在 “x64 Native Tools Command Prompt for VS” 中，并安装 CUDA Toolkit 12.8.0 / CMake / Ninja
cmake -S <llama.cpp-source-at-7d7f028> -B build -G Ninja `
  -DCMAKE_BUILD_TYPE=Release `
  -DCMAKE_CUDA_COMPILER="$env:CUDA_PATH\bin\nvcc.exe" `
  -DCMAKE_CUDA_ARCHITECTURES=120 `
  -DBUILD_SHARED_LIBS=ON -DGGML_CUDA=ON -DGGML_CUDA_FA=ON `
  -DGGML_CUDA_GRAPHS=ON -DGGML_CUDA_COMPRESSION_MODE=size `
  -DGGML_NATIVE=ON -DGGML_OPENMP=ON -DGGML_LLAMAFILE=ON `
  -DLLAMA_BUILD_TOOLS=ON -DLLAMA_BUILD_SERVER=ON `
  -DLLAMA_BUILD_TESTS=ON -DLLAMA_BUILD_EXAMPLES=ON
cmake --build build --config Release --parallel
```

要获得可在更广泛 CPU 上分发的通用包，建议自行把 `GGML_NATIVE` 改为 `OFF` 并选择基线指令集；本发布物保持作者本机构建的原始状态。

## 已做验证

验证范围仅限构建产物识别、CUDA 二进制检查和设备枚举；没有提供模型，因此没有做推理正确性、速度、长上下文、并发或稳定性测试。

| 检查 | 观察结果 |
|---|---|
| `llama-cli.exe --version` | 打印 `version: 0.9.0-dev (build 0, commit unknown)` 与 `built with MSVC 19.44.35229.0 for Windows AMD64` |
| `llama-bench.exe --list-devices` | CUDA 后端初始化成功；`CUDA0: NVIDIA GeForce RTX 5060 Laptop GPU (8150 MiB, 7033 MiB free)`；日志报告计算能力 12.0 |
| `cuobjdump --list-elf ggml-cuda.dll` | 列出 **147** 个内嵌 ELF/cubin，名称为 `ggml-cuda.*.sm_120a.cubin`；不是仅靠旧架构 PTX JIT |
| `dumpbin /dependents ggml-cuda.dll` | 除系统/MSVC/ggml 库外，直接依赖 `cudart64_12.dll`、`cublas64_12.dll`、`nvcuda.dll` |
| `dumpbin /dependents cublas64_12.dll` | 依赖 `cublasLt64_12.dll`（这是未随包的 cuBLAS 所需文件） |
| 两个原始目录对比 | `build\bin` 与 `D:\app\LLMai\bin` 共有的 98 个文件 SHA-256 全部相同；后者仅多出 `cudart64_12.dll`，整理时以后者为源 |
| 签名检查 | 抽查的 `llama-cli.exe`、`llama-server.exe`、`ggml-cuda.dll` 均为 `NotSigned` |

**未验证：**真实模型加载/生成、perplexity、`llama-bench` 吞吐或延迟、`llama-server` HTTP 服务、视觉/音频投影工具、测试套件、其他显卡或其他驱动版本。欢迎在 Issues 中补充带完整环境的测试结果，但请勿把本包描述为经过广泛生产验证。

## 校验值

- 仓库 `SHA256SUMS.txt`：发布压缩包的 SHA-256。
- 仓库 `checksums/SHA256SUMS-binaries.txt`：压缩包内 99 个原始构建文件的逐文件 SHA-256（同一文件也放在压缩包根目录）。
- PowerShell 核对全部文件（在解压目录运行）：

```powershell
Get-Content .\SHA256SUMS-binaries.txt | ForEach-Object {
  $expected, $name = $_ -split '  ', 2
  $actual = (Get-FileHash -Algorithm SHA256 -LiteralPath $name).Hash.ToLowerInvariant()
  if ($actual -ne $expected) { throw "SHA-256 mismatch: $name" }
}
'All bundled binaries match.'
```

## 已知限制

- **仅面向 Blackwell `sm_120a`**。CUDA 代码只包含该架构；其他 GPU 不在本次构建目标内。
- **CPU 后端针对本机优化（`GGML_NATIVE=ON`）**。在缺少对应指令集的旧 CPU 上可能无法启动或不适合作为通用 x64 包。
- **不是完全自包含运行时**。cuBLAS/cuBLASLt 与 VC++ 运行库需由用户环境提供，见上文。
- **非官方且未签名**。Windows SmartScreen 可能提示未知发布者。请核对 SHA-256；介意时可依据上游源码和本页配置自行重建。
- **保留完整构建输出**。除常用工具外还包括上游测试程序和实验性工具，不代表它们都适合日常使用。
- **并非可复现构建证明**。不同工具链版本、路径和 CPU 特性可能产生不同二进制。二进制中的断言/诊断字符串包含构建时源路径 `D:\app\llama.cpp\llama.cpp-master`（发布前扫描未发现 Windows 用户名或 `C:\Users` 路径），但未做 `/pathmap` 消毒。
- **维护范围有限**。上游更新快；本仓库只归档这一份已构建和核对过的产物，不承诺逐版本跟进。

## 许可证与免责声明

llama.cpp 以 MIT License 发布，原始许可证文本见 [LICENSE](LICENSE)。本包未修改其源码。`cudart64_12.dll` 是 NVIDIA CUDA Toolkit 的运行时分发文件，适用 NVIDIA 的许可条款而非 MIT；详见 [CUDA_NOTICE.md](CUDA_NOTICE.md)。本包不包含 cuBLAS、cuBLASLt、MSVC 运行库或任何模型。

本仓库是独立非官方归档，与 ggml-org、llama.cpp 维护者及 NVIDIA 无隶属或背书关系。软件按“现状”提供，不附带任何明示或暗示担保；使用风险由使用者自行承担。
