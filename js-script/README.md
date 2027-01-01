# JS 脚本目录

脚本按上游服务或模块名分类，避免根目录持续平铺。

## 命名约定

- 多脚本服务：`js-script/<service>/<role>.js`
- 单脚本服务：`js-script/<service>/<name>.js`
- 跨模块共用脚本：`js-script/_shared/<name>.js`
- 文件名使用小写字母、数字和连字符；尽量保留上游脚本角色名。

## 当前分类

- `gamersky/`：游民星空相关脚本。
- `yangjibao/`：羊仔包相关脚本。

## 来源标注

每个脚本顶部至少保留原始脚本地址和源模块地址：

```js
// Source: https://example.com/original-script.js
// Original module: https://example.com/original-module
```

## 提交前检查

```bash
node --check js-script/<service>/<file>.js
```

移动脚本后，需要同步更新 Shadowrocket、Reka、Surge、Loon 等模块中的脚本引用，并验证 raw 链接可访问。
