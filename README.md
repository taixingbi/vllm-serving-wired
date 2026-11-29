# vLLM self-hosted serving over a wired network

Deployment guides for running OpenAI-compatible LLM API servers with vLLM on two Linux GPU servers on the local network. Each folder is named after the server it targets.

| Folder | Server | Model | Wi-Fi LAN IP | Wired IP |
|---|---|---|---|---|
| [gpu-node-1/](gpu-node-1/) | `gpu-node-1` | `Qwen/Qwen2.5-7B-Instruct` | `192.168.86.173` | `10.10.10.1` |
| [gpu-node-2/](gpu-node-2/) | `gpu-node-2` | `mistralai/Mistral-7B-Instruct-v0.3` | `192.168.86.176` | `10.10.10.2` |

Both servers have an NVIDIA RTX 3090 (24 GiB VRAM), run Linux, and use the `tb` account with a Conda environment named `vllm`. Each serves on port `8000` with a 4,096-token maximum context length.

## What's in each folder

| Path | Contents |
|---|---|
| `README.md` | Step-by-step deployment: connect, activate vLLM, start the server, verify, send requests, monitor metrics, stop or restart, and troubleshoot. |
| `self-hosted-sample-output.md` | Sample requests and responses, plus `/metrics` output from a running server. |
| `per_tenant_cache/` | A guide and a retry test script (`test_per_tenant_cache_retry.py`) for measuring per-tenant prefix KV-cache hits. |
| `scripts/gpuwatch.sh` | A live GPU table, similar to `nvidia-smi dmon`, read from `nvidia_gpu_exporter` with only `curl` and `awk`. It defaults to that folder's server. |

**Note:** `gpu-node-2/self-hosted-sample-output.md` and `gpu-node-2/per_tenant_cache/` are copies of the gpu-node-1 (Qwen) versions. They have not yet been re-recorded for Mistral on gpu-node-2.

## Network

There are two networks:

- **Wi-Fi LAN `192.168.86.0/24`:** used for internet access and DNS. All default routes go through the router at `192.168.86.1`.
- **Wired network `10.10.10.0/24`:** a dedicated 1 Gbps network on a Gigabit Ethernet switch, which isn't connected to the router. Use it for API traffic, benchmarks, and server-to-server traffic.

| Host | Interface | Wired IP |
|---|---|---|
| Mac (client) | `en0` | `10.10.10.10/24` |
| gpu-node-1 | `enp3s0` | `10.10.10.1/24` |
| gpu-node-2 | `enp12s0` | `10.10.10.2/24` |

The wired addresses are static and have no gateway or DNS, so internet traffic keeps using Wi-Fi. The guides use the Wi-Fi IPs; once the wired network is configured, you can use the wired IPs in their place, for example:

```bash
curl http://10.10.10.2:8000/v1/models
gpu-node-2/scripts/gpuwatch.sh 10.10.10.2
```

### Configure the wired addresses

On the Mac:

```bash
networksetup -setmanual Ethernet 10.10.10.10 255.255.255.0
```

On each server, run this over the Wi-Fi SSH address. It needs sudo. Use `10.10.10.1/24` on gpu-node-1 and `10.10.10.2/24` on gpu-node-2:

```bash
sudo nmcli con mod "Wired connection 1" ipv4.method manual ipv4.addresses 10.10.10.2/24 \
  ipv4.gateway "" ipv4.dns "" ipv4.ignore-auto-dns yes ipv4.never-default yes
sudo nmcli con up "Wired connection 1"
ip route show default   # should still go through the Wi-Fi interface (wlp...)
```

Check the result from the Mac:

```bash
ping -c 3 10.10.10.1 && ping -c 3 10.10.10.2
ssh tb@10.10.10.1 hostname   # gpu-node-1
ssh tb@10.10.10.2 hostname   # gpu-node-2
```

### Roll back

Wi-Fi SSH doesn't depend on the switch, so you can always reach a server to undo the change:

```bash
# Server
sudo nmcli con mod "Wired connection 1" ipv4.method auto ipv4.addresses "" \
  ipv4.never-default no ipv4.ignore-auto-dns no
sudo nmcli con up "Wired connection 1"

# Mac
networksetup -setdhcp Ethernet
```

## Security

The vLLM servers (port `8000`) and GPU exporters (port `9835`) have no authentication. Keep them on these trusted local networks and never expose them to the internet.
# vllm-serving-wired
