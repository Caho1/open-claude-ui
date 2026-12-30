---
title: frame 运行时的能力模块与内核
part: 11
category: 运行时
domain: Artifact 平台
---

<p align="center"><a href="10-UIUX模式复核.md">← 第十篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="12-frame契约变更语义.md">第十二篇 →</a></p>

# 第十一篇：frame 运行时的能力模块与内核

> **技术领域与英文指代**：能力模块（capability module）、`install(env)`、挂载与管道（mount / pipe）、shell 桥（shell bridge）、`mountPromise`、journal 内核（kernel-journal）、运行时清单（`runtime.hash.json`）。

---

> 版本：Claude Desktop 20.10192.0（Electron 45.8.2 / Chromium 156.0.8078.159）
> 只读复核：仓库 `/Users/jiahao/Desktop/PythonProject/open-claude-ui` 未做任何写入。
> 证据定位：解包路径 `/tmp/ocu20/app/...`（来自 `app.asar`，data_offset=627,220，绝对偏移由 `/tmp/ocu20/asar.py` 同源逻辑算出）；`/tmp/ocu20/ion/...`（来自 `ion-dist.asar`）。
> 下文中 `…` 代表压缩代码被截断；`@N` 为**解包后该文件的字符（JS）/字节（json）偏移**；`asar@N` 为 asar 内绝对字节偏移。
> 标记：**observed**（直接读到的字节/字符串/计数）· **derived**（由观察做差集/计数/校验得出）· **inferred**（按命名与字符串推断语义，无直接调用证据）· **unknown**（查过但没查到）。

---

## 11.1 模块约定：`install(env)` + `mount` + `pipe/wrap`

### 11.1.1 导出形态（observed，全量扫描 `_runtime/*.js` 的 `export{...}`）

26 个能力模块（`self` 无独立文件）全部是**单函数导出**，名字统一是 `install`：

| 模块 | 文件 | 字节 | 导出 | `mount(...)` 次数 | `pipe(...)` |
| :--- | :--- | ---: | :--- | ---: | :--- |
| artifact | `artifact.D1MT6Fv1.js` | 11,252 | `Y as install` | 4（`artifact`×2、`self`×2） | `artifact` |
| assets | `assets.DBSxTFQL.js` | 4,943 | `p as install` | 1 | `assets` |
| call | `call.CiVTb9NZ.js` | 13,480 | `B as install` | 1 | `call` |
| comments | `comments.2w2TXaWu.js` | 30,938 | `H as install` | 1 | `comments` |
| db | `db.BznODvS1.js` | 13,530 | `M as install` | 1 | `db` |
| desktop | `desktop.Cg-NfxDY.js` | 8,261 | `B as install` | 3（无 pipe） | — |
| dictation | `dictation.fqXCAGe_.js` | 3,914 | `f as install` | 1 | `dictation` |
| downloads | `downloads.D9AWD1BK.js` | 6,594 | `N as install` | 1 | `downloads` |
| embed | `embed.m0D6v_y7.js` | 31,811 | `Z as install` | 1（无 pipe，自带 shell 传输） | — |
| endpoints | `endpoints.DXAvmd6F.js` | 6,713 | `O as install` | 1 | `endpoints` |
| files | `files.DzxVbF3R.js` | 6,841 | `m as install` | 1 | `files` |
| mcp | `mcp.CtRXenCX.js` | 17,786 | `X as install` | 1 | `mcp` |
| network | `network.DjhW5keT.js` | 316 | `t as install` | 1 | `network` |
| paste | `paste.Dvyv_U40.js` | 2,875 | `u as install` | 1 | `paste` |
| permissions | `permissions.DoY0u_jr.js` | 6,141 | `x as install` | 1 | `permissions` |
| **push**（新） | `push.B5N7EOpW.js` | 1,300 | `i as install` | 1 | `push` |
| reads | `reads.D960A97N.js` | 10,401 | `O as install` | 1 | `reads` |
| room | `room.SxRBDSGb.js` | 25,413 | `ge as install` | 1 | `room` |
| sample | `sample.Dw1uqtWb.js` | 24,259 | `Ce as install` | 1 | `sample` |
| **scratch**（新） | `scratch.DpwXWdLF.js` | 6,446 | `H as install` | 1（`mountPromise`） | `scratch` |
| **server**（新） | `server.CCFXzVi6.js` | 363,425 | `pn as hosted` **+** `Sj as install` | 0 直接；仅 `mountPromise` | — |
| **session**（新） | `session.WG9JM_LJ.js` | 3,464 | `l as install` | 1 | `session` |
| **trace**（新） | `trace.DZ52jvak.js` | 3,398 | `c as install` | 1（无 pipe） | — |
| tts | `tts.D3MNcfv6.js` | 6,801 | `m as install` | 1 | `tts` |
| **ui**（新） | `ui.DcUpD514.js` | 22,567 | `L as install` | 1 | `ui` |
| user | `user.DXQ9h24B.js` | 8,815 | `E as install` | 1 | `user` |

**约定（observed）**：`export function install(env)`；模块在 `install` 体内取 `env.capabilities.<name>.config` / `env.capabilities.<name>.optional`（如 `network.DjhW5keT.js@0`：`let t=e.capabilities.network; if(!t||t.optional===!0)return[]`），然后 `env.mount("<cap>", apiObject)` 挂出 API，需要宿主 RPC 的再 `env.pipe("<cap>").wrap("<method>", fn)` 包一层。`mount` 的名字一般等于能力名；`artifact` 例外（同时挂 `artifact` 与 `self`）。`trace` 不 `pipe`（纯页内对象），`desktop`/`embed` 不 `pipe`（自带传输）。**server 只 `mountPromise`**，因为它要先异步连宿主 `journals` 再一次性挂 `db/server/room/assets/user/artifact`（见 2.6）。

### 11.1.2 `env` 的字段（observed，来自两个内核的环境构造器）

`kernel.DdVKs7TV.js@33234`（当前内核）：
```js
function Ut(e,t,n){return{contract:e.contract,changes:new Set(e.changes??[]),flags:new Set(e.flags??[]),
  capabilities:e.capabilities??{},brokerGen:e.brokerGen,transforms:new Map,  // +capBudgets
  shellOrigin:t,shell:n,mount:sn,pipe:()=>({wrap:(e,t)=>(...e)=>{try{return t(...e)}catch(e){…}}})}}
````kernel-0.1.x.Cuno4hho.js@14980` 是同源旧版：`{contract,changes,flags,capabilities,capBudgets,transforms,shellOrigin,mount:me,pipe:...}`，**没有** `brokerGen`/`shell`。

据此，`env` 可读作（observed 字段名）：
- `contract`（字符串，如 `0.2.114`）、`changes`（Set）、`flags`（Set）、`capabilities`（name→`{config?,optional?,…}` 的对象）、`capBudgets`；
- `brokerGen`（broker 代次，用于 `__frame_cap_rewired` 熔断/重放）；
- `transforms`（Map；v20 `_transforms` 导出的 `TRANSFORMS` 是空对象，所以实际为空）；
- `shellOrigin`、`shell`（在宿主 shell 内嵌时是 shell 桥对象，见 1.4）；
- `mount(cap, api)`、`pipe(cap).wrap(method, fn)`；
- 另有若干模块自行读取的扩展字段（observed 出现在模块源码，非内核构造）：`mountPromise`（server/scratch/artifact/`_server_capture`）、`noShell`（scratch `e.noShell&&!r`）、`hot`、`user`、`places`（server 结束处返回对象含 `hot`/`user`/`places`，供 `_use`/其它模块取）。

### 11.1.3 `mount` 的两种语义（observed）

- **v20 `kernel`**：`kernel.DdVKs7TV.js@34749`
  ```js
  sn=(e,t)=>{let n=$.get(e); … let r=typeof t=="function"?Object.setPrototypeOf(t,an):Object.assign(Object.create(null),t);
  typeof r.then=="function"&&delete r.then, n.want=void 0, n.r(Object.freeze(r)) …}
  ```
  `an = {call:Function.prototype.call,apply:…,bind:…}` 的冻结对象。即：**一次性冻结**、清掉 thenable、原型只保留 call/apply/bind（不泄漏 `Object.prototype`），并 resolve 该能力的等待 promise（`window.claude.<cap>` 在 kernel 里是"尚未就绪"的 promise，`kernel@35101 function cn()` 负责把 `window.claude` 建成 null 原型对象并给每个能力挂 pending 承诺）。
- **v20 `kernel-0.1.x`**：`kernel-0.1.x@16217`
  ```js
  function me(e,t){const r=x.get(e);if(!r)return;const o=Object.assign(Object.create(null),t);
  Object.assign(r.impl,o),r.r(r.ns),r.impl.__settled=()=>Promise.reject({code:"capability_removed",…}); … }
  ```
  旧版是**合并式**：同一能力名的多次 `mount` 会 `Object.assign` 叠加到同一 impl，并带一个 `queue` 回放已排队的调用；还有按 `(cap, method)` 的 transform 表（`V[e]?.[s.method]`）和 `capability_removed` 错误。v20 当前内核里已经没有 `__settled` 这套。

### 11.1.4 `shell` / `pipe` 的第二个实现（observed）

`kernel-journal-top.CI1WHNkX.js` 末尾的 `ct(pt,bt,Ht,{settle:nn,mount:sn})` 与 `_transforms.Cjpzvcp6.js` 的 `buildBoot(...)` 构造的是**带宿主 shell 的环境**；此时若干模块自己重写了一份"shell 桥"：

`push.B5N7EOpW.js@0`、`session.WG9JM_LJ.js@0`、`ui.DcUpD514.js@0`、`embed.m0D6v_y7.js@0` 都内联了同一段：
```js
if(e.shell)return e.shell; let t=e.shellOrigin,
n=e.pageKey??/"(?:post|call)Key":"([^"]+)/.exec(String(globalThis.name))?.[1], …
return{post(e,n){(n?.activation?parent.postMessage(r,{targetOrigin:t,includeUserActivation:!0,…}):…)}}
```
即：**有 `env.shell` 就用宿主给的桥，否则退化到 `parent.postMessage(targetOrigin=shellOrigin)`，并从 `window.name` 里正则抠出 `pageKey` 作为 `__frame_key` 附带**（`globalThis.name` 形如 `"postKey":"…"`，`kernel-journal.Dl5MPIj1.js@11217` 里还能看到对 `frame-sync:`/`goto_`/`follow_`/`copy_page_`/`desktop_` 类型消息的 `stopImmediatePropagation` 过滤）。`{activation:true}` 用于在需要用户手势的调用上带 `includeUserActivation`（session 的 `send`/`warm`、push 的 `request`/`setTopic`）。

统一的线格式（observed，多个模块一致）：
```js
{__frame_cap:!0, cap:"<cap>", id:"<gen-rand>", method:"<m>", args:[…], key?}
```
宿主回来的是 `{__frame_cap_r:!0, id, result|error}`（ack 为 `{__frame_cap_ack:!0,id}`）。

