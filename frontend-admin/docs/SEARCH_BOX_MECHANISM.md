# 搜索框整体机制详解

## 文档概述

本文档详细说明京东商城前端搜索框组件的完整工作机制，包括输入校验、历史记录管理、热门词渲染以及日志分级约定，结合 Vue 3 Composition API 分层架构进行分步解析。

**相关文件：**
- 组件实现：[SearchBar.vue](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue)
- 日志工具：[logger.js](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/utils/logger.js)
- Mock 数据：[banner.js](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/mock/banner.js)
- Toast 工具：[toast.js](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/utils/toast.js)

---

## 一、分层架构总览

搜索框功能采用清晰的三层架构：

```
┌─────────────────────────────────────────────────────────┐
│                    视图层 (Template)                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐  │
│  │ 输入框   │  │ 热门词   │  │  历史记录下拉面板     │  │
│  └──────────┘  └──────────┘  └──────────────────────┘  │
└─────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────┐
│                  业务逻辑层 (Script Setup)                │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │
│  │输入校验  │  │历史管理  │  │热门词处理│  │日志记录 │ │
│  └──────────┘  └──────────┘  └──────────┘  └─────────┘ │
└─────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────┐
│                    数据/工具层                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │
│  │Mock 数据 │  │localStorage│ │Logger   │  │  Toast  │ │
│  └──────────┘  └──────────┘  └──────────┘  └─────────┘ │
└─────────────────────────────────────────────────────────┘
```

---

## 二、输入校验机制

### 2.1 配置常量

校验规则通过配置对象统一管理，便于维护：

```javascript
// SearchBar.vue#L144-L148
const SEARCH_CONFIG = {
  minLength: 1,        // 最小搜索长度
  maxLength: 100,      // 最大搜索长度
  maxHistoryItems: 10  // 最大历史记录数
}
```

### 2.2 校验函数 `validateSearchInput`

