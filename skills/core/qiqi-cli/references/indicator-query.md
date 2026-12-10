# 指标库查询

`describe indicators`、`describe indicator`、`query indicator` 用于发现和查询企企服务业ERP指标库（BaseBI）中的预置经营指标与租户自定义派生指标（如收入合同签约金额、收款金额、应收余额、项目实际成本等）。

## 0. 三层取数选型规则

面对统计或经营分析问题时，按以下边界选择工具，避免用错层级：

| 场景特征 | 推荐命令 | 判断依据 |
| --- | --- | --- |
| 查单一业务对象的明细记录、单据状态或简单字段求和/计数 | `query list` / `query aggregate` | 问题直接指向具体对象（如“本月待审批报销单”“按状态统计付款申请笔数”），无需跨单据核算口径 |
| 查标准经营指标、期初/期末余额、本年/历史累计、同环比或多指标对比与计算 | `describe indicators` → `describe indicator` → `query indicator` | 需要 ERP 权威财务/经营口径（过账状态、含税/无税、红蓝冲抵、期间余额或累计值），或需跨单据汇总后继续下钻明细 |
| 用户明确点名某张已有报表，或需消费固定交叉表/自由表（SpreadJS）方案 | `describe reports` → `describe report` → `query report` | 用户指定了报表名称/`reportDefinitionId`，或业务流程要求与某张定制报表版式及预置方案完全一致 |

## 1. 检索指标目录

```shell
qiqi describe indicators [text] [--category <categoryId>] [--offset <n>] [--limit <n>]
```

- 按关键词（匹配指标名称、编码、描述、分类名称）或 `--category` 查找当前账号可访问的指标。
- **可见性与权限过滤**：目录仅返回当前企业已启用 BI、已启用所属业务模块、且当前账号具备对应业务领域查看权限的指标。未检索到时可能是关键词不匹配、模块未启用或当前身份无权访问；若整个指标库尚未启用（`BiStatus.notStarted`），`describe indicators` 会返回空列表（`items: [], total: 0`），而 `describe indicator` 与 `query indicator`（含未初始化企业默认会计期间方案时）会返回 `INDICATOR_UNAVAILABLE`。
- 返回项中的 `code` 或 `id` 均可作为后续 `describe indicator` 与 `query indicator` 的 `<indicatorId>`。

## 2. 查看单指标契约、维度与溯源入口

```shell
qiqi describe indicator <indicatorId>
```

- 返回结构包含五部分：
  1. `indicator`：指标基本信息（`id`、`code`、`name`、`categoryId`、`categoryName`、`measureTypeId`、`measureTypeName`、`unitTypeId`、`aggregationMethodId`、`orgScopeField`、`isComposite`、`isDerived`）。
  2. `defaultFormula`：默认取数口径（`valueType`、`valuePeriodType`、`valueDirection`、`valueElement`、`valueStatus`）。
  3. `formulas`：该指标允许的公式组合及 `supportedPeriodValueTypes`（查询覆盖口径时必须落在此集合内）。
  4. `dimensions`：可用分组与过滤维度，以 `id` 作为规范维度标识（`code` 仅为排序号）；树形维度标记 `isTree: true`（如 `department`）。内置时间维度固定为 `businessYear`、`businessQuarter`、`businessMonth`、`businessDate`；会计期间方案不是分组维度，如需切换请在 `--input` 顶层传 `accountingPeriodDefId`。业务维度支持点路径访问关联档案属性（如 `customer.name`、`project.code`）。
  5. `drillTargets`：当前账号可访问的**明细溯源入口**（见第 4 节下钻工作流）。

## 3. 聚合查询指标

### 常用参数模式

```shell
qiqi query indicator <indicatorId[,indicatorId2...]> \
  [--group-by <dimension> ...] \
  [--where <field> <operator> [values...] ...] \
  [--order-by <field> <asc|desc> ...] \
  [--filter-zero] \
  [--offset <n>] \
  [--limit <n>] \
  [--dry-run]
```

示例（`describe indicators`、`describe indicator`、`query indicator` 默认均输出 JSON；如需终端表格预览可加 `--format table`）：

```shell
# 按业务年汇总收入合同签约金额
qiqi query indicator arContractAmount --group-by businessYear --where businessYear eq 2025

# 同时查询多个指标（收入合同签约金额与收款金额）、过滤全 0 分组行，并按客户分组排序
qiqi query indicator arContractAmount,receiptsAmount \
  --group-by customer.name \
  --where businessYear eq 2025 \
  --where department belongto <deptId> \
  --order-by arContractAmount desc \
  --filter-zero \
  --limit 20
```

