# 实验手册

每个实验一个 `.pkt` 文件 + 一份说明。做完一个，在这里打勾。

| 编号 | 主题 | 文件 | 状态 |
| --- | --- | --- | --- |
| 01 | 两台 PC 互通（同一广播域） | `lab-01-两台PC互通.pkt` | ✅ 已跑通（文件丢失，需重建保存） |
| 02 | 同交换机划 VLAN，验证二层隔离 | `lab-02-VLAN隔离.pkt` | ✅ 已跑通 |
| 03 | 三层交换机做 VLAN 间路由 | `lab-03-三层交换VLAN间路由.pkt` | ✅ 已跑通 |
| 04 | 路由器出口 + NAT | `lab-04-出口NAT.pkt` | ✅ 已跑通 |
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
| 划 VLAN 之后 | Request timed out（4 包全丢） |
| `sh vl br` 里 Fa0/1 在 | VLAN 10 `DEV` |
| `sh vl br` 里 Fa0/2 在 | VLAN 20 `SALES` |

存成 `labs/lab-02-VLAN隔离.pkt`。

---

## 实验 03：三层交换机做 VLAN 间路由

**目标**：给 VLAN 10 和 VLAN 20 各配一个网关（SVI），让 PC0 和 PC1 跨 VLAN 重新 ping 通。

### 拓扑改动

在实验 02 基础上加一台 **3560-24PS** 当核心：

```text
PC0 (VLAN 10) ── 2960 Fa0/1         3560 Gi0/1 ── SVI VLAN 10: 192.168.10.1
PC1 (VLAN 20) ── 2960 Fa0/2   2960 Gi0/1 ──(trunk)──┘  SVI VLAN 20: 192.168.20.1
```

两端都连 **2960 的 Gi0/1 ↔ 3560 的 Gi0/1**，线缆用直通线。

两台 PC 换到规划里的网段（**别忘了网关**）：

| 主机 | IP | 掩码 | 网关 |
| --- | --- | --- | --- |
| PC0（VLAN 10） | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC1（VLAN 20） | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |

### 2960（接入交换机）

```text
en
conf t
int gi0/1
switchport mode trunk
switchport trunk allowed vlan 10,20
end
wr
```

### 3560（核心三层交换机）

```text
en
conf t
ip routing
vlan 10
vlan 20
exit
int gi0/1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 10,20
exit
int vlan 10
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
int vlan 20
ip address 192.168.20.1 255.255.255.0
no shutdown
exit
end
wr
```

> 3560 配 trunk 前必须多敲一句 `switchport trunk encapsulation dot1q`（它默认可能是 auto/L3），这是 3560 和 2960 的一个区别，报错时先检查这句。

### 验证

3560 上：

```text
show ip interface brief
```

应该看到 `Vlan10`、`Vlan20` 都是 `up/up`，地址分别是 `.1`。

PC0 上：

```text
ping 192.168.20.11
```

**这次应该重新 4/4 通** —— 网关起作用了。

### 为什么能通

VLAN 10 和 VLAN 20 在二层是隔离的，但 3560 同时拥有这两个 VLAN 的虚拟接口（SVI），它**同时站在两个广播域里**。
PC0 要访问 192.168.20.11 时发现目标不在自己的网段，就把包交给网关（SVI VLAN 10）→ 3560 查路由表 → 从 SVI VLAN 20 发出去 → 到 PC1；回程同理。
**这就是“三层交换机做 VLAN 间路由”的本质。**

### 记录（做完填）

| 检查项 | 结果 |
| --- | --- |
| 改 IP 前 ping（VLAN 隔离） | 100% loss |
| 配好 SVI 后 ping | 3/4 通（第 1 包 ARP 超时，正常）；再 ping 4/4 |
| `show ip interface brief` 里 Vlan10/Vlan20 | 192.168.10.1 / 192.168.20.1，均 up/up |
| `sh ip route` | `C 192.168.10.0/24 Vlan10`、`C 192.168.20.0/24 Vlan20` |
| `sh int trunk` | Gi0/1 trunking，allowed 与 active 均为 10,20 |

存成 `labs/lab-03-三层交换VLAN间路由.pkt`。

---

## 实验 04：出口路由器 + NAT

**目标**：加一台 2911 当出口，配 NAT，让内网 PC 能访问"外网"（用一台路由器模拟 ISP）。

### 拓扑新增

- 3560 `Fa0/1`（改成路由口）↔ 2911 `Gi0/1`：`10.255.255.2/30` ↔ `10.255.255.1/30`
- 2911 `Gi0/0` ↔ ISP 路由器 `Gi0/0`：`200.1.1.2/30` ↔ `200.1.1.1/30`
- ISP 上加一个 loopback `8.8.8.8/32`，模拟"公网上的服务器"

