# Spec 09 · 窗口与 UI

> 覆盖 PRD §2.3(主窗口/状态栏)、§4(交互与 UI)。定义四类窗口的规格、布局与通用 UI 约定。

---

## 1. 窗口清单

| label | 类型 | 生命周期 | 入口 |
|---|---|---|---|
| `main` | 静态(tauri.conf) | 常驻可隐藏 | 托盘 / 快捷键 `Alt+Cmd+T` |
| `popup` | 静态(tauri.conf) | 常驻可隐藏 | F1/F2 结果推送时 show |
| `selection-{i}` | 运行时创建 | 一次性 | F2/F3 触发时**每块显示器各一个** |
| `overlay` | 运行时创建 | 一次性 | F3 截图完成即创建,后续更新 OCR/翻译进度与结果 |

## 2. main 窗口

### 2.1 窗口属性

```json
{
  "label": "main",
  "width": 800, "height": 560,
  "minWidth": 680, "minHeight": 460,
  "resizable": true,
  "decorations": true,
  "center": true,
  "visible": false
}
```

macOS:`titleBarStyle: "overlay"`(隐藏标题栏,前端用 `data-tauri-drag-region` 实现拖拽)。

主题由 `<html>.dark` 统一控制,Tailwind `dark:` 用相同 class selector,避免手动深色主题下选中控件仍出现白底。

应用图标按 PRD §4.4 使用冰蓝渐变圆角底板。`scripts/gen-icons.mjs` 复用透明的 `src/assets/lenz-logo.svg` 生成带底板的 `lenz-logo.png`(1024×1024),再执行 `pnpm tauri icon src/assets/lenz-logo.png` 同步 `src-tauri/icons/` 的 PNG、macOS ICNS 与 Windows ICO/MSIX 图标。窗口内 `LensMark` 仍直接使用透明 SVG;macOS 托盘模板使用独立的 `tray.svg`,Windows 托盘使用生成的彩色 `32x32.png`(见 spec 10 §1.1)。

### 2.2 Tab 结构

| Tab | 路由 | 内容 |
|---|---|---|
| 通用 | `/settings/general` | 语言、主题、自启、更新、划词图标开关 |
| 快捷键 | `/settings/shortcuts` | 各功能快捷键录制/清空 |
| 服务 | `/settings/services` | 分段控件切换:文本翻译(引擎列表+编辑器)/ OCR(服务列表、编辑、默认切换、样例识别测试及系统偏好) |
| 关于 | `/settings/about` | 版本、开源协议、GitHub 链接 |

> **服务页**用分段控件(Segmented)在「文本翻译」与「OCR」两个子视图间切换,而非两个独立侧边栏 Tab——对齐设计稿(`docs/design`)。侧边栏共四项;底部展示后端实际可用默认引擎,仅最近一次测试成功后显示绿灯;配置变更清除旧测试状态。

头部搜索支持中英文关键词、上下选择和 Enter 跳转,滚动、聚焦目标设置。通用页显示实际监听状态及 macOS 辅助功能/屏幕录制授权入口。OCR 页按系统能力展示控件,支持语言添加/删除/排序和配置保存。

OCR 服务列表固定保留系统 OCR,可新增多个百度 OCR / 腾讯云 OCR / 视觉模型服务,文本字段失焦保存。支持设为默认、测试识别及二次点击确认删除;删除当前默认服务后恢复系统 OCR。百度提供 API Key、Secret Key、含位置版本、语言和超时;腾讯云提供 SecretId、SecretKey、通用/多语种场景、置信度及超时,使用固定高精度接口并明确截图上传行为;视觉模型提供接口地址、可选密钥、模型及超时,明确标注仅用于截图翻译、覆盖翻译回退系统 OCR。按选中服务显示能力控件,第三方不展示系统语言包/精度开关。测试只发送内置样例图,显示识别文字、耗时和本地化错误;编辑或切换服务后旧测试结果失效。

### 2.3 服务 · 文本翻译分段

- 左侧:引擎列表(拖拽排序、启用/禁用 toggle、删除)。
- 右侧:选中引擎的详情表单:
  - 名称、类型(下拉)、API URL、API Key(password 输入)、模型名(LLM 类)。
  - System Prompt(LLM 类,多行文本框,含变量说明)。
  - 超时时间(数字 + "ms" 单位)。
  - "测试连接"按钮 → 调 `test_engine` command,显示延迟 / 错误。
- 底部"添加引擎"按钮 → 新建空表单。

### 2.4 快捷键 Tab

每行:功能名 + 当前快捷键显示 + "录制"按钮 + "清空"按钮。