- 常用模式下服务端自动补齐每个指标的 `defaultFormula`。注意：绝大多数预置指标的 `orgScopeField` 为空（默认汇总当前可见组织范围），且底层引擎遵循系统规则对管理员角色跳过 `orgScopeFields` 组织范围裁剪（此时响应 `appliedScope.orgScopeFields` 与 `orgScopeValues` 返回空数组 `[]`）；在多组织企业中如需限定单一财务组织或创建组织，请显式传入 `--where financialOrg eq <orgId>`（或按 `financialOrg.name` 分组）。
- 内置时间维度格式：`businessYear` 传四位年份（如 `2025`）；`businessMonth` 同时兼容 `2025-06` 与 `202506`（输出统一为 `2025-06`）；`businessQuarter` 同时兼容 `2025-2` 与 `20252`（输出统一为 `2025-2`）；`businessDate` 传 `YYYY-MM-DD`。
- 服务端自动按指标所属业务领域的授权控制视图（`*IndicatorDataAuthCtlView`）施加行级数据权限过滤。若同一请求混查跨业务领域指标，且非管理员账号在多个不同控制视图上同时存在行级范围限制，服务端会拒绝并返回 `CROSS_SCOPE_QUERY_UNSUPPORTED`——此时请拆分为按单指标/同领域分次查询后再在上层对齐维度，切勿尝试绕过权限。
- `--where` 支持操作符：`eq`、`ne`、`gt`、`ge`、`lt`、`le`、`contains`、`begin`、`end`、`notlike`、`in`、`notin`、`between`、`belongto`（树形维度包含下级节点过滤）、`isnull`、`notnull`；多个 `--where` 按 `AND` 组合。
- `--filter-zero` 过滤本次所有查询指标值均为 0 的分组行。

### 结构化输入模式（`--input`）

当需要覆盖指标口径（指定 `valuePeriodType`、`valueStatus`、`valueElement`、占比 `calcRatio`、同环比 `multiPeriodic`、单指标 `filterZero` 或单指标独立 `where`）、指定会计期间方案（`accountingPeriodDefId`）、显式覆盖组织范围（`orgScopeFields` / `orgScopeValues`）、定义派生计算列（`exprFields`）或复杂 `OR`/`NOT` 嵌套过滤条件时，使用 `--input <path|->`（`indicators` 必填且至少包含 1 个指标）：

```json
{
  "indicators": [
    {
      "id": "arContractAmount",
      "aliasName": "contractAmt"
    },
    {
      "id": "receiptsAmount",
      "aliasName": "receiptAmt"
    }
  ],
  "groupBy": ["businessYear", "customer.name"],
  "filterZero": true,
  "exprFields": [
    {
      "aliasName": "unreceivedAmt",
      "title": "未收款金额",
      "expr": "contractAmt - receiptAmt",
      "scale": 2
    }
  ],
  "where": {
    "AND": [
      {"businessYear": "2025"},
      {"department": {"belongto": ["<deptId>"]}},
      {"NOT": [{"customer.name": {"contains": "测试"}}]}
    ]
  },
  "orderBy": [
    {"field": "unreceivedAmt", "direction": "desc"}
  ],
  "limit": 20
}
```

同一指标多口径对比示例（同时指定 `aliasName` 与可选 `title`，区分不同 `valuePeriodType`）：

```json
{
  "indicators": [
    {
      "id": "arAmount",
      "valuePeriodType": "occurs",
      "aliasName": "arOccurs",
      "title": "本月应收发生额"
    },
    {
      "id": "arAmount",
      "valuePeriodType": "balance",
      "aliasName": "arBalance",
      "title": "期末应收余额"
    }
  ],
  "groupBy": ["customer.name"],
  "where": {"businessMonth": "202506"},
  "filterZero": true,
  "limit": 20
}
```

- `--input` 中 `indicators[]` 对象允许的键为：`id`、`aliasName`、`title`、`valueType`、`valuePeriodType`、`valueDirection`、`valueElement`、`valueStatus`、`expr`、`calcRatio`、`filterZero`、`where`、`multiPeriodic`、`orgScopeFields`、`orgScopeValues`。公式口径枚举仅接受短名（且 `(valueType, valuePeriodType, valueDirection)` 必须属于 `describe indicator` 返回的 `formulas`）：
  - `valueType`：`actuals` | `budget` | `encumbrances` | `preEncumbrances` | `fullActuals`
  - `valuePeriodType`：`init` | `occurs` | `netOccurs` | `balance` | `accOccurs` | `accNetOccurs` | `taccOccurs` | `taccNetOccurs`
  - `valueDirection`：`deposit` | `withdraw`
  - `valueElement`：`value` | `withoutTax` | `begin` | `end` | `length` | `width` | `height`
  - `valueStatus`：`unBookKept` | `posted` | `confirmed` | `bookKept` | `fact`