### 11.1.5 `mountPromise`（observed，5 个文件）

`grep -c mountPromise`：`server.CCFXzVi6.js`(1)、`scratch.DpwXWdLF.js`(1)、`artifact.D1MT6Fv1.js`(1)、`_server_capture.DSdBb5yK.js`(2)、`_transforms.Cjpzvcp6.js`(1)、`kernel-journal-top.CI1WHNkX.js`(4)。
用法都是 `env.mountPromise(cap, promiseOfApi)`：`artifact.D1MT6Fv1.js@5335` `e.mountPromise("artifact", T().use("db").then(…))`；`scratch.DpwXWdLF.js@6399` `e.mountPromise("scratch",t)`；`server@301517` `let t=e.mountPromise`。**内核侧没有 `mountPromise` 的实现**（`grep mountPromise kernel*.js` = 0）→ 它是宿主/`buildBoot` 注入的扩展（inferred：`buildBoot` 生成的 env 补上了它；`kernel-journal-top` 的 4 次是使用方）。

### 11.1.6 装载链路（observed）

1. 宿主（`frameLocalWorker.js` / 线上 shell）在 HTML 里注入 `window.__FRAME_PREAMBLE = {"v":1,"origins":[…],"capabilities":{…},"transforms":…,"comments":…,"translate":…,"diag":…,"ldx":…,"cred":…,"contract":…}`（构造见 `frameLocalWorker.js@58300–59500`，`<`/`>`/`&` 转义，失败退化为 `{"v":1}`；`origins` 内核默认 `["https://claude.ai","https://preview.claude.ai"]`）。
2. 内核从 preamble 取能力表：`kernel.DdVKs7TV.js@31664` `var wt=Object.freeze({...window.__FRAME_PREAMBLE?.capabilities}), Z=…transforms, Tt=…comments, Et=…translate`。
3. 内核 `import()` 各能力文件（v20 用 `fetch`+`blob` 的 `_chunk_loader` 在 shell 模式下预取），拿到 `install` 后 `install(env)`；模块 `mount` 后 `window.claude[cap]` 可用，`claude.use(cap)` 走 `_use.Cz2VUvFH.js` 的 Proxy。

---

## 11.2 六个新模块深读

> 说明：六者都用同一份"shell 桥"样板（见 1.4）。`server` 例外——它不直接 `pipe`，全部经内部能力 `journals` 走 `{__frame_cap:!0,cap:"journals",id,method,args,key}`（`server@302266`、`scratch@5122`）；`journals` **不在契约 34 个能力里**，是宿主/持有器（holder）提供的内建通道（observed：`_holder_data.CPKKLeCP.js@40427` 读 `capabilities.journals.config`，`@84172` 分发 `method==="scratch"` 并回传 MessagePort）。

### 11.2.1 `push`（1,300 B，全文可读）

`push.B5N7EOpW.js` 全部内容就是样板 + 三个方法：

```js
n.post({__frame_cap:!0,cap:"push",id:i(),method:e,args:t},{activation:!0})  // a(method,args)
o=e=>a("setTopic",…) ;  s=e=>a("nameTopics",[[String(t??""),String(n??"")]])
e.pipe("push"); e.mount("push",{request:…,setTopic:…,nameTopics:…})
```

| 项 | observed |
| :--- | :--- |
| mount 名 | `push` |
| 导出 API | `request()`、`setTopic(path,name)`、`nameTopics([[path,name],…])`（`@960`/`@1020`） |
| 触发 | 三个都带 `{activation:true}`（需要用户手势） |
| 宿主实现 | `ion/assets/v1/frame-shell-broker-5gZhFqSD.js@631931`：`setTopic` 写 `d6.set(t,n)`，`nameTopics` 截断 `slice(0,500)`，`request` 走 `C(r)&&w(t)&&E(t)`，且整个处理器受 `spent` 一次性门控（`!S().spent`） |
| 用途（inferred） | 极简的"把 artifact 顶栏/标题/主题名推给宿主"的只写通道（setTopic/nameTopics）+ 一个可被宿主回推的 `request` 拉取点；与 `ui` 的 slot/标题栏是配套的 |

### 11.2.2 `session`（3,464 B，全文可读）

`session.WG9JM_LJ.js`。`mount("session", {open})`，`open(thread?)` 返回冻结对象（`@0` 段可见）：

```
open(thread?:string) -> {
  send(message, opts?)  -> Promise        // 经 pipe.wrap("send"), args [thread, msg, opts]
  warm()                -> Promise‹void›  // "热启动"
  onMessages(fn) -> unsubscribe           // 事件订阅（thread 过滤）
  stop(reason?)         -> Promise‹void›
  undo(id)              -> Promise
}
```

| 类别 | observed（字符串 / 常量偏移） |
| :--- | :--- |
| 线上方法 | `send`、`warm`、`stop`、`undo`、`watch`、`cancelCall`（`@2731` 附近的 `p(r(),"cancelCall",[e])`；`watch` 见 `h=()=>p(m=r(),"watch",[s.size>0])`） |
| 宿主方法（broker） | `frame-shell-broker-5gZhFqSD.js@732207`：`watch` / `tray` / `cancelCall` / `send` / `warm` / `stop` / `undo`；并发 >8 返回 `busy`（`h>8?HV("busy")`）；未知方法返回 `upstream_error: unknown method <m>` |
| 事件帧 | `__frame_session_ev`（`{messages:[…], problem?}`, `@2208`）、`__frame_cap_ack`、`__frame_cap_r` |
| 错误码 | `upstream_error` `@1876`（"may not have run: the artifact was updated before this call was answered"、"no reply from shell"）、`unavailable` `@1981`（"sessions are no longer offered here"）、`invalid_request` `@2664`（"the arguments must be plain data"） |
| 超时 | 单次调用 `7e4`=70 s → 落到 `cancelCall`（`@2731`）；收到 ack 后计时器改为 `9e5`=900 s 再 `cancelCall`（`@2482`） |
| 访问控制 | `watch` 只有在本地有订阅者（`s.size>0`）时才发；`onMessages` 用 `structuredClone` 克隆再过滤 `thread`；`tray` 只有在 `capabilities.ui.config.composer===true` 或 `await window.claude.use("session")` 时才可用（在 ui 模块内，见 2.5） |
| 用途（inferred） | artifact 与 Claude 会话（chat thread）之间的双向通道：发消息、热启动、监听回复、停止、撤销一步；v20 新增 `session` 能力（契约 0.2.108） |

### 11.2.3 `scratch`（6,446 B，全文可读）

`scratch.DpwXWdLF.js`，导出 `install`，唯一 `mountPromise("scratch", …)`（`@6399`）。是**IndexedDB 支撑的、按 owner 隔离的、加密的键值暂存**。

| 项 | observed |
| :--- | :--- |
| 启动 | `V(e)`：`let {disabled,secret}=await t({op:"open"})`（`t` 是宿主 `journals.scratch` 的 MessagePort 通道）；`disabled \|\| (e.noShell&&!secret)` → 返回 `null`（能力不可用） |
| 密钥来源 | 向宿主发 `{__frame_cap:!0,cap:"journals",method:"scratch",args:[],id,key}` 并 `transfer:[port2]`（`@5122`），拿到 `secret`；单次 30 s 超时（`i=3e4`），超时回 `{error:"unavailable"}` |
| 加密 | `crypto.subtle.importKey("raw", secret, "HKDF")` → `deriveKey(info:"values")` 得 **AES-GCM-256**，`deriveKey(info:"keys")` 得 **HMAC-SHA-256**（`@2068`）；加密是 `12字节随机IV ‖ 密文`（`g=12`）；键名 `HMAC-SHA256(JSON.stringify(key))` 转 base64 作 IDB key；owner id = `HMAC(null)+":"`（不落 secret） |
| IDB 结构 | 库名 `frame-scratch`（`@2767`），objectStore 名 `rows`；key 前缀 `usage:`（owner 用量）与 `value:`（owner+key） |
| 配额 | 每 owner **67,108,864 B（64 MiB）**（`@597`），超限返回 `{error:"quota_exceeded"}`；单个 Blob 也按 64 MiB 判（`n.size<=67108864`） |
| TTL | `2592e6` ms = **30 天**（`@845`，`Date.now()-usedAt>2592e6` 清理过期 owner 行）；`renew` 刷新 `usedAt` |
| 键限制 | `r=1024`（`@197`）字符上限；错误文案 `A key must be a string of up to ${r} characters.` |
| 值形态 | `N()`：JSON 头 + 尾部拼接的 Blob/File 二进制；只允许 plain JSON / Blob / File，否则 `invalid_argument`（`Can't store …, since it isn't plain JSON, a Blob or a File.`）；`P()` 反序列化还原 File/Blob |
| 操作 | `op`: `open` / `renew` / `list` / `get` / `set` / `delete`（事务模式：`set`/`delete`/`renew` → `readwrite`，其余 `readonly`） |
| 导出 API | `get(key)` / `set(key,value)` / `delete(key)` / `entries()`（按 key 排序）；内部把操作串成一条 promise 链（`Promise.allSettled([n,t])`）保证顺序 |
| 错误码 | `quota_exceeded`（"Scratch storage is full. Delete something first."）、`unavailable`（"Scratch storage isn't available right now."）、`invalid_argument` |
| 用途（inferred） | 给 artifact 一个**跨刷新、按 owner 隔离、明文不落盘**的小型本地缓存（给 `server`/`db` 做离线副本或草稿），配额与失效策略都由 64 MiB / 30 天两档硬限制约束 |

### 11.2.4 `trace`（3,398 B，全文可读）

`trace.DZ52jvak.js`，唯一 `mount("trace", s())`，`s` 是"把页面里的 traces 注册表拿来"的函数：`s(c=()=>Object(globalThis)[t], l=()=>globalThis.document?.documentElement)`。

| 项 | observed |
| :--- | :--- |
| Symbol 键 | `Symbol.for("sqlRow")`、`Symbol.for("claude.places")`、`Symbol.for("traces")`、`Symbol.for("claude.traced")`（`@0–29`） |
| 导出 API | `shows` / `from` / `writes` / `with` / `on` / `canvas` / `inspecting()` / `onInspect(fn)` + `[Symbol.toPrimitive]` 序列化（`__proto__:null` 构造） |
| 可见字段 | `["from","writes","label","value","props","code","draft","at"]`（→ 一组 `{k, enumerable, get(){…JSON.stringify(…)}}` 描述符；`code` 过滤掉带 `?` 的查询段后取带 `:行:列` 的栈帧 `slice(2,5)` = 3 帧） |
| 调试态 | 根元素带 `data-inspecting` 属性时为"检查态"（`@684`），此时会给被 trace 的 DOM 元素挂 `data-trace-<字段>`（`@` 内 `Object.defineProperty(this,"data-trace-"+e.k,e)`）；`onInspect` 用 `MutationObserver` 监听 `data-inspecting` 变化 |
| 上限 | 每层最多 **200** 条（`s[200]` / `s.splice(200)`，`@830`/`@845`），超出折叠为一行 `{label: c.length+" more"}`；`Not traced` 为占位标签 |
| 用途（inferred） | artifact 数据→DOM 的**可观测性/自省层**：给 db 行（`sqlRow`）、草稿（`claude.places`）等值打上溯源元数据，`data-inspecting` 打开时把这些元数据镜像成 `data-trace-*` 属性供宿主/调试 UI 读取。它不连宿主（无 `pipe`、无 `post`），是纯页内对象 + 全局 Symbol 注册表 |

