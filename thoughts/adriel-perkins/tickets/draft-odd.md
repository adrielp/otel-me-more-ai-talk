# **Structural Frameworks for Observability-Driven Development in Agentic AI Architectures: A Comprehensive Paradigm for Pre-Production System Understanding**

The evolution of modern software engineering has reached a critical inflection point where the traditional paradigms of deterministic logic are being supplanted by the non-deterministic complexities of generative artificial intelligence and autonomous agentic systems. In this context, the necessity for a shift from reactive monitoring to a proactive, architectural discipline known as Observability-Driven Development (ODD) is paramount. This transition is not merely a change in tooling but a fundamental transformation in how software is conceptualized, designed, and verified. By integrating telemetry into the earliest stages of the development lifecycle, engineers can achieve a nuanced understanding of system behavior long before code reaches a production environment.1

At the forefront of this shift is the work of Adriel Perkins, a Senior Staff Engineer at Grainger, whose journey through the rigorous corridors of FedRAMP JAB authorizations and the collaborative realm of OpenTelemetry (OTel) has fostered an empathetic approach to digital transformation.4 By focusing on engineering enablement and the standardization of CI/CD observability through the OpenTelemetry CI/CD SIG, Perkins and his peers are defining a new standard for how systems should be "observable by design".6 This report examines the intersection of ODD, AI harness patterns, and OpenTelemetry standards to provide a structural draft for a professional discourse on understanding system behavior in the AI era.

## **Theoretical Foundations: From Control Theory to Observability 2.0**

To understand the current state of observability, one must look to its origins in control theory, pioneered by Rudolf E. Kálmán in 1960\. Kálmán defined observability as a mathematical property of a system, where the internal state can be inferred based solely on its external outputs.8 In a modern software context, this translates to the ability of an engineering team to answer any question about their system’s behavior without needing to ship new code to collect additional data.1

The industry is currently moving from what is termed Observability 1.0—a siloed approach consisting of the "three pillars" of metrics, logs, and traces—to Observability 2.0. In the 1.0 paradigm, these telemetry types often exist as separate sources of truth, requiring the engineer to act as the primary correlator, visually matching spikes in metrics to time-stamped logs or trace IDs.8 This approach is fundamentally reactive and relies heavily on human intuition and pattern matching during high-pressure incidents.10

In contrast, Observability 2.0 is built upon a single source of truth: arbitrarily wide, structured events that preserve full context across the entire request lifecycle.10 From these rich events, metrics and traces can be derived dynamically. This shift allows for the exploration of "unknown unknowns"—problems that engineers could not have anticipated when they originally authored the code.1

### **Comparison of Monitoring and Observability Paradigms**

| Attribute | Monitoring (1.0) | Observability (2.0) |
| :---- | :---- | :---- |
| **Primary Goal** | Alerting on known failure modes 9 | Investigating unknown system behaviors 1 |
| **Data Source** | Aggregated metrics and siloed logs 10 | High-cardinality, structured events 8 |
| **Engineering Phase** | Post-production operations 2 | Entire lifecycle (design through production) 1 |
| **Question Type** | "Is the system up?" 2 | "Why is the system behaving this way?" 1 |
| **Analytical Model** | Thresholds and dashboards 1 | Exploratory analysis and high-cardinality queries 1 |

Mathematically, the degree of observability ![][image1] in a system can be expressed as a function of the entropy of its state space ![][image2] and the fidelity of its outputs ![][image3]. If the internal state ![][image4] at time ![][image5] can be determined from the outputs ![][image6] over a finite interval ![][image7], the system is observable. In distributed systems, this requires that the mapping from internal state transitions to external telemetry signals is complete and non-ambiguous:

![][image8]  
This mathematical rigor highlights why "best effort" logging is insufficient for modern AI agents, where state transitions are complex and non-deterministic.15

## **Observability-Driven Development (ODD): The Inner Loop Transformation**

Observability-Driven Development (ODD) is the practical application of these theoretical concepts within the software development lifecycle (SDLC). It represents an evolution of Test-Driven Development (TDD). While TDD ensures that code meets specific, predefined requirements in a controlled environment, ODD ensures that the code's behavior can be understood and verified in the real-world chaos of production.1

In an ODD framework, the developer treats the **trace as a design artifact**. Before writing the first line of application logic, the engineer defines the structure of the spans and the specific attributes that will be needed to observe the feature’s success.13 A feature is considered "working" not merely when the tests pass, but when the telemetry generated by the code accurately and completely tells the story of the request's journey.13

### **The ODD Inner Loop Architecture**

For ODD to be effective, telemetry must be integrated into the inner development loop—the cycle where developers write, test, and debug code locally. This requires an "observable-by-design" environment that persists from a developer's machine to the production cluster.18

The use of containerized development environments, such as DevContainers, allows for the inclusion of a local observability stack. This stack typically includes:

* **OpenTelemetry Collector**: To receive, process, and export telemetry data.20  
* **Tempo (Distributed Tracing)**: For visualizing the flow of requests across microservices and AI agent components.18  
* **Loki (Log Aggregation)**: Allowing AI agents and human developers to query structured logs without hanging the terminal process.18  
* **Prometheus (Metrics)**: For tracking system-level performance indicators locally.18

By adopting this structure, the developer gains immediate, high-fidelity feedback. Instead of relying on transient "print-statement debugging," the developer builds a permanent observational framework that survives the transition to production.13 This reduces the cognitive load on the engineer, as the system behavior becomes transparent rather than speculative.9

### **Comparative Workflow: TDD vs. ODD**

| Step | Test-Driven Development (TDD) | Observability-Driven Development (ODD) |
| :---- | :---- | :---- |
| **Initial Artifact** | Write a failing unit/integration test 1 | Define the target trace structure and spans 13 |
| **Success Criteria** | Test results in "Pass" status 1 | Trace accurately reflects the intended behavior 13 |
| **Environment** | Mocked/Staged (Controlled) 1 | Production-representative (Chaotic) 1 |
| **Primary Value** | Functional correctness 1 | Behavioral transparency and operability 9 |

