---
description: "Copy the Puffo DEX IPNS name and open the app through the default IPFS gateway, your own gateway, or a local Kubo node."
---

# Access Puffo DEX via IPFS and IPNS

[Open Puffo DEX](https://k51qzi5uqu5djrpvtb6oz8gkx160af6jqyh3fmvkmdhbxuqtm50xpbxg5aehxc.ipns.inbrowser.link/index.html) in your browser. No IPFS installation is required. If the default link is unavailable or you prefer your own gateway, copy the **Puffo DEX IPNS name** below.

```text
k51qzi5uqu5djrpvtb6oz8gkx160af6jqyh3fmvkmdhbxuqtm50xpbxg5aehxc
```

## Use your own gateway

If your gateway supports IPNS subdomains, copy the URL below and replace `gateway.example.com` with your gateway’s hostname. Keep the name and the `.ipns.` segment intact.

```text
https://k51qzi5uqu5djrpvtb6oz8gkx160af6jqyh3fmvkmdhbxuqtm50xpbxg5aehxc.ipns.gateway.example.com/index.html
```

For example, replacing `gateway.example.com` with `inbrowser.link` gives you the default link. Before connecting your wallet, check the full IPNS name and gateway hostname. Use a gateway you run or trust.

### Local gateway

If your local Kubo node is running and its gateway supports IPNS subdomains on `localhost:8080`, open the following URL in your browser. Replace `8080` if your gateway uses a different port.

```text
http://k51qzi5uqu5djrpvtb6oz8gkx160af6jqyh3fmvkmdhbxuqtm50xpbxg5aehxc.ipns.localhost:8080/index.html
```

### Path gateways

Some gateways accept `https://gateway.example.com/ipns/<name>/index.html`. Without a redirect to a dedicated subdomain, sites share a browser origin and the app may show a blank page if files under `/assets/` fail to load. Use the subdomain format above for the DEX.

## How IPFS and IPNS work together

[IPFS](https://docs.ipfs.tech/concepts/what-is-ipfs/) is a peer-to-peer network that locates files by their content. Puffo DEX distributes its pages, scripts, and styles through IPFS. Each release directory has a content identifier (CID) that changes when its files change.

[IPNS](https://docs.ipfs.tech/concepts/ipns/) lets one name point to successive releases. The publisher updates the name to point to the new CID, so your bookmark stays the same. An [IPFS gateway](https://docs.ipfs.tech/how-to/address-ipfs-on-web/) resolves the name and delivers the files to your browser. Gateways may refresh their caches at different times.

## Use the IPNS name directly

If your browser or client supports `ipns://`, you can open this address directly.

```text
ipns://k51qzi5uqu5djrpvtb6oz8gkx160af6jqyh3fmvkmdhbxuqtm50xpbxg5aehxc/index.html
```

To check which release your local node resolves, run this [Kubo command](https://docs.ipfs.tech/reference/kubo/cli/#ipfs-name-resolve). The returned `/ipfs/<CID>` path identifies that release.

```sh
ipfs name resolve k51qzi5uqu5djrpvtb6oz8gkx160af6jqyh3fmvkmdhbxuqtm50xpbxg5aehxc
```
