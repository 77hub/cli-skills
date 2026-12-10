# 企企 ERP 核心蓝图与红线速查（兜底参考）

> **说明**：本文件是**无工作区蓝图场景下的精简兜底速查**。若当前工作区存在 `.weave/docs/blueprint/`，优先读取工作区最新同步的完整蓝图（`README.md`、`runtime-laws.md`、`org-auth.md` 及 `domains/*.md`）。

---

## 1. 服务业核心经营事实链与标准主干

企企面向项目与专业服务型组织，核心业务单据沿同一条经营事实链串联：

```text
商机（Opportunity） → 合同（contract：ArContract / ApContract；或 sales/purchase：SalesContract / PurContract） → 项目（Project）
  ├─ 营收链：RevenueConfirmation（收入确认）/ InvoiceApplication → IssuedInvoice（销项开票）
  │         → ArrivalNotice（到账） / Receipt（收款） → SalesVerification（核销）
  └─ 成本链：PurSettle（采购结算）/ ReceivedInvoice（进项票）/ Loan & Reimburse & CorporateReimburse（借款报销）
            → PaymentApplication（付款申请） → Payment（付款） → ExpenseAllocated / CarryOverCost（分摊结转）
                                         ↓
                                 财务总账（Voucher 凭证）
```

**高频标准主干速查**（先核对租户已开通模块，再决定复用或轻量过渡）：
* **基础档案（`DOCUMENT`）**：`Customer`、`Vendor`、`Organization`、`Department`、`User`、`Product`、`BudgetAccount`
* **合同管理（`contract`，`BILL`）**：`ArContract`（应收合同）、`ApContract`（应付合同）——纯服务/项目型租户常用主干
* **销售与采购（`sales`/`purchase`，`BILL`）**：`SalesContract`、`SalesOrder`、`PurContract`、`PurOrder`、`PurSettle`——购销/订单驱动型常用主干（改造前先核对租户开的是 `contract` 还是 `sales`/`purchase`，勿跨体系引用）
* **项目与交付（`BILL`）**：`Project`（注意是 `BILL` 形态）、`ProjectSchedule`、`BudgetPlan`、`Timesheet`、`ProjectProgress`、`ProjectClosing`
* **费用与往来资金（`BILL`）**：`Loan`、`Reimburse`、`CorporateReimburse`、`RevenueConfirmation`、`InvoiceApplication`、`IssuedInvoice`、`ReceivedInvoice`、`ArrivalNotice`、`Receipt`、`PaymentApplication`、`Payment`

---

## 2. 五条不可破坏的架构红线

1. **禁止另建自定义对象替代标准经营主干**：已开通标准模块时，不建 `CsContract` / `CsProject` 等替代 `SalesContract` / `Project`；独立前置或补充单据应建 `Cs*` 并通过外键参照标准主干。
2. **严格遵守业务阶段分离**：不在合同/项目主表手填“已收款/已开票/已确认收入”；各阶段由对应单据沉淀事实，跨阶段汇总走回写、报表或只读视图。
3. **不为了查数/看台账新建冗余物理表**：跨表汇总台账优先复用标准报表，定制口径使用只读 `customView`（EQL），禁止建表加脚本双写同步。
4. **不在业务单据脚本里硬编码模拟做账**：业务单据只沉淀可追溯的业务事实，凭证与科目映射交由核算规则/凭证模板。
5. **不把审批流、定时预警、打印套打塞进对象字段或表单脚本**：各自归位至审批流设计器、调度任务（`ScheduledTask`）与打印模板设计器。

---

## 3. 核心平台运行边界

* **对象形态落库后不可改**：
  * `DOCUMENT`（基础档案）：主数据/字典、启停用、可伴生分类树，无单据状态机；
  * `BILL`（业务单据）：单据编码、业务日期、状态机、审批流、可支持变更单；
  * `DETAIL`（明细子表）：寄生于主表，无独立菜单和主表单，同单汇总一律用公式（`formulaExpr`），**禁止**配跨对象回写；
  * `customView`（自定义视图）：纯只读 EQL 聚合查询，不可写入、不可挂业务菜单。
* **多渠道输入与前后端边界**：数据不仅来自表单手工录入，还来自发票识别、Excel 导入、上游下推、OpenAPI、CLI 自动化和银行回单——这些渠道**不执行**前端 `fieldAction` / 表单脚本。凡涉及**金额、额度、合规、唯一性、必填底线、跨单汇总**，必须落在后端层（公式、约束/范围/唯一、预置规则、跨单回写 `postCheckExpr`、预审 `preDoGroup`、后端 `JSF`）。
* **自定义对象回写控制**：自定义对象默认 `checkAfterWriteback = false`，超额/超量拦截应写在下游来源单据的 `writeback.postCheckExpr` 中。
* **Web 与移动端视图独立**：修改 Web 表单视图不会自动同步 Mobile 视图；涉及移动端填单或审批时，需显式同步并精简移动端字段。
* **菜单 ≠ 权限**：新建自定义对象并挂载菜单后，必须为业务角色授予功能权限，否则业务员看不到入口；涉密字段须走字段权限/敏感信息控制，不能仅靠表单隐藏。