- **时点与累计口径期间防呆（`INVALID_PERIOD_SEMANTICS`）**：
  - 当指标口径为期初/期末余额或累计值（`init`、`balance`、`accOccurs`、`accNetOccurs`、`taccOccurs`、`taccNetOccurs`）时，底层引擎按单个截止期间聚合（如 `balance` 计算 `<= 截止期` 期末余额、`accOccurs` 计算财年首期至截止期的本年累计、`taccOccurs` 计算历史总累计）。
  - 因此这类口径**必须指定唯一目标截止期间**（如 `--where businessMonth eq 2025-06` 或 `--where businessYear eq 2025`），且**不支持按时间维度（`businessYear` / `businessQuarter` / `businessMonth` / `businessDate`）分组**；未传截止期间、传入多期范围，或将时间维度放入 `groupBy` 时，服务端会返回 `INVALID_PERIOD_SEMANTICS`，避免将单期发生额误认为滚动期末余额或重复累加。如需查看各期发生额趋势请使用 `occurs` / `netOccurs` 口径；如需对比某截止期的同比/环比余额，请在非时间分组（或总计）下配合 `multiPeriodic` 使用。
- `--input` 中的 `where`（以及 `indicators[].where`）与 `query list` / `query aggregate` 使用同一套条件对象树语法：
  - 等值与空值使用字段简写：`{"businessYear": "2025"}`、`{"customer.code": null}`（不要写 `{"eq": ...}` 或 `{"isnull": ...}`）。
  - 其它操作符使用单键对象：`{"customer.name": {"notnull": null}}`、`{"customer.name": {"notlike": "测试"}}`、`{"department": {"belongto": ["<deptId>"]}}`、`{"businessMonth": {"between": ["202501", "202506"]}}`。
  - 逻辑组合使用 `{"AND": [...]}`、`{"OR": [...]}`、`{"NOT": [<singleNode>]}`。
- 启用 `calcRatio: true` 时自动生成 `<alias>_ratio` 占比列；启用 `multiPeriodic` 同环比（例如 `{"fieldName": "businessYear", "periods": [{"periodType": "yoy", "offset": -1}]}`）时自动生成 `<alias>_period_yoy_1` / `<alias>_period_mom_1` / `<alias>_period_qoq_1` 等期间扩展列，均可在 `exprFields` 计算表达式和 `orderBy` 中直接引用。
- `--dry-run` 在本地校验语法并输出最终构造的请求参数 JSON，不要求登录或访问网络。

### 阅读自解释响应（`columns[]` 与 `appliedScope`）

向用户汇报指标结果前，先核对响应中的自解释口径元数据，避免误报含税/无税或组织范围：

- `columns[]` 中每个 `kind="indicator"` 列除了 `valueType`、`valuePeriodType`、`valueDirection` 外，还返回：
  - `valueElement`：如 `withoutTax` 表示**无税金额**，`value` 表示默认含税/原值；汇报时须明确标注含税或无税口径。
  - `valueStatus`：如 `posted`（已过账）、`confirmed`（已确认/生效）、`fact`（全部事实）。
  - `measureTypeId` / `measureTypeName` / `unitTypeId` / `aggregationMethodId`：度量类型（如“本币金额”“数量”）、计量单位与聚合方式。
- 顶层 `appliedScope` 返回本次查询实际生效的上下文边界：
  - `accountingPeriodDefId`：生效会计期间方案 ID。
  - `contextOrgId`、`orgScopeFields`、`orgScopeValues`：当前工作组织及实际注入的组织范围隔离字段与组织 ID 列表。
  - `dataAuthControlViews`：实际参与行级数据权限过滤的控制视图列表。

## 4. 异常定位与明细下钻（`drillTargets`）

指标聚合结果发现异常（如某客户应收余额偏高、某部门费用突增）需要追查底层单据或账表时，**不要盲猜单据对象名**，按以下步骤通过 `describe indicator` 的 `drillTargets` 衔接现有原语：

1. 查看 `qiqi describe indicator <indicatorId>` 返回的 `drillTargets[]`：
   - `kind: "object"`：给出源业务对象 `objectType`、可选表体对象 `itemObjectType`、标题 `title`，以及维度到源单据字段的静态映射 `dimensionFieldMappings`（如 `{"customer": "customer", "department": "department", "project": "project"}`）。
   - `kind: "report"`：给出关联穿透报表 `reportDefinitionId` 与 `title`。
2. 衔接查询：
   - 对 `kind: "object"`：优先用 `describe fields <objectType>`（查行明细时可用 `<itemObjectType>`）核对时间与状态字段，再将当前分组行的维度值按 `dimensionFieldMappings` 转为 `qiqi query list <objectType> --where ...` 过滤条件拉取对应单据。
   - 对 `kind: "report"`：执行 `qiqi describe report <reportDefinitionId>` 查看报表条件契约后，用 `qiqi query report <reportDefinitionId> ...` 查询对应账表（如科目余额表、应收账龄表）。
   - 注意：部分综合指标由红蓝单据对冲、多表合成或结转算法生成，单张源单据列表的简单加总不一定恒等于指标聚合值；向用户解释明细时以指标公式说明与单据实际状态为准。
