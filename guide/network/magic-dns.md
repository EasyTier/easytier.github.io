# 魔法 DNS

EasyTier 支持类似 Tailscale 的魔法 DNS 功能，允许用户通过域名访问其他节点，无需记住虚拟 IP 地址。只要在启动时加入 `--accept-dns` 参数即可启用魔法 DNS 功能。

魔法 DNS 默认使用 `100.100.100.101` 作为 DNS 服务器地址，可以 `ping` 该地址测试魔法 DNS 是否成功启用。

假设魔法 DNS 启用成功，节点 A 的主机名为 `node-a`，则其他节点可以通过 `node-a.et.net` 访问节点 A。

```sh
ping node-a.et.net
```

主机名支持中文。

## 指定魔法DNS的顶级域名区域

使用`--tld-dns-zone <区域名称>`参数可以指定魔法DNS的顶级域名区域，默认区域名称为`et.net.`。

## 在 Linux 上手动配置魔法 DNS

::: tip 注意
魔法 DNS 目前仅支持在 Windows 和 MacOS 上自动配置系统 DNS，Linux 上 Easytier 版本低于 2.7.2 的设备需要手动配置 DNS 服务器为 `100.100.100.101` 才可正常使用。
:::

以下教程将添加 systemd-networkd 配置文件以配置魔法 DNS。

### 1. 找到 EasyTier 虚拟网卡名称

若手动设置了 TUN 名称，可直接使用。

若没有手动设置 TUN 名称，可用命令查询当前设备的所有网卡：

```sh
ip -br addr
```

在输出中找到对应 Easytier 创建的虚拟网卡的名称，例如 `tun0`。

下文以 `tun0` 为例，请根据实际情况替换。

### 2. 给 EasyTier 网卡指定魔法 DNS

```sh
IFACE="tun0" TLD="et.net" sh -c 'printf "[Match]\nName=%s\n\n[Network]\nDNS=100.100.100.101\nDomains=~%s\n" "$IFACE" "$TLD"' | sudo tee /etc/systemd/network/easytier-magic-dns.network
```

此命令将在 `/etc/systemd/network/` 目录下创建 `easytier-magic-dns.network` 配置文件以持久化设置 DNS 配置。

该配置只有以 `et.net` 结尾的域名查询才会发给 `100.100.100.101`，其他域名仍然走系统原来的 DNS。

如果启动 EasyTier 时使用 `--tld-dns-zone` 修改了顶级域，请把 `et.net` 替换为自定义域。

### 3.应用配置

```bash
sudo systemctl restart systemd-networkd systemd-resolved
```

### 3. 验证配置

```sh
resolvectl status tun0
```

应能看到类似的输出结果代表设置成功：

```text
DNS Servers: 100.100.100.101
DNS Domain: ~et.net
```
