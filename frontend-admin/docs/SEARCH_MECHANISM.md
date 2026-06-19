# 搜索框整体机制详解

本文档详细说明搜索框组件的整体工作机制，包括输入校验、历史记录管理、热门词渲染、日志分级等核心功能，并结合分层架构进行分析。

---

## 一、整体架构概览

### 1.1 分层架构

搜索框功能采用典型的前端分层架构设计：

```
┌─────────────────────────────────────────────────────────┐
│                    视图层 (View Layer)                  │
│  SearchBar.vue 组件 - 模板渲染、事件绑定、用户交互      │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────┐
│                  业务逻辑层 (Logic Layer)               │
│  - 输入校验函数 validateSearchInput()                   │
│  - 历史记录管理函数 load/save/clear/searchHistory()     │
│  - 热门词选择处理 selectHotWord()/selectHistory()       │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────┐
│                  数据层 (Data Layer)                    │
│  - mock/banner.js: hotSearchWords, defaultSearchHistory│
│  - localStorage: jd_search_history (持久化存储)        │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────┐
│                  工具层 (Utils Layer)                   │
│  - logger.js: 分级日志记录                             │
│  - toast.js: 用户提示反馈                               │
└─────────────────────────────────────────────────────────┘
```

### 1.2 核心文件清单