录制流程:
1. 点击"录制" → 按钮变为"按下快捷键…"(监听 keydown)。
2. 捕获组合键后显示预览(macOS `⌥ S`,Windows 使用 `Alt`/`Ctrl`/`Shift`/`Win` 文字)。
3. 检测重复/系统冲突;注册失败保留旧配置和绑定,显示错误。
4. 点击"保存"→ 调 `set_config` 更新 `shortcuts.*`。

## 3. popup 窗口

### 3.1 窗口属性

```json
{
  "label": "popup",
  "width": 360, "minHeight": 120, "maxHeight": "屏幕可用高度 - 48",
  "resizable": false,
  "decorations": false,
  "transparent": true,
  "alwaysOnTop": true,
  "skipTaskbar": true,
  "visible": false,
  "focusable": true
}
```

高度动态调整:内容渲染后调用 `resize_popup` 更新。保持另一维时读取 `inner_size` 并按当前 DPI 转为逻辑尺寸,与 `set_size` 的内容区尺寸保持一致;禁止把包含 Windows 隐形边框/阴影的 `outer_size` 回填为内容尺寸,以免 ResizeObserver 反复触发后无限加宽或加高。窗口定位和屏幕边界计算仍使用外框尺寸。

宽度可调 + 记忆:卡片右缘有一个宽度调节手柄,用户拖拽实时改变窗口宽度(命令 `resize_popup_width`,夹紧 300~720);拖拽结束时把最终宽度 `patch` 进 `ui.popup.width` 持久化,下次打开 popup 由后端按该宽度摆放(`core::screenshot::popup_width`)。故窗口配置的 `width: 360` 仅为默认/首次宽度,`resizable:false` 指不走系统原生缩放(改用自定义手柄)。

### 3.2 布局

```
┌─────────────────────────────────┐
│ [英语] → [中文]      [×]        │  ← 语言行 + 关闭按钮
├─────────────────────────────────┤
│ 原文(可折叠)                    │
│  selected text here...          │
├─────────────────────────────────┤
│ 译文                            │
│  翻译后的文字...                 │
├─────────────────────────────────┤
│ [复制译文]    via DeepSeek-R2   │  ← 底部工具栏
└─────────────────────────────────┘
```

- 背景:macOS `vibrancy: "hud"`,Windows `acrylic`(Tauri 支持的程度为准)。
- 圆角:8px。
- 字号:14px(译文),12px(原文、语言标识)。
- padding:12px。

F1/F2 弹窗按设置顺序为每个已启用服务显示一行:徽标/名称、默认标记、加载状态或耗时、译文和独立复制按钮。各服务结果独立到达,失败行显示错误与单项重试。弹窗随内容增高以一次完整展示译文,仅超过屏幕可用高度时共用列表滚动,头部、原文、语言条和底部服务数量/Esc 提示保持可见;禁用服务不展示。原文或语言修改按记忆折叠策略重新请求启用服务,关闭/新请求取消旧会话全部请求(→ spec 04 §2.1)。

每行标题提供可聚焦的折叠/展开按钮,右侧齿轮打开设置菜单。菜单仅包含“记住折叠状态”和“折叠时不自动翻译”,每服务独立持久化;点击服务标题切换折叠时同时关闭菜单。折叠后仅保留标题、状态/耗时和菜单入口;开启跳过的 idle 行显示“展开后翻译”,展开再请求。菜单支持方向键/Home/End 导航,Escape 先关闭菜单并恢复焦点,再次 Escape 关闭弹窗。设置失败显示中英文错误并恢复已保存策略。菜单随列表滚动,保持 300px 窄窗和深浅主题可用(→ spec 01 §2、spec 04 §2.1)。

### 3.3 状态

| 状态 | 展示 |
|---|---|
| loading | 骨架屏:语言行灰色占位 + 两行占位块 |
| input | 空白输入框、源/目标语言和翻译按钮;自动聚焦,空白时禁用提交;权限/修饰键说明不阻断输入 |
| success | 完整布局 |
| error | 错误图标 + 错误信息 + 重试按钮 |

### 3.4 交互

- 点击窗口外部 → 隐藏(通过 `on_window_event BlurEvent` 或前端 blur 监听)。
- ESC → 隐藏。
- 无选区按划词快捷键打开手动输入,清空旧草稿与译文;Enter 提交、Shift+Enter 换行,输入法组字期间不提交。语言切换只更新输入偏好,待提交后再请求服务。
- 复制按钮 → 将译文写入剪贴板,按钮短暂变"已复制"。
- 原文区点击折叠/展开 → 调整窗口高度。

### 3.5 定位

由各功能模块(F1/F2)在调用 `show_popup` 前计算目标坐标,通过 `window.setPosition` 设置。F1 默认锚定选中文字下方,内容 resize 沿用本次选区;手动拖动后释放锚定。定位逻辑见 [Spec 05 §7](./05-selection-translation.md) 和 [Spec 06 §2.6](./06-screenshot-translation.md)。

