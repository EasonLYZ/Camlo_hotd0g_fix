# Camlo · hotd0g build recipe

维护者 / Maintainer：**EasonLYZ**（hotd0g 直写通道与 Camlo 的融合、真机验证、版本发布）


把 [lostfnm/hotd0g](https://github.com/lostfnm/hotd0g) 的沙盒通道接进 [Kianuni/Camlo](https://github.com/Kianuni/Camlo)，
并用 GitHub Actions 在 macOS runner 上编出可自签的 IPA。

**本仓库不含原创漏洞研究，也不分发上游完整源码。** 所有利用代码来自 hotd0g，壁纸引擎与 App 来自 Camlo；
这个仓库的产出只有三样胶水：ObjC 适配层、Swift 路由改动、CI 构建脚本。

---

## 上游与归属

| 项目 | 作者 | 许可 | 在本仓库中的形态 |
| --- | --- | --- | --- |
| [Kianuni/Camlo](https://github.com/Kianuni/Camlo) | Kianuni | GPL-3.0 | 构建时 `git clone` 拉取，不在此仓库内分发；仅附带 2 个被修改文件与它们的 diff |
| [lostfnm/hotd0g](https://github.com/lostfnm/hotd0g) | Simon Münch (lostfnm) | GPL-3.0 | `Camlo/Bridge/hotd0g_core.{h,m}` 为其 PoC 原文件，保留原始版权头与许可声明 |
| Erosion-CN | — | GPL-3.0 | 经 Camlo 间接使用（`WorseQueryBridge.swift` 头部已注明） |

## 相对上游改了什么（2026-12-17）

| 文件 | 来源 | 改动 |
| --- | --- | --- |
| `Camlo/Bridge/hotd0g_core.h` | hotd0g `Hotd0gShim.h` | 改 include guard 名；新增 `hd_inode_sweep` 声明；顶部加修改声明 |
| `Camlo/Bridge/hotd0g_core.m` | hotd0g `Hotd0gShim.m` | 仅 2 处：`hd_grant` / `hd_photos_grant` 把已消费的 scope `handle` 返回给调用方（`[Camlo patch]` 标注），其余与上游一致 |
| `Camlo/Bridge/hotd0g.{h,m}` | 本仓库新增 | 适配层：路径规范化（`/var` → `/private/var`）、已覆盖根复用、bookmark → PhotosFileProvider 两段路线、错误码映射、handle 引用计数、批量根拒绝（`HdIsBulkRoot`） |
| `Camlo/Bridge/WorseQueryBridge.swift` | Camlo 同名文件 | `grantAccess` 优先 hotd0g，失败回落 worse_query；handle 分路由登记/释放；连接预热；`hasUsableAppGroupContainer` 纳入 hotd0g |
| `Camlo/bridge.h` | Camlo 同名文件 | 增加 `#import "Bridge/hotd0g.h"` |
| `.github/workflows/build.yml`、`ci/*` | 本仓库新增 | 补丁落位、结构校验、clang 语法预检、构建、Mach-O 断言、发布 Release |

需要逐行核对时直接看 `WorseQueryBridge.swift.diff` 与 `bridge.h.diff`。

## 构建

**网页方式（不需要本地工具链）**

1. 把 `camlo_ci_bundle.zip` 上传到仓库根（文件名不要改）；
2. `Add file → Create new file`，路径填 `.github/workflows/build.yml`，内容用本仓库里那份（或 `workflow_web.yml`）；
3. `Actions → build-camlo-hotd0g → Run workflow`，8–15 分钟后产物在 `Releases`。

**命令行方式**

```bash
git clone <this repo> && cd <repo>
gh repo create camlo-hotd0g --public --source . --push
gh run watch "$(gh run list --limit 1 --json databaseId -q '.databaseId')" --exit-status
gh release download --pattern '*.ipa' --dir .
```

CI 顺序：`apply.sh`（sparse clone 上游 + 覆盖 6 个文件）→ `verify.py`（20 项结构检查）→
`clang -fsyntax-only`（hotd0g.m / hotd0g_core.m）→ `swiftc -parse` → `xcodebuild` →
`strings` 断言 `com.apple.siri.VoiceShortcuts.xpc` / `PhotosFileProvider` / `resolveBookmarkData` → `gh release create`。

产物未签名，需自行用 Sideloadly / AltStore / Feather 重签；hotd0g 通道不依赖 App Group，
免费 Apple ID 的 7 天证书即可运行。

## 权限与副作用

* 仓库需要 `contents: write`（用于发布 Release）；
* App 运行时申请的是 `/private/var/mobile/Containers`、`/private/var/mobile/Media` 下的 sandbox extension，
  对 11 个「批量根」（如 `/Containers/Data/Application`、`/Media`）主动拒绝，避免一次授权整表；
* 构建本身只读上游仓库，不写入任何上游内容。

## 许可

GPL-3.0，全文见 [LICENSE](./LICENSE)。本仓库是 Camlo 与 hotd0g 的派生组合作品，
分发与再分发同样遵循 GPL-3.0；上游版权归各自作者所有，修改点已按 GPLv3 §5a 在文件头标注。
