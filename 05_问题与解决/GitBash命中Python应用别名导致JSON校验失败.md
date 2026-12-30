# 问题：Git Bash命中Python应用别名导致JSON校验失败

## 现象

- 注册表校验脚本可以找到 `python3`，但读取JSON后字段为空，多个有效产品被报为配置错误。
- Windows上的Git Bash中，`command -v python3` 指向 `Microsoft/WindowsApps` 下的应用执行别名。

## 影响范围

- 依赖Python读取JSON的本地Bash构建或校验脚本；可能阻断验证流程。
- 本次没有发现配置内容损坏；不能根据空输出直接修改业务JSON。

## 原因

- 命令存在不等于解释器可用。当前环境的 `python3` 命中了Windows应用执行别名，未按脚本预期输出解析结果。
- 本次 `python` 指向另行安装的解释器。其它机器的别名行为与PATH顺序未验证，需实际检查。

## 解决步骤

1. 分别检查 `command -v python3` 和 `command -v python` 的目标。
2. 用 `python -c 'print("interpreter-ok")'` 验证真实解释器的标准输出与退出状态。
3. 确认 `python` 可用后，仅在本次Bash进程内映射命令，再运行原脚本：

```bash
python3() { python "$@"; }
export -f python3
bash path/to/validation.sh
```

## 验证

- 修复前：原注册校验脚本取得空JSON字段并失败，命令定位指向WindowsApps别名。
- 修复后：保持配置及共享校验脚本不变，使用进程内映射，两次原注册校验均通过全部9个产品。
- 本次未修改系统PATH或全局应用别名设置。

## 预防

- 排查批量JSON字段为空时，先验证解释器确实执行、标准输出非空，再判断配置是否损坏。
- 自动化环境除了检测命令存在，还应执行最小解释器探针并检查预期输出。

## 来源与验证

- 来源：独立WinForms产品同步到统一仓库时的注册表校验。
- 适用版本或环境：Windows、Git Bash；当前安装目录显示Python 3.12，具体补丁版本未验证。
- 验证情况：当前环境已验证；其它Windows环境未验证。
- 最后更新：2026-12-30。