### 11.2.5 `ui`（22,567 B，分段读）

`ui.DcUpD514.js`。结构：`const S=n.pipe("ui")`，`C=Object.fromEntries(j.map(e=>[e,S.wrap(e,t=>b(e,t))]))`，`w=S.wrap("composer",g(n))`，`n.mount("ui",{...C, composer:w})`（文件尾）。

| 项 | observed |
| :--- | :--- |
| 方法集 | `j=["share","comment","people"]`（`@18822`）+ `composer`（`@3503` 起 `g(n)`） |
| 每个方法 | `ui.<kind>({at?, change, bar?, caret?})` → `{set({open?, menu?, list?, avoid?}), release()}`；`invalid_argument` 文案 `ui.${e}() needs a change function. If you pass at, it must be an HTML element.`；`composer` 必须是 `{in, change}`：`composer takes {in, change}: an element and a function` |
| 宿主消息 | `{__frame_ui:!0, of:<kind>, open, at:[x,y,w,h], byKey}`、`{__frame_ui:!0, hello:!0}`、`{__frame_comments_request:!0, show/list/popupAt/drawn/listRow/topPx}`、`{__frame_share_request:!0}`（`__frame_*` 计数：comments_request×4、ui×3、share_request×1） |
| 自定义元素 | 定义 `claude-composer`（`@7935`，`attachShadow({mode:"open"})` + `<slot>` + `ResizeObserver`，工具栏 `crowded/roomy` 自适应、`:host([available])` 展开为 640px、`--claude-radius`/`--claude-end` 等 CSS 变量）、`claude-share` / `claude-comment` / `claude-people`（SVG 图标 + `data-comment-pass` 等） |
| tray iframe | `E()` 里 `S.src=\`${e.shellOrigin}/artifact-tray\``（`@5664`），`S.name=crypto.randomUUID()+m`、`part="artifact-frame"`、`title="Claude"`；`l(e,t)` 把 div 塞进 `e` 的 `position:relative;height:100%` 容器；`grows==="up"` 时用 `position:absolute;inset:auto -12px -12px;width:calc(100% + 24px);height:100vh` |
| 与 session 的耦合 | 发 `{__frame_cap:!0,cap:"session",id,method:"tray",args:[about, u, e, {…,ask}, i, bare, text, v, y, s]}`（`@4540`），并监听 `__frame_session_ev.tray`；`frame-page-covered` 事件、`setInterval(…,250)` 轮询可见性、`window.claude.use("session")` 兜底授权 |
| 尺寸/休眠 | `M=500`、`N=100`、`P=120`、`v=3e3`（cancel 恢复窗口）、`u=12`（溢出 12px） |
| 用途（inferred） | 宿主 UI 的**受控控件面**：frame 不能直接画宿主控件，只能声明"我要一个 share/comment/people 入口 + 一段 composer 插槽"，由宿主（`/artifact-tray` iframe）真正渲染；`ui` v20 新增（契约 0.2.102），`ui-composer` 在 0.2.108 登记 |

### 11.2.6 `server`（363,425 B 主体 + 10 个 `_server_*` 子块）

**主体不直接 `mount`**：`server.CCFXzVi6.js@301517` 取 `let t=e.mountPromise`，`@9504` 处完成挂载：
`e.capabilities.user||t("user", J.then(e=>e&&sP(e.id)))`、`e.capabilities.artifact||t("artifact", J.then(e=>e&&e.withVerbs()))`、`for(let e of Gy) t(e, J.then(t=>t&&t[e]))`，`Gy=["db","server","room","assets"]`（`@361759`）。`J=K().catch(…)`，`K()` 发 `journals` 的 `open`（`@` 内 `M("open",[],B3,[t.port2])`，B3=10 s）。

**分块映射（observed，`@136264` `rK=(function(e,t){…})`）**——运行时按需 `import("/_runtime/<file>?r="+ver)` 或走 `env.chunk(...)`：

| 内部键 | 文件 | 导出 | 大小 | 推断角色 |
| :--- | :--- | :--- | ---: | :--- |
| `engine` | `_server_text.oysnINQQ.js` | `text` | 189,177 | 文本/CRDT 引擎（"text"），`@` 内 `jz/Uk/rebase` |
| `more` | `_server_lazy.D1qTYXRE.js` | `lazy` | 152,365 | 懒加载大块（`Ed()` 返回此文件名） |
| `works` | `_server_computed.C-KCMyCJ.js` | `computed` | 63,480 | 计算字段/公式（`DbError`） |
| `imports` | `_server_files.BkRrqGUI.js` | `imports` | 69,304 | 文件导入（xlsx/csv/sql；`//# allFunctionsCalledOnLoad` 标记） |
| `steps` | `_server_unsent.jKuvFHYu.js` | `files` | 73,946 | 未发送写步骤 / 离线队列 |
| `undo` | `_server_undo.Bqrc1_cE.js` | `undo` | 30,543 | 撤销/历史（DataView 浮点、23 档 1eN 数组、`heard`/`unwrapPreview` Symbol） |
| `translator` | `_server_live.CBfezVkZ.js` | `Translator` | 87,106 | live 线协议编解码（`send`/`receiveMessages`，逐行 JSON、`{"receipt":1}`） |
| `follower` | `_server_follow.pRA_SKHW.js` | `follower` | 7,408 | 房间跟随（锚点选择器正则与 comments 同源） |
| （单独 install） | `_server_capture.DSdBb5yK.js` | `install` | 8,958 | 用内存 stub 替换 `shell` 并 `mountPromise`：`_t({...e,shell:a,mountPromise:s,capabilities:{server:{config:{documents:!0}}}})`，带 owner 角色注入 → 离线抓取/预览模式 |
| （manifest 有） | `_server_digest.zN3xM9r8.js` | `digest` | 5,465 | 摘要/哈希（无直接调用点，仅 manifest `serverDigest`） |

**`journals` 客户端方法（observed，server+scratch 调用点）**：`open`、`load`、`keep`、`transfer`、`artifact`、`handover`、`notifyTabs`、`cachedCode`、`cacheRows`、`cacheParts`、`cachedParts`、`reopens`、`create`、`unsent`、`recheck`、`agents`、`names`、`chunk`、`scratch`、`ping`。
**宿主侧分发（observed，`_holder_data.CPKKLeCP.js` `method===` 扫描）**：`agents, artifact, cacheParts, cacheRows, cachedCode, cachedParts, chunk, create, handover, keep, load, names, notifyTabs, open, recheck, reopens, scratch, transfer, unsent`（19 个）。

**观测到的错误码（`code:"…"` 字面量 + 结构化错误）**：`invalid_argument`(45×)、`unavailable`(23×)、`denied`(23×)、`not_found`(15×)、`overwrite`(12×)、`outcome_unknown`(9×)、`too_large`(8×)、`resource_exhausted`(8×)、`conflict`(7×)、`forbidden`(6×)、`refused`(5×)、`cancelled`(4×)、`closed`(6×)、`stale`、`outdated`、`connecting`；`{code:"upstream_error", message:"may not have run: …"}`（`GN`）、`{code:"unavailable", message:"no reply from shell"}`（`CF`）、`{code:"not_found", message:"the viewer no longer has access to this data"}`（`g6`）、`sampling_disabled`、`claude_unavailable`。状态串：`live`(59×)/`offline`(41×)/`loading`/`deleted`/`restore`/`offlineCopy`/`presence`/`home`。

**状态模型（observed 常量与文案）**：
- 每页最多 **16,384** 个订阅（`D2=16384` `@346030`；文案 `A page holds 16,384 subscriptions, and each part of a path with * is one. Stop some.` `@35981`，错误码 `resource_exhausted`）。
- 每页最多 **240** 个 shard：`ll={no:"resource_exhausted",say:"A page listens to 240 shards at most. Stop some."}`（`@346102`）。
- 单键/单串上限 **8,192** 字符且禁止孤立代理项（`od=8192` `@361567`，`hG=(e="")=>e.length<=od&&!YP.test(e)`，`YP=/\\ud[89a-f]/i`）。
- 超时：`m5=3e4`（30 s 默认 journals 调用）、`B3=1e4`（10 s `open`）、`y2=132e5`（22 min `transfer`）、`fY=18e4`（180 s 宿主 RPC）、`y8=13e4`（130 s room/sample）；探活 `[OI,r9]=[3e3,3e4]`、`OL=500`、`mA=4e3`、`xQ=6e4`。
- 负载：`(t||n||r?tb(i):3*i.length)>3e5` → 拒绝（`@5855`，300,000 上限）；`S7()`：JSON 长度 ≤`df=40` 原样，否则用 `[fnv1a, len]` 占位（`@356734`）；`whole` 模式下 `rows: 4e6`（`wF`）；资源预取 `lG=200` 条、单文件 `dW=1<<20`/`Xi=65536`、`SY=1e4`。
- 行/字段协议：`$id`、`$order`、`$createdAt`、`$values`、`$errors`、`$v`、`$clock`（`now`/`today`）、`$record`、`__proto__` 显式拒绝（`w6`：`Name a field by text.`）、`\0rows`/`\0saves`/`\0heads`/`\0cache`/`\0can`/`\0names`/`\0state`/`\0=` 这些内部键前缀。
- 两种 copy 模式：`whole`（整库）与 `rows`（分片），`offlineCopy`、`rowCache`、`saves`、`kept`、`ring:()=>j("notifyTabs")`。
- 文案样例（说明语义）：`The server did not give these records. Try again.`、`Pass the object that db.preview({ merge: draft }) or db.preview({ restore: point, paths }) returned. You can't merge or restore a diff, or a serialized preview.`、`This list has no search. Read it, and filter in code.`、`Scratch…`（scratch 模块）、`Import the function, as import {lend} from "./server/loans.js", or by import() in a classic script.`（`Bi`，stub 的用法提示）。

