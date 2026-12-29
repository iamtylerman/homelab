# Investigating a worker outage after a rack move

**Outcome:** Service recovered after a manual power cycle. The initiating cause remains unresolved.

After moving hardware, I investigated a period when worker-02 stopped responding. I wanted to distinguish a host interruption from a monitoring failure or an isolated application problem.

## Evidence in order

| Observation | What I could infer |
|---|---|
| Host and pod endpoints failed within seconds of the last local journal entry. Peer scrapes continued. | The evidence pointed toward a shared worker failure rather than a cluster-wide scrape outage. |
| Kubernetes reported 13 minutes 44 seconds between the node becoming NotReady and Ready again. | This bounds the recorded control-plane state transition. |
| Successful Home Assistant samples were 15 minutes apart. | The application observation window differs from the node event interval. Neither gives exact user-visible downtime. |
| The Ethernet link negotiated 100 Mbps after the move, down from 1 Gbps. | This was worth investigating, but the link worked at 100 Mbps both before the incident and after recovery. |

I compared host journals across boot boundaries, checked Prometheus samples and queried Loki. I found no preserved panic or out-of-memory signature and no recorded loss of carrier at the failure boundary. A freeze and an abrupt power interruption both fit the evidence. The manual power cycle itself could explain unclean shutdown records.

## Follow-up

My next diagnostic step is to test one physical variable at a time with a known-good cable and switch port, recording link speed and error counters before and after. I also want an independent power signal and a repeatable post-move checklist. Those are proposed improvements. I cannot assign a root cause from the current evidence.
