# 单人/多人抢票模式设计文档

## 概述

为 12306 命令行抢票助手增加单人/多人两种抢票模式，通过配置文件控制。

## 背景

当前程序只支持一种行为：为 `PASSENGER_NAMES` 中配置的所有乘车人同时提交订单。用户需要一种方式在"只给自己抢"和"给全家抢"之间切换，而无需反复增删配置文件中的乘车人名单。

## 需求

1. 在 `config.py` 中新增配置项，控制单人/多人模式
2. **单人模式**：只抢 `PASSENGER_NAMES` 列表中的第一个人，抢到后立即退出
3. **多人模式**：保持现有行为，为列表中所有乘车人一起提交订单（同时占座）

## 设计

### 1. 配置文件 (`config.py`)

在 `PASSENGER_NAMES` 下方新增一行：

```python
SINGLE_MODE = False
```

- `True` = 单人模式
- `False` = 多人模式（默认，保持向后兼容）

### 2. 配置模型 (`configuration.py`)

- `AppConfig` 类新增字段 `single_mode: bool`
- `from_module()` 中通过 `value("SINGLE_MODE", False)` 读取，默认 `False`
- `validate()` 中增加校验：
  - 若 `single_mode=True` 且 `passenger_names` 为空，抛出 `AppError`

### 3. 业务逻辑 (`runner.py`)

修改 `_select_passengers()` 方法：

```python
def _select_passengers(self) -> List[Dict[str, Any]]:
    passengers = self.client.get_passengers()
    by_name = {item.get("passenger_name"): item for item in passengers}
    # 根据模式决定目标乘车人
    target_names = self.cfg.passenger_names
    if self.cfg.single_mode:
        target_names = [self.cfg.passenger_names[0]]
    # 校验
    missing = [name for name in target_names if name not in by_name]
    if missing:
        available = "、".join(sorted(name for name in by_name if name))
        raise AppError(f"配置中的乘车人不存在: {missing}。当前账号常用乘车人: {available}")
    selected = [by_name[name] for name in target_names]
    mode_label = "单人" if self.cfg.single_mode else "多人"
    logging.info("已选择乘车人(%s模式): %s", mode_label, "、".join(target_names))
    return selected
```

后续 `_prepare_passengers_by_seat_code()` 和 `_book_ticket()` 无需改动，因为它们只处理传入的乘客列表。

### 4. 不受影响的部分

- `main.py` — 无改动
- `client.py` — 无改动
- `helpers.py` — 无改动
- `stations.py` — 无改动
- `clock.py` — 无改动

## 影响范围

| 文件 | 改动量 | 说明 |
|------|--------|------|
| `config.py` | +1 行 | 新增 `SINGLE_MODE` 配置项 |
| `configuration.py` | +4 行 | 字段定义、读取、校验 |
| `runner.py` | ~4 行修改 | `_select_passengers()` 增加模式分支和日志 |

总计约 10 行净改动，零外部依赖，完全向后兼容（默认行为不变）。

### 特别说明：抢到即退的退出逻辑

**审查结论：已有现成机制，无需额外补充。**

当前程序在 `runner.py:75-76` 中：

```python
if self._book_ticket(candidate, prepared_passengers):
    return 0  # 抢票成功 → 整个程序退出
```

`_book_ticket()` 返回 `True` 后，`run()` 直接 `return 0` 终止程序。单人模式下只给第一个人抢票，抢到后同样走这个路径退出，完全满足"抢到即退"的需求。

> ⚠️ **设计反馈提醒（来自审阅者）：**  
> 此设计本身不会造成功能性破坏，但容易让人遗漏验证"抢到即退"的退出逻辑。实施时必须先确认当前程序成功下单后的行为，再决定是否补充退出判断代码。

## 验收标准

1. `SINGLE_MODE = False`（默认）→ 行为与改动前完全一致
2. `SINGLE_MODE = True` → 只抢列表中的第一个人，日志明确标注"单人模式"
3. `SINGLE_MODE = True` 且 `PASSENGER_NAMES` 为空 → 程序报错提示