### 3560 上

```text
conf t
int fa0/1
no switchport
ip address 10.255.255.2 255.255.255.252
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 10.255.255.1
end
wr
```

### 2911（出口）上

```text
en
conf t
int gi0/1
ip address 10.255.255.1 255.255.255.252
no shutdown
exit
int gi0/0
ip address 200.1.1.2 255.255.255.252
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 200.1.1.1
ip route 192.168.0.0 255.255.0.0 10.255.255.2
access-list 1 permit 192.168.0.0 0.0.255.255
int gi0/1
ip nat inside
exit
int gi0/0
ip nat outside
exit
ip nat inside source list 1 interface gi0/0 overload
end
wr
```

### ISP 上（模拟互联网）

```text
en
conf t
int gi0/0
ip address 200.1.1.1 255.255.255.252
no shutdown
exit
int loopback 0
ip address 8.8.8.8 255.255.255.255
exit
end
wr
```

### 验证

- PC0 上 `ping 8.8.8.8` → 应该通
- 2911 上 `show ip nat translations` → 看到 `192.168.10.10` 被翻译成 `200.1.1.2`
- 2911 上 `show ip route` → 有默认路由和 `192.168.0.0/16` 的回程路由

### 为什么 2911 上必须有那条回来的路由

`ip route 192.168.0.0 255.255.0.0 10.255.255.2` —— 没有它，包能从 3560 送到 2911，但**回包找不到 3560**，结果就是「去得了、回不来」。这是 NAT/出口配置里最容易漏的一行。

### 记录（做完填）

| 检查项 | 结果 |
| --- | --- |
| r1 ping 200.1.1.1（ISP 接口） | 通 |
| PC0 ping 8.8.8.8 | 2/4 通（前 2 包超时是 ARP/路由收敛，正常）；再 ping 4/4 |
| `show ip nat translations` | `icmp 200.1.1.2:18 192.168.10.10:18 8.8.8.8:18` 等（PAT 端口复用） |
| r1 `show ip route` | `S* 0.0.0.0/0 via 200.1.1.1`、`S 192.168.0.0/16 via 10.255.255.2` |
| r1 `show ip route` 直连 | `C 10.255.255.0/30 Gi0/1`、`C 200.1.1.0/30 Gi0/0` |

---

## 实验 05：ACL 访问控制

**目标**：用 ACL 实现「研发（VLAN 10）和市场（VLAN 20）互相不能访问，但都能上外网」。

### 在 3560 上配置

```text
en
conf t
ip access-list extended BLOCK-DEPT
 deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
 permit ip any any
exit
int vlan 10
ip access-group BLOCK-DEPT in
exit
int vlan 20
ip access-group BLOCK-DEPT in
exit
end
wr
```

### 为什么这么写

- **两条 deny 各管一个方向**：A→B 和 B→A 是两条不同的包，方向不同，各需要一个匹配
- **`permit ip any any` 必须写**：ACL 末尾有隐含的 `deny any`，不写这句，连上外网也会被挡掉
- **应用在 SVI 的 `in` 方向**：`in` = 从该 VLAN 进入交换机的包，也就是“源在这个 VLAN”

### 验证（这就是验收矩阵）

| 从 ↓ 到 → | VLAN 10 | VLAN 20 | 网关 .1 | 8.8.8.8 |
| --- | --- | --- | --- | --- |
| PC0（VLAN 10） | — | ❌ 不通 | ✅ 通 | ✅ 通 |
| PC1（VLAN 20） | ❌ 不通 | — | ✅ 通 | ✅ 通 |

### 记录（做完填）

| 检查项 | 结果 |
| --- | --- |
| PC0 → PC1 | |
| PC1 → PC0 | |
| PC0 → 192.168.10.1 | |
| PC0 → 8.8.8.8 | |
| PC1 → 8.8.8.8 | |

存成 `labs/lab-05-ACL访问控制.pkt`。

### 如果 ping 不通了但网关也 ping 不通

说明 `permit ip any any` 没写，或者 ACL 应用方向写成了 `out`。用 `show access-lists` 看每行的匹配计数（matches）来定位。

---

---

## 常见卡点

- **`vl` 还是 `v1`**：命令里全是字母 `vlan` 的缩写 `vl`（字母 L），没有数字 1。看不清就打全称 `show vlan brief`；想偷懒就打完按 **Tab**，是字母它才会补全、是数字 1 会报错，立刻能分辨。
- **`% Invalid input`**：`^` 指着哪里，就是那一段没被识别。**那一行没执行**，前面执行过的都还在。
- **一报错就 `end` 退出**：不用，报错后还在原模式，改对接着敲就行。
- **配置立刻生效**：不需要重启设备，改完的下一秒 ping 结果就变了。
