# Roadmap

## Core

{| class="wikitable"
| Status
| Group
| Item
| Description
|-
| Not Started
| Delegated Restarters
| Chronological Restarter
| A delegated restarter for periodic and scheduled tasks.
|-
| Not Started
| Delegated Restarters
| Internet Service Restarter
| A delegated restarter for socket-activated services. Investigate whether we can integrate with inetd. 
|}

## Possibly

{| class="wikitable"
| Status
| Group
| Item
| Description
|-
| Not Started
| Delegated Restarters
| Filesystem Restarter
| A delegated restarter for filesystems. We absolutely don't want to reinvent this so we should investigate how we can communicate with autofs or similar instead. 
|-
| Not Started
| Delegated Restarters
| Filesystem Restarter
| A delegated restarter for Devices. As with filesystems, we don't want to reinvent the wheel, so figure out how to talk to existing tools.
|}