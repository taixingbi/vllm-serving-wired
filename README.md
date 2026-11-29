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

## SSH key access and restricted passwordless sudo (2026-11-29)

Both GPU nodes accept key-based SSH from the Mac over the dedicated wired network, without an interactive SSH password:

```bash
ssh -o BatchMode=yes tb@10.10.10.1 hostname  # gpu-node-1
ssh -o BatchMode=yes tb@10.10.10.2 hostname  # gpu-node-2
```

SSH **password authentication remains enabled** on the servers (`PasswordAuthentication yes` as last audited). Key-based login working without a prompt does not mean password-based login has been disabled. Do not disable password authentication until key access and fallback recovery have been verified.

The `tb` account also has an **installed, least-privilege passwordless sudo policy** on both nodes, as reported and tested on 2026-11-29. This is *not* unrestricted root access:

| Host | Allowed noninteractive privileged commands | Installation test |
|---|---|---|
| gpu-node-1 (`10.10.10.1`) | `qs-inspect units\|firewall-counts\|docker-ps\|sshd-auth\|disk` | 27 passed, 0 failed |
| gpu-node-2 (`10.10.10.2`) | Same `qs-inspect` commands; plus `qs-hygiene status\|plan\|apply\|revert` | 35 passed, 0 failed |

The helpers are installed under `/usr/local/sbin/`, owned by root, and allowed through hash-pinned, exact-argument entries in `/etc/sudoers.d/quotashift-maint`. Arbitrary shells, `systemctl`, file deletion and `NOPASSWD: ALL` are **not** granted. Other privileged operations still require interactive sudo authentication.

Examples, executed from the Mac:

```bash
# Read-only inspections (either node)
ssh tb@10.10.10.1 'sudo -n /usr/local/sbin/qs-inspect units'
ssh tb@10.10.10.2 'sudo -n /usr/local/sbin/qs-inspect docker-ps'

# X2 experimental host hygiene (gpu-node-2 ONLY; changes maintenance-unit state)
ssh tb@10.10.10.2 'sudo -n /usr/local/sbin/qs-hygiene status'
ssh tb@10.10.10.2 'sudo -n /usr/local/sbin/qs-hygiene plan'
ssh tb@10.10.10.2 'sudo -n /usr/local/sbin/qs-hygiene apply'
ssh tb@10.10.10.2 'sudo -n /usr/local/sbin/qs-hygiene revert'
```

`qs-hygiene apply` temporarily stops a fixed list of 12 Ubuntu maintenance services/timers for controlled measurements; `revert` restores those it stopped. A reboot also restores normal unit startup. It does **not** stop vLLM, Docker, networking, SSH, NVIDIA services or GDM. Only use `apply` when the host is reserved for an experiment, and always verify/revert afterward. The policy has no hygiene permission on gpu-node-1.

**K3s status:** the former K3s agents were permanently uninstalled from both GPU nodes; Docker, system containerd, NVIDIA drivers, model caches and user-managed vLLM remain independent. Do not use K3s commands in these deployment instructions.

**Source of truth / rollback:** the reviewed sudo helpers, policies, installation, tests and rollback instructions live in [QuotaShift: infra/sudo/](https://github.com/taixingbi/quotashift-bench/tree/main/infra/sudo) and [INFRA_SUDO_POLICY.md](https://github.com/taixingbi/quotashift-bench/blob/main/docs/INFRA_SUDO_POLICY.md). To remove the policy, use that repository's audited rollback procedure with interactive sudo; do not assume the commands above give general root access.

**QuotaShift X2 note:** both G0 model experiments run sequentially on **gpu-node-2**, with the frozen X2-A4 wired-transport overlay. This is separate from the default per-node serving examples in this repository. The frozen X2 qualification/stage confirmation still requires a real interactive `yes`; SSH key access and passwordless limited sudo do not bypass it.

## Security

The vLLM servers (port `8000`) and GPU exporters (port `9835`) have no authentication. Keep them on these trusted local networks and never expose them to the internet.
# vllm-serving-wired