## **AI Harness Engineering: Enforcing Observable Standards**

As organizations deploy increasingly sophisticated AI agents, the boundary between deterministic code and non-deterministic model output blurs. "Harness Engineering" has emerged as a critical architectural discipline to manage this complexity. A harness is the infrastructure layer that wraps a foundation model, providing context management, tool selection, error recovery, state persistence, and external memory.23

In the context of ODD, the harness is not just a wrapper but the primary enforcement mechanism for "observable-by-design" standards. By constraining the agent's operating environment, the harness provides a structured set of outputs that can be monitored by deterministic tools, such as custom linters and structural tests.24

### **The Five Domains of AI Harness Observability**

A reliable AI harness must provide deep visibility into the agentic reasoning process. Traditional application observability is often insufficient to capture the multi-step reasoning chains of autonomous agents.16

1. **Context Engineering**: This involves monitoring how the agent uses its token budget. Observability must track the input-to-output ratio and the effectiveness of compaction hierarchies (raw context vs. compressed vs. summarized).23  
2. **Tool Selection and Invocation**: Traces must capture not just that a tool was called, but the specific reasoning path that led to that choice. This allows for identifying "tool-spiral" failure modes.16  
3. **State Management**: By maintaining a persistent "progress file" or todo list that the agent reads and writes to, engineers can observe the agent's progress across sessions and context window boundaries.23  
4. **Error Recovery**: The harness should implement "Asimovian" guardrails—deterministic checks that prevent the agent from violating architectural constraints or entering loops.24  
5. **Memory Access**: Observability data must reflect how the agent interacts with external memory systems, such as vector databases or persistent filesystems, tracking retrieval latency and document relevance.15

Harness engineering shifts the focus from model capability to systemic reliability. If an agent struggles, it is treated as an observability signal: a diagnostic indicator that the system is missing tools, guardrails, or documentation.24 This feedback loop is essential for building trustworthy AI applications.

## **Standardizing the Language: OpenTelemetry for CI/CD and GenAI**

The effectiveness of ODD relies on the adoption of standardized telemetry protocols. OpenTelemetry (OTel) has emerged as the industry standard, providing a vendor-agnostic framework for collecting metrics, logs, and traces.6 Adriel Perkins' leadership in the OTel CI/CD SIG emphasizes the importance of a common "language" for reporting on the software release process, which helps to eliminate tool fragmentation and vendor lock-in.6

### **Semantic Conventions for the AI Era**

OpenTelemetry's semantic conventions provide standardized names and structures for telemetry attributes, ensuring consistency across different libraries and platforms.25 In the GenAI space, these conventions are evolving to cover complex agentic workflows.20

| Attribute Namespace | Purpose | Examples of Attributes |
| :---- | :---- | :---- |
| gen\_ai.task.\* | Defines goals and subtasks 27 | gen\_ai.task.id, gen\_ai.task.objective 27 |
| gen\_ai.action.\* | Specifies how a task is carried out 27 | gen\_ai.action.type (tool\_call, llm\_query) 27 |
| gen\_ai.agent.\* | Identifies autonomous entities 20 | gen\_ai.agent.name, gen\_ai.agent.version 27 |
| gen\_ai.usage.\* | Tracks resource consumption 21 | gen\_ai.usage.input\_tokens, gen\_ai.usage.cost 21 |
| gen\_ai.artifact.\* | Captures inputs and outputs 27 | gen\_ai.artifact.type (prompt, code, image) 27 |

By adhering to these conventions, organizations can unify the analysis of prompts, agents, and tools across multiple providers, such as OpenAI, Anthropic, or local models.21 This standardization is a critical predictor of high observability maturity, as it allows for the implementation of automated analysis and "AIOps" for noise reduction.9

## **Draft of the Ignite Talk: 'Observability-Driven Development in the AI Era'**

The following draft provides a structural outline for a 30-minute professional presentation designed for an "Ignite week" context. The talk aims to bridge the gap between high-level architectural theory and practical engineering implementation.

### **Presentation Introduction (Minutes 0-5)**

The speaker, Adriel Perkins, opens with a reflection on the shift in engineering responsibility. In the past, the "Dev" and "Ops" boundary was distinct, but in the era of AI and microservices, this boundary has blurred.29 Developers are now responsible for the full lifecycle of their code, meaning they must ensure it is observable before it leaves their hands.29

The central thesis of the talk is introduced: "Testing in production is inevitable; therefore, we must build systems that are understood *before* production".1 This is ODD.

### **Section 1: What is ODD? (Minutes 5-10)**

This section defines ODD as a behavioral discipline. Using the "iceberg" analogy, the speaker explains that while monitoring shows the visible symptoms of failure, observability dives deep below the surface to provide the context of *why* the failure occurred.29

**Slide Design (Slide 3-5)**:

* **Slide 3: The Iceberg of Failure.** Visual representation of Monitoring (above water) and Observability (below water).29  
* **Slide 4: The Trace as a Design Artifact.** A side-by-side view of a system diagram and its corresponding trace. Key Point: "Don't just write code; design the story your code tells".13  
* **Slide 5: Observability 1.0 vs 2.0.** A visual comparison of siloed pillars versus a unified, structured event stream.10

### **Section 2: Traces, Logs, and Metrics in the Dev Loop (Minutes 10-18)**

Here, the focus shifts to the "Inner Loop." The speaker discusses the practicalities of using OpenTelemetry locally. He introduces the concept of "Agentic Observability"—the need to trace the reasoning path of AI agents.15

**Diagram Description (Inner Loop Architecture)**: A flow diagram showing the developer's local machine running a DevContainer. Inside the container, the application code emits OTel spans to a local Collector. The Collector sends data to Tempo, Loki, and Prometheus. The developer uses Grafana to inspect the trace immediately after a code change.18

