<img src="./assets/header.svg" width="100%" alt="Sarthak Jagota — Backend systems and databases">

I’m a **Computer Engineering** student at Thapar Institute of Engineering and Technology (B.E. 2028). I build databases and web services, then put them under load to see where requests slow down and why.

[LinkedIn](https://www.linkedin.com/in/sarthak-jagota/) · [Email](mailto:sarthakjagota34@gmail.com) · [All repositories](https://github.com/SarthakJagota?tab=repositories)

## Selected projects

### [FerrumDB](https://github.com/SarthakJagota/ferrum-db) · In-memory database

`Rust` `TCP` `RESP2`

I built a key-value store that supports 21 Redis commands. To see how concurrency affects performance, I compared a shared mutex with a dedicated database thread.

In my 64-client `GET` benchmark, the mutex handled **145k reads/s** versus **100k** for the dedicated thread. The dedicated thread cut p99.9 latency from **121 ms to 1.7 ms**. I kept the mutex as the default for its higher throughput.

[Compare the engines](https://github.com/SarthakJagota/ferrum-db/blob/main/docs/execution-engines.md) · [Benchmark results](https://github.com/SarthakJagota/ferrum-db/blob/main/benchmarks/results/engine_comparison/report.md) · [Redis client tests](https://github.com/SarthakJagota/ferrum-db/blob/main/tests/redis_interop.py)

### [API Gateway](https://github.com/SarthakJagota/API-Gateway-Project) · Distributed rate limiting

`Java` `Spring Boot` `Redis` `PostgreSQL`

My team built a reverse proxy that lets developers set per-client limits without changing their APIs. In our [concurrency test](https://github.com/SarthakJagota/API-Gateway-Project/blob/main/src/test/java/com/gateway/api_gateway/RateLimitConcurrencyTest.java), two rate limiters shared a quota of 20. Both the token bucket and sliding window algorithms admitted **exactly 20 of 400 requests**.

### [Microservice RCA Bench](https://github.com/SarthakJagota/Microservice-RCA-Bench) · Incident diagnosis

`Python` `RCAEval` `Llama 3.2`

I tested whether an LLM could improve root cause diagnosis. The baseline and the LLM-assisted system each identified the correct service in **3 of 12** held-out incidents. Median diagnosis time rose from 0.10 s to 6.69 s. [Compare the results](https://github.com/SarthakJagota/Microservice-RCA-Bench/blob/main/results/re2-ob-m7-comparison.json)

## Open source

- **[Brian2tools #56](https://github.com/brian-team/brian2tools/pull/56)** · Replaced invisible plotting points with bounds calculated from neuron geometry. **Merged**
- **[Neurobagel #748](https://github.com/neurobagel/query-tool/pull/748)** · Simplified TSV export and removed a TypeScript error suppression. **Merged**
- **[Apache OpenDAL #9912](https://github.com/apache/opendal/pull/9912)** · Proposed a way for C and Go callers to read just the first few bytes of an object.
- **[DeepLense #780](https://github.com/ML4SCI/DeepLense-AI-Scientist/pull/780)** · Proposed a case-sensitive check for dataset filenames on Windows.

---

I’m open to collaborating on **databases, backend infrastructure, and developer tools**. [Get in touch](mailto:sarthakjagota34@gmail.com).
