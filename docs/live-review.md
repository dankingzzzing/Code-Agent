# 项目代码审查报告

## 优先复核

高 6 · 中 2 · 低 0 · 测试 failed

按严重程度列出前五条证据。同一问题可能有多条证据，规则候选需人工确认。

| 级别 | 来源 | 位置 | 问题 | 修复建议 |
| --- | --- | --- | --- | --- |
| high | 语义证据 | calculator.py:9 | add_tag 使用可变列表作为默认参数，跨调用共享状态 | 将默认值改为 None，函数内 tags = [] if tags is None else tags，再 tags.append(tag) 并 return tags；保留传入显式列表时向该列表追加的行为。 |
| high | 规则候选 | calculator.py:9 | 可变对象作为默认参数 | 将默认值改为 None，并在函数内部创建新对象。 |
| high | 语义证据 | calculator.py:17 | parse_score 使用 eval 解析用户输入，且不满足“数值 JSON”契约 | 改用 json.loads(raw)（JSONDecodeError 是 ValueError 的子类，可满足测试），并校验解析结果类型为 int/float 且排除 bool（isinstance(v, bool) 或 type(v) 不在 (int, float) 时显式 raise ValueError）；如需拒绝 NaN/Infinity 可限制 parse_constant。 |
| high | 规则候选 | calculator.py:17 | 动态执行字符串 | 使用明确的解析器、白名单操作或 ast.literal_eval 解析字面量。 |
| high | 语义证据 | calculator.py:24 | load_score 裸 except 捕获一切异常并静默吞掉，违反“非法输入应抛异常”契约 | 删除 try/except，直接 return int(raw)，让 int 对非法输入自然抛出 ValueError；若必须捕获，只写 except Value Error: raise 以保留异常。 |

## 审查覆盖

发现 **2** 个代码文件；完整读取 **2** 个；LLM 逐文件审查 **2** 个；跳过 **0** 个。

| 文件 | 行数 | 检查状态 | 静态候选 / 语义发现 |
| --- | ---: | --- | ---: |
| `calculator.py` | 25 | 完整源码 + 语义审查 | 4 / 4 |
| `test_calculator.py` | 35 | 完整源码 + 语义审查 | 0 / 0 |

## 项目分析与修复建议

# 项目审查报告

## 审查结论与证据边界

- 审查范围：`calculator.py` 与 `test_calculator.py`，共 2 个文件，覆盖完整，无跳过和截断。
- 测试结果依据提供的真实执行：共 6 项，**通过 2、失败 3、异常 1**，退出码 1。本报告未重新执行测试。
- `test_calculator.py` 未发现缺陷；测试断言与 `file_interfaces` 中的 docstring 契约一致，不应通过修改测试规避实现问题。
- 下列 4 个问题均来自 `file_reviews` 已核验项；`static_candidates` 仅是候选，不单独升级。代码位置、片段和触发机制为确认的源码事实；修复后的行为及新增用例结果需运行验证，**未运行**。

## 项目结构与模块关系

| 文件 | 职责 | 关键函数/用例 |
|---|---|---|
| `calculator.py` | 实现计算与解析契约 | `average:4`、`add_tag:9`、`parse_score:15`、`load_score:20` |
| `test_calculator.py` | 验证上述 4 个函数契约 | 6 个 `CalculatorTests` 用例，无自身缺陷 |

测试文件导入实现文件；当前失败集中在 `calculator.py`。函数签名与测试调用兼容，修复时应保持参数接口不变。

## 测试结果

| 用例 | 结果 | 证据 |
|---|---|---|
| `test_average_numbers` | 通过 | 常规平均值符合预期 |
| `test_empty_average` | 异常 | `calculator.py:6` 除零，返回 `ZeroDivisionError` |
| `test_independent_default_lists` | 失败 | 两次结果共享，实际为 `['first', 'second']` |
| `test_invalid_integer` | 失败 | `ValueError` 未抛出 |
| `test_numeric_json` | 通过 | 但未覆盖安全执行和非数值类型校验 |
| `test_reject_expression` | 失败 | `ValueError` 未抛出，表达式被求值 |

