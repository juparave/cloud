# Docker containers blocked by CSF from a service on the host

A container cannot connect to a service running on the Docker host itself, such as
MySQL, and the connection **times out**. The same service works from the host and
even from other containers.

A common cause is a CSF (ConfigServer Security & Firewall) rule that allows only Docker's default network, while the container is on a Docker
Compose network with a different subnet.

> The addresses below are examples: `203.0.113.10` is the host's public IP,
> `172.18.0.0/16` the Compose network, and `myapp` the project.

## Quick fix

```bash
# 1. Find the subnet of the container's network
docker network inspect -f '{{range .IPAM.Config}}{{.Subnet}}{{end}}' myapp_default
# 172.18.0.0/16

# 2. Permanent rule (back up first)
cp -p /etc/csf/csf.allow /root/csf.allow.$(date +%Y%m%d-%H%M%S)
echo 'tcp|in|d=3306|s=172.18.0.0/16' >> /etc/csf/csf.allow

# 3. Same rule in the running firewall: no CSF or Docker restart needed
iptables -A ALLOWIN -s 172.18.0.0/16 ! -i lo -p tcp -m tcp --dport 3306 -j ACCEPT
```

## Symptoms

The application fails at startup, and Docker restarts it over and over:

```text
failed to initialize database, got error dial tcp 203.0.113.10:3306: connect: connection timed out
panic: Could not connect to the database
```

```bash
docker inspect -f '{{.State.Status}} restarts={{.RestartCount}}' myapp-backend-1
# running restarts=7083
```

`docker ps` can be misleading here: it shows the container as `Up` between crashes.
Look at the restart count.

The type of error is a useful hint:

| Error | Usual meaning |
| --- | --- |
| `connection timed out` | A firewall is silently dropping the packets |
| `connection refused` | Nothing is listening on that address and port |
| `Access denied for user` | The network is fine; check the MySQL user and its allowed host |

## Why it happens

### Every Compose project gets its own network

| Started with | Network | Typical subnet |
| --- | --- | --- |
| `docker run` | `bridge` (interface `docker0`) | `172.17.0.0/16` |
| `docker compose up` | `<project>_default` (interface `br-<id>`) | `172.18.0.0/16`, `172.19.0.0/16`, ... |

A rule written for the default network does not cover the others:

```text
# /etc/csf/csf.allow
tcp|in|d=3306|s=172.17.0.0/24     <- containers started with "docker run" work
                                  <- nothing for 172.18.x, so Compose is blocked
```

### Traffic to the host goes through INPUT

Docker adds its own rules to the `FORWARD` chain, so containers can reach the
internet and published ports work. A packet addressed to **the host itself**, even to
its public IP, goes through `INPUT` instead, which CSF controls:

```text
container -> internet         FORWARD   Docker's rules allow it
container -> host IP:3306     INPUT     CSF decides: allowed by a rule, or dropped
```

This is why the container has internet access but cannot reach MySQL a few
microseconds away. Using `host.docker.internal` does not avoid it, because that
traffic also ends at the host.

## Diagnose

Run these as root on the host.

**1. Look for dropped packets.** With `DROP_LOGGING = "1"` in `csf.conf`, the kernel
log shows them:

```bash
journalctl -k --since "1 hour ago" | grep "DPT=3306" | grep "SRC=172\."
```

```text
Firewall: *TCP_IN Blocked* IN=br-0123456789ab SRC=172.18.0.2 DST=203.0.113.10 PROTO=TCP DPT=3306
```

`SRC` is the container and `IN=br-...` is its Compose network.

**2. See what is allowed now:**

```bash
grep 3306 /etc/csf/csf.allow
iptables -S ALLOWIN | grep 3306
```

**3. Test a new connection from the container's network.** `nsenter` uses the host's
tools, so it works even if the image has no shell:

```bash
P=$(docker inspect -f '{{.State.Pid}}' myapp-backend-1)
nsenter -t "$P" -n timeout 6 bash -c 'exec 3<>/dev/tcp/203.0.113.10/3306' \
  && echo OK || echo BLOCKED
```

Run it before and after the fix, to confirm that the rule is what solved it.

## The rule explained

```text
tcp|in|d=3306|s=172.18.0.0/16
 |   |    |        |
 |   |    |        source: the Compose network
 |   |    destination port
 |   incoming
 protocol
```

A plain `172.18.0.0/16` line would also work, but it would open **every** port on the
host to those containers. Limit it to the port they need.

The line in `csf.allow` is read when CSF starts. The `iptables` command applies the
same rule immediately. `ALLOWIN` is the chain where CSF puts the `csf.allow` entries.

`csf -r` would also load the line, but reloading CSF can remove the rules Docker
created and break published ports until Docker is restarted.

## Keep the subnet from changing

Docker picks the subnet when it creates the network. After `docker compose down` and
`up` it may be different, and the rule stops matching. Set it in the Compose file:

```yaml
services:
  backend:
    image: myapp-backend

networks:
  default:
    ipam:
      config:
        - subnet: 172.30.0.0/24
```

Check that no other network uses that subnet. The network has to be recreated
(`docker compose down && docker compose up -d`), and the CSF rule must use the same
subnet.

## The workaround that hides the problem

This is often suggested, and it seems to work:

```bash
csf -x                      # firewall off
iptables -t filter -F       # clear the rules
iptables -t filter -X
service docker restart      # Docker recreates its own rules
csf -e                      # firewall on
```

The container connects while the firewall is off. When CSF returns, it accepts
connections that are **already open** (`RELATED,ESTABLISHED`), so the application
keeps working. New connections are still blocked, and the failure comes back when the
pool needs another one or the container restarts.

It also has a cost:

- It restarts every container on the server.
- It leaves the server without a firewall while it runs. If MySQL listens on
  `0.0.0.0`, its port is open to the internet during that time.

It is the right tool for a different problem: when Docker's own chains are missing.
See [iptables in Docker tips](docker.md#iptables).

## Checklist for a new Compose project

- [ ] Does it connect to something on the host (MySQL, Postfix, Redis)?
- [ ] Is its subnet fixed in the Compose file?
- [ ] Is there a rule in `csf.allow` for that subnet and port?
- [ ] Does the MySQL user accept connections from that subnet?
- [ ] Does a **new** connection work with the firewall on?
