# 搜索框整体机制说明

本文档面向 `Header/SearchBar.vue` 中的搜索框，从分层架构出发，梳理输入校验、搜索历史的初始化与去重存储、热门搜索词从数据层到界面的渲染链路，以及各环节的日志分级约定。涉及到的主要文件：

- 视图层：[SearchBar.vue](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue)
- 数据层（Mock）：[banner.js](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/mock/banner.js)
- 工具层 - 日志：[logger.js](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/utils/logger.js)
- 工具层 - 提示：[toast.js](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/utils/toast.js)

---

## 一、分层架构概览

整个搜索框遵循一种轻量级的"数据层 → 工具层 → 视图层"三层结构：

| 层次 | 职责 | 对应文件 |
| --- | --- | --- |
| 数据层（Mock 数据源） | 提供热门搜索词、默认历史词 | `src/mock/banner.js` |
| 持久化层（浏览器） | 通过 `localStorage` 存放用户搜索历史 | `localStorage[jd_search_history]` |
| 工具层 | 统一日志输出、统一 Toast 提示 | `src/utils/logger.js`、`src/utils/toast.js` |
| 视图层 | 输入校验、状态管理、事件处理、UI 渲染 | `src/components/Header/SearchBar.vue` |

视图层将所有业务规则（最小/最大长度、最大历史条数、非法字符）集中在 [SEARCH_CONFIG](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L143-L148) 与 [validateSearchInput](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L196-L220)，便于后续接入真实接口时只替换"数据来源"而不动业务规则。

---

## 二、输入校验机制

### 2.1 业务规则

校验配置集中定义在 [SEARCH_CONFIG](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L143-L148)：

```javascript
const SEARCH_CONFIG = {
  minLength: 1,        // 最小搜索长度
  maxLength: 100,      // 最大搜索长度
  maxHistoryItems: 10  // 最大历史记录数
}
```

[validateSearchInput](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L196-L220) 按以下顺序校验：

1. **去除首尾空白**：`keyword.trim()`，统一关键词形态。
2. **空输入校验**：`trim` 后为空 → "请输入搜索关键词"。
3. **最小长度校验**：`< minLength` → "搜索关键词至少需要 N 个字符"。
4. **最大长度校验**：`> maxLength` → "搜索关键词不能超过 N 个字符"。
5. **非法字符校验**：正则 `/[<>]/`，避免最基础的 XSS 风险 → "搜索关键词包含非法字符"。

校验函数返回统一结构：`{ valid, error, value }`。其中 `value` 是 `trim` 后的"干净关键词"，是后续入库与历史去重时使用的唯一形式，避免出现 `"iPhone "` 与 `"iPhone"` 视为不同词的问题。

另外组件内还提供了一个 [canSearch](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L223-L225) 计算属性，用于按钮可用态等场景的快速判断（当前模板未直接绑定 `disabled`，但保留了扩展点）。

### 2.2 触发与失败反馈

[handleSearch](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L227-L260) 是搜索的统一入口：

