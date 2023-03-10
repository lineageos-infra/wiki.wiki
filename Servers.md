All of these should be available via `tailscale ssh root@` for anyone who has membership in this organization

- agrippa:
  - acc.umu.se build host

- blob:
  - blob storage, used for builds (servers upload here, signing downloads from here)

- buildkite:
  - digitalocean host that runs some small CI jobs, like nightly kickoff)

- eggplant (previously butternut):
  - digitalocean NYC3
  - download, stats, etc
  - all docker, auto updates, see config in /srv (uses docker-compose)

- figleaf:
  - hetzner DE
  - runs gerrit
  - look in /data/gerrit, updates are manual, managed via `systemctl <start/stop/restart> gerrit`

- gourd:
  - mirror, mirror-sync, mirrorbits, mirrorbits-api
  - most are systemd, mirrorbits-api is docker

- iktinos:
  - acc.umu.se build host

- kallikrates:
  - acc.umu.se build host

- lists:
  - mailing list setup

- mail:
  - SMTP server, only used for outgoing email from lists + users (gerrit uses AWS SES)

- osuosl1:
  - osuosl.org build host

- osuosl2:
  - osuosl.org build host

- osuosl3:
  - osuosl.org build host

- build1/build2/build3:
  - hetzner DE
  - android build host, we pay for this. (48 core epyc + 3T build raid0)
