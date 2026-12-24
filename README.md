# dsh-plugins-index

DSH 插件市场索引（**market index format 1**），收录 [zzl0244](https://github.com/zzl0244) 的
DeepSeek Harness 插件包。

其它电脑上的 DSH 可以把这个仓库加成插件索引，然后在「插件 → Discover」里一键安装。

## 用法

**1. 目标机需要 Discover 页**

Discover 由可选 bundle `@deepseek-ai/dsh-experimental-plugin-market-bundle` 提供。
在 DSH 的插件管理里启用它（若你的 profile 已包含这个 bundle 则无需操作）。

**2. 添加索引**

插件页 → **Discover** → 设置索引，填：

```
git+https://github.com/zzl0244/dsh-plugins-index.git
```

也可以直接用 CLI：

```bash
dsh plugin --profile web add git+https://github.com/zzl0244/dsh-plugins-index.git
```

**3. 安装**

在 Discover 里搜到插件，点安装即可。安装走 pnpm → `git clone`，**目标机需要能访问 GitHub**。

国内网络的目标机可以复用同一局域网内 NAS 上的代理（示例）：

```bash
git config --global http.proxy http://<nas-lan-ip>:20171
```

**4. 不用市场的直接安装方式**

```bash
dsh plugin --profile web add git+https://github.com/zzl0244/dsh-session-handoff-lite.git
dsh plugin --profile web add git+https://github.com/zzl0244/dsh-session-mytrash.git
dsh plugin --profile web add git+https://github.com/zzl0244/dsh-model-fallback-mini.git
dsh plugin --profile web add git+https://github.com/zzl0244/dsh-vercel-tokenpass-usage.git
```

## 局域网直连安装（不需要外网）

同一局域网的机器可以直接从 NAS 上的只读包仓库拉预编译包（**不碰 GitHub、不碰 npm**）：

```bash
dsh plugin --profile web add http://192.168.2.108:8901/dsh-session-handoff-lite-0.1.1.tgz
dsh plugin --profile web add http://192.168.2.108:8901/dsh-session-mytrash-0.2.2.tgz
dsh plugin --profile web add http://192.168.2.108:8901/dsh-model-fallback-mini-0.2.2.tgz
dsh plugin --profile web add http://192.168.2.108:8901/dsh-vercel-tokenpass-usage-0.2.2.tgz
```

浏览器打开 <http://192.168.2.108:8901/> 可以看到当前可用的包。

## 收录的插件

| 插件 | 版本 | 说明 |
|---|---|---|
| `dsh-session-handoff-lite` | 0.1.1 | 极简会话交接：在当前工作区建同级会话，投递一次格式固定的交接摘要 |
| `dsh-session-mytrash` | 0.2.2 | 会话回收站：保留期、反悔窗口、交接后自动入站、手动还原 |
| `dsh-model-fallback-mini` | 0.2.2 | 模型兜底：主模型额度/限流/鉴权/服务不可用时同轮切备用模型 |
| `dsh-vercel-tokenpass-usage` | 0.2.2 | Vercel Token Pass 用量条（5h 窗口与月度额度、悬停明细、点击刷新）+ 网关出口健康探测与 Windows/Linux hosts 托管块 |

## 索引格式

根目录的 `index.json` 是 [market index format 1](https://github.com/deepseek-ai/dsh) 的
规范文档，由官方校验器 `@deepseek-ai/dsh-plugin-market-index` 的 `parseMarketIndex` 校验通过。

每个版本的安装源是 `type: "git"`，指向该插件独立仓库的**固定 40 位 commit SHA**：

```json
{
  "type": "git",
  "url": "https://github.com/zzl0244/dsh-session-handoff-lite.git",
  "commit": "de67915e5aad14148cf1c058b4a8022577514ac3"
}
```

⇒ 每次发版后要重新生成索引（见 `scripts/gen-index.mjs`），否则 Discover 里仍然是旧版本。

> `icon` 在 git 索引源里必须是**绝对 HTTPS URL**（相对路径不会被解析），所以这里用
> `raw.githubusercontent.com` 的直链。

## 重新生成索引

```bash
node scripts/gen-index.mjs --staging staging --out staging/dsh-plugins-index/index.json
```

## 许可

索引文件与本仓库的文档采用 MIT。
