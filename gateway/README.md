# cidekick-gateway

Alpine Linux with Linux's firewall (nftables) and a small name server (dnsmasq), and nothing else. CIDEKick runs
it in a small VM between its job VMs and the internet: jobs reach the internet through it, and never the Mac, its
local network or each other. CIDEKick starts it with its own script; the image has no entry point of its own.

Before it was published here, CIDEKick installed nftables and dnsmasq from Alpine's mirrors each time the
gateway started on a Mac without them, so a slow or unreachable mirror stopped every job. With them in the image,
the gateway needs nothing from the internet to start.

- Base: `alpine:3.25`, pinned by digest, brought up to date with Alpine's fixes when the image is built.
- Added: `nftables`, `dnsmasq-dnssec-nftset`, and what they need. That's Alpine's build of dnsmasq that can put the
  addresses it answers with in nftables sets (`--nftset`), so firewall rules can go by a site's name. The plain
  `dnsmasq` package comes without it. Nothing uses it unless dnsmasq is started with that option.
- Platform: `linux/arm64`, for VMs on Apple silicon.
