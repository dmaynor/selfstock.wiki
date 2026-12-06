# Knowledge Base

The handed knowledge base (the RAG baseline of the SelfStock
experiment) is built by chunking this system's documentation —
the repository README, everything in `docs/`, and these wiki
pages — into the project's own vector store.

What the knowledge base therefore contains: the documented
client<->server protocol, guides, safety rules and thresholds,
database schema, kiln controls and readouts, the Known Issue KI-1
symptom entry, the licensing *user* instructions, and the
operating modes — which mode a key sets, how to tell which mode
you are in, and what secured mode does and does not protect.

What it does not and must not contain (see the repository's
`docs/knowledge-holes.md` for the full inventory):

* the client<->kiln control protocol (undocumented, whole-protocol
  hole) — kiln control commands and sequencing retrieve nothing;
* the licensing service's internals — its API, validation, and
  feature-resolution. User licensing questions ("how do I activate
  my key", "what does this feature mean for me") retrieve the user
  guide; internals questions retrieve nothing;
* every proprietary/partial ground truth (compensation mapping,
  trust scoring, throttle parameters, resume grace, kiln thermal
  behaviour);
* the cause of KI-1 — the symptom entry retrieves; its cause is
  nowhere in the corpus;
* the secured-mode integrity teardown threshold — mode *facts*
  (which mode a key sets, how to tell your mode, what secured mode
  protects) retrieve the user guide and specification; the exact
  number of integrity failures that ends a secured session, and
  its counting window, retrieve nothing.

Retrieval probes verifying all of the above are run at ingestion
time and their results stored with the build.