**返回值形态（observed，`@301288` 与 `install` 尾部）**：引擎对象 `{db, server:Ai, stubs:Wi(Bi), scope, room, assets, client, hot, user, places}`；`install` 解构后挂 `{db, server, room:{__proto__, join, …members}, assets, withVerbs}`，并定义 `db[Symbol.for("claude.user.id")]`、`db[Symbol.for("claude.artifact")]`（= `withVerbs`）、`window[Symbol.for("claude.places")]`；`hosted`（`pn`，`@360952`）= `R4({...e, persists:Et, parts:[nd]}).then(e=>({...e, server:e.stubs}))`。也就是说**挂到 `claude.server` 的是 `stubs`（宿主 RPC 桩）**，`db/room/assets` 是本地引擎（推论：stubs 走 `M2(...)` 的宿主桥，180 s 超时，`@` 内 `let Oe=M2(X.artifact,be,((e,t)=>o(e,t,fY)), async e=> (await claude.scope(e).use("permissions")).request(["scope"])…`）。

**server 与 ui/comments/rooms 的接线（observed）**：`_comments.B4-80l5X.js`（80 KB）与 `comments.2w2TXaWu.js`（30 KB）**同时存在**且都导出 `install`；manifest 给的是 `comments: _comments.B4-80l5X.js`（在 startChunks 里），能力表给的是 `comments.2w2TXaWu.js`。谁被真正装载 **unknown**（`_chunk_loader` 与 `ui` 各引用一次 `_comments`，内核/`_use` 引用的是 `comments`）。

### 11.2.7 六个新模块的"指纹"对比

| 模块 | 传输 | 宿主方法（observed） | 错误码（observed） | 硬限额（observed） |
| :--- | :--- | :--- | :--- | :--- |
| push | `cap:"push"` postMessage | `request`/`setTopic`/`nameTopics` | — | 宿主 `nameTopics` 截断 500 条 |
| session | `cap:"session"` | `send`/`warm`/`stop`/`undo`/`watch`/`cancelCall`/`tray` | `upstream_error`/`unavailable`/`invalid_request`/`busy` | 70 s / 900 s 超时、并发 8 |
| scratch | `cap:"journals"` method=`scratch`（MessagePort） | `open`（→`{disabled,secret}`） | `quota_exceeded`/`unavailable`/`invalid_argument` | 64 MiB / 30 天 / 键 1024 字符 |
| trace | 无（页内） | — | — | 200 条/层、`code` 取 3 帧 |
| ui | `cap:"ui"` + `cap:"session"`(tray) | `share`/`comment`/`people`/`composer` | `invalid_argument` | `:host([available])` 640px、轮询 250 ms |
| server | `cap:"journals"`（19 方法） | `open/load/keep/transfer/artifact/handover/notifyTabs/cachedCode/cacheRows/cacheParts/cachedParts/reopens/create/unsent/recheck/agents/names/chunk/scratch/ping` | 20+（见 2.6） | 16,384 订阅/页、240 shard/页、8,192 键长、3e5 负载、30 s/10 s/22 min 超时 |

---

## 11.3 `midi`：契约有 + 权限门控有 + 模块无（observed）

| 位置 | 观测 |
| :--- | :--- |
| 契约 | `contracts/0.2.106/index.json` 起 `capabilities` 出现 `"midi"`，同版 `inertChanges` 出现 `"midi"`；0.2.114 仍在（`capabilities` 34 项之一，仅在 `capabilities` 与 `inertChanges` 各出现，**无对应 change**） |
| 运行时清单 | `runtime.hash.json:capabilities`（27 项）**无** `midi`；`manifest.ac13cc90c1eb3070.json:capabilities`（27 项）**无** `midi`；`_runtime/` 无 `midi.*.js` |
| 权限模块 | `permissions.DoY0u_jr.js@3294`：`if(l&&typeof l.requestMIDIAccess=="function"&&i.has("midi")&&(l.requestMIDIAccess=()=>o(["midi"])), i.has("speech")) …` —— 把 `navigator.requestMIDIAccess` 换成走权限请求 `o(["midi"])`（即：**midi 只作为"权限点"被门控**） |
| 能力名表 | `_use.Cz2VUvFH.js@14156` 的 `ne=[…"midi"…]`（35 名，含已移除的 `notifications`）；`@14488` 的 `_e=["camera","geolocation","microphone","midi","motion","screenshare","speech"]`（`noModule` 组） |
| 宿主侧权限映射 | `_holder_data.CPKKLeCP.js@111110`：`Nl=[…["midi",["midi"]]]`（能力→Permissions-Policy 名）、`Pl=[…["midi","midi"]]`（能力→设备种类） |
| 主进程响应头 | `app/.vite/build/index.chunk-norvmjlx.js@2327503`：`Llr="camera=(), microphone=(), geolocation=(), display-capture=(), usb=(), serial=(), hid=(), bluetooth=(), midi=(), screen-wake-lock=(), …"`（默认全禁的 Permissions-Policy）；另有 mime 表 `"audio/midi":["mid","midi","kar","rmi"]`（无关） |
| 其余 `midi` 命中 | 仅 `app/resources/i18n/*.json`、`ion/i18n/*.json` 里的语言/文案子串；`frame/types/*/artifact-type/i18n/es-*.js` 是 `"midi"` 子串误命中（大小写不敏感的子串检索） |

**结论**：`midi` 是 v20 新增的**契约占位 + 权限点**（契约 0.2.106 引入，`inertChanges` 里同名），运行时不随包任何 midi API；`navigator.requestMIDIAccess` 被换成一个权限请求钩子，如果 artifact 真的调用它会走 `permissions.request(["midi"])`，但由于没有能力模块提供对应 API，`claude.midi` 只可能是 `_use` 的 `noModule` 空壳：`Te(e,{callable:…, noModule:_e.includes(e), …})` 使该能力不走 fake stub 分支，读 `claude.midi.<x>` 得到 `undefined`。**"为什么没有模块"：unknown**（可能只是待发布占位；`inertChanges` 的 `midi` 暗示文档先行）。

---

## 11.4 内核：`kernel` / `kernel-0.1.x` / `kernel-journal` / `kernel-journal-top`

### 11.4.1 内核选择规则（observed，`app/.vite/build/frame-local-worker/frameLocalWorker.js`）

```js
var rr="0.2.12", ir="0.3.0";
function ar(e){return e!==void 0&&Oe(e)&&ke(e,ir)>=0}
function or(e){return e===void 0||!Oe(e)||e===je?!1:ke(e,rr)<0}
```
- `/_emu/contract` 自述：`rule:"contract < 0.2.12 (and not 0.0.0) ⇒ kernel-0.1.x; else kernel (framesplice.KernelSwitchContract)"`（`@234317`）。
- 服务端拼 `<script>`：`ba(e,t)`：`let n=t&&e["kernel-0.1.x"]?e["kernel-0.1.x"]:e.kernel; … "<script>"+r+"</script>"`（`@60607`），并要求内核文本不含 `</script`/`<!--`（"splice-safe"）。
- journal 开关：`Fe(e)`：`if(e["kernel-journal"]) return {...e, kernel:e["kernel-journal"], transforms:e["transforms-journal"]||e.transforms}`；调用点 `ae=e.journal?Fe(ne.m):ne.m`（`@66900`）——**`journal` 是一个服务端选项**（与 `shell-manifest.build.defines.__JOURNAL__=true` 对应）。

**derived 结论**：本版 `shell-manifest.json` 的 `defines` 含 `__JOURNAL__=true`、`flavour="emulator"`、`MODE="emulator"`，且 `runtime.hash.startChunks[0]="_transforms.Cjpzvcp6.js"`（journal 变体）→ 随包这套（`resources/frame/shell` + `resources/frame/runtime`）是**emulator/journal 组合**；生产（ion）的 `frame-shell` 自报 pin `manifest.58902f39c24e00ae.json`（`/tmp/ocu20/ion/frame-shell.html` 的 `<meta name="frame-runtime-pin">`，以及 `frame-shell-base-DBKg5ENH.js@76292` 的 `fetch(\`${e}/_runtime/start.json?__frame_v=manifest.58902f39c24e00ae.json\`)`），该 manifest **不在** `resources/frame/runtime/_runtime` 里（那里只有 `manifest.ac13cc90c1eb3070.json`）。→ 线上 runtime 走网络按版本取，本地随包的是 emulator/离线那份（observed 差集）。

### 11.4.2 `kernel` vs `kernel-0.1.x`（observed 差集）

| 项 | `kernel.DdVKs7TV.js`（45,138 B，当前契约） | `kernel-0.1.x.Cuno4hho.js`（24,985 B，contract <0.2.12） |
| :--- | :--- | :--- |
| 环境构造 | `Ut(e,t,n)`@33234：含 `brokerGen`、`shell`、`transforms`、`capBudgets` | `wt(e,t)`@14980：无 `brokerGen`、无 `shell` |
| `mount` | `sn`@34749：单次冻结 + 去掉 thenable + 原型只留 call/apply/bind | `me`@16217：`Object.assign(r.impl,o)` 合并式 + `queue` 回放 + `impl.__settled` |
| 能力方法 transform | `env.transforms`(Map) + `buildBoot(b, TRANSFORMS??{}, …)` | `V[cap][method]` 表 + `transform_error` 错误码 |
| 错误码 | — | `capability_disabled`("capability not available in this session")、`not_granted`、`capability_removed`（`@23668`） |
| 安装钩子（transforms 导出被内核调用） | `installDrawnReporter / installPaintReporter / installHotExtras / installLightDark / installAnchorMirror / installFocusKeep / installHostKeyForward / installEscapeForward / installSizeReporter / installTabStop` | 只有 `installSizeReporter`、`installTabStop`、`installEscapeForward`、`installFocusKeep`、`installHostKeyForward` |
| hot/journal 消息 | 有（`__frame_hot`, `__frame_hot_update`, `__frame_hot_verdict`, `__frame_hot_snapshot`, `__frame_hot_snapshotted`, `__frame_hot_restart`, `__frame_hot_held`, `__frame_hot_readdress(ed)` …） | **无**（`__frame_hot*` 0 命中） |
| 其它消息 | `__frame_cap_want/grant/rewired/recovered/telemetry`, `__frame_layout*`, `__frame_first_view`, `__frame_theme`, `__frame_font`, `__frame_read_line`, `__frame_host_quiet/visible`, `__frame_scroll_framed`, `__frame_native_new_tab_off` … | `__frame_cap_recovered/telemetry`, `__frame_host_quiet/visible`, `__frame_scroll_framed`, `__frame_size_poke`, `__frame_theme`… |
| 导航计时 | 无 | `Ue(e,t)` 上报 `navigation` 条目（`responseStart/redirectEnd/domContentLoadedEventStart/connectEnd/…`，`Pt=3e5` 上限）→ `__frame_ready {nav}` |
| `__claude_hot` 清理 | 无 | `He(e,t)` 清理 sessionStorage 里 `^__claude_hot(?:_in)?(?::|$)` 的旧键 |
| 全局 `claude` | `cn()`@35101：构建 `window.claude`，逐能力 pending，定义 `claude.use` | 同（不同实现） |