## 优先修复的问题

### 1. P0：`parse_score` 使用 `eval` 执行任意表达式
位置：`calculator.py:17`

```python
return eval(raw)
```

- 确认触发：输入 `"1 + 2"` 时返回 3 而非抛异常；`"True"`、`"'12'"` 会分别返回 bool、str；恶意表达式可被动态执行。
- 影响：违反“解析数值 JSON”契约，存在代码执行风险，`test_reject_expression` 失败。
- 修复：改用 `json.loads`，并显式限制结果类型为 `int/float` 且排除 `bool`。`JSONDecodeError` 是 `ValueError` 的子类，可满足非法输入测试。

### 2. P0/P1：`load_score` 裸 `except` 静默吞异常
位置：`calculator.py:24`

```python
except:
    pass
```

- 确认触发：`load_score("invalid")` 时 `int()` 的 `ValueError` 被捕获后返回 `None`。
- 影响：调用方无法区分成功与失败；裸 `except` 还可能吞掉 `KeyboardInterrupt`、`SystemExit` 等退出信号；`test_invalid_integer` 失败。
- 修复：删除该 `try/except`，直接返回 `int(raw)`；如保留捕获，也应明确 `except ValueError: raise`。

### 3. P1：`add_tag` 可变默认参数共享状态
位置：`calculator.py:9`

```python
def add_tag(tag, tags=[]):
```

- 确认触发：连续无显式列表调用 `add_tag("first")`、`add_tag("second")`。
- 影响：默认列表只创建一次，返回同一对象并相互污染，`test_independent_default_lists` 失败。
- 修复：默认值改为 `None`，函数内按需创建新列表；传入显式列表时仍向该列表追加。

### 4. P2：`average` 空序列除零
位置：`calculator.py:6`

```python
return sum(values) / len(values)
```

- 确认触发：`average([])`。
- 影响：抛出 `ZeroDivisionError`，未按契约返回 `0.0`，`test_empty_average` 异常。
- 修复：计算前判断 `if not values: return 0.0`。

## 具体修复示例

```python
import json

def average(values):
    if not values:
        return 0.0
    return sum(values) / len(values)

def add_tag(tag, tags=None):
    if tags is None:
        tags = []
    tags.append(tag)
    return tags

def parse_score(raw):
    value = json.loads(raw)
    if type(value) not in (int, float):
        raise ValueError("score must be a JSON number")
    return value

def load_score(raw):
    return int(raw)
```

## 跨文件影响

- `test_calculator.py` 无需修改；修复后应保持现有 6 个用例接口兼容。
- `load_score` 恢复抛异常后，调用方不能再依赖返回 `None` 表示失败，应处理 `ValueError`。
- `parse_score` 将只返回数值类型并拒绝 bool/字符串等；不再执行表达式。
- `add_tag` 默认调用生成独立列表，显式传参仍追加到原列表。

## 回归测试建议

修复后应重新运行现有 6 个用例，预期：`test_average_numbers`、`test_empty_average`、`test_independent_default_lists`、`test_numeric_json`、`test_reject_expression`、`test_invalid_integer` 全部通过；**当前未运行修复后结果**。

建议补充且当前**未运行**的用例：

| 用例建议 | 预期 |
|---|---|
| 执行 `parse_score("true")`、`parse_score("\"12\"")` | 抛 `ValueError` |
| 将恶意表达式字符串传入 `parse_score` | 抛 `ValueError`，不产生副作用 |
| 执行 `add_tag("b", ["a"])` | 返回 `["a", "b"]` |
| 执行 `load_score("12")` | 返回 `12` |

## 已核验的逐文件结果

### calculator.py

