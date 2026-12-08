# Prince James Nagar

**Full-stack developer · Computer Science at IIIT Bhagalpur**

I build real-time applications and the infrastructure behind them. After solving 1,250+ problems on LeetCode, I wanted to see what happens on the other side of the **Submit** button. So I built CodeSaga.

[LinkedIn](https://linkedin.com/in/princejamesnagar) · [LeetCode](https://leetcode.com/u/james007_nagar) · [CodeSaga](https://github.com/jamesnagar11/codesaga)

## [CodeSaga](https://github.com/jamesnagar11/codesaga) — behind the Submit button

A coding platform that runs Java, C++ and Python submissions in isolated containers and streams verdicts back to the browser.

The interesting part was figuring out **what to scale**. A contest can have thousands of connected users reading the same problem, then a sudden burst of submissions. Those two workloads need different signals.

| Workload | Signal | How I handle it |
| --- | --- | --- |
| Live connections | Active sockets in Prometheus | KEDA scales the Socket.IO gateways independently. |
| Code execution | Redis Streams consumer lag | KEDA adds workers as submissions pile up. Warm containers reduce startup time. |
| Verdict delivery | Completed submissions | Redis Pub/Sub routes results across gateways so the right browser gets the verdict. |

## More projects

**[AmazonHelp Agent](https://github.com/jamesnagar11/amazonhelp-agent)** · Python, LangGraph, Qdrant  
I built a support agent that classifies requests across 25 intents, retrieves relevant context and decides when to hand a conversation to a person.

**[Token Bridge](https://github.com/jamesnagar11/token-bridge)** · TypeScript, Bull, Prisma  
I built a bridge between Ethereum Sepolia and Polygon Amoy. Event listeners pick up deposits and burns, queued workers process transfers, and PostgreSQL tracks progress across both testnets.

## On my workbench

I'm building a local voice assistant that understands English and Hindi in the same conversation. The question I'm exploring is how quickly it can start speaking after I finish a sentence, without cutting me off when I pause.
