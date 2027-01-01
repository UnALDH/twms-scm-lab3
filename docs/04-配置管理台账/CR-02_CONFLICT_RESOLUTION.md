# CR-02 变更请求与并发合并冲突仲裁记录

| 属性 | 内容 |
| --- | --- |
| 变更请求编号 | `CR-02` |
| 配置项编号 | `GZL-SCM-05` |
| 涉及受控配置项 | `GZL-SCM-02`（`docs/04-配置管理台账/DATA_DICTIONARY.md`） |
| 共同基线 | `v1.1`（commit `386ca51`） |
| 冲突分支与提交 | `task/a-overall`（`90aa7bf`，洪泽明 / CMO） vs `task/c-teaching-task`（`7f99a86`，赖俊达 / 核心技术实施） |
| 合并目标分支 | `develop`（前置合并 `task/a-overall`：`b30c991`） |
| 冲突发生时间 | `2027-01-01 18:48:10` |
| 目标版本基线 | `v1.2`（验证通过后合入 `main` 发布 `v2.0`） |
| 当前状态 | 已仲裁闭环（待合入提交生成双亲 merge commit） |

## 1. 变更背景与并发提案差异

在 `v1.1` 审计确认物理库存在 `zwb`（职务表）但源码缺少对应 `ZW.cs` BLL 类（`DB-E12`）后，两条分支基于同一基线 `386ca51` 并发修改了 `DATA_DICTIONARY.md` 第 171 行 `DB-E12` 处置结论：

- **任务 A 提案（`90aa7bf`，洪泽明 / CMO）**：强调本机缺乏 SQL Server 运行实例，无法直接附加 `.MDF` 回归联调；建议 `v2.0` 保持 `zwb` 只读字典表定位、暂不新增 `ZW.cs` 与表结构修改，冻结变更以保障兼容性。
- **任务 C 提案（`7f99a86`，赖俊达 / 核心技术实施）**：从长期架构一致性出发，建议补建 `App_Code/BusinessLogicLayer/ZW.cs` 只读封装类，并在 `jsb.Zwlx` / `zwbh` 侧补齐外键引用校验约束与异常处理说明。

## 2. 真实合并冲突现场（原始摘录）

完整原始现场保存于本机实验根目录 `_conflict_evidence.txt`：

```text
Auto-merging docs/04-配置管理台账/DATA_DICTIONARY.md
CONFLICT (content): Merge conflict in docs/04-配置管理台账/DATA_DICTIONARY.md
Automatic merge failed; fix conflicts and then commit the result.
```

冲突行原始差异标记：

```diff
<<<<<<< HEAD
| DB-E12 | `zwb` | 架构缺口 | 文档有 `Duty`，源码无 `ZW.cs` BLL 类 | **v2.0 决策（task-a / CMO 方案）**：保持 `zwb` 只读字典表定位，暂不新增 `ZW.cs` BLL 与独立维护页，仅保留现网 `JS.cs` JOIN 兼容并冻结表结构变更 | 待 CCB 确认(CR-02) |
=======
| DB-E12 | `zwb` | 架构缺口 | 文档有 `Duty`，源码无 `ZW.cs` BLL 类 | **v2.0 决策（task-c 方案）**：建议新增 `App_Code/BusinessLogicLayer/ZW.cs` 只读封装类，并在 `jsb.Zwlx` / `zwbh` 侧补齐外键引用校验约束与异常处理说明 | 待 CCB 确认(CR-02) |
>>>>>>> task/c-teaching-task
```

## 3. CCB 仲裁与手工融合方案

经组长/CMO（洪泽明）与核心技术实施负责人（赖俊达）评审，一致采用**“短期保兼容 + 长期留路线”**的分阶段融合决策，手工清除冲突标记后定稿如下：

> **CR-02 仲裁融合结论**：v2.0 短期基线维持 `zwb` 现网只读字典表定位与 `JS.cs` JOIN 兼容（不修改表结构与既有逻辑）；同时明确二期重构路线：在具备 SQL Server 联调环境后补建 `App_Code/BusinessLogicLayer/ZW.cs` 只读封装并收紧 `jsb.Zwlx` / `zwbh` 外键校验约束。

## 4. 解决后校验结论

- 冲突标记（`<<<<<<<`、`=======`、`>>>>>>>`）已全部手工清理，确认无残留。
- 合并提交保留双亲（`b30c991` 与 `7f99a86`）完整 Git 历史链路。
- 更新 `CHANGE_LOG.md` 与 `CI_BASELINE_LIST.md`，打附注标签 `v1.2`。
