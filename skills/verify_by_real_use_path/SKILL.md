# Verify by the Real Use Path

## Test through the real client path

- Test the exact operation the user asked about through the exact route the user will use.

- Treat a webpage that opens, a server that answers, a port that listens or a label that says clean as a partial signal only and never as proof that the service works.

- For a proxy, VPN or VLESS node, connect with a real client and fetch a page through it, then read the response you get through that connection.

- For a tunnel or service endpoint, call it through the public route the user will use, such as the Cloudflare domain, and read the status and body you get on that route.

- For a login, upload, sync or publish check, exercise that operation itself, because a homepage that loads does not prove the operation succeeds.

- When the real test cannot run because a device is offline or only the user can act, say the check is untested and name the blocker instead of calling the service usable.

## Confirm recovery is sustained on the same path

- Treat one green probe after an outage or a flapping stretch as recovering and not yet recovered, however clean that single result looks.

- Probe again after a gap of several minutes and run one real operation through the same route before you call the service recovered, and record the time and result of each probe.

- Match the session that failed when you retest, because a manual check in a logged in browser does not prove a scheduled or automated session works, and a cloud session does not prove a device session works.

- Keep any stop, cooldown or pause in place until the same kind of session that hit the block passes the real operation, and say plainly which session type is still unproven.

- Report the interim state in those words while you wait, such as one green probe so far and still watching, instead of announcing recovery and retracting it later.

- Retract a recovery claim at once when a later probe fails, and restart the spaced probes from that failure rather than counting the earlier green result.

## Read the real exit and identity

- Record the exit IP, the network or ASN, the proxy flag and the latency you observed in the real test.

- Do not trust a name, a port number or a supplier label for the exit, because the same port can map to several different exits and a label can expire while the port stays open.

- Compare the observed exit with the claimed exit and report a mismatch plainly, even when the connection itself succeeded.

- Re-test after any change to the config, the credentials, the port assignment, the tunnel or the service, because an earlier pass does not carry over to a changed setup.

- Keep one test per exit and per route, because sharing one node across several tunnels can make health checks flap and hide which route actually works.

## Report what you tested and what is still untested

- State the client, the route, the target URL or endpoint and the exact result for each test you ran.

- State separately what you did not test, such as the user side of a node that connects on the server but fails on the user computer.

- Do not report a service as fixed, clean or usable when the only evidence is that a page opened or a server answered.

- When a server side test passes and the user side still fails, keep the item open and name the next check on the user side instead of closing it as resolved.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Test a second independent exit or route when the first result is surprising, because one probe can be a stale or shared node.

- Ask the user for a live result from their own device when only their device can show the failure, and record that result as the deciding test.

- Narrow the claim to what the test actually covered, such as the connection works but the exit is already flagged as a proxy, instead of widening it to usable in general.
