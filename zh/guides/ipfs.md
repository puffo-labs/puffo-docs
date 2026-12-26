---
description: "复制 Puffo DEX 的 IPNS 名称，通过默认 IPFS 网关、自有网关或本地 Kubo 节点打开交易页面。"
---

# 通过 IPFS 和 IPNS 访问 Puffo DEX

用浏览器[打开 Puffo DEX](https://k51qzi5uqu5djrpvtb6oz8gkx160af6jqyh3fmvkmdhbxuqtm50xpbxg5aehxc.ipns.inbrowser.link/index.html)，无需安装 IPFS。若默认入口无法访问，或你已经有自己的网关，可复制下方的 **Puffo DEX IPNS 名称**。

```text
k51qzi5uqu5djrpvtb6oz8gkx160af6jqyh3fmvkmdhbxuqtm50xpbxg5aehxc
```

## 使用自己的网关

如果网关支持 IPNS 子域名，复制下面的网址，将 `gateway.example.com` 换成你的网关域名。保留名称和中间的 `.ipns.`。

```text
https://k51qzi5uqu5djrpvtb6oz8gkx160af6jqyh3fmvkmdhbxuqtm50xpbxg5aehxc.ipns.gateway.example.com/index.html
```

例如，将 `gateway.example.com` 换成 `inbrowser.link` 就是默认入口。连接钱包前，请核对完整的 IPNS 名称和网关域名，只使用自己运行或信任的网关。

### 本地网关

如果本机的 Kubo 节点已启动，且网关在 `localhost:8080` 支持 IPNS 子域名，可在浏览器打开下方地址。使用其他端口时，请替换 `8080`。

```text
http://k51qzi5uqu5djrpvtb6oz8gkx160af6jqyh3fmvkmdhbxuqtm50xpbxg5aehxc.ipns.localhost:8080/index.html
```

### 路径式网关

有些网关接受 `https://gateway.example.com/ipns/<名称>/index.html`。如果网关没有自动跳转到独立子域名，浏览器会将多个站点视为同源，前端也可能因无法加载 `/assets/` 下的文件而白屏。请用上面的子域名方式访问 DEX。

## IPFS 和 IPNS 如何配合

[IPFS](https://docs.ipfs.tech/concepts/what-is-ipfs/) 是一个按内容寻址的点对点网络。Puffo DEX 的网页、脚本和样式文件通过 IPFS 分发。每个版本的文件目录都有一个内容标识符（CID），文件内容变化后，目录的 CID 也会变化。

[IPNS](https://docs.ipfs.tech/concepts/ipns/) 让同一个名称可以指向不同版本。发布新版时，发布者更新名称指向的 CID，你可以继续使用原来的书签。[IPFS 网关](https://docs.ipfs.tech/how-to/address-ipfs-on-web/) 负责解析名称并把网页文件提供给浏览器。不同网关的缓存更新时间可能不同。

## 直接使用 IPNS 名称

如果浏览器或客户端支持 `ipns://`，可直接打开下方地址。

```text
ipns://k51qzi5uqu5djrpvtb6oz8gkx160af6jqyh3fmvkmdhbxuqtm50xpbxg5aehxc/index.html
```

要查看本地节点解析到的版本，可运行以下 [Kubo 命令](https://docs.ipfs.tech/reference/kubo/cli/#ipfs-name-resolve)。返回的 `/ipfs/<CID>` 路径对应一个具体版本。

```sh
ipfs name resolve k51qzi5uqu5djrpvtb6oz8gkx160af6jqyh3fmvkmdhbxuqtm50xpbxg5aehxc
```