### 11.4.3 journal 家族的接线（observed）

| 文件 | 大小 | 关键导出/调用 | 位置 |
| :--- | ---: | :--- | :--- |
| `kernel-journal.Dl5MPIj1.js` | 28,030 | 启动器；`n.extras.then(r=>{let m=r?.finishKernel; if(m) return m(n,e,t,()=>x(),f,u,d,p,"") …})`（把控制权交给 transforms-journal） | `@8904` |
| `kernel-journal-top.CI1WHNkX.js` | 39,623 | 顶层（top）侧：`buildBoot` + `hot` 控制器 + 快照/揭示/重载 | `@5283` `pe(...)`, `@13627` |
| `_transforms.Cjpzvcp6.js` | 409,398 | 导出 `buildBoot` **和** `finishKernel`（`@409055`） | `@408850` `gO={}` |
| `_transforms.B5larrWZ.js` | 352,133 | 导出 `buildBoot`，**无** `finishKernel`、无 hot（`__frame_hot` 0 命中） | `@351604` `a8={}` |
| `kernel.DdVKs7TV.js` | 45,138 | 调 `transforms.buildBoot(b, TRANSFORMS??{}, {shellOrigin, mount:sn, shell}, telemetry)` | `@44347` |

**两个 transforms 变体都导出 `TRANSFORMS = {}`（空对象）**（`_transforms.B5larrWZ.js@351604`、`_transforms.Cjpzvcp6.js@408850`）→ derived：v20 已经**没有任何 capability 方法级 transform 注册**；`_transforms` 现在实质是"boot 构建器 + 布局/镶边/焦点/测量钩子集合"（导出名 22 个：`TRANSFORMS, answerLayoutCheck, applyHostQuiet, applyHostVisible, buildBoot, declaresCover, declaresNoJump, declaresSides, drawRefusedNotice, installAnchorMirror, installDrawnReporter, installEscapeForward, installFocusKeep, installHostKeyForward, installHotExtras, installLightDark, installPaintReporter, installSizeReporter, installTabStop, watchBackground, watchFirstView, wireEngagement, wireNav` + journal 版多 `finishKernel`）。

### 11.4.4 `kernel-journal` 的事件与状态（observed）

| 项 | 观测 |
| :--- | :--- |
| `addEventListener` 类型（17） | `abort, afterprint, auxclick, click, error, focus, keydown, load, message, pagehide, pageswap, pointerdown, pointermove, readystatechange, securitypolicyviolation, unhandledrejection, unload` |
| 快照状态串（文件头 `@0–120`） | `ok, empty, snapshot_error, snapshot_timeout, unclonable, oversize, unavailable, restore_error, withheld` |
| 错误名归一化 | `["TypeError","RangeError","ReferenceError","SyntaxError","DataCloneError","QuotaExceededError","AbortError","TimeoutError","SecurityError","Error","other"]`（首字母归 `other`） |
| Symbol 键 | `Symbol.for("scope")`、`Symbol.for("early")`、`Symbol.for("claude.hot.moves")`(`@1302`)、`Symbol.for("claude.hot.cut")`；另有 `Symbol.for("frame.hostTags")` |
| storage key | `__claude_hot` / `__claude_hot:<key>`，正则 `^__claude_hot(?:_in)?(?::|$)`、key `/^[0-9a-z]{1,32}$/`；`__claude_hot_in` |
| 焦点/惯性 | `focusAsked`（拦截 `HTMLElement.prototype.focus`/`blur`：`document.hasFocus()` 为假或元素不可见/`:disabled` 时把请求记成 `focusAsked=[el,args]`，`pointerdown` 清除）；`attachShadow` 打标；`isEvalSupported`；`javascript:` URL 归一为 `javascript:void(0)`（`@` 内 `ke=["javascript:;","javascript:void(0)","javascript:void(0);",…]` 是 React 允许表） |
| 路由/证书 | `/^\/_f\/[^/]+/` 路径解析（`te()`）、`?r=` 版本参数、`?__frame_copy=`/`__frame_v`/`__frame_call`/`__frame_r` 剥离（`ce()`）、`__frame_nav`（外链点击 → 宿主拦截）、`__frame_cred`/`__frame_init`/`__frame_connect`/`__frame_ready`/`__frame_alive`/`__frame_init_wait`/`__frame_keys_all`/`__frame_size_poke`/`__frame_cached_chunks`/`__frame_cache_chunk`/`__frame_cached`/`__frame_cap_telemetry`/`__frame_reveal_hold`/`__frame_reveal_ready`/`__frame_scroll`/`__frame_draft_ask`/`__frame_rtc_lockdown_failed` |
| 预取/缓存 | 把 `_runtime/<chunk>` 预取成 blob URL，`sessionStorage["__frame_cached:<chunk>"]` 记标记（`S(a,6e3,e,t)`，6 s 内重试），`__frame_cache_chunk` 向宿主索要 10 s（`setTimeout(e,1e4)`） |
| `submit` | **没有** `submit` 监听；两内核里的 `submit` 命中都是 React 的 `javascript:throw new Error('React form unexpectedly submitted.')` 允许表（7 处） |
| 用途（inferred） | 内核的"启动器 + 页内日志/热身"层：在 `/_f/<id>/` 页面里建立 init/cred/connect 握手、接管焦点/滚动/导航、缓存并加载 runtime 分块，然后交给 `transforms-journal.finishKernel` 继续 |

### 11.4.5 `kernel-journal-top` 的消息、快照与数据（observed）

| 项 | 观测 |
| :--- | :--- |
| `addEventListener` 类型（10） | `abort, beforeunload, error, keydown, load, message, navigate, readystatechange, securitypolicyviolation, unhandledrejection`（`navigate` 用于 `adopt()`：监听 `window.navigation` 以便回滚 URL） |
| hot 消息（主机→frame） | `__frame_hot_update {id, from{ver,seq}, to{ver,seq}, changed, required, update…}`、`__frame_hot_snapshot {gen, timeoutMs, deadline, handoff, key, seq, note}`、`__frame_hot_restart {note?, required:"hard-reload"?}`、`__frame_hot_cancel`、`__frame_revealed`、`__frame_hot_overlay` |
| hot 消息（frame→主机） | `__frame_hot {ready, accept, demand, …}`、`__frame_hot_ready {gen}`、`__frame_hot_verdict {id, verdict}`（`restart`/`adopt`/`deferred`/`applied`）、`__frame_hot_acted {…}`、`__frame_hot_held {gen}`、`__frame_hot_snapshotted {gen, handoff, bytes, errName?}`、`__frame_reveal_hold`、`__frame_reveal_ready`、`__frame_cap_rewired {brokerGen}` |
| snapshot 生成 | `Ke(e)`（`@14256`）/`Q()`：`JSON.stringify(snapshot)` → `errName` 归一 → 字节数用 `TextEncoder` 量 → **超过 262,144（256 KiB）判 `oversize`**（`@15547`）→ 正常写 sessionStorage |
| sessionStorage 记录 | 键 `__claude_hot[:key]`，值形如 `{"at":<ms>,"kv":1,"gen":<n>,"from":{"ver":…,"handoff":"ok","seq":…,"note":…},"k":<capture>,"data":<snapshot JSON>}`（`stamp()` 返回 `{"at":……,` 或 `{`）；`k` 来自 `attachExtras` 的 `capture()`/`typed()` |
| 载入/恢复 | `W(e,t,n)`：读 `__claude_hot:<k>` → `JSON.parse` → 校验 `clearsSlots`/`gen` → 返回；随后 `de(r,a,n)` 清理其他 `__claude_hot*` 键；`restore_error`/`unavailable` 是失败分支 |
| 判定（`Y` 状态机，`pe(...)`@5283） | `asked(gen, …)`、`goes()`（abort 信号，3 s 兜底 `C(e,3e3)`）、`hands(E,k,B)`（决定是否 handoff：`inJournal`、`came`、`before`、`length`…）、`gave()`、`updates({stay})`→`verdict:"deferred"`、`handled(e,t)` → `verdict` 为 `restart` 或 `adopted`，失败记 `adopt_failed`/`adopt_skipped`/`adopt_reverted`/`adopt_revert_skipped`/`adopt_revert_failed` |
| 等待 IME | `H?.holdForIme()` → 期间发 `__frame_hot_held`，结束后再继续快照（`@` 内 `c===null?a():…We=!0,K({__frame_hot_held:!0,gen:X},F)`） |
| 恢复旧键/重载 | `Re(e)`：清 `E,k`、`removeItem(l(a?.k))`；`Le(e,t,n)` 等 `e.then(...)` 记录 `comingK`；`_e(e,t,n)`：把 `/_f/<old>/…` 重写为 `/_f/<new>/…`（保留 query，去掉 `__frame_t`） |
| 缓存/重试 | `?__frame_copy=<i>&__frame_nth=<n>` 的 document.write 重试（`f` 计数 `--f`）、`__frame_held`/`__frame_ok`（用 blob 脚本触发 `__frame_held()` 检查 `getComputedStyle(t).order===He`）、`__frame_pass`（cookie 传递，`document.cookie=\`${ot}=${r};path=/…\``） |
| `persist` | `Symbol.for("claude.hot.persist")`（`@3962`）：`ready(fn,{persist:true})` 时钩住 `e.use` 并在恢复后 `E("db").then(e=>e.loaded(n))`（`@7136`）；`claude.hot.persist` 与 `claude.hot.moves` / `claude.hot.cut` 一起构成 hot 的三件公开钩子 |
| `traces` / `claude.places` / `claude.traced` | **在这两个 journal 内核里 0 命中**（observed：两文件 `grep` = 0）。这三个 Symbol 的归属是 `trace.DZ52jvak.js@0–29`（定义）、`_use.Cz2VUvFH.js@0`（转发）、`server.CCFXzVi6.js@333935`/`_transforms.Cjpzvcp6.js@366861`/`_server_files.BkRrqGUI.js@7013`（使用）。`claude.places` 的结构：`{path(el), placed(el,{of,within,stood})→{draft,at}}`（server 侧）、trace 侧 `placed(e)`/`path(t)` |

**用途（inferred）**：`kernel-journal-top` 是 frame 的"热更新/重启"顶层控制器：宿主发 `__frame_hot_update`，frame 用 `claude.hot` 判定（`defer`/`restart`/`adopt`），restart 前把状态压缩成 ≤256 KiB 的 JSON 快照写进 `sessionStorage.__claude_hot:<key>`，下一页（新 `/_f/<ver>/`）启动时读回；`adopt()` 则在原页面上直接把 URL 换到新版本目录（失败回滚并上报 `adopt_reverted`）。所以这里的 "journal" 是**跨重载的状态日志/交接**，不是"事件流日志"。（与上一轮 v20 文档 3.3 的推断"事件日志层"有修正：事件监听主要是焦点/滚动/快照相关，真正的 journal 是 sessionStorage 快照 + `__frame_hot_*` 协议。）