## 4. selection 窗口

### 4.1 窗口属性

```json
{
  "label": "selection-{i}(每块显示器一个)",
  "transparent": true,
  "decorations": false,
  "alwaysOnTop": true,
  "skipTaskbar": true,
  "resizable": false,
  "focusable": true
}
```

位置/尺寸:每块显示器各一个窗口,运行时铺满各自显示器矩形(不用单个并集窗口,以规避 macOS 独立 Space 对跨屏窗口的夹取)。macOS 先定尺再定位,并提到屏保层级以覆盖菜单栏与 Dock;有定格图时隐藏构建,前端背景就绪后经 `selection_ready` 显示,见 [Spec 02 §3.1](./02-capture.md#31-窗口规格见-spec-09)。

### 4.2 UI 实现要点

- 底层为铺满窗口的定格图(`lenz-frame` 协议,不响应鼠标),解码完成后调用 `selection_ready`;无定格图时省略。
- 全屏 canvas 或 SVG 实现选区绘制(推荐 canvas:性能更好)。
- 遮罩颜色:`rgba(0,0,0,0.35)`。
- 选区内镂空:用 `globalCompositeOperation = "destination-out"` 清除矩形区域。
- 边框:在 canvas 上绘制 1px 白色矩形。
- 尺寸提示:`{w}×{h}`:用绝对定位 div,跟随选区右上角。
- 鼠标事件:
  - `mousedown` → 开始选区,记录起点。
  - `mousemove` → 重绘选区。
  - `mouseup` → 结束选区,emit `capture://region-selected`。
  - `keydown ESC` → emit `capture://region-cancelled`,关闭窗口。

### 4.3 坐标转换

前端获取的鼠标坐标是 CSS 坐标(相对窗口,已考虑 DPR)。
窗口本身以逻辑坐标放置,因此前端的 `clientX/Y` + 窗口原点 = 虚拟屏逻辑坐标。
通过 `window.__TAURI__.window.getCurrent().innerPosition()` 获取窗口原点偏移。

## 5. overlay 窗口

规格详见 [Spec 07 §5](./07-overlay-translation.md)。此处补充 UI 相关:

- 蒙层覆盖来源显示器,半透明深色背景衬托选区截图。
- 选区截图保留原位置,每个译文块按 bbox 覆盖。
- 工具条提供标题、Esc 提示和 × 关闭按钮,支持中英与深浅主题。
- 截图完成后立即显示截图和工具条,OCR/翻译期间显示旋转 loading 与“识别中/翻译中”;完成后原位渲染译文,失败在蒙层内提示。所有阶段均可 × / Esc 取消。
- 可聚焦、可交互,窗口内 Esc 与 × 统一关闭;不注册全局 Escape。

## 6. 通用 UI 约定

### 6.1 主题

```css
/* 浅色 */
:root {
  --bg: #ffffff;
  --bg-secondary: #f5f5f5;
  --text: #111111;
  --text-muted: #888888;
  --accent: #0066ff;
  --border: #e0e0e0;
}

/* 深色 */
:root[data-theme="dark"] {
  --bg: #1a1a1a;
  --bg-secondary: #2a2a2a;
  --text: #f0f0f0;
  --text-muted: #888888;
  --accent: #4da6ff;
  --border: #3a3a3a;
}
```

主题应用:`config.app.theme`:
- `"system"`:跟随 `prefers-color-scheme`。
- `"light"` / `"dark"`:强制。

Rust 侧检测系统主题变化后 emit `config://theme-changed`。

### 6.2 字体

- UI 文字:`system-ui`(系统默认字体)。
- 代码/快捷键展示:`ui-monospace, monospace`。

### 6.3 组件库

使用 shadcn/ui:按需引入,不全量导入。覆写变量使其对接 `--bg`/`--text` 等自定义 token。

### 6.4 国际化

- `src/lib/i18n.ts`:使用 `i18next`。
- 语言包文件:`src/locales/zh-CN.json`,`src/locales/en-US.json`。
- `config.app.locale = "system"` 时,取 `navigator.language` 前缀匹配。
- 所有 UI 文字通过 `t("key")` 引用,禁止硬编码中文/英文。

## 7. 验收标准

- [ ] main 窗口所有 Tab 可正常导航,内容加载无白屏。
- [ ] popup 在 F1/F2 触发后 ≤ 500ms 出现。
- [ ] popup 高度随内容动态调整,超过上限时服务列表滚动,固定区域无截断。
- [ ] 深色 / 浅色 / 跟随系统三种主题均正常渲染,无硬编码颜色穿帮。
- [ ] 多语言切换(中/英)后所有 UI 文字即时更新,无需重启。
- [ ] selection 窗口在多显示器下覆盖所有屏幕区域。
