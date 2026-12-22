# 实验手册

每个实验一个 `.pkt` 文件 + 一份说明。做完一个，在这里打勾。

| 编号 | 主题 | 文件 | 状态 |
| --- | --- | --- | --- |
| 01 | 两台 PC 互通（同一广播域） | `lab-01-两台PC互通.pkt` | ✅ 已跑通（文件丢失，需重建保存） |
| 02 | 同交换机划 VLAN，验证二层隔离 | `lab-02-VLAN隔离.pkt` | ⬜ 进行中 |
| 03 | 三层交换机做 VLAN 间路由 | — | ⬜ |
| 04 | 路由器出口 + NAT | — | ⬜ |
| 05 | ACL 验证访问控制矩阵 | — | ⬜ |

> 习惯：**每做几步按一次 Ctrl+S**。PT 卡死或关闭，没保存的拓扑就没了。

---

## 实验 01：两台 PC 互通

**目标**：两台 PC 通过一台交换机互通（同一网段、同一广播域）。

1. 拖 2 台 `PC-PT` + 1 台 `2960-24TT`
2. 闪电图标 → `Copper Straight-Through`：PC0 `FastEthernet0` ↔ 交换机 `Fa0/1`；PC1 `FastEthernet0` ↔ 交换机 `Fa0/2`
3. PC0：`192.168.1.10 / 255.255.255.0`；PC1：`192.168.1.11 / 255.255.255.0`
4. PC0 里 `ping 192.168.1.11` → 应该 4/4 通
5. 存成 `labs/lab-01-两台PC互通.pkt`

**为什么通**：两台 PC 在同一个 VLAN（默认 VLAN 1）、同一个网段，交换机在它们之间做二层转发。

---

## 实验 02：VLAN 隔离

**目标**：同一台交换机，PC0 划进 VLAN 10、PC1 划进 VLAN 20，互 ping 不通。

### 前置

先确认实验 01 的拓扑已经建好并保存。IP 保持 `192.168.1.10` / `192.168.1.11` 不变（这一步只改 VLAN，不改地址）。

### 方案 A：命令行（缩写版）

双击交换机 → `CLI`：

```text
en
conf t
vlan 10
name DEV
vlan 20
name SALES
exit
int fa0/1
sw mo acc
sw acc vl 10
exit
int fa0/2
sw mo acc
sw acc vl 20
exit
end
wr
```

### 方案 B：图形界面

双击交换机 → `Config`：

1. 左侧 `VLAN Database` → 输入 `10` → `Add`；输入 `20` → `Add`
2. 左侧 `FastEthernet0/1` → `Access Mode` 选 `Access` → `VLAN` 选 `10`
3. 左侧 `FastEthernet0/2` → `Access Mode` 选 `Access` → `VLAN` 选 `20`

### 验证

交换机 `CLI`：

```text
sh vl br
```

应该看到 `Fa0/1` 在 VLAN 10、`Fa0/2` 在 VLAN 20。

回 PC0：

```text
ping 192.168.1.11
```

**应该 4 个包全丢（Request timed out）** —— 这就是 VLAN 隔离。

### 原理

VLAN 把一个物理交换机切成多个广播域。PC0 的 ARP 请求只在 VLAN 10 里泛洪，VLAN 20 的 PC1 根本收不到，所以连 MAC 地址都学不到，ping 自然不通。

### 记录（做完填）

| 检查项 | 结果 |
| --- | --- |
| ping 之前 | 4/4 通 |
| 划 VLAN 之后 | |
| `sh vl br` 里 Fa0/1 在 | |
| `sh vl br` 里 Fa0/2 在 | |

存成 `labs/lab-02-VLAN隔离.pkt`。

---

## 实验 03 预告：让它们重新通

实验 02 的“不通”是二层隔离的结果。要通，得在三层上做路由 —— 加一台 **3560 三层交换机**，配 SVI 当网关，IP 网段也换到规划里的 `192.168.10.0/24` 和 `192.168.20.0/24`。