---

## 11.5 `runtime.hash.json` 其余字段 + 非模块文件 + manifest

### 11.5.1 `runtime.hash.json` 全字段（observed，2912 B，asar@116960256）

| 字段 | 值 | 说明 |
| :--- | :--- | :--- |
| `kernels` | 4 项：`kernel`→`kernel.DdVKs7TV.js`(45,138)、`kernel-0.1.x`→`kernel-0.1.x.Cuno4hho.js`(24,985)、`kernel-journal`→`kernel-journal.Dl5MPIj1.js`(28,030)、`kernel-journal-top`→`kernel-journal-top.CI1WHNkX.js`(39,623) | 每项带 `sha32` |
| `sha32` | `kernel=f2d3086f…`、`0.1.x=fbba331c…`、`journal=af6f2136…`、`journal-top=85054977…`、`worker=c4796e7a…`（**derived：= SHA-256 十六进制前 32 位**，同 md5 校验为 false；4 内核 + worker 共 5 项全部验真） |
| `manifestFile` | `manifest.ac13cc90c1eb3070.json` | 运行时清单文件名（也是 startChunks/loader 的对齐依据） |
| `capabilities` | 27 名字 → 26 文件（`self` 与 `artifact` 同为 `artifact.D1MT6Fv1.js`） | 无 sha32，只有文件名 |
| `transforms` | `_transforms.B5larrWZ.js`（352,133） | 非 journal 版（只有 `buildBoot`，无 hot） |
| `worker` | `{file:"_worker.BfQbkFRB.js", sha32:"c4796e7a…f3"}` | **文件只有 30 字节**：`(function(){"use strict"})();`，即空 worker 存根 |
| `draftView` | `draft-view.5589935cb1a88fc8.js`（46,780） | 草稿页"回放器"：`Sr=2097152`、`lt=1e7` 边界夹取；按 `{type:"scroll"|"press",seq,x,y,deltaY,deltaX}` 事件重放，`MessagePort` 通信，状态 `"ready"`/`"failed"`/`"unsealed"`，结尾 `vr(window)`（监听父窗口 `message`，校验 `data-shell-origins` 后取端口）；与 shell-manifest `defines.FRAME_DRAFT_VIEW_FILE` 同名 |
| `startChunks` | 12 项（见 5.2） | 首启预取列表 |
| `fonts` | 19 项（全部以 `Anthropic*` / `anthropicons*` 开头） | **derived**：`_runtime` 里共有 **105 个 .woff2**，19 个 Anthropic 系全部在列且文件都在；另 86 个是 16 个第三方字族（BebasNeue/Caveat/DMSans/Inter/Lato/Lora/Manrope/Montserrat/Nunito/OpenSans/PlayfairDisplay/Poppins/Raleway/Roboto/SpaceGrotesk/WorkSans）及其 OFL md，未列入 `fonts`（属 artifact-type 编辑器用） |

### 11.5.2 `startChunks`（12）与 `_chunk_loader`（36）（observed / derived）

`startChunks` = `_transforms.Cjpzvcp6.js, server.CCFXzVi6.js, user.DXQ9h24B.js, permissions.DoY0u_jr.js, ui.DcUpD514.js, _server_files.BkRrqGUI.js, _server_live.CBfezVkZ.js, _server_undo.Bqrc1_cE.js, _server_computed.C-KCMyCJ.js, _server_text.oysnINQQ.js, _server_lazy.D1qTYXRE.js, _comments.B4-80l5X.js`（12 项，全部存在）。

`_chunk_loader.kjviEmL6.js`（7,043 B）自述：
- `(function(){"use strict"; var a=(e=document)=>e.scripts[0]?.nonce??""` → 用**页面首个 script 的 nonce** 注入 blob-URL `<script type=module>`（与 shell-manifest 的 CSP `script-src 'nonce-{nonce}'` 对齐）；
- `window.__frameChunkLoaders[s] = t => o(t, layer)`（`@423`），每个条目 `{footer, integrity}`；`footer` 是一段 `dispatchEvent(new CustomEvent(import.meta.url,{detail:{<导出名>:<局部名>,…}}))`，把模块导出"交给"加载器（无需 ESM 导入）。
- 它登记了 **36** 个条目（不只是 12 个 startChunks）= **26 个能力模块**（`server, user, permissions, ui, artifact, assets, call, comments, db, desktop, dictation, downloads, embed, endpoints, files, mcp, network, paste, push, reads, room, sample, scratch, session, trace, tts`）+ **10 个非能力块**（`_transforms.Cjpzvcp6, _server_files, _server_live, _server_undo, _server_computed, _server_text, _server_lazy, _comments, _server_unsent, _indexed_db`）。其中 4 个能力模块（`server, user, permissions, ui`）+ `_transforms.Cjpzvcp6` 已是 startChunks 成员，其余 30 条为懒加载候选。
- **derived 异常**：36 条 `integrity`（`sha256-<base64>`）对解包文件**全部不匹配**（对 `file`、`file+footer`、`footer+file` 三种拼法都不匹配；已对 `user.DXQ9h24B.js` 逐字节验算）。结论：这份 `_chunk_loader` 的 SRI 与当前 `_runtime` 字节不是同一次构建（或 SRI 是对别的产物算的）= 观测到的自洽性缺口；不影响其条目名/导出名可信度（导出名与各文件尾部 `dispatchEvent` 一致）。

### 11.5.3 `transforms` / `worker` / `draftView` 小结

| 字段 | 文件 | 字节 | 是什么（observed/inferred） |
| :--- | :--- | ---: | :--- |
| transforms | `_transforms.B5larrWZ.js` | 352,133 | boot/布局/镶边钩子包（非 journal）；`TRANSFORMS={}` |
| transforms（journal） | `_transforms.Cjpzvcp6.js` | 409,398 | 同上 + `finishKernel` + hot/reveal 逻辑；`TRANSFORMS={}` |
| worker | `_worker.BfQbkFRB.js` | 30 | 空 IIFE 存根（可能为 `new Worker()` 占位；inferred） |
| draftView | `draft-view.5589935cb1a88fc8.js` | 46,780 | 草稿页交互回放（scroll/press），`MessagePort` + `data-shell-origins` 校验 |

### 11.5.4 `manifest.ac13cc90c1eb3070.json`（2055 B，asar@112266251）

顶层键 **31** = `capabilities`（1 键，值 27 条，同 runtime.hash）+ **30 个名字→文件**，分五组（1 + 4 + 5 + 9 + 12 = 31 对账）：

| 分类 | 键 |
| :--- | :--- |
| 能力（27，**是 `capabilities` 的值，不是顶层键**） | `artifact assets call comments db desktop dictation downloads embed endpoints files mcp network paste permissions push reads room sample scratch self(→artifact) server session trace tts ui user` |
| 内核（4） | `kernel`→`kernel.DdVKs7TV.js`、`kernel-0.1.x`→`kernel-0.1.x.Cuno4hho.js`、`kernel-journal`→`kernel-journal.Dl5MPIj1.js`、`kernel-journal-top`→`kernel-journal-top.CI1WHNkX.js` |
| 启动/加载（5） | `chunkLoader`→`_chunk_loader.kjviEmL6.js`、`topLevel`→`_top_level.DeN_dQNR.js`、`worker`→`_worker.BfQbkFRB.js`、`transforms`→`_transforms.B5larrWZ.js`、`transforms-journal`→`_transforms.Cjpzvcp6.js` |
| server 家族（9） | `serverCapture`→`_server_capture…`、`serverComputed`、`serverDigest`、`serverFiles`、`serverLazy`、`serverLive`、`serverText`、`serverUndo`、`serverUnsent` |
| 其它（12） |  `comments`→`_comments.B4-80l5X.js`、`fileCache`→`_file_cache.BYb5uUWj.js`、`routes`→`_routes.C2k2xRXo.js`、`translate`→`_translate.Dwuf8q51.js`、`use`→`_use.Cz2VUvFH.js`、`indexedDbWorker`→`_indexed_db_worker.Bkhaxkkb.js`、`webkitStorage`→`_webkit_storage.B7TPVnyT.js`、`keyholder`→`keyholder.3241bedcd4470c16.js`、`lock`→`lock.5ecf2f4d83e6260d.js`、`lockHolder`→`lock-holder.851091339aa58b57.js`、`lockStandIn`→`lock-stand-in.73ca7940bd7f6f98.js`、`lockWorker`→`lock-worker.99ad258147c7ac96.js` |

**derived 差集（重要）**：
- manifest 声明的 56 个 `.js` 中，**3 个文件不存在**：`lock-holder.851091339aa58b57.js`、`lock-stand-in.73ca7940bd7f6f98.js`、`lock-worker.99ad258147c7ac96.js`（全盘 `grep -rl "lock-holder" /tmp/ocu20` 只在 manifest 里命中）。它们应为锁/仲裁用的 worker 系列（`lock.*` 自身只有 13 字节 `"use strict";`）。
- `_runtime` 里另有 **15 个 .js 既不在 runtime.hash 也不在 manifest**：`_guide`、`_holder_data`、`_holder_updates`、`_holder_user`、`_indexed_db`、`_page_draft`、`_popup`、`_presence`、`_resident`、`_server_follow`、`_shader_wait`、`_view`、`_watch`、`draft-view`、`mermaid-12.4.1.min.js`（其中 `draft-view` 在 runtime.hash.draftView、`_server_follow` 在 server 的 `rK` 里、`_indexed_db` 在 chunk_loader 里 —— 部分是被别处引用的）。

### 11.5.5 `_runtime` 非模块文件一览（observed；角色为 inferred）

