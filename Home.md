# Lantern — Home

A working telemetry/control system that serves as a knowledge
domain: a documented client<->server protocol (LTP/1), a simulated
kiln as the controlled plant, a safety monitor that judges from a
database, per-instance licensing with license-key-selected
operating modes (secured / unsecured), and five human control sites
(server :9780, client :9781, monitor :9782, kiln :9783,
licensing :9784 — all light/dark themed).

* [[Protocol Specification]] — the client<->server protocol
* [[Client Guide]] — library, CLI, client control site
* [[Monitor Guide]] — the safety monitor and its control site
* [[Kiln Guide]] — the plant, its controls, readouts, kiln site
* [[Knowledge Base]] — how the documentation feeds the RAG
  knowledge base, and what it deliberately leaves out
* [[Known Issues]] — field reports (KI-1)

## Operating modes

**What the modes do — in plain terms.** Your license key sets your operating mode: **secured** or **unsecured**. In secured mode, every message you exchange with the server after sign-in carries an integrity tag, and each side checks the other side's tags. A message that was altered in transit, replayed, or sent by someone who does not hold the session's key material fails the check, is rejected, and is recorded. That gives you two things: **integrity** (messages arrive as they were sent) and **authentication** (messages really come from the party that signed in). It does **not** give you confidentiality: secured mode does not encrypt your traffic, and anyone who can observe the connection can still read it — run the connection over TLS or a private network if the content itself must be private. In unsecured mode, messages are exchanged exactly as before, with no per-message integrity tag and no check: the handshake still identifies your node, but after that, nothing in the protocol itself detects a message being altered in transit. Unsecured mode is plain operation, and it is labelled as unsecured everywhere the system shows your session, so you are never in it unknowingly. Neither mode changes what your key's features let you do; the mode and the feature set are separate properties of the key.

Run it: `docker compose -f protocol/docker-compose.yml up` from
the main repository, with the licensing repository checked out as
a sibling. Services reach each other by service name on two
segmented networks (app + licensing).
