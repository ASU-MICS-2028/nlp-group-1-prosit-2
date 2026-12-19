# 0064. Shut down the live platform

- Status: Accepted
- Date: 2026-12-19
- Decided by: Joseph

## Context

The server from decision 0047 runs all day and costs money (about $30 a month by that decision's estimate). The project has been presented, and we don't think anyone still uses it.

## Options considered

- **Keep it running.** The links keep working, and so does the cost.
- **Move it to the class Coolify server.** No cost to us, but the platform runs code the agent writes and controls Docker on its server, which is a risk on a server every group shares.
- **Back it up and delete it.** The links stop working. The code, the results and the setup script stay in this repo.

## Decision

Back it up and delete the server and its fixed address. The builds, the published backends with their databases, and the platform's log were saved and the copy's checksum matched. Joseph keeps the backup outside this public repo, because people may have typed real details into those backends.

## Consequences

- Every `34-78-38-126.sslip.io` link in the results and notes is dead. They stay as a record of what was run.
- To run the platform again: set up a new server with `web/setup_server.sh`, change its `HOST`, and add a Claude key.
