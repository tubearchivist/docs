---
description: How to setup this project with a VPN container.
---

# VPN

As [established](faq.md#how-do-i-tunnel-all-traffic-from-this-container), using a VPN *can* be advantageous in some cases, but also disadvantageous in other cases. There are various ways to do this on Docker level:

## Default Gateway Override

!!! credit
    Core concepts of this section are largely inspired by the excellent article by [linuxserver.io](https://www.linuxserver.io) titled [Routing Docker Host And Container Traffic Through WireGuard](https://www.linuxserver.io/blog/routing-docker-host-and-container-traffic-through-wireguard#routing-docker-host-and-container-traffic-through-wireguard).

**Pros**:
<ul class="pros">
  <li>Retain most of Docker native networking convenience</li>
  <li>Use any VPN container you prefer</li>
</ul>

**Cons**:
<ul class="cons">
  <li>Needs higher permission on the Container you want to route, to allow network configuration changes: <b>NET_ADMIN</b>.</li>
  <li>More complex to setup initially</li>
  <li>Requires <i>some</i> more understanding of networking</li>
</ul>

### Core Concepts

- Setup any VPN container, WireGuard in this example
- Configure the VPN container to connect to your VPN of choice as a client
- Only the VPN container needs to be set up as a VPN client
- Configure the VPN container to handle NAT, allowing for traffic forwarding
- Point the default gateway of the container you want to connect to the VPN to the VPN container IP

### Install WireGuard Container

There are various options, [linuxserver/wireguard](https://github.com/linuxserver/docker-wireguard) is a popular option. Refer to their docs with detailed instructions.

On your Docker host, set up the VPN network on a preconfigured static IP range, adjust to your liking, adjust the subnet and name if needed, example: 

```yaml
networks:
  vpn:
    driver: bridge
    ipam:
      config:
        - subnet: 172.30.0.0/24
```

Give the WireGuard container service a static IP on that network, e.g. under the WireGuard service: 

```yaml
services:
  wireguard:
    [...]  # all your other container configs...
    networks:
      vpn:
        ipv4_address: 172.30.0.10
```

On your WireGuard config file, configure WireGuard for NAT routing, under the `[Interface]` block set:

```toml
PostUp = iptables -t nat -A POSTROUTING -o wg+ -j MASQUERADE
PreDown = iptables -t nat -D POSTROUTING -o wg+ -j MASQUERADE
```

Verify the WireGuard container is connected to the expected VPN server.

### Configure TA

Create a dedicated network for intercontainer traffic between TA, ES and Redis, e.g. at the bottom create or extend your networks section:

```yaml
networks:
  tubearchivist:
    driver: bridge
```

On the **TubeArchivist** container, set the required elevated capabilities to control its own network settings, to allow for setting its own gateway:

```yaml
services:
  tubearchivist:
    [...]
    cap_add:
      - NET_ADMIN
```

Make sure TA is part of the WireGuard VPN and the tubearchivist networks:

```yaml
services:
  tubearchivist:
    [...]
    networks:
      - vpn
      - tubearchivist
```

Also add ES and redis to the created `tubearchivist` network here. Only **TubeArchivist** needs to be on the VPN network, ES and Redis do not.

Then route all traffic through WireGuard container, there are several approaches, the most reliable is to prepend the command infront of the actual start command, like so:

```yaml
services:
  tubearchivist:
    [...]
    command:
      - /bin/sh
      - -c
      - |
        set -e
        ip route replace default via 172.30.0.10
        exec ./run.sh
```

The IP address here points to the static `ipv4_address` address you gave the WireGuard container above. `./run.sh` is the CMD in our Dockerfile. When in doubt, you can inspect the CMD used either in source code, or directly with Docker: 

```bash
docker image inspect <IMAGEID> \
  --format 'Entrypoint={{json .Config.Entrypoint}} Cmd={{json .Config.Cmd}}'
```

Verify inside the TA container that you are connected to the expected VPN server.

### Next Steps

- Optionally, you can harden the setup by setting a healthcheck test on the WireGuard container and make the TA container dependent on a healthy WireGuard container.
- Some VPN providers also allow implementing a kill switch. If they have implemented that, they like have a mention in their docs.
- Verify your DNS settings if you want to ensure DNS is resolved through the VPN container.
- Verify sour IPv6 settings, you probably will need to disable IPv6.

## Gluetun

!!! info
    This configuration is what works for one user, and while the instructions have been written to be generic, this may not be the optimal setup.

**Pros**:
<ul class="pros">
  <li>VPN container is very easy to setup</li>
  <li>Built-in compatibility for various providers, protocols, etc.</li>
  <li>Well established in the self-hosted community</li>
</ul>

**Cons**:
<ul class="cons">
  <li>Handover of large parts of host networking stack to Gluetun</li>
  <li>Loss of configuration options provided by Docker and Docker Compose</li>
  <li>Potential security concerns if sharing Gluetun with other services</li>
</ul>

### Core Concepts
- Configure Gluetun as desired following the wiki linked below
- Add TA port to Gluetun's compose.yaml or Docker command if needed
- Set network mode of all TA containers to the Gluetun container

### Create Gluetun container
First, you'll need to decide whether you want Gluetun to be part of your TA docker-compose project or run it on its own. There is no functional difference in either option; it's mainly dependent on how you organize your setup. If you plan to have other containers also use Gluetun, it would make sense to keep it in a separate compose project or run it as a standalone container, but adding it to the TA compose file doesn't mean you can't attach new containers later. It just means you have to remember it's in your TA project.

If you want to make Gluetun separate from your TA stack, the only change you need to make is adding your TA port to the published ports on the container:
```yaml
services:
  gluetun:
    image: 'qmcgaw/gluetun:latest'
    container_name: gluetun
    ports:
      - 8000:8000 # change based on your TA port
    [...] # other config items
```
You may also want to explicitly define the Gluetun container's name with `container_name`, as above, to make a later step easier.

If you want to make Gluetun part of your TA compose project, add it to TA's compose.yaml as another service:
```yaml
services:
  tubearchivist:
    image: 'bbilly1/tubearchivist:latest'
    [...]
  gluetun:
    image: 'qmcgaw/gluetun:latest'
    ports:
      - 8000:8000 # change based on your TA port
    [...]
```

Either way, you'll need to configure the TA containers (all of them) to use the Gluetun container's network via the `network_mode` setting:
```yaml
services:
  tubearchivist:
    image: 'bbilly1/tubearchivist:latest'
    network_mode: 'container:gluetun' # use whatever the Gluetun container's name is
    [...]
  archivist-redis:
    image: 'redis'
    network_mode: 'container:gluetun'
    [...]
  archivist-es:
    image: 'bbilly1/tubearchivist-es'
    network_mode: 'container:gluetun'
    [...]
```

You **must** remove any other network configuration settings from the TA service definition in your compose project or you'll get an error when it starts. This is why you published your TA port in the Gluetun container: TA's network _is_ Gluetun's network; it doesn't have its own and therefore can't control it.

Now you can verify TA is routing through your VPN via something like `curl ifconfig.me`.

### Using a reverse proxy
If you want to use a reverse proxy with TA behind a VPN without also requiring the proxy to use Gluetun, simply attach the reverse proxy to Gluetun's network. For example:

**Gluetun compose.yaml**
```yaml
services:
  gluetun:
    image: 'qmcgaw/gluetun:latest'
    networks:
      - gluetun
    [...]

networks:
  gluetun:
```

**Reverse proxy compose.yaml**
```yaml
services:
  npmplus:
    image: 'docker.io/zoeyvid/npmplus:latest'
  networks:
    - gluetun
  [...]

networks:
  gluetun:
    external: true
    name: gluetun # this must match whatever name you gave the Gluetun network
```

You no longer need to publish the TA ports in your Gluetun config, as containers sharing a network can always talk to each other on ports they expose in their Dockerfiles.

### An anecdote on security
Keep in mind that any other containers you use with Gluetun will be sharing a network with TA with no isolation, meaning if a vulnerability is found in one application, it could be used to exploit TA or vice versa. It may be possible to restructure this setup and use `gw_priority` to route traffic through Gluetun without needing `network_mode`, but this method is what's in Gluetun's guide. Just be sure to limit your Gluetun usage to what's absolutely necessary or use multiple instances (but be mindful of your VPN provider's limits).

**Links**:

- Repository: [passteque/gluetun](https://github.com/passteque/gluetun)
- Wiki: [qdm12/gluetun-wiki](https://github.com/qdm12/gluetun-wiki)
