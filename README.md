# 有依赖的批请求网关与分段结果交付

项目使用合成清册和本地端点观察。两份记录彼此独立，各自从相同初始清册开始。记录中的请求可以未获准。来源也可能在之后才报告真实效果。

## 资料

`examples/inventory.json` 保存已知端点和契约。`examples/shift.jsonl` 与 `examples/contrast.jsonl` 每行一个 JSON 对象。`at` 是观察进入值班端的相对秒数，同一秒内维持原顺序。`kind` 标明记录来源。业务生效时间以事件自己的版本、范围和观测为准。

batch 的 nodes 按编号独立声明 method/backend，各 deadline 为绝对演练秒。from_result 指向前项合法的 scope，不接受 quality=fallback 推导写范围。observed 从后端报告实收或生效，socket_closed 是客户端观测。不同批次的相同证据版本可以共享尚在执行的只读查证。

## 浏览与检查

在仓库根目录使用 Python 3.11 标准库。

```sh
python3 read_sources.py examples/shift.jsonl
python3 read_sources.py examples/contrast.jsonl
python3 -m unittest discover -s tests -v
```

读取工具按原顺序显示观察。结尾的来源完整性检查只涉及清册和记录。`--kind` 可筛选类型。