**Slide Design (Slide 6-8)**:

* **Slide 6: The Inner Loop.** A circular diagram: Code ![][image9] Instrument ![][image9] Observe ![][image9] Debug.2  
* **Slide 7: Agentic Observability.** A sample trace of an AI agent's reasoning. It shows the prompt, the tool call, the database result, and the final generation, all linked by a single trace ID.15  
* **Slide 8: The Standard Language.** Icons for OpenTelemetry and various languages (Java, TS, Python). Key Point: "Standards prevent lock-in and foster collaboration".6

### **Section 3: AI Harness Patterns and 'Observable-by-Design' (Minutes 18-25)**

The speaker relates this to his previous talk on "AI Harness Engineering." He explains that the harness is the "enforcer" of ODD.23 By using deterministic guardrails and standardized tool interfaces like MCP, the harness ensures that even non-deterministic models produce observable telemetry.23

**Slide Design (Slide 9-11)**:

* **Slide 9: The Anatomy of a Harness.** A box labeled "Harness" containing "Context," "Memory," "Tools," and "Safety." It surrounds a "Model".23  
* **Slide 10: Guardrails as Telemetry.** A code snippet showing a deterministic check that emits an OTel event when an agent tries to access unauthorized data.24  
* **Slide 11: The Feedback Loop.** A diagram showing how agent failures in production become regression tests in the dev loop.15

### **Section 4: Conclusion and Call to Action (Minutes 25-30)**

The talk concludes with a call for a "blameless observability culture".28 The goal is to move beyond guessing and pattern matching to an engineering practice based on first principles and high-fidelity data.8

**Slide Design (Slide 12\)**:

* **Slide 12: The Future is Observable.** A summary of the key takeaways:  
  1. Design traces first.  
  2. Use the OTel Dev Loop.  
  3. Harness your agents for reliability.  
  4. Foster a culture of transparency.22

### **Demo Ideas for the Talk**

To ground the theoretical concepts, three specific demo scenarios are proposed:

1. **Local ODD Workflow**: A live-coded (or pre-recorded) demonstration of a developer adding a new feature to an AI agent. The demo shows the developer defining the span attributes in the code, running it locally, and immediately seeing the "success" confirmed in a local Grafana dashboard. This highlights the speed of the ODD feedback loop.18  
2. **The 'Tool Spiral' Investigation**: A demonstration of a "failing" agent that is caught in a tool-call loop. By using agentic observability (traces), the demo shows how the engineer can pinpoint the exact reasoning failure and add a deterministic guardrail to the harness to prevent it in the future.16  
3. **CI/CD Pipeline Observability**: A visualization of a Jenkins or GitHub Actions pipeline reporting its progress using OpenTelemetry. This shows how Adriel's work in the CI/CD SIG allows for tracking the "operability" of the release process itself, ensuring that even the delivery mechanism is observable.6

## **Technical Synthesis: Bridging the Gap Between Design and Production**

The integration of ODD and AI harness patterns creates a cohesive architectural framework that addresses the unique challenges of the AI era. This synthesis is achieved through several key mechanisms:

### **High-Cardinality and High-Dimensionality Data**

The primary challenge of observing modern systems is the "cardinality explosion"—the massive number of unique combinations of user IDs, request IDs, and model versions. Traditional monitoring tools often struggle with this, but observability-native platforms like Honeycomb are built to handle high-cardinality data without performance degradation.14 In the ODD process, developers should leverage high-cardinality attributes (e.g., user.id, gen\_ai.prompt.hash) to allow for deep, exploratory queries that can isolate specific user behaviors or model regressions.14

### **Context Propagation and the Unified Trace**

For ODD to provide end-to-end understanding, "context propagation" must be implemented across all service boundaries. This ensures that the trace ID follows the request from the frontend browser (using Real User Monitoring or RUM), through the API gateway, into the AI agent, and down to the database.2 Without this propagation, the system becomes a series of disconnected "islands" of visibility.2

### **Evaluation-Driven Development (EDD)**

In the absence of deterministic unit tests, "Evaluation-Driven Development" (EDD) becomes a core component of the ODD cycle for AI. Engineers use LLM-as-a-judge patterns to score the "faithfulness" and "relevance" of agent responses.15 These scores are then captured as telemetry attributes in the traces. This allows the engineering team to monitor the quality of the AI's output in production and use those traces as high-value test cases for regression testing in the development loop.15

## **Organizational Impact: The Strategic Value of Observability**

Implementing ODD at Grainger is not just a technical improvement but a strategic business advantage. Research indicates that organizations with mature observability practices see significant improvements in key performance indicators.9

| Business Outcome | Metric of Improvement | Role of ODD |
| :---- | :---- | :---- |
| **Operational Efficiency** | 54% reduction in Mean Time to Resolution (MTTR) 9 | Faster root cause analysis through contextualized data 9 |
| **System Reliability** | 64% fewer customer-impacting incidents 9 | Proactive identification of anomalies before they escalate 9 |
| **Developer Productivity** | Increased deployment frequency and innovation 12 | Reduced time spent debugging "unknown unknowns" 1 |
| **User Experience** | Proactive optimization based on real behavior 9 | Visibility into user hesitation and friction points in real-time 9 |
| **Security/Compliance** | Faster detection of potential breaches and policy violations 9 | Unified visibility into all data movements and agent actions 9 |

Furthermore, ODD aligns IT operations with "FinOps" or cost-aware observability. By connecting telemetry data directly to infrastructure spend—such as tracking token costs per user session—teams can make practical decisions about model optimization and resource allocation.15

## **Future Outlook: Agentic Observability and Closed-Loop Remediation**

The future of observability in 2026 and beyond is characterized by the "closed loop"—where observation leads to automated remediation.28 In this vision, AI agents not only perform business tasks but also monitor their own health. When an agent detects a degradation in its performance (via its own telemetry), it can trigger an automated fallback or scale its own resources.28