| 文件 | 职责 | 关键代码位置 |
|------|------|-------------|
| [SearchBar.vue](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/components/Header/SearchBar.vue) | 搜索框主组件 | 所有核心逻辑 |
| [logger.js](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/utils/logger.js) | 日志工具 | LOG_LEVELS、createLogger |
| [toast.js](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/utils/toast.js) | 提示工具 | showErrorToast 等 |
| [banner.js](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/mock/banner.js#L87-L103) | 数据源 | hotSearchWords、defaultSearchHistory |
| [Header/index.vue](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/components/Header/index.vue) | 组件入口 | SearchBar 挂载 |

---

## 二、输入校验机制详解

### 2.1 校验配置常量

校验规则通过 `SEARCH_CONFIG` 常量集中配置，便于维护：

[SearchBar.vue#L144-L148](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/components/Header/SearchBar.vue#L144-L148)

```javascript
const SEARCH_CONFIG = {
  minLength: 1,        // 最小搜索长度
  maxLength: 100,      // 最大搜索长度
  maxHistoryItems: 10  // 最大历史记录数
}
```

### 2.2 校验函数流程

核心校验函数 `validateSearchInput()` 实现了四层校验，按顺序执行：

[SearchBar.vue#L196-L220](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/components/Header/SearchBar.vue#L196-L220)

```
输入关键词 (keyword)
       │
       ▼
┌─────────────────────┐
│ 1. trim() 去空格     │  ← 去除首尾空白字符
└──────────┬──────────┘
           ▼
┌─────────────────────┐
│ 2. 空输入校验        │  ← 空字符串直接返回错误
└──────────┬──────────┘
           ▼
┌─────────────────────┐
│ 3. 长度范围校验      │  ← minLength ~ maxLength
└──────────┬──────────┘
           ▼
┌─────────────────────┐
│ 4. 非法字符校验      │  ← 正则 /[<>]/ 防注入
└──────────┬──────────┘
           ▼
    返回校验结果
{ valid, error, value }
```

### 2.3 各校验规则详细说明

| 校验项 | 规则 | 错误提示 | 业务目的 |
|-------|------|---------|---------|
| 空输入校验 | `!trimmed` 为真 | "请输入搜索关键词" | 防止无意义的空搜索 |
| 最小长度 | `trimmed.length &lt; 1` | "搜索关键词至少需要1个字符" | 避免单字符以下的无效搜索 |
| 最大长度 | `trimmed.length &gt; 100` | "搜索关键词不能超过100个字符" | 防止超长输入导致的性能问题和注入风险 |
| 特殊字符 | `/[&lt;&gt;]/` 匹配 | "搜索关键词包含非法字符" | 基础的XSS防护，阻止HTML标签注入 |

### 2.4 校验触发时机与调用链

```
用户交互
   ├─ 按 Enter 键 → @keyup.enter="handleSearch"
   └─ 点击搜索按钮 → @click="handleSearch"
           │
           ▼
    handleSearch()
           │
           ├─ logger.debug() 记录触发日志
           │
           ├─ validateSearchInput(searchKeyword.value)
           │      │
           │      ├─ 校验失败
           │      │    ├─ logger.warn() 记录警告
           │      │    ├─ searchError.value = error
           │      │    └─ showErrorToast(error) → 用户可见提示
           │      │    └─ return 终止执行
           │      │
           │      └─ 校验通过
           │           └─ 继续后续搜索流程
           │
           └─ 执行搜索...
```

### 2.5 响应式校验状态

通过计算属性 `canSearch` 提供实时校验状态，可用于按钮禁用等UI反馈：

[SearchBar.vue#L223-L225](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/components/Header/SearchBar.vue#L223-L225)

```javascript
const canSearch = computed(() =&gt; {
  return searchKeyword.value.trim().length &gt;= SEARCH_CONFIG.minLength
})
```

---

## 三、历史记录机制详解

历史记录实现了**初始化加载 → 去重添加 → 数量限制 → 自动持久化 → 清空**的完整生命周期管理。

### 3.1 存储 Key 定义

[SearchBar.vue#L141](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/components/Header/SearchBar.vue#L141)

```javascript
const SEARCH_HISTORY_KEY = 'jd_search_history'
```

使用 localStorage 进行客户端持久化，key 命名采用 `业务前缀_功能名称` 的规范。

### 3.2 初始化加载流程

组件创建时，通过 `loadSearchHistory()` 从 localStorage 读取历史记录：

[SearchBar.vue#L151-L165](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/components/Header/SearchBar.vue#L151-L165)

```
组件初始化
     │
     ▼
loadSearchHistory()
     │
     ├─ 尝试 localStorage.getItem(SEARCH_HISTORY_KEY)
     │      │
     │      ├─ 有数据 → JSON.parse 解析
     │      │      │
     │      │      └─ 验证是否为 Array → 是则返回
     │      │      └─ 不是数组 → 降级到默认值
     │      │
     │      └─ 无数据 / 解析异常
     │             │
     │             ├─ logger.error() 记录错误
     │             └─ 返回 [...defaultSearchHistory] 默认值
     │
     └─ 赋值给 searchHistory ref
```

**默认历史数据来源**（mock数据）：

[banner.js#L99-L103](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/mock/banner.js#L99-L103)

```javascript
export const defaultSearchHistory = [
  'iPhone 15',
  '笔记本电脑',
  '机械键盘'
]
```

### 3.3 去重存储机制

搜索成功后，执行历史记录添加逻辑：

[SearchBar.vue#L247-L256](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/components/Header/SearchBar.vue#L247-L256)

```javascript
// 添加到搜索历史（去重逻辑）
if (!searchHistory.value.includes(keyword)) {
  searchHistory.value.unshift(keyword)
  logger.debug('添加到搜索历史', { keyword })

  // 限制历史记录数量
  if (searchHistory.value.length &gt; SEARCH_CONFIG.maxHistoryItems) {
    const removed = searchHistory.value.pop()
    logger.debug('移除旧的历史记录', { removed })
  }
}
```

**去重算法详解**：

| 步骤 | 操作 | 说明 |
|-----|------|------|
| 1 | `includes(keyword)` 查重 | 精确字符串匹配，已有该关键词则跳过 |
| 2 | `unshift(keyword)` 头部插入 | 最新搜索词始终放在第一位 |
| 3 | 长度检查 | 超过 maxHistoryItems(10) 条时触发裁剪 |
| 4 | `pop()` 移除尾部 | 移除最旧的一条记录（FIFO策略） |

**去重效果示例**：

```
初始状态: ["iPhone 15", "笔记本电脑", "机械键盘"]

搜索"空调" → ["空调", "iPhone 15", "笔记本电脑", "机械键盘"]
搜索"笔记本电脑" → 已有，不重复添加
搜索"空调" → 已有，不重复添加（即使位置不同）
...持续搜索直到10条 → 继续搜索时弹出最旧的
```

### 3.4 自动持久化机制

通过 Vue 的 `watch` 深度监听，实现数据变化自动保存：

[SearchBar.vue#L187-L193](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/components/Header/SearchBar.vue#L187-L193)

```javascript
watch(
  searchHistory,
  (newHistory) =&gt; {
    saveSearchHistory(newHistory)
  },
  { deep: true }
)
```

**saveSearchHistory 实现**：

[SearchBar.vue#L168-L174](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/components/Header/SearchBar.vue#L168-L174)

```javascript
const saveSearchHistory = (history) =&gt; {
  try {
    localStorage.setItem(SEARCH_HISTORY_KEY, JSON.stringify(history))
  } catch (e) {
    logger.error('保存搜索历史失败:', e)
  }
}
```

**自动保存触发时机**：
- 添加新搜索词时
- 清空历史记录时
- 任何对 searchHistory 数组的修改（unshift/pop/splice等）

### 3.5 历史记录交互

#### 3.5.1 显示控制

- **显示**：输入框 `@focus` 事件触发 `showHistory = true`
- **隐藏**：执行搜索后 `showHistory = false`

#### 3.5.2 选择历史项

[SearchBar.vue#L270-L274](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/components/Header/SearchBar.vue#L270-L274)

```javascript
const selectHistory = (item) =&gt; {
  logger.debug('选择历史记录', { item })
  searchKeyword.value = item
  searchError.value = ''
}
```

点击历史项 → 填充到输入框 → 清除错误状态（用户仍需点击搜索按钮触发搜索）

#### 3.5.3 清空历史

[SearchBar.vue#L276-L279](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/components/Header/SearchBar.vue#L276-L279)

```javascript
const clearHistory = () =&gt; {
  logger.info('清空搜索历史', { count: searchHistory.value.length })
  searchHistory.value = []
}
```

空数组赋值触发 watch 自动保存，localStorage 也会被更新为空数组。

### 3.6 异常容错处理

历史记录模块在每个IO操作都包裹了 try-catch：

| 操作 | 异常处理 |
|-----|---------|
| localStorage 读取 | JSON.parse 失败 → 返回默认值 |
| localStorage 写入 | setItem 失败（如配额满）→ 只记录日志，不影响主流程 |
| 数据格式校验 | 解析后非数组 → 降级到默认值 |

---

## 四、热门词机制详解

热门词采用**静态数据源 → 组件导入 → 响应式渲染**的完整链路。

### 4.1 数据层定义

热门词在 mock 数据层统一定义：

[banner.js#L87-L94](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/mock/banner.js#L87-L94)

```javascript
export const hotSearchWords = [
  'iPhone 15',
  '华为Mate60',
  '笔记本',
  '空调',
  '冰箱',
  '洗衣机'
]
```

### 4.2 数据聚合导出

通过 mock/index.js 统一导出入口：

[index.js#L26-L32](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/mock/index.js#L26-L32)

```javascript
export {
  slides,
  newsList,
  services,
  hotSearchWords,
  defaultSearchHistory
} from './banner'
```

### 4.3 组件层导入与初始化

[SearchBar.vue#L135](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/components/Header/SearchBar.vue#L135)

```javascript
import { hotSearchWords, defaultSearchHistory } from '@/mock/banner'
```

初始化为响应式 ref：

[SearchBar.vue#L184](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/components/Header/SearchBar.vue#L184)

```javascript
const hotWords = ref(hotSearchWords)
```

### 4.4 视图层渲染流程

模板中使用 v-for 循环渲染：

[SearchBar.vue#L42-L52](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/components/Header/SearchBar.vue#L42-L52)

```html
&lt;nav class="hot-words" aria-label="热门搜索"&gt;
  &lt;a
    v-for="word in hotWords"
    :key="word"
    href="#"
    role="button"
    @click.prevent="selectHotWord(word)"
  &gt;
    {{ word }}
  &lt;/a&gt;
&lt;/nav&gt;
```

**渲染链路图**：

```
数据层 (mock/banner.js)
    hotSearchWords = ["iPhone 15", "华为Mate60", ...]
          │
          ▼
聚合导出 (mock/index.js)
    export { hotSearchWords } from './banner'
          │
          ▼
组件导入 (SearchBar.vue)
    import { hotSearchWords } from '@/mock/banner'
          │
          ▼
响应式包装
    const hotWords = ref(hotSearchWords)
          │
          ▼
模板渲染
    v-for="word in hotWords"
          │
          ├─ 每个词生成一个 &lt;a&gt; 标签
          ├─ :key="word" 就地复用
          ├─ @click.prevent 阻止默认跳转
          └─ 第一个词特殊样式（红色高亮）
```

### 4.5 热门词点击交互

[SearchBar.vue#L263-L267](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/components/Header/SearchBar.vue#L263-L267)

```javascript
const selectHotWord = (word) =&gt; {
  logger.debug('选择热门搜索词', { word })
  searchKeyword.value = word
  searchError.value = ''
}
```

点击热门词 → 填充到搜索框 → 清除错误。（与选择历史项行为一致）

### 4.6 UI 样式规则

[SearchBar.vue#L449-L473](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/components/Header/SearchBar.vue#L449-L473)

| 样式项 | 规则 | 响应式 |
|-------|------|-------|
| 位置 | 搜索框下方，margin-top 间距 | - |
| 文本溢出 | `white-space: nowrap; text-overflow: ellipsis` | - |
| 显示/隐藏 | 桌面端显示 | 平板/移动端 `display: none` |
| 链接间距 | `margin-right: $spacing-md` | - |
| 默认颜色 | `$color-text-secondary` 灰色 | - |
| Hover 颜色 | `$jd-red` 京东红 | - |
| 第一个词颜色 | 始终为 `$jd-red` 高亮 | - |

---

## 五、日志分级机制详解

项目实现了一套完整的分级日志系统，定义在 [logger.js](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/utils/logger.js) 中。

### 5.1 日志级别定义

[logger.js#L9-L14](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/utils/logger.js#L9-L14)

| 级别 | 数值 | 颜色 | 用途约定 |
|-----|------|------|---------|
| DEBUG | 0 | 灰色 `#7f8c8d` | 开发调试细节、数据流追踪 |
| INFO | 1 | 蓝色 `#3498db` | 正常业务操作、关键节点记录 |
| WARN | 2 | 橙色 `#f39c12` | 潜在问题、可恢复异常、校验失败 |
| ERROR | 3 | 红色 `#e74c3c` | 错误异常、IO失败、需要关注的问题 |

级别数值越小优先级越低，日志输出采用**阈值过滤机制**：只有 `日志级别 &gt;= 当前设置级别` 才会输出。

### 5.2 环境配置

[logger.js#L17](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/utils/logger.js#L17)

```javascript
const currentLevel = import.meta.env.DEV ? LOG_LEVELS.DEBUG : LOG_LEVELS.WARN
```

| 环境 | 当前级别 | 输出日志 |
|-----|---------|---------|
| 开发环境 (DEV) | DEBUG (0) | DEBUG / INFO / WARN / ERROR 全部输出 |
| 生产环境 (PROD) | WARN (2) | 仅输出 WARN / ERROR |

**生产环境自动关闭调试日志，避免性能损耗和敏感信息泄露。**

### 5.3 日志格式

每条日志统一格式：

```
[HH:MM:SS] [LEVEL] [ModuleName] message data
```

示例输出：

```
[14:35:22] [DEBUG] [SearchBar] SearchBar 组件初始化 { hotWordsCount: 6, historyCount: 3 }
[14:35:25] [DEBUG] [SearchBar] 触发搜索 { keyword: "iPhone 15" }
[14:35:25] [INFO] [SearchBar] 执行搜索 { keyword: "iPhone 15" }
[14:35:25] [WARN] [SearchBar] 搜索校验失败 { error: "搜索关键词包含非法字符" }
[14:35:25] [ERROR] [SearchBar] 读取搜索历史失败: [Error object]
```

### 5.4 搜索框各环节日志约定

搜索框功能中每个关键节点都有对应的日志记录：

| 操作场景 | 日志级别 | 日志消息 | 附加数据 |
|---------|---------|---------|---------|
| 组件初始化 | DEBUG | "SearchBar 组件初始化" | hotWordsCount, historyCount |
| 用户触发搜索 | DEBUG | "触发搜索" | { keyword } |
| 输入校验失败 | WARN | "搜索校验失败" | { error } |
| 校验通过执行搜索 | INFO | "执行搜索" | { keyword } |
| 添加到历史记录 | DEBUG | "添加到搜索历史" | { keyword } |
| 移除旧历史记录 | DEBUG | "移除旧的历史记录" | { removed } |
| 选择热门词 | DEBUG | "选择热门搜索词" | { word } |
| 选择历史项 | DEBUG | "选择历史记录" | { item } |
| 清空历史记录 | INFO | "清空搜索历史" | { count } |
| localStorage 读失败 | ERROR | "读取搜索历史失败:" | error 对象 |
| localStorage 写失败 | ERROR | "保存搜索历史失败:" | error 对象 |

### 5.5 日志级别使用原则

**DEBUG (0) - 开发追踪**
- 用于追踪执行流程、变量状态变化
- 高频调用的细节（如每次点击、每次数据变更）
- 生产环境不输出

**INFO (1) - 业务关键**
- 用户主动触发的重要操作（执行搜索、清空历史）
- 业务流程的关键里程碑
- 生产环境默认不输出

**WARN (2) - 潜在问题**
- 校验失败（用户输入错误）
- 可恢复的异常（降级到默认值）
- 不影响主流程但需要关注的情况
- 生产环境输出

**ERROR (3) - 错误异常**
- IO操作失败（localStorage读写失败）
- 捕获到的异常
- 需要排查的问题
- 所有环境都输出

### 5.6 扩展 API

logger 还提供了两个实用的调试工具方法：

[logger.js#L106-L127](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Jupiter/frontend-admin/src/utils/logger.js#L106-L127)

| 方法 | 用途 |
|-----|------|
| `group(label, fn)` | 日志分组，用于组织相关日志输出 |
| `time(label)` / `timeEnd(label)` | 性能计时，用于分析执行耗时 |

---

## 六、完整业务流程图

### 6.1 搜索执行完整流程

```
用户输入/点击
     │
     ▼
┌─────────────────────────────────────────┐
│ 1. 记录触发日志 (logger.debug)          │
└──────────────────┬──────────────────────┘
                   ▼
┌─────────────────────────────────────────┐
│ 2. 输入校验 validateSearchInput()       │
│  ├─ trim 去空格                         │
│  ├─ 空值校验                            │
│  ├─ 长度校验 (1~100)                    │
│  └─ 特殊字符校验 (&lt;&gt;)                   │
└──────────────────┬──────────────────────┘
                   │
         ┌─────────┴─────────┐
         │ 校验失败          │ 校验通过
         ▼                   ▼
┌──────────────────┐  ┌─────────────────────────────────┐
│ logger.warn()    │  │ 3. 清除错误状态                 │
│ showErrorToast() │  │ logger.info("执行搜索")         │
│ return           │  └──────────────────┬──────────────┘
└──────────────────┘                     ▼
                              ┌─────────────────────────────────┐
                              │ 4. 去重添加到历史记录           │
                              │  ├─ includes() 查重             │
                              │  ├─ 新关键词 → unshift 头部     │
                              │  └─ 超10条 → pop 移除尾部       │
                              └──────────────────┬──────────────┘
                                                 ▼
                              ┌─────────────────────────────────┐
                              │ 5. watch 自动触发               │
                              │  saveSearchHistory()            │
                              │  localStorage.setItem()         │
                              └──────────────────┬──────────────┘
                                                 ▼
                              ┌─────────────────────────────────┐
                              │ 6. 关闭历史下拉                 │
                              │  showDevelopingToast()          │
                              └─────────────────────────────────┘
```

### 6.2 组件初始化流程

```
SearchBar 组件创建
     │
     ├─ 创建 logger 实例: createLogger('SearchBar')
     │
     ├─ 初始化响应式状态
     │   ├─ searchKeyword = ref('')
     │   ├─ showHistory = ref(false)
     │   ├─ searchError = ref('')
     │   ├─ searchHistory = ref(loadSearchHistory())
     │   │      └─ 尝试 localStorage 读取
     │   │             ├─ 成功 → 返回解析后的数组
     │   │             └─ 失败 → 返回 defaultSearchHistory
     │   └─ hotWords = ref(hotSearchWords)
     │
     ├─ 注册 watch 监听器（deep: true）
     │   └─ searchHistory 变化 → saveSearchHistory()
     │
     └─ 记录初始化日志
        logger.debug('SearchBar 组件初始化', {
          hotWordsCount: hotWords.value.length,
          historyCount: searchHistory.value.length
        })
```

---

## 七、无障碍 (A11y) 支持

搜索框组件实现了完整的无障碍支持：

| 属性 | 值 | 用途 |
|-----|----|------|
| `role="search"` | 搜索区域标识 | 屏幕阅读器识别搜索功能 |
| `role="listbox"` | 历史下拉列表 | ARIA 列表框角色 |
| `role="option"` | 历史项 | 下拉选项角色 |
| `aria-label` | 各按钮/区域描述 | 为屏幕阅读器提供标签 |
| `aria-expanded` | showHistory 状态 | 告知下拉面板展开状态 |
| `aria-controls` | search-history-list | 关联受控元素 |
| `sr-only` class | 隐藏标签 | 视觉隐藏但屏幕阅读器可读 |
| `autocomplete="off"` | 禁用浏览器自动填充 | 避免与自定义历史冲突 |

---

## 八、响应式设计规则

热门词和搜索框布局在不同屏幕尺寸下有差异化表现：

| 断点 | 热门词显示 | 搜索按钮 | 历史下拉 |
|-----|-----------|---------|---------|
| 桌面端 (&gt;md) | 显示6个词 | 文字+图标 (80px) | right: 80px |
| 平板端 (md) | 隐藏 | 仅图标 (60px) | right: 60px |
| 手机端 (sm) | 隐藏 | 仅图标 (50px) | right: 50px |

---

## 九、核心设计要点总结

### 9.1 输入校验
- ✅ **集中配置**：所有阈值在 SEARCH_CONFIG 统一管理
- ✅ **分层校验**：按优先级顺序执行，快速失败
- ✅ **防御性编程**：基础XSS防护 + 长度限制
- ✅ **用户反馈**：错误时 toast 提示 + 状态记录

### 9.2 历史记录
- ✅ **自动持久化**：watch 深度监听，变化自动保存
- ✅ **去重策略**：精确匹配 + 最新优先 + 数量上限
- ✅ **优雅降级**：localStorage 异常时使用默认值
- ✅ **FIFO策略**：超过10条自动移除最旧记录

### 9.3 热门词
- ✅ **数据分层**：mock数据独立，便于未来替换为API
- ✅ **响应式渲染**：ref 包装支持未来动态更新
- ✅ **视觉引导**：第一个词高亮红色，吸引点击

### 9.4 日志系统
- ✅ **分级明确**：四级日志，环境自动适配
- ✅ **结构化**：统一格式包含时间戳、模块、消息、数据
- ✅ **生产友好**：自动屏蔽调试日志
- ✅ **全链路覆盖**：从初始化到用户操作的每个关键节点
