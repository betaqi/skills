# 前端基础

从候选人刚讲的功能里选一处追问。只有引用块可直接念，其他内容仅供面试官判断。一次问一题，分支只选一条。换成具体输入仍说不清，就记下缺口，结束该点。

## 进度条卡在零

> 一次导入几万行，每处理一百行都更新进度，再执行一次 `await Promise.resolve()`。为什么用户可能只看到最后的 100%？

**按回答追问**　归因于框架批量更新，就把进度改成直接写 DOM。建议用定时器，就问每批是否一定能显示一帧。

**核对与停问**　等待已兑现的 Promise 会把后续工作排成微任务。检查点会继续处理新追加的微任务，持续追加可能推迟渲染。切到后续任务能留出渲染机会，不能保证逐批绘制。能解释屏幕现象并说明如何从性能时间线验证即可停。

## 读一段真实会执行的代码

> 假设下面是浏览器里同一个脚本任务，没有其他代码。控制台的输出顺序是什么？
>
> ```js
> Promise.resolve().then(() => {
>   console.log('A')
>   queueMicrotask(() => console.log('B'))
> }).then(() => console.log('C'))
> queueMicrotask(() => console.log('D'))
> console.log('E')
> ```

**按回答追问**　只背微任务优先级，就问 A 返回前队列里还有谁。答得充分可把 B 改到零延时定时器中。

**核对与停问**　原题依次为 E、A、D、B、C。D 已排队，A 执行时追加 B，A 返回后下一个 then 对应的回调才排队。改后为 E、A、D、C、B。能说明 C 的入队时点即可。

## 搜索结果倒退

> 用户先搜 A，再搜 B，最后又搜 A。你怎么保证页面只显示最后一次搜索的结果？

**按回答追问**　只比关键词，就让第一次 A 最后返回。只取消请求，就让第一次 A 已经收到响应，正在做一段无法取消的异步转换。

**核对与停问**　按发起顺序区分请求，在写入时判定归属。取消可以减少浪费，旧任务的异常或 `finally` 仍可能覆盖新状态。能推演出旧任务先结束时谁能关闭加载提示即可停。

## 接口类型与运行时数据

> 导出接口有时返回下载地址，有时只给任务编号。你会怎么写 TypeScript，让调用方少用错字段？

**按回答追问**　两个字段都可选，就问两个都缺的对象能否通过编译。用了可辨识联合，就让服务端返回一个旧客户端没见过的状态。

**核对与停问**　用字面量标记关联不同分支的必填字段。类型断言不会校验 JSON。能区分编译期收窄和运行时检查，并给未知状态安排明确处理即可停。

## 横向布局溢出

> 一张卡片用 flex 横排，左边是标题，右边是按钮。标题换成很长的连续编号，按钮就被挤出去了。你会从哪一层查起？

**按回答追问**　直接加省略号，就把标题包进一层默认样式的 flex 子项。建议固定宽度，就把卡片放到可拖拽的侧栏里。

**核对与停问**　横向 flex 子项的自动最小宽度可能受内容限制。可在需要收缩的子项上试 `min-width: 0`，在文本层控制单行、溢出和省略。能指出哪层无法缩小，哪层负责截断即可停。

## 重复访问与缓存

> 两次打开同一个页面，脚本一次显示来自磁盘缓存，一次是 304，这两次加载差在哪儿？

**按回答追问**　认为都没发请求，就让他还原 304 的请求头。认为缓存过期一定要重传正文，就给一个内容未变、带 ETag 的脚本。

**核对与停问**　新鲜副本可直接复用。条件 GET 可带 `If-None-Match`，收到 304 后复用缓存正文，仍有请求往返。能用请求头和传输记录解释两次差别即可停。

核验可查 [MDN 微任务](https://developer.mozilla.org/en-US/docs/Web/API/HTML_DOM_API/Microtask_guide)、[取消请求](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)、[TS 类型收窄](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)、[类型断言](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-assertions)、[最小宽度](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/min-width)、[文本溢出](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-overflow) 和 [HTTP 缓存](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching)。
