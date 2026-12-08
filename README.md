<img width="100%" src="https://raw.githubusercontent.com/jamesnagar11/jamesnagar11/main/night.svg" alt="James Nagar. A train rolls through the city at 1:37 AM. On the left rooftop, six windows glow in this order: on, off, on, off, on, off. A cat watches from the other roof." />

<p align="center"><a href="https://linkedin.com/in/princejamesnagar">LinkedIn</a>　✦　<a href="https://leetcode.com/u/james007_nagar">LeetCode</a>　✦　<a href="https://github.com/jamesnagar11/?tab=repositories">Repositories</a>　✦　<a href="#last-train">Last train ↘</a></p>

**Hey, I’m James.** I’ve solved 1,250+ problems on LeetCode. Eventually I wanted to know how a thousand people could hit **Submit** at once and still get the right verdict back. So I [built the judge](https://github.com/jamesnagar11/codesaga).

Right now I’m trying to teach a local voice assistant that **“haan, ek second…”** is a pause, not the end of my sentence. My entire GPU budget is 4 GB of VRAM. The assistant and I are both learning patience.

### Inside the repos

| Repo | Where I’d start |
| :--- | :--- |
| **[CodeSaga](https://github.com/jamesnagar11/codesaga)** | [Start with my hand-drawn architecture](https://github.com/jamesnagar11/codesaga/blob/main/diagram/handmade.png) → [see the benchmark](https://github.com/jamesnagar11/codesaga#-performance--scale-metrics). A burst of 1,000 submissions took ~12 seconds with 50 workers. |
| **[AmazonHelp](https://github.com/jamesnagar11/amazonhelp-agent)** | [Read the evaluation results](https://github.com/jamesnagar11/amazonhelp-agent/blob/main/evaluation_results/evaluation_results.json) before you [look at the agent](https://github.com/jamesnagar11/amazonhelp-agent/tree/main/agent). Which replies would you trust enough to send? |
| **[Token Bridge](https://github.com/jamesnagar11/token-bridge)** | Follow an event from [the listener](https://github.com/jamesnagar11/token-bridge/blob/main/indexer/src/event-listener.ts) to [the processor](https://github.com/jamesnagar11/token-bridge/blob/main/indexer/src/processor.ts) as tokens move between two testnets. |

<details>
<summary><b>Why two autoscalers?</b>　A 30-second engineering note</summary>

A thousand open tabs and a thousand submissions look like the same crowd. They need very different resources.

I use **active sockets** from Prometheus to scale the gateways and **Redis Streams lag** to scale the execution workers. Redis Pub/Sub gets the verdict back to the gateway holding the browser connection.

The counterintuitive part: a busy contest lobby can need more gateways while the execution workers sit idle.

</details>

### Last train

Six windows on the left rooftop hide the train number. Read them left to right in binary. **Lit = 1**, dark = 0. Which train are you taking?

<details><summary>🚃　21</summary>

Right platform, wrong direction. You read the windows from the cat’s side. Try again from the left.

</details>

<details><summary>🚃　42</summary>

**Ticket accepted.** 101010₂ = 32 + 8 + 2. You stayed up long enough to unlock sunrise.

<img width="100%" src="https://raw.githubusercontent.com/jamesnagar11/jamesnagar11/main/sunrise.svg" alt="Sunrise over the city. All tests passed. Okay, now I can sleep." />

<details><summary>Pet the rooftop cat</summary>

<code>purr request approved ✓</code>　You now have read-only access to the cardboard box.

</details>
</details>

<details><summary>🚃　63</summary>

That’s every window lit. Nobody on this street can afford that electricity bill.

</details>

<!-- If you're reading the source, you're already on the maintenance crew. The cat owns production. -->
