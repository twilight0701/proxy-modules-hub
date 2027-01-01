# proxy-modules-hub

个人代理脚本与规则的存放仓库，主要供自己学习和日常使用。

## 使用范围

- 本仓库仅供本人学习和个人使用。
- 请勿传播、分享、分发，或用于任何公开场景。

## 目录结构

- `shadowrocket/`：Shadowrocket 模块，后缀 `.sgmodule`。
- `reka/`：Reka 模块，后缀 `.rkmod`。
- `surge/`：Surge 模块，后缀 `.sgmodule`。
- `loon/`：Loon 模块，后缀 `.lpx`。
- `js-script/`：模块依赖的 JS 脚本，按服务或模块名分目录。


- 脚本保留上游脚本和源模块链接；官方源不可用时使用内置镜像。
- Shadowrocket 参数页使用中文展示名，但 Script argument JSON 的内部 key 必须保持英文，占位符写成 `{{{中文展示名}}}`。
- 参数集合变化时，同步器会更新参数页元数据，并按上游各 Script 的参数模板同步对应 JSON key；参数说明已人工润色且 key 集合不变时保留原文。
- 上游 URL Rewrite、Script 条目或 MITM 域名出现无法映射的结构变化时，脚本会要求人工复核，不会强推。
- 当前 MITM 保持 `rr*.googlevideo.com`，不扩大为 `*.googlevideo.com`，避免在没有明确收益时扩大 HTTPS 解密范围。
- 上游 `initplayback` 复杂负向先行正则暂不自动改写为 Shadowrocket 规则；真机匹配行为未验证前保留现有宽匹配写法。

### 脚本分类

- 同一服务只有一个独立脚本时，可先放在 `js-script/<service>/<name>.js`；脚本增多或出现配套资源时再拆分。
- 多个模块共用的脚本放在 `js-script/_shared/`。
- 脚本头部保留原始来源、源模块地址和必要版本信息；模块内优先引用 `main` 分支的 raw 地址。
- 新增或移动脚本后，同步更新所有客户端模块中的 `script-path`，并验证 raw 链接和 JS 语法。

## 免责声明

本项目不承诺稳定性、可用性或适用性，内容可能随时变动，也可能不再维护。使用者需自行判断并承担由此产生的全部风险与后果。

如果你不是仓库所有者，建议仅作了解，不要依赖或使用其中的内容。
