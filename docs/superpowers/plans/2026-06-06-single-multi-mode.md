# 单人/多人抢票模式 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 允许用户在 config.py 中通过 `SINGLE_MODE` 开关选择单人/多人抢票模式。

**Architecture:** 在 `AppConfig` 新增 `single_mode: bool` 字段，`_select_passengers()` 根据该字段决定只取列表第一个人还是全部人。下单成功后程序已有 `return 0` 退出机制，无需额外改动。

**Tech Stack:** Python 3.10+, unittest

---

## 文件映射

| 文件 | 改动类型 | 职责 |
|------|----------|------|
| `config.py:17` | 修改 | 在 `PASSENGER_NAMES` 下方新增 `SINGLE_MODE` 配置 |
| `ticket_app/configuration.py:54` | 修改 | `AppConfig` 新增 `single_mode` 字段 |
| `ticket_app/configuration.py:94` | 修改 | `from_module()` 读取新字段 |
| `ticket_app/configuration.py:141` | 修改 | `validate()` 增加空乘客+单人模式校验 |
| `ticket_app/runner.py:81-90` | 修改 | `_select_passengers()` 增加模式分支 |
| `tests/test_optimizations.py` | 修改 | 新增单人模式相关测试 |

---

### Task 1: 配置层新增 SINGLE_MODE

**Files:**
- Modify: `config.py:17`
- Modify: `ticket_app/configuration.py:54,94,141`
- Test: `tests/test_optimizations.py`

- [ ] **Step 1: 在 config.py 中添加 SINGLE_MODE 配置**

在 `PASSENGER_NAMES` 下方追加：

```python

# 抢票模式。True=单人模式(只抢PASSENGER_NAMES第一人)，False=多人模式(全员一起抢)
SINGLE_MODE = False
```

- [ ] **Step 2: 在 AppConfig 中添加 single_mode 字段**

修改 `configuration.py` 中 `AppConfig` 类，在 `passenger_names` 字段后方新增：

```python
    passenger_names: List[str]
    single_mode: bool
```

- [ ] **Step 3: 在 from_module() 中读取 SINGLE_MODE**

在 `configuration.py:94` 处的 `from_module()` 中，`passenger_names` 行后新增：

```python
            single_mode=bool(value("SINGLE_MODE", False)),
```

- [ ] **Step 4: 在 validate() 中增加校验**

在 `configuration.py` 的 `validate()` 方法中，`auto_submit` 校验块（第141行附近）下方追加：

```python
        if self.single_mode and not self.passenger_names:
            raise AppError("SINGLE_MODE=True 时必须填写 PASSENGER_NAMES")
```

- [ ] **Step 5: 添加测试——验证单人模式且空乘客时报错**

在 `tests/test_optimizations.py` 的 `OptimizationTests` 类中新增测试方法：

```python
    def test_single_mode_with_empty_passengers_raises_error(self):
        from ticket_app.configuration import AppConfig, AppError

        cfg = AppConfig(
            from_station="广州东",
            to_station="潮汕",
            train_date="2026-06-19",
            passenger_names=[],
            single_mode=True,
            seat_types=["二等座"],
            preferred_trains=[],
            only_preferred_trains=False,
            start_at="",
            stop_at="",
            pre_query_seconds=1.5,
            hot_query_interval_seconds=0.25,
            hot_window_seconds=5.0,
            query_interval_seconds=0.6,
            max_retries=10,
            auto_submit=True,
            choose_seats="",
            purpose_codes="ADULT",
            request_timeout_seconds=10,
            login_qr_timeout_seconds=180,
            login_qr_poll_seconds=1.0,
            time_sync_samples=3,
            time_sync_max_rtt_seconds=1.0,
            order_wait_attempts=5,
            order_wait_interval_seconds=2.0,
            station_cache_days=7,
            session_file=Path("/tmp/session.cookies"),
            station_cache_file=Path("/tmp/stations.json"),
            qr_code_file=Path("/tmp/login_qr.png"),
            log_level="INFO",
            perf_log=False,
            config_path=Path("/tmp/config.py"),
        )
        with self.assertRaises(AppError) as cm:
            cfg.validate()
        self.assertIn("SINGLE_MODE", str(cm.exception))
```

注意在文件头部 `from pathlib import Path` 可能没导入，需要在文件顶部添加 `from pathlib import Path` 导入。

- [ ] **Step 6: 运行测试确认失败**