- 触发方式：输入框 `@keyup.enter` 或搜索按钮 `@click`。
- 校验失败时：
  - 把错误写入 `searchError`（视图态）。
  - 通过 [showErrorToast](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/utils/toast.js#L28-L34) 弹出统一错误提示。
  - 立即 `return`，不进入历史入库。
- 校验通过时：清空 `searchError`，使用 `validation.value` 进入历史入库流程。

---

## 三、搜索历史的初始化与去重存储

### 3.1 初始化（应用启动 / 组件 setup 阶段）

历史记录存储在 `localStorage`，键为：

```javascript
const SEARCH_HISTORY_KEY = 'jd_search_history'
```

[loadSearchHistory](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L151-L165) 在初始化时执行：

1. 从 `localStorage` 读取字符串。
2. `JSON.parse` 失败或解析结果不是数组时，会被捕获并 **logger.error** 记录。
3. 任意一步失败或没有数据，回退到 `defaultSearchHistory`（来自 [banner.js](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/mock/banner.js#L99-L103)），并通过浅拷贝 `[...defaultSearchHistory]` 防止外部数组被引用修改。

随后将结果赋给响应式状态：

```javascript
const searchHistory = ref(loadSearchHistory())
```

最后在组件初始化末尾通过 [logger.debug](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L286-L289) 输出一次"组件初始化"调试信息，便于排查初始数据来源。

### 3.2 自动持久化（响应式 → localStorage）

通过 `watch` 监听 `searchHistory`，深度变化即触发 [saveSearchHistory](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L168-L174)：

```javascript
watch(searchHistory, (newHistory) => {
  saveSearchHistory(newHistory)
}, { deep: true })
```

写入异常（如 quota 超限、隐私模式）会被 `try/catch` 兜底，并通过 **logger.error** 暴露。视图层不会抛错给用户，避免影响搜索主流程。

### 3.3 去重与容量约束

入库逻辑见 [handleSearch](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L246-L256)：

```javascript
if (!searchHistory.value.includes(keyword)) {
  searchHistory.value.unshift(keyword)
  logger.debug('添加到搜索历史', { keyword })

  if (searchHistory.value.length > SEARCH_CONFIG.maxHistoryItems) {
    const removed = searchHistory.value.pop()
    logger.debug('移除旧的历史记录', { removed })
  }
}
```

业务规则要点：

- **去重**：使用 `Array.includes` 严格比对（基于 `trim` 后的标准形式）。重复输入不会改变历史顺序，也不会重复占位。
- **最近优先**：新词总是 `unshift` 到首位，保证 UI 顺序与"最新搜索在前"一致。
- **容量上限**：超过 `maxHistoryItems`（10 条）时 `pop` 末尾旧记录，形成 FIFO 淘汰。
- **隐式不变量**：如果同一关键词已存在但不在首位，当前实现并 **不会** 把它"提前"。这是一种刻意的轻量策略：避免每次搜索都引发数组顺序重排。

### 3.4 清空历史

[clearHistory](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L276-L279) 把 `searchHistory` 直接置为空数组，`watch` 会自动同步到 `localStorage`，写入空数组而非删除 key。这保证下次启动 `loadSearchHistory` 仍然走 `JSON.parse([]) → []` 的稳定分支，不会回退到默认历史词。

### 3.5 历史记录使用流程总览

```
启动 → loadSearchHistory()
         │  read localStorage[jd_search_history]
         │  └─ 失败/为空 → [...defaultSearchHistory]
         ▼
     searchHistory (ref)
         │
   ┌─────┴─────────────┬──────────────────┐
   ▼                   ▼                  ▼
selectHistory()    handleSearch()     clearHistory()
回填输入框          unshift + 去重 +    置空
                    长度截断
   │                   │                  │
   └─── 触发 watch ────┴──────────────────┘
                       │
                       ▼
              saveSearchHistory()
              localStorage.setItem
```

---

## 四、热门搜索词：数据层到界面渲染

### 4.1 数据层来源

热门词在 [banner.js](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/mock/banner.js#L87-L94) 中以静态数组形式导出：

```javascript
export const hotSearchWords = [
  'iPhone 15', '华为Mate60', '笔记本', '空调', '冰箱', '洗衣机'
]
```

按照该文件顶部的 JSDoc 注释，这些 Mock 数据在生产环境应替换为后端 API（例如 `/api/search/hot-words`）。当前作为零依赖的演示数据存在。

### 4.2 视图层接入

`SearchBar.vue` 仅做一次具名导入：

```javascript
import { hotSearchWords, defaultSearchHistory } from '@/mock/banner'

const hotWords = ref(hotSearchWords)
```

这里使用 `ref` 而非 `const`，留出后续替换为接口异步赋值的扩展能力（例如 `hotWords.value = await api.fetchHotWords()`），同时不破坏当前模板。

### 4.3 模板渲染

模板中使用 `v-for` 遍历输出，并以 `role="button"` 配合 `@click.prevent` 实现可访问的"伪按钮"链接：

```html
<nav class="hot-words" aria-label="热门搜索">
  <a v-for="word in hotWords" :key="word" href="#" role="button"
     @click.prevent="selectHotWord(word)">
    {{ word }}
  </a>
</nav>
```

要点：

- `:key="word"` 直接以词作为唯一 key（业务上不允许重复）。
- `@click.prevent` 阻止默认导航，避免 hash 写入地址栏。
- CSS 中第一个热门词使用 `$jd-red` 强调色（`&:first-child`），符合电商页"主推词加红"的常见交互规则。
- 在 `md` 断点下整个 `.hot-words` 直接 `display: none`，热门词只在桌面态出现。

### 4.4 选词回填

[selectHotWord](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L263-L267) 与 [selectHistory](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L270-L274) 设计上是对称的：

- 都只做"回填输入框 + 清错"，**不直接触发搜索**。
- 用户仍需点击"搜索"按钮或回车，再走一遍校验与入库流程。
- 这避免了误点热门词造成历史记录污染，也让校验路径只有一条（`handleSearch`）。

### 4.5 热门词渲染链路

```
mock/banner.js
   └─ export hotSearchWords (静态数组)
        │ import
        ▼
SearchBar.vue setup()
   └─ const hotWords = ref(hotSearchWords)
        │ v-for
        ▼
<nav class="hot-words"> 模板渲染
        │ @click.prevent
        ▼
selectHotWord(word) → searchKeyword.value = word
        │ 用户回车 / 点击"搜索"
        ▼
handleSearch() → validate → unshift to history
```

---

## 五、日志分级约定

### 5.1 工具层契约

[logger.js](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/utils/logger.js) 提供 `createLogger(moduleName)` 工厂方法，输出统一前缀 `[时间][级别][模块]`，并按级别使用不同 console API 与颜色：

| 级别 | 数值 | 用途 | 控制台 API | 颜色 |
| --- | --- | --- | --- | --- |
| DEBUG | 0 | 开发调试细节、状态轨迹 | `console.log` | 灰 `#7f8c8d` |
| INFO  | 1 | 关键业务操作 | `console.info` | 蓝 `#3498db` |
| WARN  | 2 | 可恢复的异常或校验失败 | `console.warn` | 橙 `#f39c12` |
| ERROR | 3 | 不可恢复或意外异常 | `console.error` | 红 `#e74c3c` |

环境分级阈值由：

```javascript
const currentLevel = import.meta.env.DEV ? LOG_LEVELS.DEBUG : LOG_LEVELS.WARN
```

控制：

- **开发环境**（`DEV`）：DEBUG 起步，全部级别都打印。
- **生产环境**：仅 WARN 与 ERROR 输出，避免污染线上控制台。

此外提供 `group / time / timeEnd` 调试辅助，仅在 DEBUG 阈值下生效。

### 5.2 SearchBar 的分级使用

`SearchBar.vue` 在 [createLogger('SearchBar')](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L138) 后，对各环节按下述规则使用：

| 环节 | 级别 | 调用点 | 含义 |
| --- | --- | --- | --- |
| 组件初始化 | `debug` | [初始化日志](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L286-L289) | 记录热门词数量与历史词数量 |
| 触发搜索 | `debug` | [handleSearch 起始](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L228) | 标记原始 keyword |
| 校验失败 | `warn` | [校验失败分支](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L233-L238) | 业务可恢复，但用户操作不通过 |
| 执行搜索 | `info` | [执行搜索](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L244) | 关键业务事件 |
| 添加 / 淘汰历史 | `debug` | [入库与淘汰](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L249-L255) | 内部状态轨迹 |
| 选择热门词 | `debug` | [selectHotWord](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L264) | 用户辅助操作 |
| 选择历史 | `debug` | [selectHistory](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L271) | 用户辅助操作 |
| 清空历史 | `info` | [clearHistory](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L277) | 关键业务事件，附带被清数量 |
| 读取 localStorage 异常 | `error` | [loadSearchHistory catch](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L160-L162) | 持久化读取失败 |
| 写入 localStorage 异常 | `error` | [saveSearchHistory catch](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Mercury/frontend-admin/src/components/Header/SearchBar.vue#L171-L173) | 持久化写入失败 |

### 5.3 分级语义总结

可以用一句话描述项目对四个级别的语义约定：

- **DEBUG**：「内部发生了什么」——开发期定位状态变更，生产期不打印。
- **INFO**：「用户做成了一件事」——成功的关键业务事件，便于回溯主流程。
- **WARN**：「用户做错了一件事，但系统没坏」——校验失败、合法但异常的输入。
- **ERROR**：「系统真的坏了」——异常被 `try/catch` 兜底，不应让用户感知，但必须留痕。

UI 反馈与日志是 **正交关系**：日志只写控制台，用户提示走 `toast.js`。两者互不替代。

---

## 六、端到端时序回顾

以"用户输入 iPhone 15，按回车"为例：

1. 用户聚焦输入框 → `showHistory = true`，下拉显示历史。
2. 用户输入 → `v-model` 同步到 `searchKeyword`。
3. 回车 → `handleSearch()`：
   - `logger.debug('触发搜索', …)`
   - `validateSearchInput` 通过（trim、长度、非法字符）。
   - `logger.info('执行搜索', { keyword })`
   - `searchHistory.value.includes(keyword)` 判定不存在 → `unshift` + `logger.debug('添加到搜索历史')`。
   - 若超过 10 条 → `pop` + `logger.debug('移除旧的历史记录')`。
4. `watch(searchHistory)` 触发 → `saveSearchHistory` 写入 `localStorage`。
5. `showHistory = false`，关闭下拉。
6. `showDevelopingToast()` 给出"开发中"提示（真实业务里这一步会替换为路由跳转或接口请求）。

至此，输入校验、历史去重存储、热门词渲染、日志分级在同一条链路里全部归位，整个搜索框模块也保持着"业务规则集中、副作用集中、表现层薄"的清晰分层。
