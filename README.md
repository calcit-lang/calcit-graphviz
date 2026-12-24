# Calcit Graphviz

纯 Calcit DOT 源码生成器，Demo 使用系统 Graphviz 渲染 SVG。

在线浏览源码：<a href="https://repo.calcit-lang.org/calcit-viewer/?repo=calcit-lang/calcit-graphviz" target="_blank" rel="noopener noreferrer">Calcit Viewer</a>

## 对使用者的影响

当前源码配对 Calcit / `@calcit/procs` **0.66.0** 与已发布 `calcit.std` **0.2.83**，需同步工具链并重新生成 JS。
当前源码尚未发布为新 tag；使用已发布版本时请按对应 tag 的工具链说明配对。
DOT 节点、边的调用和属性格式沿用原版本；`digraph`、`graph` 与 `str-spaced` 已迁移为显式 `List String` 参数（不再使用 Calcit 0.65.0 移除的用户变长 `& args`）。直接调用 `triadica.main/make-data-tree` 时使用 `Option DotTree`；`make-tree-demo` 继续接收原树数据。

DOT 的五种非空标量通过 `DotScalar = String | Tag | Number | Bool | Symbol` 解码并匹配。入口仍接受既有 nil 值，非法属性仍会报错；错误的具体文本由新版闭合类型解码器提供，可能不同。Demo 以递归 `DotTree` union 区分标量和子树，用 `Option` 表达旧数据中的空叶。
一小时 npm 包龄门禁与 immutable 安装保持，无单包豁免。

## API 与边界

使用 `triadica.core/digraph`、`graph`、`node`、`arrow`、`connect` 组合 DOT，详见 [Generate DOT source](docs/generate-dot-source.md)。
安装应选择实际已发布 tag：`caps add calcit-lang/calcit-graphviz@<tag>`，然后运行 `caps`。
原未实现的 native render-dot-file 桥已退役，不重新引入占位接口。

图级 Tag 属性仍生成 `rankdir = LR`，含空格的标签按原规则加引号；这不是完整 DOT 转义，外部文本仍需验证。
图级与节点、边属性共用一个外部 Map 解码入口，以 `Map<Tag, Option<DotScalar>>` 解码后按原顺序转换为键值对，不再使用 `Map<Tag, Dynamic>`。渲染接收这一具体类型，旧 nil 属性仍输出空值。
节点与边直接检查 Map 是否为空，保留旧输入的空值判断行为。

Demo 使用显式三叶分组数据，生成 0 到 9 个叶子的十帧，不把 FingerVec 调试文本当作内部树结构。
原 key 0 重置与 fullscreen 事件保持；Vite 打包 SVG 并生成资源 URL，避免原 /output 路径遗漏 CDN base。

## 开发与验收

使用 Node.js 24、Yarn 4.18.0、Graphviz 和配对 Calcit 0.66.0。

```sh
caps --strict --ci
yarn install --immutable
caps verify --toolchain
calcit --check-only --all-defs
calcit fix --workflow strict --verify
calcit --entry run-tests --check-only
calcit test --require-match
calcit --entry run-tests
calcit --entry run-tests js
node --input-type=module -e 'import { run_tests } from "./js-out/triadica.test.mjs"; run_tests();'
```

JS 测试使用原 run-tests 入口，生成后通过上述 Node 命令实际执行。默认 native Demo 先运行 `mkdir -p output`，再用 `calcit calcit.cirru` 生成原十帧；`yarn render` 保留原 dot 命令及其目录创建行为。
本轮继续执行发布依赖严格安装、工具链配对、immutable、全部定义、完整 strict、原公开定义与三项测试、双入口动态方法及弃用检查。
原 native/JS 回归、真实图属性 SVG 渲染、十帧生成、CDN 构建及开发文档检查通过；本轮未重复浏览器动画、重置或 fullscreen 交互验收。

## 前端发布

同仓库 PR 沿用独立 number/run/attempt 的 COS 预览前缀，fork PR 不上传。
上传只包含 dist，校验使用 COS Action v1.3.0 自身能力，不额外复制验证脚本。
生产仍只在 main 当前提交更新原前缀，过期任务跳过；当前提交预检不是原子锁。
本工作流无 rsync，不新增服务器路径；Actions 使用精确正式 tag，接受 tag 可移动的维护取舍。
`js-out`、`output`、`dist` 为忽略的生成目录，不进入版本库。

## License

MIT
