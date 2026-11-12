# 初始化 prompt — 给新项目生成一份私有的 gen-front-api skill

把下面整段复制到新项目的 Claude Code 里跑。会产出 `.claude/skills/gen-front-api/SKILL.md`。

---

我要在这个项目里建一份私有的 `gen-front-api` skill,用于"读后端 Controller → 生成前端 TS api"。请按以下流程做,**不要跳步,不要凭训练数据猜约定**。

## 第 1 步:让我提供样本

请先问我要这些样本(让我贴在对话里或给路径):

- **后端样本**:1-2 个完整的 Controller(最好一个 CRUD、一个含特殊场景如流式/文件上传),以及它们引用的 DTO/VO 文件。
- **前端样本**:1 个已有的 `src/api/xxx/index.ts`(对应上面的 Controller,作为风格参照)。
- **前端 request 封装**:封装 axios/fetch 的那个工具文件源码(基础类型如何定义、`get/post/...` 方法是否泛型化、是否有响应拦截器统一包 Result 等——这些会决定函数签名风格)。
- **仓库布局**:后端目录、前端目录的相对路径关系。

## 第 2 步:识别约定(必须输出清单让我确认)

读完样本后,**先不要写 SKILL.md**,先输出一份"识别到的约定清单"让我逐项确认:

```
[类型映射]
 1. 响应包装:Java `____` → TS `____`
 2. 分页包装:Java `____` → TS `____`
 3. 数字类型整体策略:Long/Integer/int/long/BigDecimal/Double/Float 各 → TS `____`(全 string / 部分 number;说明分类规则)
 4. Date/时间:Java `____` → TS `____`
 5. 第三方 JSON 类型:`JSONObject` / `JsonNode` / `Map<String, Object>` → TS `____`
 6. 文件/附件类型:有没有公共的 File 类型可复用,字段长什么样
 7. 枚举处理:展开为字符串联合 / 保持 string;读哪个属性(code/name)

[骨架与基类]
 8. 命名后缀:VO 用 `____`,入参用 `____`(TO / DTO / Req / Resp / ...)
 9. 字段注释来源:`@____` 注解的哪个属性 → TS `/** ... */`
10. 分页基类:Java `____` → TS `____`
11. 必填/可选推导:看哪些校验注解(`@NotBlank` / `@NotNull` / `@NotEmpty` / `@Valid` / 全部可选)

[前端封装]
12. 函数签名风格(二选一):
    a) 显式声明返回类型 `Promise<Result<T>>`
    b) 用 `request.get<T>(...)` 泛型让 TS 推断
13. request 客户端导入:`____.get/post/...` 的导入路径
14. `@RequestParam` 在 body 已占用时怎么传(`post(url, null, { params })` / `post(url, { ...body, ...params })` / 其它)

[路径与目录]
15. BASE_URL 前缀策略:固定网关段 / 沿用旧文件 / 按 Controller 原样
16. 跨业务子域合并:同模块下多个 `@RequestMapping`(如 `/foo` 和 `/foo-bar`)→ 合并进同一 `index.ts` 用注释段分隔 / 拆成多个文件
17. skill 输出路径:`____/<模块>/index.ts`

[特殊接口]
18. SSE / 流式 / 上传 / 下载:跳过 / 按原样生成 / 提示人工

[合并冲突]
19. 合并旧文件遇到字段违反现行规则(如旧 `id: number` vs 新规则 `string`):静默改 / 提示用户 / 保留旧值

[工具]
20. 类型检查命令:`____`(npm run type-check / vue-tsc --noEmit / tsc --noEmit / ...)
```

我确认或纠正后再进入第 3 步。**不要假设默认值,空着等我填**。

## 第 3 步:生成 SKILL.md

按下面这个**骨架结构**写,把第 2 步确认的约定填进对应位置:

```
---
name: gen-front-api
description: <一句话,带触发词:生成前端api / 同步接口 / 根据Controller生成ts>
---

# 生成前端 API

## 仓库位置约定
<后端目录、前端目录、输出路径>

## 工作流程
1. 读入口 Controller
2. 追引用类型(列出常见目录:dto/、vo/、external/dto/、entity/...)
3. 确认 BASE_URL(按第 2 步第 10 项的策略)
4. 识别特殊接口(按第 2 步第 13 项的策略)
5. 生成/合并文件(已存在 → 增量更新,保留手写部分)
6. 跑类型检查(第 2 步第 14 项的命令)

## 类型映射表(Java → TS)
<把第 2 步识别到的所有映射列成表格,包括基础类型、集合、Map、文件、枚举>

## 返回类型映射
<响应包装、分页包装、裸数据的处理>

## 基类字段
<分页基类、新增/修改基类、Entity 基类的展开规则>

## HTTP 方法映射
<@GetMapping/@PostMapping/...、@PathVariable/@RequestParam/@RequestBody 的处理>

## 命名约定
<interface 命名、函数命名、字段注释来源>

## 文件模板(新建时)
<一个最小可运行的 .ts 模板,import 路径、BASE_URL 占位、一个 VO + 一个 TO + 一个 get + 一个 post>

## 黄金范例
<引用第 1 步的样本作为"输入 → 输出"对照>

## 注意事项
<把识别过程中发现的"坑"列出来,比如 Long 精度、BASE_URL 不要臆造、特殊接口的处理边界>
```

## 第 4 步:实跑验证

让我指定一个**还没生成过前端 api 的 Controller**(或一个未覆盖到的方法),按新 skill 跑一遍。

**挑 Controller 的覆盖率要求**(尽量满足,缺哪条就找另一个补):
- 至少 1 个 `@PathVariable`
- 至少 1 个 `@RequestParam`(最好含默认值)
- 至少 1 个 `@RequestBody`
- 至少 2 种 HTTP method(GET + POST 起步)
- 至少 1 个返回 `Result<T>` / `Result<Page<X>>` / 裸 `List<X>` 中的两种

覆盖率不够的话,部分规则没被验证,skill 等于没跑通。

完成后:
- 输出生成的 `.ts` 文件
- 跑第 2 步最后一项的类型检查命令
- 报告是否 0 报错

如果有报错,**修 skill 不修生成结果**——错的是规则,不是这次的产物。

## 第 5 步:产出 INIT-PROMPT(可选)

skill 验证通过后,问我:"要不要在这个项目也留一份 INIT-PROMPT.md,方便以后再迁移到下一个项目?"——如果要,把本文件的内容拷一份过去。

---

**重要边界(别越界喵~):**

- 不要做"通用 skill"——只生成**这一个项目**的私有 skill。
- 不要把别的项目的约定带进来(`/unified` 前缀、`KnowledgeHybridFileVO` 这种名字,只在原项目成立)。
- 第 2 步的确认清单是硬门槛,**用户没逐项确认前不要写 SKILL.md**。
- 黄金范例必须引用真实样本,不要编。