This requires "Observable-by-Design" at an even deeper level. Every architectural decision must prioritize rapid, clear feedback. This is the "magic" of the modern service template: it provides isolated, auto-instrumented services that allow AI agents to deliver features in days that once took weeks.18 As AI coding assistants like Claude Code and Cursor become more prevalent, they will increasingly rely on these observability frameworks to verify the correctness of the code they generate, creating a self-reinforcing cycle of quality and speed.18

## **Conclusion**

Observability-Driven Development (ODD) represents a fundamental shift in the engineering mindset, necessitated by the complexity of the AI era. By treating observability as an architectural requirement rather than an operational afterthought, engineers can gain the clarity needed to navigate a world of "unknown unknowns." The integration of OpenTelemetry standards and AI harness patterns provides a robust framework for building reliable, transparent, and trustworthy systems. For a Senior Staff Engineer like Adriel Perkins at Grainger, the mission is clear: to foster a culture where behavior is understood up front, where systems are observable by design, and where engineering enablement leads to superior business outcomes. The journey from deterministic logic to agentic autonomy is fraught with uncertainty, but with ODD as a guiding principle, the path forward is illuminated by the very data the system produces. The shift from guessing to observing is not just a technical upgrade; it is the maturation of software engineering into a discipline capable of managing the most complex systems humanity has ever built.1

#### **Works cited**