**位置：** [SearchBar.vue#L196-L220](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L196-L220)

**校验流程分步说明：**

| 步骤 | 校验类型 | 校验规则 | 失败时错误信息 | 日志级别 |
|------|---------|---------|---------------|---------|
| 1 | 空输入校验 | `trimmed` 为空字符串 | `'请输入搜索关键词'` | WARN |
| 2 | 最小长度校验 | `trimmed.length < 1` | `'搜索关键词至少需要1个字符'` | WARN |
| 3 | 最大长度校验 | `trimmed.length > 100` | `'搜索关键词不能超过100个字符'` | WARN |
| 4 | 非法字符校验 | 包含 `<` 或 `>` | `'搜索关键词包含非法字符'` | WARN |

**返回值结构：**
```javascript
// 校验失败
{ valid: false, error: '错误提示信息' }

// 校验成功
{ valid: true, error: '', value: 'trimmed后的关键词' }
```

**代码核心逻辑：**
```javascript
const validateSearchInput = (keyword) => {
  const trimmed = keyword.trim()

  if (!trimmed) {
    return { valid: false, error: '请输入搜索关键词' }
  }

  if (trimmed.length < SEARCH_CONFIG.minLength) {
    return { valid: false, error: `搜索关键词至少需要${SEARCH_CONFIG.minLength}个字符` }
  }

  if (trimmed.length > SEARCH_CONFIG.maxLength) {
    return { valid: false, error: `搜索关键词不能超过${SEARCH_CONFIG.maxLength}个字符` }
  }

  const invalidChars = /[<>]/
  if (invalidChars.test(trimmed)) {
    return { valid: false, error: '搜索关键词包含非法字符' }
  }

  return { valid: true, error: '', value: trimmed }
}
```

### 2.3 校验触发时机

校验在用户执行搜索操作时触发，触发入口有两个：
1. **回车键**：输入框 `@keyup.enter="handleSearch"` ([SearchBar.vue#L28](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L28))
2. **搜索按钮点击**：按钮 `@click="handleSearch"` ([SearchBar.vue#L33](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L33))

### 2.4 校验失败处理

校验失败时的处理流程 ([SearchBar.vue#L233-L238](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L233-L238))：

1. 记录 WARN 级别日志，包含错误详情
2. 设置组件内部错误状态 `searchError.value`
3. 调用 `showErrorToast()` 显示用户可见的错误提示（通过 Element Plus ElMessage）
4. 终止搜索流程，提前 return

---

## 三、历史记录机制：初始化 → 去重 → 存储

### 3.1 存储配置

**localStorage Key：** `'jd_search_history'` ([SearchBar.vue#L141](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L141))

### 3.2 初始化流程

**位置：** [SearchBar.vue#L150-L165](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L150-L165)

**初始化流程图：**

```
组件挂载
    ↓
调用 loadSearchHistory()
    ↓
尝试从 localStorage.getItem('jd_search_history') 读取
    ├─ 成功读取 → JSON.parse 解析
    │   └─ 解析结果是数组 → 返回该数组 ✅
    │   └─ 解析结果不是数组 → 降级到默认值
    ├─ 读取失败 (异常) → logger.error 记录错误
    │   └─ 降级到默认值
    └─ 无存储数据 → 降级到默认值
            ↓
返回 [...defaultSearchHistory] (浅拷贝默认数据)
```

**默认历史数据来源：** [banner.js#L99-L103](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/mock/banner.js#L99-L103)
```javascript
export const defaultSearchHistory = [
  'iPhone 15',
  '笔记本电脑',
  '机械键盘'
]
```

### 3.3 响应式状态与自动持久化

**初始化响应式数据：**
```javascript
// SearchBar.vue#L183
const searchHistory = ref(loadSearchHistory())
```

**自动保存机制（Vue Watch）：** [SearchBar.vue#L187-L193](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L187-L193)

使用 Vue 3 的 `watch` API 深度监听 `searchHistory` 变化：
- 触发时机：历史记录数组任何变化（新增、删除、清空）
- 配置：`{ deep: true }` 深度监听
- 回调：自动调用 `saveSearchHistory(newHistory)` 持久化到 localStorage

```javascript
watch(
  searchHistory,
  (newHistory) => {
    saveSearchHistory(newHistory)
  },
  { deep: true }
)
```

### 3.4 去重存储逻辑

**位置：** [SearchBar.vue#L246-L256](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L246-L256)

**搜索成功后添加历史记录的流程：**

```
搜索校验通过，获得 keyword
    ↓
检查 searchHistory.value.includes(keyword)
    ├─ 已存在 → 不重复添加 ❌
    └─ 不存在 → 继续处理 ✅
            ↓
    searchHistory.value.unshift(keyword)
    (新关键词插入到数组头部，最新搜索在最前)
            ↓
    记录 DEBUG 日志: '添加到搜索历史'
            ↓
    检查数组长度 > maxHistoryItems (10)
        ├─ 未超过 → 结束 ✅
        └─ 已超过 → searchHistory.value.pop()
                  (移除数组末尾最旧的记录)
                  记录 DEBUG 日志: '移除旧的历史记录'
```

**关键设计要点：**
1. **去重策略**：使用 `Array.includes()` 进行精确字符串匹配去重
2. **顺序策略**：`unshift()` 头插法，保证最新搜索词显示在最前面
3. **数量限制**：FIFO（先进先出）策略，超过 10 条时 `pop()` 移除最旧记录
4. **触发 watch**：由于是响应式数组操作，自动触发持久化

### 3.5 持久化函数 `saveSearchHistory`

**位置：** [SearchBar.vue#L168-L174](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L168-L174)

```javascript
const saveSearchHistory = (history) => {
  try {
    localStorage.setItem(SEARCH_HISTORY_KEY, JSON.stringify(history))
  } catch (e) {
    logger.error('保存搜索历史失败:', e)
  }
}
```

**异常处理：** 用 try-catch 包裹，localStorage 可能因隐私模式、存储满等原因失败，失败时记录 ERROR 日志但不阻塞主流程。

### 3.6 清空历史记录

**位置：** [SearchBar.vue#L276-L279](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L276-L279)

```javascript
const clearHistory = () => {
  logger.info('清空搜索历史', { count: searchHistory.value.length })
  searchHistory.value = []
}
```

- 记录 INFO 级别日志，包含清空时的历史条数
- 将数组置空，触发 watch 自动持久化空数组

### 3.7 选择历史记录

**位置：** [SearchBar.vue#L270-L274](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L270-L274)

```javascript
const selectHistory = (item) => {
  logger.debug('选择历史记录', { item })
  searchKeyword.value = item
  searchError.value = ''
}
```

点击历史记录标签时：
1. 记录 DEBUG 日志
2. 将该词填入搜索框
3. 清除之前的错误状态
- 注意：此时不立即触发搜索，用户可修改后再搜索；也不调整历史顺序（避免点击一次就置顶）

---

## 四、热门词：从数据层到界面渲染

### 4.1 数据层（Mock 数据源）

**位置：** [banner.js#L87-L94](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/mock/banner.js#L87-L94)

热门词数据在 Mock 层定义为简单字符串数组：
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

**业务规则说明：**
- 数据类型：`string[]` 纯字符串数组
- 顺序约定：数组顺序即展示顺序，运营可调整优先级
- 数量：当前 6 个词（第一个词在 UI 上有特殊红色高亮样式）

### 4.2 导入与响应式包装

**位置：** [SearchBar.vue#L135](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L135) 和 [SearchBar.vue#L184](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L184)

```javascript
// 1. ES Module 导入
import { hotSearchWords, defaultSearchHistory } from '@/mock/banner'

// 2. 包装为 Vue 3 响应式引用 (ref)
const hotWords = ref(hotSearchWords)
```

**分层说明：**
- Mock 数据是静态的、不可响应的普通数组
- 通过 `ref()` 包装后成为响应式数据，未来若改为 API 异步获取，只需重新赋值 `hotWords.value = [...]` 即可触发视图更新

### 4.3 视图层渲染

**位置：** [SearchBar.vue#L42-L52](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L42-L52)

```html
<nav class="hot-words" aria-label="热门搜索">
  <a
    v-for="word in hotWords"
    :key="word"
    href="#"
    role="button"
    @click.prevent="selectHotWord(word)"
  >
    {{ word }}
  </a>
</nav>
```

**渲染要点：**

| 技术点 | 实现方式 | 说明 |
|--------|---------|------|
| 列表渲染 | `v-for="word in hotWords"` | 遍历响应式数组 |
| 唯一 key | `:key="word"` | 使用词本身作为 key（假设无重复） |
| 语义化 | `<nav aria-label="热门搜索">` | 无障碍支持 |
| 元素类型 | `<a role="button">` | 语义为导航，但视觉/交互为按钮 |
| 事件阻止 | `@click.prevent` | 阻止默认跳转（href="#"） |

### 4.4 特殊样式规则

**位置：** [SearchBar.vue#L469-L471](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L469-L471)

```scss
&:first-child {
  color: $jd-red;
}
```

**业务视觉规则：** 热门词列表第一个词使用京东红色（`$jd-red`）高亮，其余为灰色次要文字色，用于突出首推热词。

### 4.5 响应式隐藏规则

**位置：** [SearchBar.vue#L455-L457](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L455-L457)

```scss
@include respond-to(md) {
  display: none; // 平板及以下隐藏热门搜索，保持布局紧凑
}
```

**业务规则：** 屏幕宽度在 md 断点（平板/移动端）及以下时，热门词行完全隐藏，优先保证搜索框和购物车布局紧凑。

### 4.6 点击交互处理 `selectHotWord`

**位置：** [SearchBar.vue#L263-L267](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L263-L267)

```javascript
const selectHotWord = (word) => {
  logger.debug('选择热门搜索词', { word })
  searchKeyword.value = word
  searchError.value = ''
}
```

点击热门词后的行为：
1. 记录 DEBUG 日志，包含选中的词
2. 将热词填充到搜索输入框 `searchKeyword`
3. 清除错误状态
- 与历史记录选择相同，不立即触发搜索，用户可二次编辑

---

## 五、日志分级约定

### 5.1 日志系统架构

**日志工具位置：** [logger.js](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/utils/logger.js)

**使用方式：**
```javascript
// 1. 导入工厂函数
import { createLogger } from '@/utils/logger'

// 2. 创建模块专属 logger（传入模块名作为日志前缀）
const logger = createLogger('SearchBar')
```

### 5.2 日志级别定义

**位置：** [logger.js#L9-L14](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/utils/logger.js#L9-L14)

| 级别 | 数值 | 颜色 | 控制台方法 | 使用场景约定 |
|------|------|------|-----------|-------------|
| **DEBUG** | 0 | 灰色 `#7f8c8d` | `console.log` | 开发调试细节、流程追踪、变量值检查 |
| **INFO** | 1 | 蓝色 `#3498db` | `console.info` | 正常业务操作记录、关键流程节点 |
| **WARN** | 2 | 橙色 `#f39c12` | `console.warn` | 可恢复的异常、校验失败、降级处理 |
| **ERROR** | 3 | 红色 `#e74c3c` | `console.error` | 捕获到的异常、IO 操作失败、严重错误 |

### 5.3 环境级别控制

**位置：** [logger.js#L17](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/utils/logger.js#L17)

```javascript
const currentLevel = import.meta.env.DEV ? LOG_LEVELS.DEBUG : LOG_LEVELS.WARN
```

| 环境 | 输出级别 | 可见日志 |
|------|---------|---------|
| 开发环境 (`import.meta.env.DEV === true`) | DEBUG | DEBUG / INFO / WARN / ERROR 全部可见 |
| 生产环境 | WARN | 仅 WARN / ERROR 可见，屏蔽 DEBUG 和 INFO |

**过滤机制：** 每个日志方法内部判断 `if (currentLevel <= LOG_LEVELS.XXX)`，数值越小优先级越高，低级日志在高级别环境下被过滤。

### 5.4 日志格式

**位置：** [logger.js#L34-L38](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/utils/logger.js#L34-L38)

输出格式：
```
[时间戳] [级别] [模块名] 消息内容 附加数据
```

控制台中通过 `%c` 指令应用颜色样式，前缀带颜色便于区分模块和级别。

示例输出：
```
[14:35:22] [DEBUG] [SearchBar] 触发搜索 { keyword: "iPhone" }
[14:35:22] [INFO] [SearchBar] 执行搜索 { keyword: "iPhone" }
[14:35:22] [WARN] [SearchBar] 搜索校验失败 { error: "请输入搜索关键词" }
[14:35:22] [ERROR] [SearchBar] 读取搜索历史失败: [Error object]
```

### 5.5 搜索框各环节日志分布表

| 功能环节 | 日志级别 | 日志消息 | 附加数据 | 代码位置 |
|---------|---------|---------|---------|---------|
| 组件初始化 | DEBUG | `'SearchBar 组件初始化'` | `{ hotWordsCount, historyCount }` | [L286-L289](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L286-L289) |
| 用户触发搜索 | DEBUG | `'触发搜索'` | `{ keyword: searchKeyword.value }` | [L228](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L228) |
| 校验失败 | WARN | `'搜索校验失败'` | `{ error: validation.error }` | [L234](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L234) |
| 执行搜索 | INFO | `'执行搜索'` | `{ keyword }` | [L244](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L244) |
| 添加历史（去重后） | DEBUG | `'添加到搜索历史'` | `{ keyword }` | [L249](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L249) |
| 移除旧历史 | DEBUG | `'移除旧的历史记录'` | `{ removed }` | [L254](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L254) |
| 选择热门词 | DEBUG | `'选择热门搜索词'` | `{ word }` | [L264](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L264) |
| 选择历史记录 | DEBUG | `'选择历史记录'` | `{ item }` | [L271](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L271) |
| 清空历史 | INFO | `'清空搜索历史'` | `{ count: searchHistory.value.length }` | [L277](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L277) |
| localStorage 读取失败 | ERROR | `'读取搜索历史失败:'` | 异常对象 `e` | [L161](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L161) |
| localStorage 保存失败 | ERROR | `'保存搜索历史失败:'` | 异常对象 `e` | [L172](file:///Users/gaobo/repositories/gitlab/评审项目/project/gsb-0619/label-02832-代码理解-1/Earth/frontend-admin/src/components/Header/SearchBar.vue#L172) |

### 5.6 日志使用约定（开发规范）

1. **模块命名**：调用 `createLogger` 时传入组件/模块名（如 `'SearchBar'`），便于定位日志来源
2. **级别选择原则**：
   - 循环、频繁触发的细节用 DEBUG（如每次按键、列表项选择）
   - 用户完成的重要动作用 INFO（如执行搜索、清空历史）
   - 业务校验失败但有友好提示的用 WARN
   - catch 块捕获的异常、IO 失败一律用 ERROR
3. **附加数据**：始终将关键上下文作为第二参数传入对象，便于调试时查看，不要只打字符串
4. **生产环境**：DEBUG 和 INFO 日志自动隐藏，无需手动删除 console 语句

---

## 六、完整搜索操作时序图

```
用户                SearchBar 组件         localStorage        Mock 数据层
 │                       │                     │                    │
 │  输入关键词           │                     │                    │
 │──────────────────────>│                     │                    │
 │                       │                     │                    │
 │  回车/点击搜索         │                     │                    │
 │──────────────────────>│                     │                    │
 │                       │                     │                    │
 │                       ├─ logger.debug(触发搜索)                  │
 │                       │                     │                    │
 │                       ├─ validateSearchInput()                   │
 │                       │  ├─ 空/长度/非法字符校验                 │
 │                       │  └─ 校验失败 → logger.warn()             │
 │                       │     └─ showErrorToast() ────────────> 用户看到提示
 │                       │                     │                    │
 │                       │  校验通过            │                    │
 │                       ├─ logger.info(执行搜索)                   │
 │                       │                     │                    │
 │                       ├─ 去重检查: includes(keyword)             │
 │                       │  不重复则 unshift() 插入头部             │
 │                       ├─ logger.debug(添加历史)                  │
 │                       │  超10条则 pop() 移除末尾                 │
 │                       ├─ logger.debug(移除旧记录)                │
 │                       │                     │                    │
 │                       │  watch 触发          │                    │
 │                       ├─ saveSearchHistory()│                    │
 │                       ├────────────────────>│                    │
 │                       │  setItem(JSON.stringify)                 │
 │                       │<────────────────────┤                    │
 │                       │  (失败则 logger.error)                   │
 │                       │                     │                    │
 │                       ├─ showDevelopingToast() ─────────────> 用户看到提示
 │<──────────────────────────────────────────────────────────────────
 │
 └─ 搜索流程结束
```

---

## 七、历史记录显示交互流程

```
用户输入框获取焦点 (@focus)
        ↓
showHistory.value = true
        ↓
v-if 条件: showHistory && searchHistory.length
        ├─ 历史记录为空 → 不显示下拉面板
        └─ 历史记录有数据 → 显示下拉面板
                ↓
        面板内容:
        ├─ header: "搜索历史" + "清空"按钮
        └─ 列表: v-for 渲染所有历史词 (标签样式)
                ↓
        用户交互:
        ├─ 点击历史词 → selectHistory(item)
        │            → 填充搜索框，关闭面板
        └─ 点击"清空" → clearHistory()
                     → 清空数组，watch 自动保存
```

---

## 八、关键设计总结

| 设计点 | 实现策略 | 业务价值 |
|--------|---------|---------|
| 校验逻辑集中化 | `validateSearchInput()` 纯函数 | 易维护、可单元测试 |
| 响应式持久化 | Vue `watch` + `deep: true` | 数据变化自动保存，无手动调用遗漏 |
| 去重 + 数量限制 | `includes()` + `unshift/pop` | 保证历史简洁，最新在前，最多 10 条 |
| 异常降级 | try-catch + 默认数据 | localStorage 异常时功能仍可用 |
| Mock 层分离 | 数据定义在 `@/mock/banner.js` | 未来切换 API 时仅需替换数据源 |
| 分级日志 | DEBUG/INFO/WARN/ERROR + 环境控制 | 开发调试详细，生产环境无冗余输出 |
| 无障碍支持 | ARIA 属性 (`role`, `aria-label`, `aria-expanded`) | 屏幕阅读器友好 |
| 响应式适配 | mixin `respond-to(md)` | 移动端隐藏热门词，布局紧凑 |

---

*文档生成时间：2026-06-20*