```bash
cd D:/project/12306/12306FairTicket
python -m pytest tests/test_optimizations.py -v
```
Expected: 新增的 `test_single_mode_with_empty_passengers_raises_error` 通过，其他测试也全部通过。

- [ ] **Step 7: Commit**

```bash
git add config.py ticket_app/configuration.py tests/test_optimizations.py
git commit -m "feat: 新增SINGLE_MODE配置项及相关校验"
```

---

### Task 2: 业务层实现单人/多人模式切换

**Files:**
- Modify: `ticket_app/runner.py:81-90`
- Test: `tests/test_optimizations.py`

- [ ] **Step 1: 修改 _select_passengers() 方法支持模式切换**

将 `runner.py` 中 `_select_passengers()` 方法替换为：

```python
    def _select_passengers(self) -> List[Dict[str, Any]]:
        passengers = self.client.get_passengers()
        by_name = {item.get("passenger_name"): item for item in passengers}
        target_names = self.cfg.passenger_names
        if self.cfg.single_mode:
            target_names = [self.cfg.passenger_names[0]]
        missing = [name for name in target_names if name not in by_name]
        if missing:
            available = "、".join(sorted(name for name in by_name if name))
            raise AppError(f"配置中的乘车人不存在: {missing}。当前账号常用乘车人: {available}")
        selected = [by_name[name] for name in target_names]
        mode_label = "单人" if self.cfg.single_mode else "多人"
        logging.info("已选择乘车人(%s模式): %s", mode_label, "、".join(target_names))
        return selected
```

- [ ] **Step 2: 添加测试——验证单人模式下只选第一个人**

在 `tests/test_optimizations.py` 中新增测试方法：

```python
    def test_select_passengers_single_mode_returns_only_first(self):
        from ticket_app.configuration import AppConfig, AppError

        cfg = SimpleNamespace(
            single_mode=True,
            passenger_names=["张三", "李四", "王五"],
            auto_submit=True,
        )
        runner = object.__new__(TicketRunner)
        runner.cfg = cfg
        runner.client = SimpleNamespace()
        runner.client.get_passengers = lambda: [
            {"passenger_name": "张三"},
            {"passenger_name": "李四"},
            {"passenger_name": "王五"},
        ]

        result = runner._select_passengers()
        self.assertEqual(len(result), 1)
        self.assertEqual(result[0]["passenger_name"], "张三")
```

- [ ] **Step 3: 添加测试——验证多人模式下返回全部乘车人（回归测试）**

在 `tests/test_optimizations.py` 中新增测试方法：

```python
    def test_select_passengers_multi_mode_returns_all(self):
        cfg = SimpleNamespace(
            single_mode=False,
            passenger_names=["张三", "李四", "王五"],
            auto_submit=True,
        )
        runner = object.__new__(TicketRunner)
        runner.cfg = cfg
        runner.client = SimpleNamespace()
        runner.client.get_passengers = lambda: [
            {"passenger_name": "张三"},
            {"passenger_name": "李四"},
            {"passenger_name": "王五"},
        ]

        result = runner._select_passengers()
        self.assertEqual(len(result), 3)
        self.assertEqual([p["passenger_name"] for p in result], ["张三", "李四", "王五"])
```

- [ ] **Step 4: 运行测试确认通过**

```bash
cd D:/project/12306/12306FairTicket
python -m pytest tests/test_optimizations.py -v
```
Expected: 所有测试通过。

- [ ] **Step 5: 手动验证——确认"抢到即退"退出逻辑**

查看 `runner.py:75-76`，确认当前代码已有退出机制：

```python
if self._book_ticket(candidate, prepared_passengers):
    return 0  # 抢票成功 → 整个程序退出
```

单人模式下 `_select_passengers()` 返回列表只有一个人，`_book_ticket()` 处理该列表，成功后 `run()` 走 `return 0` 退出——完全符合需求。

- [ ] **Step 6: Commit**

```bash
git add ticket_app/runner.py tests/test_optimizations.py
git commit -m "feat: _select_passengers() 支持单人/多人模式切换"
```

---

## 验收清单

- [ ] `SINGLE_MODE = False`（默认）→ 行为与改动前完全一致
- [ ] `SINGLE_MODE = True` → `_select_passengers()` 只返回到表第一个人
- [ ] `SINGLE_MODE = True` 且 `PASSENGER_NAMES` 为空 → `validate()` 抛 `AppError`
- [ ] 单人模式抢票成功后，程序通过 `return 0` 退出（已有机制）
- [ ] 所有现有测试通过
