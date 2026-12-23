# 环境自适应（Hyzy-LTspiceModel）

> 首次使用 / 换机器先核对本节，再跑任何命令。占位符原样出现 = 未配置，不得当路径执行。

## 一、占位符清单

| 占位符 | 含义 |
|---|---|
| `<LIB_ROOT>` | AI 建模中心库根（唯一来源：lib/ sym/ templates/ scripts/） |
| `<LTSPICE>` | LTspice 可执行文件 |
| `<STD_SYM>` | LTspice 标准符号目录（范式来源，只读） |
| `<STD_SUB>` | LTspice 标准子电路目录（明文行为级模型参考，只读） |
| `<STD_CMP>` | LTspice 标准 cmp 目录（`standard.dio` 所在，只读） |

## 二、探测顺序

1. 用户本轮明确给出的路径；
2. 下表本机默认值（用前 `os.path.exists` 检查）；
3. 仍无 → 停，问一个会改变边界的问题（例：「中心库根目录是哪个？」）。

## 三、本机默认值（公开版留空；换机器整节删掉即可）

| 占位符 | 本机默认值 |
|---|---|
| `<LIB_ROOT>` | `<未配置>` |
| `<LTSPICE>` | `<未配置>` |
| `<STD_SYM>` | `<未配置>` |
| `<STD_SUB>` | `<未配置>` |
| `<STD_CMP>` | `<未配置>` |

> 公开版不写本机路径：LTspice 安装目录因系统与版本而异，按 §二 探测；`<LIB_ROOT>` 需自建，见 §四。

## 四、中心库自建说明

`SKILL.md` 引用的 `lib/INDEX.md`、`templates/README.md`、`templates/<类>/PARAM_MAP.md`、`templates/<类>/VERIFY*.cir`、`scripts/check_symbol.py`、`scripts/deploy_symbol.py` 都在 `<LIB_ROOT>` 下，**不属于本 skill 包**。首次使用需自建：

```text
<LIB_ROOT>/
├─ lib/        # 模型 <PART>.lib + INDEX.md 登记
├─ sym/        # 符号 <PART>.asy
├─ templates/  # 类模板（opamp / comparator / box / diode）+ README.md + PARAM_MAP.md + VERIFY*.cir
└─ scripts/    # check_symbol.py / deploy_symbol.py
```

## 五、硬门

- 路径不存在即停并说明缺什么，不猜默认值。
- 中心库符号的 `SYMATTR SpiceModel` 用中心库绝对 ASCII 路径（正斜杠）是**约定**，不算写死本机路径；其他产物里不写死本机绝对路径。
- 探测失败如实报缺口，不把推断写成事实。
