# WAF

- [BunkerWeb](https://www.bunkerweb.io)

## Files

- [pod.yaml](pod.yaml) - BunkerWeb All-In-One Pod for podman kube play
- [pvc.yaml](pvc.yaml) - Persistent volume claim for /data

## Deploy with podman kube play

1. Apply the persistent volume claim first:

```bash
cd /Users/atle/dev/nix/containers/waf
podman kube play --replace pvc.yaml
```

2. Start the BunkerWeb pod:

```bash
cd /Users/atle/dev/nix/containers/waf
podman kube play --replace --network pasta pod.yaml
```

`--network pasta` is required. Without it, rootless `kube play` puts the pod on the
`podman-default-kube-network` bridge, and its port forwarder (rootlessport) replaces every
client's address with the pod's own IP (10.89.1.x). BunkerWeb then sees all visitors as one
IP: bad-behavior bans, rate limits and country rules hit everyone at once, and the
X-Forwarded-For it sends upstream carries 10.89.1.x instead of the real client. pasta keeps
the client's source address. It also passes IPv6 clients through as IPv6, which is why
[pod.yaml](pod.yaml) sets `USE_IPV6=yes`: without it BunkerWeb only listens on IPv4 and every
IPv6 connection is reset.

Keep `USE_REAL_IP=no` in BunkerWeb: nothing sits in front of it, so trusting
X-Forwarded-For would let clients spoof their IP.

3. Check logs:

```bash
podman pod ps
podman logs -f bunkerweb-aio-bunkerweb-aio
```

4. Access setup wizard:

- https://your-host/setup

## Port setup for rootless Podman

Rootless cannot bind privileged ports by default. BunkerWeb needs host ports 80 and 443 if it should terminate TLS directly.

Option A (recommended): allow unprivileged low ports on host

```bash
sudo sysctl net.ipv4.ip_unprivileged_port_start=80
echo 'net.ipv4.ip_unprivileged_port_start=80' | sudo tee /etc/sysctl.d/99-rootless-lowports.conf
sudo sysctl --system
```

Option B: use high host ports (no sysctl change)

- Change [pod.yaml](pod.yaml) hostPort values:
	- 80 -> 8080
	- 443 -> 8443 (TCP)
	- 443 -> 8443 (UDP)
- Then access via https://your-host:8443

## Teardown

```bash
cd /Users/atle/dev/nix/containers/waf
podman kube down pod.yaml
podman kube down pvc.yaml
```

Note: running down pvc.yaml removes the named volume created by the claim. Skip that command if you want to keep data.