演示用缺陷实现，共 4 处违反 docstring 契约与测试断言：average 空序列除零、add_tag 可变默认参数共享、parse_score 用 eval 动态执行且不限制 JSON 数值类型、load_score 用裸 except 静默吞掉 ValueError。修复顺序建议：先修 parse_score（安全风险最高）→ load_score → average → add_tag，然后运行现有回归测试 test_average_numbers/test_empty_average/test_independent_default_lists/test_numeric_json/test_reject_expression/test_invalid_integer。现有测试已覆盖全部 4 个缺陷；可补充的回归建议：parse_score 对非数值 JSON（如 "true"、"\"12\""）抛 ValueError、对恶意表达式字符串拒绝且不产生副作用、add_tag 传入显式列表时仍向该列表追加。

#### [high] parse_score 使用 eval 解析用户输入，且不满足“数值 JSON”契约

位置：`calculator.py:17`。

```
return eval(raw)
```

docstring 声明解析用户提供的数值 JSON，测试要求 "12.5" 返回 12.5 且 "1 + 2" 抛 ValueError。eval 会执行任意 Python 表达式（如 "__import__('os').system(...)"），存在代码执行风险；同时 eval("1 + 2") 返回 3 而非抛出异常，测试 test_reject_expression 失败；eval("True") 返回 bool、eval("'12'") 返回 str，也不符合“数值 JSON”契约。

修复：改用 json.loads(raw)（JSONDecodeError 是 ValueError 的子类，可满足测试），并校验解析结果类型为 int/float 且排除 bool（isinstance(v, bool) 或 type(v) 不在 (int, float) 时显式 raise ValueError）；如需拒绝 NaN/Infinity 可限制 parse_constant。

回归测试：已有 test_numeric_json、test_reject_expression；建议新增 parse_score("true")、parse_score("\"12\"") 应抛 ValueError，以及恶意表达式字符串不应被执行。

#### [high] load_score 裸 except 捕获一切异常并静默吞掉，违反“非法输入应抛异常”契约

位置：`calculator.py:24`。

```
except:
        pass
```

docstring 要求非法输入抛异常，test_invalid_integer 期望 load_score("invalid") 抛 ValueError。当前 int("invalid") 的 ValueError 被裸 except 捕获后直接 pass，函数返回 None，测试失败且调用方无法区分成功/失败；裸 except 还会捕获 KeyboardInterrupt/SystemExit 等 BaseException 退出信号。

修复：删除 try/except，直接 return int(raw)，让 int 对非法输入自然抛出 ValueError；若必须捕获，只写 except Value Error: raise 以保留异常。

回归测试：已有 test_invalid_integer 应通过；建议补充 load_score("12").
        self.assertEqual(load_score("12"), 12)。

#### [medium] average 空序列触发除零，未按契约返回 0.0

位置：`calculator.py:6`。

```
return sum(values) / len(values)
```

docstring 明确要求空序列返回 0.0，test_empty_average 调用 average([]) 时期望 0.0；当前 len([]) 为 0，抛出 ZeroDivisionError，测试失败。

修复：在计算前判断：if not values: return 0.0，否则 return sum(values) / len(values)。

回归测试：已有 test_empty_average、test_average_numbers；确保 average([]) == 0.0 且 average([2, 4, 6]) == 4.0。

#### [high] add_tag 使用可变列表作为默认参数，跨调用共享状态

位置：`calculator.py:9`。

```
def add_tag(tag, tags=[]):
```

docstring 要求独立调用返回独立列表，test_independent_default_lists 期望两次调用分别得到 ["first"] 与 ["second"] 且不是同一对象。默认列表 tags=[] 只创建一次，导致第一次调用后默认列表变为 ["first"]，第二次调用返回同一个列表 ["first", "second"]，测试失败并造成状态污染。

修复：将默认值改为 None，函数内 tags = [] if tags is None else tags，再 tags.append(tag) 并 return tags；保留传入显式列表时向该列表追加的行为。

回归测试：已有 test_independent_default_lists；建议补充显式传参 add_tag("b", ["a"]) 返回 ["a", "b"]。