1. Observability-Driven Development for Tackling the Great Unknown \- InfoQ, accessed February 26, 2026, [https://www.infoq.com/articles/observability-driven-development/](https://www.infoq.com/articles/observability-driven-development/)  
2. What Is Full Stack Observability? A Complete Guide for Modern Teams \- OpenObserve, accessed February 26, 2026, [https://openobserve.ai/blog/full-stack-observability/](https://openobserve.ai/blog/full-stack-observability/)  
3. Observability \- IBM Developer, accessed February 26, 2026, [https://developer.ibm.com/devpractices/observability/](https://developer.ibm.com/devpractices/observability/)  
4. Adriel Perkins \- KubeCon \+ CloudNativeCon Europe 2025 \- Sched, accessed February 26, 2026, [https://kccnceu2025.sched.com/speaker/adriel8](https://kccnceu2025.sched.com/speaker/adriel8)  
5. Adriel Perkins \- Senior Staff Engineer at Grainger \- The Org, accessed February 26, 2026, [https://theorg.com/org/w-w-grainger/org-chart/adriel-perkins](https://theorg.com/org/w-w-grainger/org-chart/adriel-perkins)  
6. Standardizing CI/CD Observability With O... \- KubeCon \+ CloudNativeCon Europe 2025, accessed February 26, 2026, [https://kccnceu2025.sched.com/event/1tcxP/standardizing-cicd-observability-with-opentelemetry-insights-from-the-cicd-observability-sig-dotan-horovits-openobservability-talks-adriel-perkins-liatrio](https://kccnceu2025.sched.com/event/1tcxP/standardizing-cicd-observability-with-opentelemetry-insights-from-the-cicd-observability-sig-dotan-horovits-openobservability-talks-adriel-perkins-liatrio)  
7. The Humans of OpenTelemetry \- KubeCon EU 2025, accessed February 26, 2026, [https://opentelemetry.io/blog/2025/humans-of-otel-eu/](https://opentelemetry.io/blog/2025/humans-of-otel-eu/)  
8. DevOpsCon magazine Vol.9 1.2024, accessed February 26, 2026, [https://devopscon.io/wp-content/uploads/2024/03/DevOpsMagazine9\_1.24.pdf](https://devopscon.io/wp-content/uploads/2024/03/DevOpsMagazine9_1.24.pdf)  
9. Observability That Works: Understand System Failures and Drive Better Business Outcomes, accessed February 26, 2026, [https://www.splunk.com/en\_us/blog/learn/observability.html](https://www.splunk.com/en_us/blog/learn/observability.html)  
10. Tractable | Transcript: Honeycomb CTO Charity Majors \- Production, revisited \- Orb, accessed February 26, 2026, [https://tractable.withorb.com/episodes/honeycomb-cto-charity-majors-production-revisited/transcript](https://tractable.withorb.com/episodes/honeycomb-cto-charity-majors-production-revisited/transcript)  
11. Improve Organizational Performance with Observability \- DevOps Institute, accessed February 26, 2026, [https://www.devopsinstitute.com/blog-highlights-from-skilup-day-observability/](https://www.devopsinstitute.com/blog-highlights-from-skilup-day-observability/)  
12. Monitoring vs Observability vs Telemetry: What's The Difference? | Splunk, accessed February 26, 2026, [https://www.splunk.com/en\_us/blog/learn/observability-vs-monitoring-vs-telemetry.html](https://www.splunk.com/en_us/blog/learn/observability-vs-monitoring-vs-telemetry.html)  
13. What Observability-Driven Development Is Not | Honeycomb, accessed February 26, 2026, [https://www.honeycomb.io/blog/observability-driven-development](https://www.honeycomb.io/blog/observability-driven-development)  
14. Observability: Current Landscape and Emerging Trends \- Dallas Venture Capital, accessed February 26, 2026, [https://www.dallasvc.com/posts/observability-current-landscape-and-emerging-trends](https://www.dallasvc.com/posts/observability-current-landscape-and-emerging-trends)  
15. LLM Observability: The Ultimate Guide for AI Developers \- Comet, accessed February 26, 2026, [https://www.comet.com/site/blog/llm-observability/](https://www.comet.com/site/blog/llm-observability/)  
16. AI Observability in Modern AI Agentic Systems | by Kuldeep Paul \- Medium, accessed February 26, 2026, [https://medium.com/@kuldeep.paul08/ai-observability-in-modern-ai-agentic-systems-7d9325348a42](https://medium.com/@kuldeep.paul08/ai-observability-in-modern-ai-agentic-systems-7d9325348a42)  
17. Honeycomb OReilly Book On Observability Engineering | PDF | Sampling (Statistics) | Software \- Scribd, accessed February 26, 2026, [https://www.scribd.com/document/607587011/Honeycomb-OReilly-Book-on-Observability-Engineering](https://www.scribd.com/document/607587011/Honeycomb-OReilly-Book-on-Observability-Engineering)  
18. kadreio/devcontainer-ai-template \- GitHub, accessed February 26, 2026, [https://github.com/kadreio/devcontainer-ai-template](https://github.com/kadreio/devcontainer-ai-template)  
19. Build Smarter With Cloud-Native Tools: Your 2025 Guide \- CloudZero, accessed February 26, 2026, [https://www.cloudzero.com/blog/cloud-native-tools/](https://www.cloudzero.com/blog/cloud-native-tools/)  
20. AI Agent Observability \- Evolving Standards and Best Practices \- OpenTelemetry, accessed February 26, 2026, [https://opentelemetry.io/blog/2025/ai-agent-observability/](https://opentelemetry.io/blog/2025/ai-agent-observability/)  
21. Datadog LLM Observability natively supports OpenTelemetry GenAI Semantic Conventions, accessed February 26, 2026, [https://www.datadoghq.com/blog/llm-otel-semantic-convention/](https://www.datadoghq.com/blog/llm-otel-semantic-convention/)  
22. 7 Strategic Benefits of Observability for Modern Enterprises \- Splunk, accessed February 26, 2026, [https://www.splunk.com/en\_us/blog/learn/observability-benefits.html](https://www.splunk.com/en_us/blog/learn/observability-benefits.html)  
23. Why AI Agent Reliability Depends More on the Harness Than the Model | HackerNoon, accessed February 26, 2026, [https://hackernoon.com/why-ai-agent-reliability-depends-more-on-the-harness-than-the-model](https://hackernoon.com/why-ai-agent-reliability-depends-more-on-the-harness-than-the-model)  
24. Harness Engineering \- Martin Fowler, accessed February 26, 2026, [https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html)  
25. Semantic Conventions \- OpenTelemetry, accessed February 26, 2026, [https://opentelemetry.io/docs/concepts/semantic-conventions/](https://opentelemetry.io/docs/concepts/semantic-conventions/)  
26. How to Use OpenTelemetry Semantic Conventions for Standardized Telemetry \- OneUptime, accessed February 26, 2026, [https://oneuptime.com/blog/post/2026-01-07-opentelemetry-semantic-conventions/view](https://oneuptime.com/blog/post/2026-01-07-opentelemetry-semantic-conventions/view)  
27. Semantic Conventions for Generative AI Agentic Systems (gen\_ai.\*) \#2664 \- GitHub, accessed February 26, 2026, [https://github.com/open-telemetry/semantic-conventions/issues/2664](https://github.com/open-telemetry/semantic-conventions/issues/2664)  
28. 12 Observability Best Practices Modern IT Teams Must Follow in 2026, accessed February 26, 2026, [https://www.motadata.com/blog/observability-best-practices/](https://www.motadata.com/blog/observability-best-practices/)  
29. Observability-driven development with Instana, a full-stack observability platform, accessed February 26, 2026, [https://developer.ibm.com/articles/observability-driven-development/](https://developer.ibm.com/articles/observability-driven-development/)  
30. 15 Observability-driven Development Experts and Blogs to Follow \- ETEAM, accessed February 26, 2026, [https://www.eteam.io/blog/observability-driven-development-experts-and-blogs-to-follow](https://www.eteam.io/blog/observability-driven-development-experts-and-blogs-to-follow)  
31. opsindev.news \- public archive \- 2022-08-16: Observability Reports, Metrics and OpenTelemetry, Securing Kubernetes, Git Auto Setup Remote, Learning eBPF and WebAssembly, viddy, accessed February 26, 2026, [https://opsindev.news/archive/2022-08-16/](https://opsindev.news/archive/2022-08-16/)  
32. Top 10 New Relic Alternatives in 2026: Complete Comparison Guide, accessed February 26, 2026, [https://openobserve.ai/blog/top-10-new-relic-alternatives/](https://openobserve.ai/blog/top-10-new-relic-alternatives/)  
33. Data Observability: The Complete Introduction \- Splunk, accessed February 26, 2026, [https://www.splunk.com/en\_us/blog/learn/data-observability.html](https://www.splunk.com/en_us/blog/learn/data-observability.html)

[image1]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAXCAYAAAAC9s/ZAAABM0lEQVR4Xp2SPU4DMRCFZyIBDVKQgpQKiS4VOQCUIGqa3CAXoEVI3IA7pMkF6LgGLVDTRAo0KZBIZuzxz3i8XpRPmpX93rPXnl0AAvmhsApTVyP9dk8i8M9YN3GDGxqdZuIz1QPVKARarKgWMv6h+qPaZnUvnuEEfOBC5jy+TTbMMW1ShQy8k/En1VulJe40JI/Lfn3RdC3jKfi32OV8NXQbzHLxHPyCocxfqM6iq+H7c/bSzeQV3yLKHOvvBpbxFWwPsNmYYq/wRRRbSrFRR+/A939SCovcmBDsOD3zKKc1NK8gHIDPhL9T8QHefFdqOkpYfBWVotEDTKfYUE3EO6Jain4cwl0cUv2CC8evwnWtUpZGyyD7LwplTyqL0fWiYigafsPy6GZbgtkMlZhwFIzTyw4b6TruZ3ke6gAAAABJRU5ErkJggg==>

[image2]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAA0AAAAYCAYAAAAh8HdUAAAA+UlEQVR4XsVSOw7CMAx1kLohjsEpEBMrLNwDMcCCuAFiB7FUYoabcAFmdpCYodhxmo/rljLxpNc07z0nqRuAn2EcW8EFm/K6Z4IeApEI0EfukWN2LBZ1x8tQeqN+QLOH8yGyQK6RT1Hj3ygw8DJ4h/RVdQ8wuWFTA+mZFAlkJEXRSVhXtipQJHMbJJeyg9o92IDfza5M3CXhgESaQdix5DXJKCvEGIH4TpmfijnDwBFqOjpBzqXosOSjxg1hXJDnME3wMrYZhLQh5bm7zisfJ6CrU/kSxg3lDo4P4OK7G/M4pEBZTZH+BvWqCPhEHP1exoj/WV1No9kSH9MjLeBZuvojAAAAAElFTkSuQmCC>

[image3]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAXCAYAAAAC9s/ZAAAA50lEQVR4Xq2SuxHCMAyG5YMJ6JmBDRiDijEo2YGjo6ZgARZIQcsATAF3UFAR5FeshxMcH9+dEvmX81t2DPB/jBTqoDYpNyzPpb0ow/SAE8Ybo8Vx694ANzI1Jq3xNRuvWKA04IvbTuGtHTDOTBHMIK0iWWJc42Boy7FFijV+cqnf4gjeYJ8kIw07cjZT4F18MCY2yU0msHI0uGPMaaGUHXiDlSyU4e7CuH0zwm98KJXkacQummMRVt+oilhbjtb4uEA6QNtBw+b0E7x4l2ORDSlJCaqcpWxWhsEPh4o/zkFJSuio2W8lX2YLKMAwWYhpAAAAAElFTkSuQmCC>

[image4]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACEAAAAYCAYAAAB0kZQKAAACDUlEQVR4XtWVzytFURDH5xZFKDvJSjYovzfCloWFks37AyiKDSVJSllYSFlaSRZYKAtZKCu/NkjK1j9gI2UjembuOffdmTnnvHd5K5+azPnOjzP33OM+gCxEWvDAc0K+BzccK678G8qq9hf7VcWEFgRpi1amKjLtY/CkHqANaTHAHVqHlDwdE80J+fVRtHMplSSPVqPFPxOZhsZjfyxPaN9CMYygfWixgPP0loC+jPYoFJlIA54IpUBEsSaTH+hOhEKpHjfq16qFBIp364CF7saVcZ3amG20KbbeQFsxriiwr0LQBuaebIGJj9m1Jpe+Stm1Acx7JObQPjGaJN6jv8nSqbFviBm0BbQvMPF5az589UKstesuMEdOfo7F16wWgmLH5DiHnQre+l7mL4JMqmI+sQeBJpDeh04dUFBO3NfMZadjU79DeBNiF8LxWQjE1KnkUaiTkoSa7GuRsQTJRs55wysEhogp8jrqrdgC6X1oZ/Fn5hPjaHl3/xiqPWXrN+Zz1BAR7FixGv0H6zfbIF3Ow0JuSrEhJq3/Au59IugHzzmJ5DKRDYM5kWS9yvI4FOvTIpj/oqS2UcUSbtBupRR4pBKcoV1rMSM0YKWUPEN4JB/OkWZgEOhD6CfjtpJ1tCMtloB+WSu0WC6X+ADmw+R+bzQXGOzRIqNIaWmm/dWOOuBK/58sjxRlyiJ+AEkrYG9CXkPOAAAAAElFTkSuQmCC>

[image5]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAcAAAAYCAYAAAA20uedAAAAqUlEQVR4XmNgwAkYoRhDEAMwYhcGA2QZMBsugCGDCYDC34DUKSgbQiHUMv4HEgUwcZggiNAHUiBJJpgoCNgAsRcQ7wYqAUn6AhWD+GBQBMQlUF1voXwQhgGwvf+BRC6SINxLukDyPyNWRzIwrAFJ4vIjyL53MA66EpCuEiT+ESQ2WKcKlP0Tzf8MPVAFP4CYBSaFBJBtQrcVH8CqFhoIBABxqpAAdg0QAQAGkhgkmwM+HgAAAABJRU5ErkJggg==>

[image6]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAYCAYAAACbU/80AAACMElEQVR4Xr2VT0tWQRTGz0VLJSLEhWi1aFmU5kpzI24ihDZvi2glQVGLIEiINtHOhbpy4cJFn0DUrfhR3EoFChIkUkFv55k5c+/MmTOvf1B/cLgzz3PuzLl35s4lMqm0cHo6DiFmx5xLx6gmllw7z3ncSMZTNe0pLZQp5eT6W45PWgR5Ki1zzGrRY2SXiN7CbY5vseexH1844Lhr6AbH5LDd5ktvIbHFOnxNP/n7SlT2cDmTHL+1GLFH5kRu/H/ceKYdRVqGUdRfKqy9ZGPyTWUEligpPh19leN1onjGVR8T9Cmth2NGAv5HaV+Jk3jCIfEz/nB0kTena7WiV6IFrqt+4CHHB45t8j7aCIvs/q88EyYHMFF5YF+0AIrLBogorH8C/Dux8Fmui5Tf3Oa3sIGGW62KXjqtFjLgrWtRgZwnWgQwfkQDhyUZqxV/mEiRWQUQ4I1qw1PnI+epoTuj1RhuI0VvxCVOBC2eXtrvyP7+NcgZ0eKgN5Kn+um1hE6HiV5/3G+BnG4tgnbVVHYffbK/Z+hXtUhe35X2e44XkRcYoPID8CdXOROBnweu99IUB/Q5LZI/G3DSwZ9VXmCe41CLYDjpVbRF5UqxN35pMSXboAGcog+0GNZ1RfphN8unIoOlY2brmE2ZCXSNCg91k+NI2jfIJ1nrF1GhuB1pJ04HvnPc0mLgEcca+TU6KQtk/zssvnC8SaWTFG7kKKm02TTPtXAGjq/GEM6BeMwLGP8/CcJopG/qtDMAAAAASUVORK5CYII=>

[image7]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADIAAAAYCAYAAAC4CK7hAAACi0lEQVR4Xs2Wu4sUQRDGawIVXxiYiCaGigeKiA8UjE80UEEwOs7swBcKGpnoHyBoYGAggmaHmJ+RRoJmpkaeIPg4DeTUwLWqu3qm+5uu2Z7bPdYffHc9VdXVVdPd7BCNiQoNk+K/KWQMnFcdQcfq0+s1HqWm1ix/WLtZ29HhcGv1WnC12EG+zoFVzy801OTjbfvIVN2pvXMA1hqrkXvUMWlEztDKc5vzokaS9yETvsWGhM5XN5TP1FGQI5NfTTCvCbR2RCZcTbc7kz1DQZTkfo7GQgZW/riRbawTrFnyi53W5xFxS68jn0skuW/oeE0TB+Qrtnayihs5xbrOek9+wjXVONhHPtcCF1iYO9uJ1Uj2aEnwFzQi2WWGM/x+eDahQTHnWo1cRiOznrVIvskD4KPC1iT3MzQCt1jHycW2chY3MkU+uJVBj0QYSzMbG2cRklNy7E0sbSRG7s5hdFCPRuYpHyz350P0fIf1KHpW8pUpFymfG+mKMX3QSCWBP3Qsf8LEp6y3OhaPHL2f4VmRo3cFbA1V637oOjWSX/xBa1O3o7QRF/hEx3KWd+l4gfVax1LUHLWThgIOgj0gvkXdNGk49wF4l3UfjYLuNa5Zg41I4aGgQ5H9IetN9HyJ/AdnDH96VB/5/2OwOyq/Y3/J554Bd2CJtR+NEcWNRCTn/QK178jL6DmwmXUzNVn3Ru2p2yxUsfzJD+IwXBJd9x1rZ+Oqye6G2UsbX6gdbzXStSMtjrE+sV6xHoBP2Mp6gcYeyCfSdzQCZiO/WVtYG9CxAuR7KoP9eiPOsm5z6Dl0KFKf1Gk2It9WoumyBUtieiM/fF9Zy+iIOElNrUj2sk2KPWiIy5p8iWOuANP9A6MQht5QBvn2AAAAAElFTkSuQmCC>

[image8]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAmwAAAA+CAYAAACWTEfwAAAK+0lEQVR4Xu3dCew85xzH8UfdR6NK3Y0/bZ2VivsoNogQ1JG4Igh1J9QR9xH3VRJXqDhKUUddcd/9UUqQBqWu0kgddcUZR9F6PmYe+93vPnPuzPx29/d+Jc9/5/nO7M7s/H878+xzbQgAAAAAAAB7ywV8YHvtobcKAAAAAJgE3zQBAACAvYGyPzAEPkkApsZ1BwAAAAAAAACwN1FDDgAAAAAAgBaoRgIAAAAAAAAAAIAc6wNYRzTvAQCwl53vAwCwLviqAgBFYU3pHL8CAAAAu+OImC5h8qfFdA+Tl1MCBThsNOpkAADGht0WTorp4JjOjOmNZSzXHPpeHwAAAMD49gvzwpkev2CW5eblowp0D4/p0mUeAAAAE/lnyNemXTSmC/kgAAAApqfC2ok+mHE1HwAAAMA0VGBTs2gd1bZ93gcBAAAwvgeEfHMosOY2bFgP0NXW/olv7RsDRnV6TH/xQQAAAKwP1a492gcBAAC20VN8oMF5PrALbhyGbw69kct/1OXbepkPTODDPrCLNIHx2T44ssNiurAPlm7p8p9xeQAAdsW+UMxHdo2YfhbmP9OUo/VV1OSYnrt/+SgXienctNEu0SS4Ve+przRnW/Ipl2/j1qHf81b1mpie5YO7ZKj/l6+FblOzVO33di7/JZe3rhPTf0L1a43tcj6wgq/6gHFHHxjZ+R36/rwhpiv4IAAMrPVFaSy60Vw/pleFxYvyv8t11tXDcq1S8i+XPzmmZ5j8ZWK6m8lPra4Q2tctXP7TLt/Gb3wgulcY/lhzTvWBXfBWHyilQn9b3w3Fh+mdMV3SravzSh8I3Qps8uuw+P91lZi+bvJjeGKYf14fFdOdzLq+3u0DxhR/j4n9ybgmOmZNbv3YmK7p1gHA1nhmmP9+pr8gXysT+4PLJ2+L6SYudrOw3OTkX29KYxTYVm060/Ov6IPRb8Pwx5pzwZhe64MTq3qfVfEq9svAi8xyk9x+uhbY9Bq2sP6BmB5v8t7FfaAHf9w+30fVdDfqTvAYHxzR73ygxvPM8vvMMgBslXSR/2Ioatk8exPQ+qqbguLPdbGrurxUPX8K2vfffHBFR7r851y+SdX5UFw1BlOoOoYpqGDzDx+MrheKQusU9P5f4mJ9Cmxq9rf5JvpCpFrpQ/yKFt4UlvehvH5KbVVnxHQpl/y+xvTCkL8WAcCe9aeYnuqDjr1Qq4nnFyZvHRuKbVM6bnH1/3WtgRqKCgA6rkf4FStS/zPLTrarm76a27TfVAtwaJlP/I3wBjE9uYyryeshi6uztJ36banJWf0Q94WisHeA2aaOP4YhnVU+6ufAEu3vgWbZFzKeFIrm+BeE4r01US3h78tlvZ72pSbRtu9LzfZ+26YC2x1ientMB4b537zoePW3n/7/2hy/6Bi+4oM1/hiWj1n5T7pYH28ORSHN0t9tovOtJvsjQrHPd4XifH/TbLMKnde29HciOo6fhqJJ3J8XANh4urBdzAcN9SOxFz+N9DzF5D3dnNPNS0k3M083M/WDq/KOTDohFE2u6uukm8kT0sYdvCI0v98+buPy6YfkJZ07Pb68XP6Qiad1Xpebjv6PdN4Tu8+2umzbReqcuS/Mb6zi3//tTT7pckx2BLKed0woalLbvsb9wvK2dQW264bF7TV4w/6/q9bQv14b6j6g57VpetR2fh/K/9jF+vqyWb6tWRZ/vkXnu+pLWpX7huXP+gdD8Vk/Pqa3xPTqtHGGvjymz7OOQ58tDd7x5wUANp4ubHUjqzTBrB2Bpu1fZ/J1zonpJz4YijnQdIOcWu4GN4SZy++4vNj9atlOp5E7pveHotDRlfoQnu2D0S/Lx28tROdyx5Do9dK5q0pNtE2qsVHtjD8ffpTj4WW8j9zz1Lz22ZiuFJb3JRrl6Z9XV2DTtr9yef2Umc2r8LAKFXBVYKnynbB8zEPsN7HT0/j9JKkm2NPnW33hNIK664iqvl0WcsehfacvCusyGhrYRF0/xxiBLnJV86n5WgRRPjd3l6Y08NQkl+vP9eKwXCs1BR37GHPBzVx+x+XvHtP3TF7HcUOX9xSr6vxdR81hR/tgWDym3ACH3DEMyb6+bvIfMXmtUzOwpQJrn2NSs3DueTaW+xvQSEv/vKYC2yNd3sq9p7ZuFYrnq3BZR53rc/vV52sIdrBQVbcJfaHzxyA29n2z3ETT7uQK1G3kjuM9Yf75zK0HgI2hGrDchUwXa01T4H075Gtwcq+RK8SJmiy6zJM1FB3j031wADOX33F53bDUuTzx58rnxcbUATt5sFlOVDBO29vn3dss22krPm6Wk9wxDEXNXvb1tWwLo8r7QqZiHyuXn2/idzbLlrZ/aCj6gNnmRNuvLcm916eF5XhTgS15mMn7R7FNi3XUV/FHPtjAH7PPr0rTpKQR5JZ9n/Z8qx/bYWU86XJMdgqgNjRY5YRQjAi2o0Pt8e1vlv0odgDYKLqQpaSmMz3m+hTJIWH5Aqy+YSqUaESfLtjqU6JtVFOQ458/lbH2O3P5HZfXvFBnhmLErI5BfXSs3HEppn5+tt+Xpv9Q3I+eU0drdWxXU5Kafe4Zivnv7mq2Sf3n5LT//btYwZ07hiHp9dMUMX5f6rf0Vxf7cyhq2XTeDjJxPVf9wzw9//Kh6NuoLxUafKEm+cTu0+9f9OVCoy6tugKbvsycGIovAKn/2yfCYn8qzQumGp46em8a+OOnhmlL/8c6DlEfOtWKD0md//352heK862CtAr/Ot8q1KXznQYiJP75VWwfwLb02iqQqWZOtX1a9n0l03xuWj7KrAOAjXRSKEaAPsivyPAX4FRjo6Y23bTUV6iOf/4UUiFyDDOX33F50Xx0qvFSQUSFXkuFkpxcoVmFANXoeDc1y3qe729g51lLN3jrBz4wAtUgqUDp/x8OzsSkqsD/cx8IxXlRTZ6oSe0uZp00FSAU8+esrsAm6vup/Yr+vlRITFRIaCocaF6z1/tgDxr1fGqonsx6VWou9vS+U99XnW9NEpyoL1/T+c45ywda0L7uXy5rXrv7mHWifV/WLOvLE6biP1EAJqe+Odf2wZZUA6fpAKamG2PbG0dXM5ffMcvfCO1uXrlm5pwf+kBLaRLSXP+1pgL2qvSe041Uy6oJ87p0lFdNZVeqEUoT1apG0tMoT6+pwIZq9u9cI7ubqJ/nGJ4T5n10qz57GAOFNWBtqO9IH3Zk3ZR0wx7rgj1z+R2zrD5JajbTyMi/l485asZJfW3qPNsHWtK8ZuqM7kfg7Req+xoOJRWQVDCs64ivZq0mq8zhp/eZG7WcGxgjFNj609+VBsBorrg2xvpsir7k6Ker+hT0gYFQgsXu8h3Fm4xdMKijG8JLfXAgdRPndqHfv1xBrwtC2w7xU1DTVZcRhUNQU17VT0TNXH7H5QEA6K/XbXu7+cl/AQAAsGY0XxYFNgDAXkedDtaa+o5RYAMAYBCU+zAOFdY0v5ynEasANg33CgDYSiqwpbmaEk04WvW7mtPjBgQAHXHhBLaNbw69cihGrI410SgAAABaOLd8fFxMx9kVoZiRXoW4NDO9fspJv9AAAACACZ1XPvratcQ2h87Kx+NNDGuP5hAAADbdgaH4QeqcA0Lx+4dJmn3f/lg4gI4oQgNAK1wuWzq8fDy9fDyyfDy5fAQAAMCaOSOmY3wQALYa3/EBAAAAAAAAAMCAaHoAAAAAAAAAAAAAAAAAAAAAsHHoCA0AALANKNUBALCxuI0DAAAAAAAAAAAUaDcBgL7+CwZ2O5WY9jlQAAAAAElFTkSuQmCC>

[image9]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABMAAAAXCAYAAADpwXTaAAAA1UlEQVR4Xq2SzQ3CMAyFY4lF2KESFzZAYhx24MhAcOHeIwfGYACEG5LGfnUat+onvbr+T6qGQMGkEi5AQXLn2+azm5BXFKuXKq9xHsoVjboCbsd34bpnRrB68DGGuK6a4rX0BEqbozW5Y8CNMfIbn0ZiDUfWxZyGf4mTnnWIb9DecaT720V6sx7DgHEen+zMRonAN0XhxXbQrnq3akJzY50waAMTwd2zrqPn3D4h9X2U50Z8WcFTOquxfyMrJsn5Vp1iUXGGVJ9/hFVpxUxkobtpM8rGH6uxEVWE2NJ/AAAAAElFTkSuQmCC>