| 文件 | 字节 | 导出/形态 | 角色（一眼判断） | 被谁引用 |
| :--- | ---: | :--- | :--- | :--- |
| `_chunk_loader.kjviEmL6.js` | 7,043 | IIFE，`window.__frameChunkLoaders` | 用 nonce+blob URL 装载 runtime 分块（36 条目 + footer 导出表 + SRI） | `indexed_db`、manifest |
| `_comments.B4-80l5X.js` | 80,417 | `vi as install` | 第二份 comments 实现（更大：views/slides/drafts/regions/cursor/spans） | startChunks、manifest、`ui`×1 |
| `_file_cache.BYb5uUWj.js` | 3,054 | IIFE | 静态资源缓存策略（`__frame_cached_files`、`force-cache`/`no-store`、`style/script/preload`） | manifest `fileCache` |
| `_guide.yZ6TKdar.js` | 25,253 | `Ct as guide` | 页面可见性/滚动/可交互元素"向导"（`scroll, visible, sticky, aria-label, aria-rowcount, chart, watch, instant, fixed, contents`；Symbol `frame.endRoom`/`frame.press`） | `_translate` |
| `_holder_data.CPKKLeCP.js` | 126,954 | `Fu as holdData` | **宿主侧**数据持有器：IDB `frame-db-cache`/`frame-journal-parts`、`journals` 分发（19 方法）、权限策略串 `Rl()`、`Ml={self,artifact}` | `keyholder` |
| `_holder_updates.DWxqrGpi.js` | 12,585 | `H as createUpdater` | **宿主侧** hot 更新驱动器：cookie `__Host-frame-runs`、`__FRAME_PREAMBLE.at`、发 `__frame_hot_update`、收 `verdict/snapshotted`、holder 状态 `adopted/flush` | `kernel-journal-top` |
| `_holder_user.DAIroICt.js` | 37,093 | `$t as holdUser` | **宿主侧**用户/权限持有器（`__frame_cap`/`__frame_cap_r`、`unverified/transient/refused/unreachable/timeout`） | `_holder_data` |
| `_indexed_db.CGLgrwiG.js` | 19,369 | `ye as startClient` | 把 IndexedDB API 代理到 worker（消息序号/`received` 重排、`messageerror` 重发、`__frame_port_loss`）；失败文案 `IndexedDB couldn't load. Check your connection.` | `_indexed_db_worker`、`_webkit_storage`、chunk_loader |
| `_indexed_db_worker.Bkhaxkkb.js` | 2,827 | IIFE（`__frame_indexed_db`/`__frame_worker`） | IDB worker 侧的代理端（`postMessage`，`Blob`/`crypto`/`location`） | manifest `indexedDbWorker` |
| `_webkit_storage.B7TPVnyT.js` | 3,260 | IIFE | WebKit 下的同款 IDB 垫片（键同 `__frame_indexed_db`/`__frame_worker`） | manifest `webkitStorage` |
| `_page_draft.CNHBVBvb.js` | 54,954 | `Xr as installPageDraft` | 页面草稿层（`__frame_claude_draft(_ask/_drawn)`、`__frame_viewport`、`frame.draftShown`、`frame.light`、`claude.hot.moves`） | `_translate` |
| `_popup.CtVQNfg5.js` | 3,419 | `_ as install` | 重写 `window.open`：800×600、`popup,` feature、`document.write` 空文档 + `CSP script-src 'none'; frame-src 'none'; form-action 'none'`、`__frame_popup`/`__frame_popup_ready`、`pagehide` 自动关闭 | `_transforms.Cjpzvcp6` |
| `_presence.BN6RVa07.js` | 27,161 | `Qe as installPresence` | 在线/活动存在性（`__frame_claude_activity`、`__frame_db_ev`、`__frame_lit`、`frame.wrote`） | 两个 `_transforms` |
| `_resident.CpKPBNyI.js` | 92,192 | `Ls as answerPage`,`_s as installResident` | 页面驻留/预览侧栏（`frame.sandboxPort`、`frame.previewAside`、`frame.endRoom`、`frame.press`、`frame.placed`） | `_comments` |
| `_routes.C2k2xRXo.js` | 21,972 | IIFE | 拦截 `fetch`/XHR：`/_f/<id>/` 路由、追加 `__frame_t` 令牌、`Symbol.for("claude.fetchRoute")`/`("claude.isRoute")`、body 流式重放 | manifest `routes` |
| `_shader_wait.C17MlD1f.js` | 750 | IIFE | 打补丁等 WebGL `linkProgram`/`getProgramParameter` 完成（`37297`/`2`/`12e4` 常量），用于截图/绘制就绪 | `kernel-journal`、`kernel-journal-top`、`_transforms.Cjpzvcp6` |
| `_top_level.DeN_dQNR.js` | 53 | `bootTopLevel` | 顶层（top-level/非 frame）引导：`function e(e,t){t.settle()}` | manifest `topLevel` |
| `_translate.Dwuf8q51.js` | 16,764 | `je as install` | 翻译/多语言管线（`usable/translating/unusable/hidden`、`__frame_key`、`frame.draftShown`/`previewAside`） | manifest `translate` |
| `_use.Cz2VUvFH.js` | 18,185 | `at as use`, `Le as default` | `claude.use()` 能力代理：名字表、`Z={self:"artifact"}`、`Q` 方法元数据、版本表、Proxy（`available`、callable/`noModule`/`host`/`journal` 分类） | manifest `use`、`window.claude.use` |
| `_view.Dwarnbot.js` | 18,667 | `pe as answerView` | "视图"截图/呈现收尾（隐藏 canvas/iframe/字体、`frame.viewPicture`、`frame.previewAside`、`frame.draftShown`） | `_translate` |
| `_watch.mqFMOcJH.js` | 6,477 | `h as tellErrors`,`R as watch` | 页面错误捕获（`unhandledrejection`、错误名归一、`__frame_page_errors(_ask)`、`__frame_trouble`） | 两个 `_transforms` |
| `_worker.BfQbkFRB.js` | 30 | 空 IIFE | 空 worker 存根 | manifest `worker` |
| `draft-view.5589935cb1a88fc8.js` | 46,780 | IIFE | 草稿回放器 | runtime.hash `draftView` |
| `keyholder.3241bedcd4470c16.js` | 11,136 | IIFE | 帧内 OAuth/PKCE 密钥保管：IDB `frame-keyholder`、`/api/frame/bridge/top/begin`、`/v1/oauth/token`（`code_verifier`、`redirect_uri …/api/frame/bridge/top/code`）、头 `X-Frame-Key-Who`/`X-Frame-Key-Seal`/`X-Frame-Key-Refused`、`/as/<slug>/pass` | manifest `keyholder` |
| `lock.5ecf2f4d83e6260d.js` | 13 | `"use strict";` | 空（`lock-holder`/`lock-stand-in`/`lock-worker` 三个配套文件缺失） | manifest `lock` |
| `mermaid-12.4.1.min.js` | 3,824,800 | UMD/IIFE | vendored mermaid **12.4.1**，首行改注 `/*! Changed by Anthropic on 2026-12-16: mermaid@12.4.1 dist/mermaid.min.js */` | 无字符串引用（artifact 运行时按需取） |
| `manifest.ac13cc90c1eb3070.json` | 2,055 | JSON | 运行时清单 | 见 5.4 |
| 字体 105×`.woff2` + 19×`*-OFL.md` | — | — | 19 个 Anthropic 字体在 `runtime.hash.fonts`，86 个第三方字体未列入 | — |

### 11.5.6 宿主侧配对（observed / derived）

| 项 | 观测 |
| :--- | :--- |
| `resources/frame/shell/shell-manifest.json`（50,330 B，asar@116963168） | `v=1`、`appsSha=cd152b35…`、`flavour="emulator"`、`builtAt="2026-12-28T12:03:41Z"`、`bundleId="d7f7f258e0cabf6f"`、`entries` 13 个（`appDb/base/broker/call/chrome/deferred/dictation/embed/html/keep/lock/readaloud/shell`）、`files` 229 项、`runtime:{contracts:[147], hash:"manifest.ac13cc90c1eb3070.json"}`、`template`（`stamper:"ion-edge handleFrameShell"`、`html:"frame-shell.html"`、`placeholders` 6、`stamps` 6）、`build.defines`（`FRAME_DRAFT_VIEW_FILE`、`FRAME_RUNTIME_HASH`、`FRAME_RUNTIME_START_CHUNKS`(12)、`__JOURNAL__=true`、`MODE="emulator"`、`FRAME_SHELL_DEV_SERVER=false`） |
| ion 生产 shell | `ion/frame-shell.html`（51,418 B）`frame-runtime-pin="manifest.58902f39c24e00ae.json"`；`ion/assets/v1/frame-shell-*.js`（broker 759,169 B、deferred 510,159 B、base 205,679 B、DQABHh27 252,787 B …）；`frame-shell-base@76292` 从网络取 `${shellOrigin}/_runtime/start.json?__frame_v=manifest.58902f39c24e00ae.json`（`start`/`more` 两段 + `Ky&&i` 的 `v` 版本） |
| 配对结论 | 随包的 `resources/frame/{runtime,shell}` 是 **emulator/journal**  flavour（manifest ac13cc90…），与 ion 的生产 shell（58902f39…）**不同 pin**；两个 manifest 只差版本号命名，`_runtime` 目录里只有 ac13cc90… 那份 → 生产的 runtime 资源按 URL 版本取（observed） |
| 宿主 shell 的 `frame-shell-broker` | 实现 `session`（`watch/tray/cancelCall/send/warm/stop/undo`、并发 8 → `busy`）、`push`（`setTopic/nameTopics/request`，`nameTopics` 500 条）、`mcp`/`sample`/`endpoints` 的 `cancelCall`、以及 `journals`（经 `_holder_data`） |

---

## 11.6 `self` 为什么指向 `artifact` 的文件（alias 机制）

四份独立证据（observed）拼成一条链：

1. **清单层**：`runtime.hash.json:capabilities.self = "artifact.D1MT6Fv1.js"`（`manifest.ac13cc90c1eb3070.json` 同），与 `capabilities.artifact` 是同一个文件；契约 0.2.114 的 `capabilities` 同时列 `artifact` 与 `self`（`changes` 里有 `self`、`self-edit-in-place`、`self-edit-live-docs`、`self-sync-regions`；`inertChanges` 有 `self-consent-retired`、`self-prompt-reframe`）。
2. **模块层**：`artifact.D1MT6Fv1.js` 自己挂两个名字：`e.mount("self",t)`（`@10563`，`publish:false` 分支）与 `e.mount("self",k)`（`@11213`，正常分支）；`artifact` 名则经 `D(e,api)` 挂（有 `capabilities.server` 时 `e.mountPromise("artifact", claude.use("db").then(db => db[Symbol.for("claude.artifact")] ?? …))`，`@5335`）。配置读取同时兼容两处：`b=e.capabilities.artifact?.config??e.capabilities.self?.config`（`@10075`）。
3. **解析层**：`_use.Cz2VUvFH.js@15919` `Z={self:"artifact"}`，随后 `k=e=>Object.hasOwn(Z,e)?Z[e]:e`；`claude.use("self")` 会被改写成 `claude.use("artifact")` 查模块（在 `ne` 名表里两者都在，`@14156`）。同文件 `@17821` 还有 `journal: ce in Object(F.claude)&&/^(db|room|server)$/.test(e)`（只对 db/room/server 开 journal 模式）。
4. **宿主层**：`_holder_data.CPKKLeCP.js@111078` `Ml=new Set(["self","artifact"])`（与设备类能力集合 `Nl`/`Pl` 并列，说明宿主也把这两个名字视作同一个"self/artifact"族）。

**inferred 语义**：`self` 是 v20 给 artifact 的"自我/自指"别名（artifact 内部改自己、同步区域等 `self-*` 能力），实现、配置、模块、宿主集都复用 `artifact`；因此 `runtime.hash.json` 的 27 条能力只有 26 个文件。是否在 `window.claude` 上也同时挂 `self` 与 `artifact`：`kernel@35101 cn()` 按 preamble 里出现的能力名逐个 `Kt(e,t,e[t])`，`mount("self")` 会写入 `claude.self`；`claude.artifact` 则可能被 `mountPromise` 后写 —— 两个名字都会出现（inferred）。