### test_calculator.py

审查了全部 6 个测试用例与入口写法：unittest 的 TestCase、assertEqual、assertIsNot、assertRaises 上下文用法以及 if __name__ == "__main__": unitttest.main() 均有效；断言内容与 calculator.py 各 docstring 契约（空序列 0.0、默认列表独立、解析数值 JSON 并拒绝表达式、非法整数抛 ValueError）一致。测试本身无缺陷，修复前应如期失败、修复后应全部通过；无需修改测试。

## 静态规则候选风险

以下是源码规则发现，需要结合项目用途确认；演示和测试中的故意缺陷也会列出。

| 位置 | 严重程度 | 候选问题 | 建议 |
| --- | --- | --- | --- |
| `calculator.py:9` | high | 可变对象作为默认参数 | 将默认值改为 None，并在函数内部创建新对象。 |
| `calculator.py:17` | high | 动态执行字符串 | 使用明确的解析器、白名单操作或 ast.literal_eval 解析字面量。 |
| `calculator.py:24` | medium | 裸 except 捕获所有异常 | 捕获明确的异常类型，并保留异常信息。 |
| `calculator.py:24` | high | 异常被静默吞掉 | 记录必要信息并重新抛出，或明确返回失败状态。 |

## 实际测试状态

状态：失败或未完成；执行数量：6；停止原因：`completed`。

```text
test_average_numbers (test_calculator.CalculatorTests.test_average_numbers) ... ok
test_empty_average (test_calculator.CalculatorTests.test_empty_average) ... ERROR
test_independent_default_lists (test_calculator.CalculatorTests.test_independent_default_lists) ... FAIL
test_invalid_integer (test_calculator.CalculatorTests.test_invalid_integer) ... FAIL
test_numeric_json (test_calculator.CalculatorTests.test_numeric_json) ... ok
test_reject_expression (test_calculator.CalculatorTests.test_reject_expression) ... FAIL

======================================================================
ERROR: test_empty_average (test_calculator.CalculatorTests.test_empty_average)
----------------------------------------------------------------------
Traceback (most recent call last):
  File ".\test_calculator.py", line 13, in test_empty_average
    self.assertEqual(average([]), 0.0)
                     ~~~~~~~^^^^
  File ".\calculator.py", line 6, in average
    return sum(values) / len(values)
           ~~~~~~~~~~~~^~~~~~~~~~~~~
ZeroDivisionError: division by zero

======================================================================
FAIL: test_independent_default_lists (test_calculator.CalculatorTests.test_independent_default_lists)
----------------------------------------------------------------------
Traceback (most recent call last):
  File ".\test_calculator.py", line 18, in test_independent_default_lists
    self.assertEqual(first, ["first"])
    ~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^
AssertionError: Lists differ: ['first', 'second'] != ['first']

First list contains 1 additional elements.
First extra element 1:
'second'

- ['first', 'second']
+ ['first']

======================================================================
FAIL: test_invalid_integer (test_calculator.CalculatorTests.test_invalid_integer)
----------------------------------------------------------------------
Traceback (most recent call last):
  File ".\test_calculator.py", line 30, in test_invalid_integer
    with self.assertRaises(ValueError):
         ~~~~~~~~~~~~~~~~~^^^^^^^^^^^^
AssertionError: ValueError not raised

======================================================================
FAIL: test_reject_expression (test_calculator.CalculatorTests.test_reject_expression)
----------------------------------------------------------------------
Traceback (most recent call last):
  File ".\test_calculator.py", line 26, in test_reject_expression
    with self.assertRaises(ValueError):
         ~~~~~~~~~~~~~~~~~^^^^^^^^^^^^
AssertionError: ValueError not raised

----------------------------------------------------------------------
Ran 6 tests in 0.004s

FAILED (failures=3, errors=1)
```


## 覆盖限制

目录报告依据实际读取的源码、经过验证的逐文件证据及测试结果；静态检查和 LLM 分析不构成完整正确性证明。
