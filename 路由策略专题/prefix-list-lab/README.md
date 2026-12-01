# 前缀列表与 route-map 实验

对应笔记 [前缀列表.md](../前缀列表.md)。在 R2 上只改路由策略，观察 **OSPF 路由始终有三条，而本地 BGP 表里的路由从一条变两条，再变零条**。

## 拓扑和起始配置

```text
R1 eth1 192.0.2.1/30 ─── OSPF Area 0 ─── 192.0.2.2/30 eth1 R2
   三条静态路由 → OSPF                     OSPF → route-map → 本地 BGP 表
```

| R1 发出的路由 | 用途 |
| --- | --- |
| `10.201.0.0/17` | 地址和掩码与前缀列表规则完全相同 |
| `10.201.2.0/24` | 落在上述 `/17` 范围内，掩码更长 |
| `10.202.2.0/24` | 位于上述 `/17` 范围之外，用作对照 |

本机使用 Docker 和 Containerlab 0.83.0，拓扑固定使用 FRR 10.7.1。Docker 运行容器，Containerlab 创建两个节点和连接它们的虚拟网线，FRR 负责路由协议。[Containerlab 的 FRR 节点文档](https://containerlab.dev/manual/kinds/frr/)

- [prefix-policy.clab.yml](prefix-policy.clab.yml) 定义节点、镜像、启动配置和两端的 `eth1`。`daemons` 为 R1 启用 `ospfd`，为 R2 启用 `ospfd` 和 `bgpd`。FRR 自带的 Zebra 和 Staticd 负责路由管理和静态路由。
- [r1.conf](r1.conf) 和 [r2.conf](r2.conf) 是启动配置。两台设备用 `hostname` 设置 CLI 提示符名称，用 `interface eth1` 进入接口配置，`ip address` 设置各自的接口地址，`ip ospf area 0.0.0.0` 把接口加入骨干区域，`ip ospf network point-to-point` 把两节点链路设为点到点。进入 `router ospf` 后，`ospf router-id` 设置各自的 OSPF 标识，`exit` 退出当前配置层，`!` 用来分隔配置段。
- R1 额外用三条 `ip route … Null0` 创建静态路由。指向这些测试目的的流量会被丢弃，用路由表验证实验结果。R1 的 `redistribute static metric-type 2` 把它们通告为 OSPF E2 外部路由。

## 1. 启动实验并确认 OSPF

在 **Ubuntu 终端**执行。本机的镜像已经下载。如果两台节点已经运行，跳过 `deploy`，从 `inspect` 或最后的 `docker exec` 继续。在另一台机器复现时，先按照安装文档准备 Docker 和 Containerlab 0.80 或以上版本，以支持 `kind: frr`。[Containerlab 安装文档](https://containerlab.dev/install/) · [FRR 节点支持说明](https://containerlab.dev/rn/0.80/)

```bash
cd '/home/lushiheng/学习/GitRepo/Networking/路由策略专题/prefix-list-lab'
sudo docker version
containerlab version
sudo containerlab deploy -t prefix-policy.clab.yml
sudo containerlab inspect -t prefix-policy.clab.yml
sudo docker exec -it clab-prefix-policy-r2 vtysh
```

| 命令 | 作用 |
| --- | --- |
| `cd …` | 进入实验目录，接下来的相对路径从这里解析。 |
| `sudo docker version` | 检查 Docker 客户端和服务端能否通信。 |
| `containerlab version` | 查看 Containerlab 版本。 |
| `sudo containerlab deploy -t prefix-policy.clab.yml` | 读取指定拓扑，启动容器、接线并载入初始配置。需要时会下载镜像。 |
| `sudo containerlab inspect -t prefix-policy.clab.yml` | 查看这个拓扑的容器名称和状态。 |
| `sudo docker exec -it clab-prefix-policy-r2 vtysh` | 进入 R2 的 FRR CLI。`-i` 保留标准输入，`-t` 分配交互终端。 |

看到 `r2#` 后，在 **FRR CLI** 执行。以下命令块均可复制，提示符无需输入。

```text
show ip ospf neighbor
show ip route ospf
```

- `show ip ospf neighbor` 查看邻居，等 R1 的 Router ID `1.1.1.1` 达到 `Full`。
- `show ip route ospf` 查看 R2 的 OSPF 路由，确认三条测试前缀都在，下一跳都是 `192.0.2.1`。如果刚启动时还看不全，等邻居收敛后再查。

## 2. 配置精确匹配，只引入一条

在 R2 的 `r2#` 执行。

```text
configure terminal
ip prefix-list rid_vip seq 23 permit 10.201.0.0/17
route-map OSPF-to-BGP permit 10
 match ip address prefix-list rid_vip
exit
router bgp 65001
 bgp router-id 2.2.2.2
 address-family ipv4 unicast
  redistribute ospf route-map OSPF-to-BGP
end
show ip prefix-list rid_vip
show route-map OSPF-to-BGP
show bgp ipv4 unicast
```

| 命令 | 作用 |
| --- | --- |
| `configure terminal` | 进入全局配置模式。 |
| `ip prefix-list rid_vip seq 23 permit 10.201.0.0/17` | 给前缀列表加序号 23，前缀地址和掩码都相同才通过这一条。 |
| `route-map OSPF-to-BGP permit 10` | 建立 route-map 第 10 条，并指定匹配时允许重分发。 |
| `match ip address prefix-list rid_vip` | 用前缀列表决定哪些候选路由命中第 10 条。 |
| `exit` | 返回全局配置模式。 |
| `router bgp 65001` | 创建本地 BGP 进程并设置本地 AS。 |
| `bgp router-id 2.2.2.2` | 设置本地 BGP Router ID。 |
| `address-family ipv4 unicast` | 进入 IPv4 单播地址族配置。 |
| `redistribute ospf route-map OSPF-to-BGP` | 从 OSPF 向这个 BGP 地址族重分发，候选路由须通过指定的 route-map。 |
| `end` | 回到 `r2#`。 |
| `show ip prefix-list rid_vip` | 查看前缀列表实际装载的规则。 |
| `show route-map OSPF-to-BGP` | 检查 route-map 的动作和匹配条件。 |
| `show bgp ipv4 unicast` | 查看本地 BGP 表。两台设备之间只建立 OSPF 邻居，足以观察本地重分发结果。 |

预期只有 **`10.201.0.0/17`** 在 BGP 表里。两条 `/24` 没通过前缀列表，route-map 第 10 条也就没匹配上，走到策略末尾被隐式拒绝。

若刚配置完显示 0 条，稍等几秒再查，确认第 1 步的三条 OSPF 路由已经出现。

## 3. 加上 `le 32`，观察第二条路由

保持 route-map 第 10 条的 `permit` 不动。先猜哪个 `/24` 会进入 BGP，再执行。

```text
configure terminal
ip prefix-list rid_vip seq 23 permit 10.201.0.0/17 le 32
end
show ip prefix-list rid_vip
show bgp ipv4 unicast
show ip route ospf
```

- `ip prefix-list … seq 23 … le 32` 在 FRR 中覆盖同序号旧条目。新规则要求路由在这个 `/17` 的地址范围内，且掩码长度在 `/17` 至 `/32` 之间。
- `show ip prefix-list rid_vip` 确认第 23 条已经带上 `le 32`。
- `show bgp ipv4 unicast` 对比 BGP 表。应看到 **`10.201.0.0/17` 和 `10.201.2.0/24`**。策略变更可能需要几秒生效，稍等后重查。
- `show ip route ospf` 确认 OSPF 表仍有三条。地址范围外的 `10.202.2.0/24` 始终由 OSPF 学到，仍未进入 BGP。

## 4. 保持前缀匹配，把 route-map 改成拒绝

```text
configure terminal
no route-map OSPF-to-BGP permit 10
route-map OSPF-to-BGP deny 10
 match ip address prefix-list rid_vip
end
show route-map OSPF-to-BGP
show bgp ipv4 unicast
show ip route ospf
```

- `no route-map OSPF-to-BGP permit 10` 删除原条款及其条件。
- `route-map OSPF-to-BGP deny 10` 以拒绝动作重建第 10 条。
- `match ip address prefix-list rid_vip` 恢复原匹配条件。前缀列表仍然选中那两条路由，所以这次两条都命中第 10 条，并执行 `deny`。
- `show route-map OSPF-to-BGP` 确认第 10 条是 `deny` 且仍引用 `rid_vip`。
- `show bgp ipv4 unicast` 确认三条测试路由全部不在 BGP 表中。若刚改完还看到旧路由，等几秒再查。`show ip route ospf` 仍应显示三条。

| R2 当前策略 | OSPF 路由数（实测） | 本地 BGP 路由数（实测） |
| --- | ---: | ---: |
| 精确匹配 `/17`，route-map `permit` | 3 | 1 |
| 匹配 `/17 le 32`，route-map `permit` | 3 | 2 |
| 匹配 `/17 le 32`，route-map `deny` | 3 | 0 |

## 5. 退出和重做

在 `r2#` 输入 `exit` 退出 FRR CLI。回到 **Ubuntu 终端**，在本实验目录下运行：

```bash
sudo containerlab destroy -t prefix-policy.clab.yml --cleanup
```

`destroy` 停止并删除本拓扑的节点和链路，`--cleanup` 同时清理生成的实验运行目录。实验源文件保留。想从头做一遍，就再执行第 1 步的 `deploy`。本实验里的 CLI 改动只用于当次练习。

参考阅读 [FRR 前缀列表](https://docs.frrouting.org/en/latest/filter.html#ip-prefix-list) · [FRR Route Maps](https://docs.frrouting.org/en/latest/routemap.html) · [FRR BGP 路由重分发](https://docs.frrouting.org/en/latest/bgp.html#redistribution)
