# AGENTS.md

本文件为在此仓库中工作的 AI 代理提供项目上下文与约定。

## 项目概览

`audio-cpp-rs` 是把 C++ 音频推理框架 [audio.cpp](https://github.com/0xShug0/audio.cpp) 封装为 Rust 库的项目。目标是**共享 C++ 运行时实现**，而非重写。

工作区（resolver = 3，edition 2024）：

- **`audio-cpp-sys/`** — 底层 FFI crate。`build.rs` 负责全部本地构建：
  1. CMake + **Ninja** 构建上游 `engine_runtime` 静态库（submodule at `audio-cpp-sys/audio.cpp`）；
  2. `cc` 编译 C shim（`capi.h` / `capi.cpp`）；
  3. `bindgen` 生成绑定，输出到 `OUT_DIR/bindings.rs`，由 `src/lib.rs` 用 `include!` 引入。
- **`audio-cpp/`** — 高层安全封装 crate（Registry / Model / Session，离线 + 流式，
  类型化请求与 serde 类型，见 `audio-cpp/README.md`）。

`links = "audio-cpp"` 声明在 `audio-cpp-sys/Cargo.toml`，防止同一程序出现两份本地运行时。

## 关键约束

### 1. 上游源码以 git submodule 引入
`audio-cpp-sys/audio.cpp` 是 git submodule（`.gitmodules` → `https://github.com/0xShug0/audio.cpp.git`），
**内容不入库**。克隆本项目后必须执行 `git submodule update --init --recursive` 补齐。
任何操作都不应假定该目录存在且保持内容；不要在编辑 `git` 版本历史时删除/改动它。
`build.rs` 会在启动时断言其存在（`audio.cpp/CMakeLists.txt`），缺失时报错提示。

### 2. C ABI 边界不可破坏
跨 C/Rust 的契约全部定义在 `audio-cpp-sys/capi.h`。修改结构或语义时，必须**同步修改**：
- `capi.h`（声明）、`capi.cpp`（实现）、build.rs bindgen allowlist（`audiocpp_.*`）；
- 高层 `audio-cpp` crate 的消耗代码；
- `bindings.docsrs.rs`（docs.rs 预生成绑定：改 `capi.h` 后本地完整构建一次，
  把 `target/debug/build/audio-cpp-sys-*/out/bindings.rs` 拷回；否则下次发布的
  docs.rs 文档与新 ABI 脱节）。

约定：结构化数据走 JSON 字符串；音频走 `float*`；返回值为非 NULL 的 `char*`/`float*`/句柄必须用对应 `free()` 释放；异常在 shim 内捕获为错误码 + `audiocpp_last_error()`。

### 3. 注释语言
项目约定中文注释。`capi.h`、`capi.cpp`、`build.rs`、Cargo.toml 的说明性注释为中文；代码本身保持原有语言（C++/Rust）。

### 4. 构建环境（win32）
- 工具：PowerShell 7（`pwsh`）、CMake、Ninja（build.rs 强制 `generator("Ninja")`）、MSVC 或 GCC/Clang、bindgen 需要 clang 与 MSVC `INCLUDE` 环境。
- **中文乱码约定**：本机 pwsh 的 `[Console]::OutputEncoding` 默认是系统代码页（936/GB2312），而 opencode 等工具读 pwsh 输出时按 UTF-8 解码——含中文的命令输出（如 `git log`、`rg`、`cargo` 的警告、`Get-Content`、`Get-ChildItem`）会乱码。**执行含中文输出的命令前**，先设置 UTF-8（四行都设，`$PSStyle.OutputRendering='PlainText'` 可避免 pwsh 7 的 ANSI 样式在管道时干扰编码）：
  ```powershell
  [Console]::OutputEncoding = [System.Text.Encoding]::UTF8
  [Console]::InputEncoding = [System.Text.Encoding]::UTF8
  $OutputEncoding = [System.Text.Encoding]::UTF8
  $PSStyle.OutputRendering = 'PlainText'
  ```
  也可把上述四行写入 pwsh profile（`$PROFILE`）让所有会话自动生效；`Get-Content` 读中文文件建议加 `-Encoding UTF8`。
- 构建命令：
  - `cargo build`（默认 `core-models` + CPU）
  - `cargo build --features full-models,openmp`
  - 验证：从仓库根目录运行 `cargo check` / `cargo build`。build.rs 有 `BUILD_DEBUG=1` 调试日志。

### 5. feature → audio.cpp 映射
| Cargo feature | CMake 选项 |
|---|---|
| `core-models`（默认） | `AUDIOCPP_MODEL_SET=core` |
| `full-models` | `AUDIOCPP_MODEL_SET=full` |
| `custom-models` | `AUDIOCPP_MODEL_SET=custom`（与 `model-*` feature / `AUDIOCPP_MODELS` 取并集） |
| `model-<族>`（40+ 个） | custom 并集中的一项（build.rs 扫描 `CARGO_FEATURE_MODEL_*` 自动映射，无需改 build.rs） |
| `prebuilt` | 启用预编译自动下载（tag 默认 `v{version}`，见预编译节） |
| `cuda` | `ENGINE_ENABLE_CUDA=ON`（与 `hip` 互斥，build.rs 已硬校验） |
| `hip` | `ENGINE_ENABLE_HIP=ON` |
| `vulkan` | `ENGINE_ENABLE_VULKAN=ON` |
| `metal` | `ENGINE_ENABLE_METAL=ON`（Apple 默认；非 Apple 可用 `AUDIOCPP_FORCE_METAL=1` 强制） |
| `openmp` | `ENGINE_ENABLE_OPENMP=ON`（同步 `GGML_OPENMP`；crt-static 下强制关闭） |
| `native` | `ENGINE_ENABLE_NATIVE_CPU=ON` |

### 6. 发布 / 标签 / Release 操作需显式授权
AI 代理**不得擅自**执行以下“对外发布”类操作，除非用户在对话中**明确命令**：
- 发布到 crates.io（`cargo publish`）；
- 创建 / 删除 GitHub Release（含 `gh release create` / `delete` / `upload`）；
- 创建 / 删除 / 推送 git tag（含 `git tag`、`git push --delete <tag>`，以及 `gh release create` 顺带建出的 tag）。
以上操作多为**不可逆**（crates.io 版本无法撤回；tag / release 直接决定预编译资产的寻址与下游消费端），
即便推断“应该”这么做（如版本号已变、需要发布预编译资产等），代理也必须先停下、向用户确认，
由用户决定是否执行。预编译资产归属哪个 release / tag 以用户指定为准，代理不得自行拍板。

## audio.cpp 升级检查清单

每次把 `audio-cpp-sys/audio.cpp` submodule 更新到上游新 commit 后，按下表顺序审查，缺一不可：

0. **切换工作树（先做）**：submodule 是 detached HEAD，`git pull --ff-only` 不适用且会留下
   半更新工作树 + `index.lock`。正确做法：
   `git -C audio-cpp-sys/audio.cpp fetch origin && git -C audio-cpp-sys/audio.cpp reset --hard origin/main`
   （文件多时可能数分钟，需耐心等完）；随后核对 `git -C audio-cpp-sys/audio.cpp log -1`
   与父仓库 `git ls-tree HEAD audio-cpp-sys/audio.cpp` 一致。
1. **定位 diff**：`git -C audio-cpp-sys/audio.cpp diff <旧commit>..HEAD --stat`，先看整体改动面。
   计数口径三件事要分别核：`audiocpp_add_model` 的 **target** 数、`make_*_loader` 的
   **去重 loader 名**数、`model_specs/*.json` 的 **spec** 数。自 `cc21c9ea` 起
   「loader 数 = spec 数」不再恒成立（`earshot_vad` 为无 spec 的手写 loader）：
   新增此类族时除了同步 `ModelFamily`，还要在 `scripts/gen-models-doc.ps1` 的
   `$specless` 表补登记，否则 `docs/models.md` 会静默漏族。
   另：升级后务必确认 submodule **工作树**已切到新 commit
   （`git -C audio-cpp-sys/audio.cpp log -1` 与父仓库 `git ls-tree HEAD audio-cpp-sys/audio.cpp`
   一致，`git status` 不应长期挂 ` M audio-cpp-sys/audio.cpp`）——只改指针不切工作树时，
   构建验证跑的是旧源码，结论无效。
2. **新增模型 loader → 同步 `ModelFamily`**：查 `audio.cpp/CMakeLists.txt` 是否新增
   `make_*_loader`。有则同步 `audio-cpp/src/types.rs`：`ModelFamily` 枚举（`as_str()`
   返回的字符串须与上游 loader 族名一致）+ `from_path()` 关键词表 + Cargo.toml 新增
   `model-*` feature（如适用）。若只是现有 loader 的行为/选项变化（如 dots_tts 新增
   edit 推理），枚举无需动，但需评估高层类型/示例是否要暴露新能力。
   无论新增还是改名 loader 族，都要重跑 `pwsh -File scripts/gen-models-doc.ps1`
   刷新 `docs/models.md`，并在 `scripts/model-desc-zh.tsv` 补/改对应中文简介。
3. **C ABI 边界**：capi.cpp 只依赖 5 个头（`engine/framework/core/backend.h` /
   `engine/framework/io/json.h` /
   `engine/framework/runtime/{model,registry,session}.h`）。diff 这些头文件：
   公共 API（session/request/types/registry）改了就要同步 capi.h / capi.cpp / build.rs
   bindgen allowlist（`audiocpp_.*`）。新增异常类型必须派生自 `std::exception`
   （shim 统一 `catch (const std::exception&)` 转 `audiocpp_last_error`）；上游新增的
   `engine::runtime::CapacityError`（请求过大应归 400 而非 500）按需在 shim 里映射。
   新 loader 须确认其 session 自持资产（`shared_ptr`），否则高层 `Session` 独立于
   `Model` 存活的保证不成立（见 `audio-cpp/src/lib.rs` 资源生命周期节）。
4. **请求/响应 JSON 结构**：上游 `app/server/runtime.cpp` 或模型 `request.cpp` 新增
   task 类型 / 选项键 / 输出字段时，检查 C ABI `dump_task_result` / `dump_stream_event`
   / `dump_audio_buffer` 是否要补字段，以及高层 `types.rs` 的 serde 结构（两端 serde
   均向后兼容，未知字段忽略，但新增字段要显式加）。
5. **构建验证（必跑）**：
   - `cargo fmt --all -- --check`——CI 卡得最频繁的一项，示例里换行/长行经常不过；
   - `cargo build --workspace`——验证 shim 对新引擎编译链接通过。build.rs 已跟踪
     submodule HEAD 指针会自动触发重编；若输出仍是 0.x 秒未重编，说明跟踪失效需排查；
   - 涉及后端/模型行为变化时按需跑相关示例验证。
6. **预编译资产**：`metadata.json.audio_commit` 与 submodule HEAD 不一致会强制回落
    源码构建（预编译自动下载被跳过），下游自动退化为源码构建即可，无需代理干预。
    `.github/workflows/prebuilt-audio-cpp.yml` **仅**在推送 `v*` tag 或手动
    `workflow_dispatch` 时构建并上传预编译资产（main 开发期推送**不**触发，submodule
    指针变动也不会触发）。因此「升级 submodule 后重新发布预编译资产」属于第 6 节
    定义的**发布 / Release 操作**，必须由用户显式下达发布命令才处理，代理不得擅自
    触发或执行。已在“已知状态”记录的验证结论随版本变化需复核。

## 当前状态

- 当前 submodule HEAD = `25e6834a`（origin/main，`5266669b` 之后 138 个提交；工作树与父仓库 gitlink 已核对一致，gitlink 更新已暂存待提交）。
- crate 版本 **0.11.0**（workspace 统一；crates.io 已发布最新为 0.10.0，本版本未发布）。
- loader 族计数：CMake target **169** / 去重 loader 名 **180** / spec 文件 **178**（`earshot_vad`、`earshot2_vad` 无 spec）。
- **`25e6834a` 升级审查要点**：新增 13 族（`ace_music` / `dbs` / `dialogue_sidon2` /
  `fish_atd` / `fish_realtime` / `gigaam_vad` / `haru` / `irodori_tts_v5` /
  `longcat_audiodit2` / `magenta_realtime_3` / `overtone` / `redimnet` / `wespeaker`），
  已在 `types.rs` / 两处 Cargo.toml / `model-desc-zh.tsv` / `docs/models.md` 同步。
  `fish_atd` 与 `fish_realtime` 共享 CMake target `fish_realtime`，`redimnet`/`wespeaker`
  为 `speaker_encoders` 的 alias；`from_path()` 须用 `mini-atd` 前置命中 ATD 权重名。
  C ABI **无签名改动**（`backend.h` 加自由函数、`options.h` 加 `MemorySaverLevel`、
  `partial_text.h` 删未用声明，`task_vocabulary`/`errors.h`/`spec_backed_model.h` 零改动；
  末提交把各模型 session 错误改 `InvalidRequestError`→400 不经 shim 签名），
  `bindings.docsrs.rs` 无需重拷。详见 `docs/upgrade-history.md`。
- **逐条升级历史（32 条）与历史里程碑**：见 `docs/upgrade-history.md`。新增升级记录写进该文件，
  不要把长内容堆回本文件。

## 常用命令速查
```bash
git submodule update --init --recursive                                  # 补齐 audio-cpp-sys/audio.cpp（克隆后必需）
git -C audio-cpp-sys/audio.cpp fetch origin                               # 拉取上游（submodule 是 detached HEAD）
git -C audio-cpp-sys/audio.cpp reset --hard origin/main                   # 切换工作树到最新（不要用 pull --ff-only）
git -C audio-cpp-sys/audio.cpp diff <旧commit>..HEAD --stat                # 升级审查：定位改动面
cargo build -p audio-cpp-sys                                              # 单独构建底层
BUILD_DEBUG=1 cargo build                                                 # 调试构建脚本
AUDIOCPP_PREBUILT_DIR=<预编译目录> cargo build                            # 跳过 CMake，直接用预编译静态库
pwsh -File scripts/gen-models-doc.ps1                                     # 由上游 model_specs 重新生成 docs/models.md（升级 submodule 后）
```