---

## 11.7 未查明 / unknown

| 项 | 查过什么 | 结论 |
| :--- | :--- | :--- |
| `midi` 为何只有契约 | 契约 0.2.100–0.2.114 全量 key 扫描、`_runtime` 全文件 `grep -i midi`、`app/.vite/build/*.js`、`ion/assets/v1/*.js`、i18n | 只有契约 + `permissions` 钩子 + `_use` 名表 + `_holder_data` 映射 + 主进程 Permissions-Policy；**无 midi 模块/API**。原因（发布策略）unknown |
| `lock-holder` / `lock-stand-in` / `lock-worker` | `find /tmp/ocu20 -name "lock-*"`、全盘 `grep`、`shell-manifest.files`、`frameLocalWorker` | manifest 声明但包内不存在；谁在服务它们 unknown（可能由别处按需生成/另一 flavour） |
| `_chunk_loader` 的 36 条 SRI 全不匹配 | 逐条对 `plain`/`file+footer`/`footer+file` 算 sha256 比对 | 观测到系统性不匹配，原因 unknown（跨构建/跨 flavour 打包） |
| 两份 comments（`comments.*` vs `_comments.*`）谁生效 | manifest/runtime.hash/`_chunk_loader`/`ui` 引用点、内核字符串 | 两者都在包里且都导出 `install`；决定逻辑未在可读代码中定位到 → unknown |
| `_server_digest` 的调用方 | `grep -o "_server_digest" *.js` 仅 manifest；server 的 `rK` 无 digest 键 | 通过别处（manifest 键 `serverDigest` + 动态名字）装载；具体调用点 unknown |
| `_worker.BfQbkFRB.js` 30 B 存根的用途 | 文件全读、manifest/runtime.hash `worker` 字段 | 空 IIFE；谁 `new Worker` 它 unknown（inferred 占位） |
| `mountPromise` 的实现体 | `grep mountPromise kernel*.js` = 0；`_transforms.*` 只有 1 次使用 | 实现位于 `buildBoot`/宿主侧（未逐行定位）→ 语义为 inferred |
| 生产 runtime (`manifest.58902f39…`) 内容 | 全盘 `grep 58902f39` 只在 ion 的 shell 三个文件 + html | 包内无该 manifest → unknown（线上按 URL 取） |

---

## 11.8 证据索引（E-ID | 类型 | 位置 | 支撑结论）

| ID | 类型 | 位置 | 支撑结论 |
| :--- | :--- | :--- | :--- |
| E-1 | observed | `app.asar:resources/frame/runtime/runtime.hash.json`（asar@116960256，2912 B） | 27 能力/26 文件、kernels 4、fonts 19、startChunks 12、transforms/worker/draftView/manifestFile |
| E-2 | derived | 同 E-1，`sha32` 与 4 内核 + `_worker` 文件 SHA-256 前 32 hex 全等 | `sha32`=sha256[:32]（md5 为 false） |
| E-3 | observed | `app.asar:.../_runtime/manifest.ac13cc90c1eb3070.json`（asar@112266251，2055 B，31 键） | 运行时清单结构；`manifestFile` 对应 |
| E-4 | derived | 同上 vs 目录列举：56 个声明 .js 里 3 个缺失（`lock-holder/lock-stand-in/lock-worker`）；15 个 .js 未列 | 清单元数据缺口 |
| E-5 | observed | `app.asar:.../_runtime/artifact.D1MT6Fv1.js@10075,5335,10563,11213`（asar@111932269） | `capabilities.artifact?.config??capabilities.self?.config`；`mountPromise("artifact",use("db").then(db[Symbol.for("claude.artifact")]))`；两处 `mount("self",…)` |
| E-6 | observed | `app.asar:.../_runtime/_use.Cz2VUvFH.js@15919,14156,14488,17537,17821`（asar@111604878） | `Z={self:"artifact"}`；能力名表 35；`_e` 设备组含 midi；`There is no capability named`；`journal: ce in claude && /^(db|room|server)$/` |
| E-7 | observed | `app.asar:.../_runtime/_holder_data.CPKKLeCP.js@111078,111110,84172,40427,149`（asar@109739502） | `Ml={self,artifact}`；`Nl/Pl` 含 midi；`journals` 分发与 `scratch` 端口；IDB `frame-journal-parts` |
| E-8 | observed | `app.asar:.../_runtime/kernel.DdVKs7TV.js@33234,34749,31664,35101`（asar@112209964） | `env` 字段与 `pipe` 空实现；`sn` 冻结 mount；preamble→能力表；`window.claude` 构建 |
| E-9 | observed | `app.asar:.../_runtime/kernel-0.1.x.Cuno4hho.js@14980,16217,23668`（asar@112117326） | 旧 `env`/合并式 mount/`__settled`/`capability_disabled` |
| E-10 | observed | `app.asar:.../_runtime/kernel-journal.Dl5MPIj1.js@0–120,1302,8904,10100,11217`（asar@112181934） | 快照状态串/错误名表/hot Symbol/`finishKernel` 委托/`pageswap` 等事件 |
| E-11 | observed | `app.asar:.../_runtime/kernel-journal-top.CI1WHNkX.js@3962,5283,8944,12433,13627,14256,14471,15547`（asar@112142311） | hot 协议、verdict、快照 262,144 阈值、sessionStorage `__claude_hot` 结构、`claude.hot.persist` |
| E-12 | observed | `app.asar:.../_runtime/push.B5N7EOpW.js@0,960,1020`（asar@116120365，1300 B） | `request/setTopic/nameTopics` + shell 桥样板 + `{activation:true}` |
| E-13 | observed | `app.asar:.../_runtime/session.WG9JM_LJ.js@1876,1981,2208,2482,2664,2731`（asar@116551609） | `send/warm/onMessages/stop/undo`；`__frame_session_ev`；错误码与 70 s/900 s 超时 |
| E-14 | observed | `ion/assets/v1/frame-shell-broker-5gZhFqSD.js@727315,732207,631931` | 宿主侧 session 方法/`busy`；push `setTopic/nameTopics(500)/request` |
| E-15 | observed | `app.asar:.../_runtime/scratch.DpwXWdLF.js@197,597,845,2068,2767,5122,6399`（asar@116181738） | 64 MiB/30 天/键 1024；IDB `frame-scratch`/`rows`；HKDF+AES-GCM+HMAC；journals `scratch` 端口；`mountPromise` |
| E-16 | observed | `app.asar:.../_runtime/trace.DZ52jvak.js@0–29,684,830,845`（asar@116555073） | 4 个 Symbol；`data-inspecting`/`data-trace-*`；200 条上限 |
| E-17 | observed | `app.asar:.../_runtime/ui.DcUpD514.js@3503,4540,5664,7935,18822`（asar@116565272） | `share/comment/people/composer`；`/artifact-tray` iframe；`claude-composer` 自定义元素；`session.tray` |
| E-18 | observed | `app.asar:.../_runtime/server.CCFXzVi6.js@17422,361759,136264,302266,301517,301288,360952,346030,346102,35981,361567,361665–361679,356734,5855`（asar@116188184） | 分块映射 `rK`；`Gy`；journals 客户端；`mountPromise`；引擎返回形态；16,384 订阅/240 shard/8192 键/超时/3e5 负载/`df=40` |
| E-19 | observed | `app.asar:.../_runtime/_transforms.B5larrWZ.js@351604`（asar@~）与 `_transforms.Cjpzvcp6.js@408850,409055`（asar@111178716） | 两变体 `TRANSFORMS={}`；journal 版多 `finishKernel` |
| E-20 | observed | `app.asar:.../_runtime/permissions.DoY0u_jr.js@3294`（asar@116114224） | `navigator.requestMIDIAccess` 被替换为 `permissions` 请求（midi 门控） |
| E-21 | observed | `app.asar:.vite/build/index.chunk-norvmjlx.js@2327503` | 主进程默认 `Permissions-Policy … midi=() …` |
| E-22 | observed | `app.asar:.vite/build/frame-local-worker/frameLocalWorker.js@39000`（`rr="0.2.12"`,`ir="0.3.0"`）、`@234317`（rule 文案）、`@60607`（内核 splice）、`@58300–59500`（preamble）、`@8908`（`Fe` journal 换核）、`@76292`（ion 侧 start.json 取法在 ion 文件） | 内核切换规则；preamble 结构；journal 换核 |
| E-23 | observed | `app.asar:resources/frame/shell/shell-manifest.json`（asar@116963168，50,330 B） | `flavour=emulator`、`__JOURNAL__=true`、defines/entries/files/template/runtime.hash |
| E-24 | observed | `ion/frame-shell.html`（`frame-runtime-pin=manifest.58902f39c24e00ae.json`）、`ion/assets/v1/frame-shell-base-DBKg5ENH.js@76292` | 生产 pin 与随包 runtime manifest 不同；`/_runtime/start.json?__frame_v=…` |
| E-25 | observed | `app.asar:.../_runtime/_chunk_loader.kjviEmL6.js@423`（asar@109623735，36 条目） | 分块装载器：nonce+blob、footer 导出表、SRI（对解包字节全不匹配，derived E-26） |
| E-26 | observed | `app.asar:.../_runtime/keyholder.3241bedcd4470c16.js@32,503,617`、`_routes.C2k2xRXo.js@55`、`_holder_updates.DWxqrGpi.js@10444` | keyholder OAuth/PKCE、路由拦截 Symbol、宿主 updater |
| E-27 | observed | `app.asar:.../_runtime/mermaid-12.4.1.min.js@0`（3,824,800 B） | vendored mermaid 12.4.1（Anthropic 改注 2026-12-16） |
| E-28 | derived | `_runtime/*.woff2` 计数 105，`runtime.hash.fonts` 19 | 仅 19 个 Anthropic 字体入表；86 个第三方字体（16 字族）+19 个 OFL md 在目录里 |
| E-29 | observed | `app.asar:.../_runtime/_worker.BfQbkFRB.js`（30 B）、`lock.5ecf2f4d83e6260d.js`（13 B）、`_top_level.DeN_dQNR.js`（53 B） | `worker` 空存根；`lock` 空；`topLevel` 只 `settle()` |
| E-30 | derived | `grep -c finishKernel/buildBoot/__frame_hot` 6 文件矩阵 | kernel→`buildBoot`；kernel-journal→`finishKernel`；journal transforms 两者都有；非 journal transforms 无 hot |

---

<p align="center"><a href="10-UIUX模式复核.md">← 第十篇</a> · <a href="README.md">📚 本卷索引</a> · <a href="12-frame契约变更语义.md">第十二篇 →</a></p>
