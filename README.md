<img width="100%" src="https://raw.githubusercontent.com/jamesnagar11/jamesnagar11/main/stack.svg" alt="Prince James Nagar • Full-stack development, distributed systems and AI • Computer Science at IIIT Bhagalpur" />

<p align="center">
  <a href="https://linkedin.com/in/princejamesnagar"><b>LinkedIn ↗</b></a>　 · 　<a href="https://leetcode.com/u/james007_nagar"><b>LeetCode ↗</b></a>　 · 　<a href="#selected-work"><b>Projects</b></a>　 · 　<a href="#debug-room"><b>Debug room ↓</b></a>
</p>

I’m James. After solving **1,250+ problems** on LeetCode and reaching **Knight**, I got curious about the other side of the **Submit** button. How does a judge run everyone’s code at once and still send each verdict to the right browser?

I built [CodeSaga](https://github.com/jamesnagar11/codesaga) to find out.

## Selected work

### 01　[CodeSaga ↗](https://github.com/jamesnagar11/codesaga)　·　Distributed code judge

A thousand people reading a problem and a thousand people submitting code put pressure on different parts of the system. I scale the Socket.IO gateways by **active connections** and the execution workers by **Redis Streams backlog**. Redis Pub/Sub carries verdicts back across gateways.

> **1,000 simultaneous submissions in ~12 seconds** with 50 workers, compared with ~4–5 minutes on a single core in my [project benchmark](https://github.com/jamesnagar11/codesaga#-performance--scale-metrics).

[Architecture sketches](https://github.com/jamesnagar11/codesaga/tree/main/diagram) · [Database schema](https://github.com/jamesnagar11/codesaga/tree/main/prisma) · [Deployment workflows](https://github.com/jamesnagar11/codesaga/tree/main/.github/workflows)

### 02　[AmazonHelp Agent ↗](https://github.com/jamesnagar11/amazonhelp-agent)　·　Retrieval and evaluation

What should a support agent do when the first search misses? I built a LangGraph workflow that rewrites queries, retrieves support examples from Qdrant and can escalate a case to a person.

[Follow the agent logic](https://github.com/jamesnagar11/amazonhelp-agent/tree/main/agent) · [Inspect evaluation results](https://github.com/jamesnagar11/amazonhelp-agent/tree/main/evaluation_results)

### 03　[Token Bridge ↗](https://github.com/jamesnagar11/token-bridge)　·　Cross-chain infrastructure

I built a two-way ERC-20 bridge between Ethereum Sepolia and Polygon Amoy. An indexer watches contract events and queues the work needed to mint or release tokens on the other chain.

[Read the contracts](https://github.com/jamesnagar11/token-bridge/tree/main/contracts) · [Trace the indexer](https://github.com/jamesnagar11/token-bridge/tree/main/indexer)

## Toolbox

| | Tools I use |
| :--- | :--- |
| **Applications** | TypeScript · React · Next.js · Node.js · FastAPI |
| **Data & messaging** | PostgreSQL · Prisma · Redis Streams · Socket.IO |
| **Infrastructure** | Docker · Kubernetes · KEDA · Prometheus |
| **AI & audio** | Python · LangGraph · Qdrant · WebRTC · Whisper |

## Currently building

**A local voice assistant for Hindi and English.** My toughest test is a mid-sentence pause. Can I give the speaker time to think and still get the first word of the reply out quickly? I’m experimenting with voice activity detection and streaming speech on a laptop with 4 GB of VRAM.

## Debug room

<details>
<summary><b>▶ Run incident #042</b>　 · 　Can you find the bottleneck?</summary>

A contest just started. Verdicts are getting slower. You can scale one service.

~~~text
gateway connections     2,100 / 10,000
oldest queued job       38 s and climbing
execution workers       8 / 8 busy
database write p95      6 ms
~~~

<details><summary>A · Add Socket.IO gateways</summary>

The gateways have room for more connections. Check where submissions are waiting.

</details>

<details><summary>B · Add execution workers</summary>

**Accepted ✓** All eight workers are busy and the oldest job keeps getting older. Add workers, then check whether queue age falls. That second step tells you whether the fix worked.

<details><summary>Unlock bonus level</summary>

What if the queue drains but verdicts still arrive late? Trace a submission ID from worker completion to Pub/Sub delivery to the browser. The time gap tells you where to look next.

</details>

</details>

<details><summary>C · Add a database replica</summary>

A read replica helps with reads. The clue here is the growing wait before execution even starts.

</details>

</details>

<details><summary><code>sudo cat .secret</code></summary>

Permission granted. You found the second exit. Try the [source of this README](https://github.com/jamesnagar11/jamesnagar11/blob/main/README.md?plain=1) and search for `0x2A`.

</details>

<!-- 0x2A • You made it to the source. The answer is 42, but the real question is why it passed locally. -->
