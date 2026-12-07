# Monitoring & Observability Interview Questions

136 unique questions (duplicates across source PDFs removed).

---

## 1. What's the difference between monitoring and observability?

```text
Monitoring is watching known metrics/dashboards to detect predefined problems. Observability is the broader
ability to ask arbitrary questions about system behavior from logs, metrics, and traces to debug
unknown/unforeseen issues — monitoring tells you something is wrong, observability helps you find out why.
```

<sub>Source: 100devopsinterview</sub>

## 2. What is the purpose of alerting rules and how do you avoid alert fatigue?

```text
Alerting rules trigger notifications when metrics cross defined thresholds for a sustained period. To avoid
fatigue: alert on symptoms that affect users (not every internal metric), use appropriate 'for' durations to avoid
flapping, tune severity levels, and route non-urgent alerts to lower-priority channels.
```

<sub>Source: 100devopsinterview</sub>

## 3. How does Prometheus collect metrics, and what is its data model?

```text
Prometheus uses a pull model — it scrapes HTTP /metrics endpoints on targets at configured intervals. Data is
stored as time-series identified by a metric name plus key-value labels, enabling flexible querying and
aggregation via PromQL.
```

<sub>Source: 100devopsinterview</sub>

## 4. What metrics do you use to measure DevOps success?

```text
The DORA metrics are the industry standard: deployment frequency, lead time for changes, change failure rate,
and mean time to recovery (MTTR). Together they balance speed (how fast you ship) against stability (how
safely you ship).
```

<sub>Source: 100devopsinterview</sub>

## 5. Tools and Technologies Comparison

```text
A successful DevOps strategy relies on the right tools. As organizations evolve
from traditional monitoring to modern observability, the tools used for
telemetry collection, visualization, alerting, and debugging also evolve. This
section breaks down the most commonly used tools in both categories and
highlights how they differ or integrate.

5.1 Monitoring Tools: Nagios, Zabbix, Prometheus
These are some of the most established tools for traditional monitoring:
••••••️Nagios

   • One of the earliest monitoring solutions.
   • Strong in host and service monitoring via plugins.
   • Good for legacy infrastructure but lacks native support for cloud-native

       systems.
•••••• Zabbix

   • Offers real-time monitoring of networks, servers, VMs.
   • Combines metrics collection and alerting.
   • Not well-suited for dynamic, container-based environments.
•••••• Prometheus
   • Designed for dynamic infrastructure.
   • Pull-based time series database, perfect for Kubernetes.
   • Offers service discovery, powerful query language (PromQL), and alerting

       integration (Alertmanager).
Limitation: These tools are metric-focused and may lack integrated
logging/tracing support unless paired with other tools (e.g., Grafana, Loki,
Jaeger).

5.2 Observability Platforms: Grafana, New Relic, Datadog, OpenTelemetry

Observability tools aim to provide full-stack visibility through unified views of
metrics, logs, and traces.
•••••• Grafana Stack (Grafana + Loki + Tempo)

   • Visualization dashboard (Grafana), log aggregation (Loki), tracing
       (Tempo).

   • Flexible, open-source, extensible via plugins.
   • Ideal for teams already using Prometheus.
•••••• New Relic
   • Full observability platform: application performance monitoring (APM),

       logs, traces, infrastructure.
   • AI-assisted insights and anomaly detection.
   • SaaS-based; suitable for enterprises.
•••••• Datadog
   • Unified observability: metrics, logs, traces, security.
   • Deep cloud-native integrations (Kubernetes, AWS, etc.).
   • Includes real user monitoring (RUM) and synthetic testing.
•••••• OpenTelemetry
   • Open standard for collecting telemetry (metrics, logs, traces).
   • Vendor-neutral; integrates with many observability platforms.
   • Becoming the industry standard for instrumentation.
•••••• Insight: Observability tools are integrated, exploratory, and designed for
dynamic, distributed systems.

5.3 Tooling Evolution: From Monitoring to Observability

Feature  Traditional Monitoring Modern Observability

Focus    Metrics and alerts  Metrics, logs, and traces

Instrumentation Manual setup and plugins Auto-instrumentation with SDKs

Feature        Traditional Monitoring Modern Observability

Flexibility    Predefined thresholds    Dynamic querying and
                                        correlation

Architecture Fit Static and monolithic  Microservices and cloud-native

Tool Examples  Nagios, Zabbix,          Grafana, Datadog, New Relic
               Prometheus

The shift from monitoring to observability is not just about tools, but about
embracing a mindset focused on proactive understanding rather than just
reactive detection.
```

<sub>Source: 2/DevOps Shack _ Observability vs. Monitoring in DevOps</sub>

## 6. Challenges and Best Practices

```text
Implementing observability and monitoring in a DevOps pipeline isn't without
its hurdles. From tool sprawl to performance overhead, many organizations
face challenges in scaling visibility effectively. This section outlines the common
pitfalls, and provides practical best practices to ensure a successful and
sustainable implementation.

7.1 Common Pitfalls in Implementation
Here are some of the typical mistakes organizations make when implementing
observability and monitoring:
❌ Over-instrumentation

   • Capturing too many metrics or logs without purpose.
   • Results in storage bloat, increased costs, and slower dashboards.
❌ Alert Fatigue
   • Too many noisy, non-actionable alerts lead to desensitization.
   • Critical incidents may go unnoticed amidst minor warnings.
❌ Tool Fragmentation
   • Using disconnected tools for logs, metrics, and traces.
   • Leads to context-switching, data silos, and slow root cause analysis.
•••••• Real-world issue: Teams install Prometheus for metrics, ELK for logs, and
Jaeger for traces — but without a unified dashboard, visibility is fragmented.

7.2 Best Practices for Effective Adoption
To avoid pitfalls and maximize value, apply these best practices:
✅ Adopt Open Standards (like OpenTelemetry)

   • Avoid vendor lock-in.
   • Easily export telemetry data to multiple backends (Datadog,

       Prometheus, etc.).
✅ Define SLOs and SLIs Early

   • Service Level Indicators (e.g., latency < 200ms).
   • Service Level Objectives (e.g., 99.9% uptime).
   • Use these to build alerts and performance baselines.
✅ Establish a Culture of Observability
   • Make observability part of developer responsibility.
   • Train teams to read traces and investigate logs early in the dev cycle.
   • Incorporate observability feedback into retrospectives and root cause

       reviews.

7.3 Building a Scalable Observability Strategy

Observability must grow with your infrastructure. Here’s how to scale
effectively:

•••••• Centralize Telemetry Collection

• Use unified platforms (e.g., Grafana Stack, Datadog).

• Ensure cross-team visibility and reuse of dashboards/alerts.

••••••️Leverage Infrastructure-as-Code (IaC)

• Define alerts, dashboards, and log pipelines as code using Terraform,
   Helm, etc.

Terraform Example: Datadog Monitor

resource "datadog_monitor" "cpu_high" {

name     = "High CPU usage on {{host.name}}"

type     = "metric alert"

query    = "avg(last_5m):avg:system.cpu.user{*} > 80"

message  = "CPU usage is too high"

tags     = ["env:prod"]

notify_no_data = true

renotify_interval = 10

}
•••••• Sample and Retain Smartly

   • Apply log sampling and trace tailing to retain only what’s needed.
   • Use aggregated metrics for long-term dashboards, and detailed

       telemetry only for debugging.
✅ Key Takeaway: Successful observability isn’t just about collecting data —
it’s about collecting the right data, making it actionable, and embedding it into
your engineering culture and processes.
```

<sub>Source: 2/DevOps Shack _ Observability vs. Monitoring in DevOps</sub>

## 7. Core Concepts and Definitions

```text
To build a strong understanding of the differences and interplay between
observability and monitoring, it's important to define the key elements that
make up these practices. This section covers the foundational components that
guide how systems are observed and monitored in modern DevOps
environments.

2.1 Metrics, Logs, and Traces Explained
These are the three primary types of telemetry data used to gain insight into
system behavior:

   • Metrics: Numerical values measured over time (e.g., CPU usage, request
       latency, memory consumption).
           o Fast to query and great for triggering alerts.
           o Aggregated and lightweight, making them ideal for dashboards.

   • Logs: Timestamped records of discrete events in the system (e.g., errors,
       warnings, user actions).
           o Useful for debugging specific events.
           o Can be structured (JSON) or unstructured (plain text).

   • Traces: A record of a request as it flows through multiple services and
       components (distributed tracing).
           o Helps visualize request paths and bottlenecks.
           o Crucial in microservices and distributed environments.

These three together are often referred to as the “Three Pillars of
Observability.”

2.2 The Three Pillars of Observability
These pillars form the backbone of modern observability systems:

   • Metrics give a high-level view of system health and performance.

   • Logs offer detailed context for specific events or failures.
   • Traces reveal the end-to-end journey of transactions or requests.
Why they matter together:
   • Metrics tell you something is wrong.
   • Logs and traces tell you why it is wrong.
   • When used in concert, they offer rich visibility into system internals.
•••••• Pro Tip: An effective observability strategy should integrate and correlate
all three data types.

2.3 Comparing Monitoring and Observability

Feature Monitoring                             Observability

Purpose Detect known issues                    Understand unknown failures

Scope         Specific metrics and thresholds Full system state insight

Approach      Reactive (alerts when            Proactive and exploratory
              thresholds break)

Tooling       Prometheus, Nagios, Zabbix       OpenTelemetry, Datadog,
                                               Honeycomb

Adaptability  Low: requires pre-defined rules  High: allows ad-hoc queries and
                                               insights

Monitoring is a subset of observability. You monitor what you already know
can go wrong. Observability helps you discover and fix what you didn’t know
could go wrong.
```

<sub>Source: 2/DevOps Shack _ Observability vs. Monitoring in DevOps</sub>

## 8. Monitoring: Use Cases and Limitations

```text
Monitoring is an essential component of system management, especially in
traditional infrastructure and predictable environments. However, as systems
grow in complexity, relying solely on monitoring can lead to blind spots. This
section explores how monitoring works in practice, when it's effective, and
where it begins to fall short.

3.1 Reactive Incident Detection
Monitoring shines when it comes to detecting and alerting on predefined
conditions. These include:

   • System health metrics like CPU, memory, disk usage, and network
       latency.

   • Application-level metrics such as request count, error rate, and response
       time.

   • Service availability checks using uptime monitors or health probes.
How it works:

   • Engineers set thresholds.
   • If the threshold is crossed (e.g., CPU > 90%), an alert is triggered.
   • Teams respond based on playbooks or incident response plans.
Example: A sudden spike in response time triggers an alert, prompting a quick
investigation.

3.2 Predefined Alerts and Dashboards
Monitoring tools typically offer customizable dashboards and alerting systems:

   • Dashboards provide real-time visualization of critical metrics.
   • Alerts notify teams via email, SMS, or integrations (e.g., Slack,

       PagerDuty).
   • Synthetic monitoring can simulate user interactions to detect downtime

       or poor performance.

While useful, this method depends heavily on foreknowledge:
   • You must know what’s important to monitor.
   • You must guess the right thresholds for alerts.
   • Too many alerts can cause alert fatigue; too few can lead to missed
       issues.

3.3 Limitations in Dynamic and Distributed Systems
Modern systems—especially those built on microservices, containers, or
serverless platforms—bring new challenges:

   • Ephemeral infrastructure: Containers or pods may exist for seconds,
       making traditional monitoring difficult.

   • Distributed architectures: A single transaction may touch dozens of
       services, each with its own telemetry.

   • Unknown unknowns: You can’t monitor what you don’t expect or
       haven’t configured.

Real-world limitation:
A dashboard shows high latency, but doesn’t explain which microservice
caused the bottleneck or why it happened. Without deeper observability,
you're left guessing.
•••••• Key Insight: Monitoring is essential for system awareness, but not
sufficient for system understanding.
```

<sub>Source: 2/DevOps Shack _ Observability vs. Monitoring in DevOps</sub>

## 9. Future Trends and Recommendations

```text
As software systems become increasingly complex, observability and
monitoring must evolve to meet the demands of real-time, intelligent, and
automated DevOps environments. This section explores where the industry is
heading and how teams can prepare for what's next.
8.1 AI and ML in Observability
Artificial Intelligence and Machine Learning are transforming observability by
adding predictive and automated capabilities to traditional workflows.
•••••• Key Use Cases:

   • Anomaly Detection: Identify outliers in traffic, latency, and CPU usage
       before thresholds are breached.

   • Root Cause Analysis: ML models analyze logs/traces to pinpoint failure
       causes.

   • Auto-Remediation: Trigger automated actions (e.g., rollbacks, scaling)
       based on learned patterns.

•••••• Example: Datadog’s Watchdog uses machine learning to identify
performance regressions and notify teams automatically, reducing MTTR
drastically.

8.2 Shift from Reactive to Proactive DevOps
Modern observability empowers a shift-left approach — enabling teams to
surface performance and reliability issues earlier in the development lifecycle.
•••••• What This Looks Like:

   • Pre-deployment checks for baseline compliance (SLOs, security policies).
   • Observability in CI/CD to catch regressions before they hit users.
   • Proactive capacity planning based on usage trends.
✅ Tools supporting this shift:
   • Chaos Engineering frameworks like Litmus or Gremlin combined with

       observability dashboards.
   • Service Reliability tools that simulate traffic and test scaling.

8.3 Recommendations for Teams and Organizations
•••••• For Dev Teams:

   • Instrument everything that matters — not everything you can.
   • Learn to read traces like a stack trace.
   • Use observability for feature flag testing, A/B analysis, and perf

       optimization.
•••••• For Organizations:

   • Appoint an Observability Champion in each team.
   • Embed observability reviews in sprint planning and incident

       postmortems.
   • Standardize tooling around OpenTelemetry for long-term sustainability.
•••••• For Leadership:
   • Track business-impacting SLIs (e.g., checkout latency, user session

       errors).
   • Invest in developer observability training.
   • Treat observability as a competitive advantage, not just a cost center.
```

<sub>Source: 2/DevOps Shack _ Observability vs. Monitoring in DevOps</sub>

## 10. A spike in latency occurs. With observability, you trace the issue to a single downstream service, observe the deployment that caused it, and

```text
correlate it with error logs—all within minutes.
Benefit: Holistic visibility turns guesswork into actionable insight.

4.2 Ad-hoc Queries and Dynamic Exploration
Unlike monitoring, observability tools allow engineers to ask open-ended
questions about systems:

   • What changed before this latency spike?
   • Which service is causing cascading failures?
   • What’s the performance trend for user requests from Europe?
With platforms like Grafana, New Relic, Honeycomb, or OpenTelemetry:
   • You can build queries on the fly.
   • You don’t need to predefine everything.

   • The system supports exploratory debugging, crucial for unknown
       failures.

•••••• Insight: Observability empowers teams to investigate, not just react.

4.3 Benefits for Microservices and Cloud-Native Environments
Modern applications often consist of dozens (or hundreds) of microservices,
spread across containers and orchestrated by platforms like Kubernetes.
Observability is especially crucial in these environments because:

   • Traditional monitoring breaks down with frequent service changes.
   • Distributed tracing maps out request flow across services, making it

       easier to detect bottlenecks or dropped transactions.
   • Real-time debugging is possible even when infrastructure is transient.
Example: In a Kubernetes-based system, a user request passes through six
services. A trace shows one service causing a 3-second delay. Observability
tools let you instantly drill down into logs and metrics for just that service
instance.

✅ Summary: Observability enhances your ability to:
   • Debug complex issues quickly.
   • Gain real-time insights in dynamic environments.
   • Make confident, data-driven operational decisions.
```

<sub>Source: 2/DevOps Shack _ Observability vs. Monitoring in DevOps</sub>

## 11. 2 What is Observability?

```text
Observability, on the other hand, is a broader, systemic capability that enables
teams to understand the internal states of a system based on its external
outputs (like logs, metrics, and traces). It allows teams to:

   • Ask new questions about system behavior without predefining metrics.
   • Diagnose root causes in complex, distributed environments.
   • Gain insights into emergent issues that weren’t previously anticipated.
Key Differentiator: Observability doesn’t require you to know what to look for
in advance.

1.3 Why This Distinction Matters in DevOps
In modern DevOps environments—especially with microservices, cloud-native
architectures, and containerization—the complexity is too vast to monitor
every potential failure scenario. Here’s why understanding this distinction is
crucial:

   • Monitoring is proactive but rigid; it’s useful for known issues.
   • Observability is dynamic and flexible, supporting debugging of unknown

       failures.
   • Teams relying solely on monitoring often struggle with troubleshooting

       in production.
   • Observability improves Mean Time to Resolution (MTTR) and supports

       continuous delivery by increasing system transparency.
Takeaway: You need both—monitoring for visibility and alerting, and
observability for exploration and diagnosis.
```

<sub>Source: 2/DevOps Shack _ Observability vs. Monitoring in DevOps</sub>

## 12. Observability: Deep Insights and Root Cause Analysis

```text
While monitoring answers “What’s wrong?”, observability answers “Why is it
wrong?”. In dynamic and distributed DevOps environments, observability
provides the context-rich insights needed for rapid troubleshooting, deep root
cause analysis, and continuous improvement. This section highlights how
observability enables deeper system understanding and facilitates robust,
scalable operations.

4.1 Understanding System Behavior Holistically
Observability offers a comprehensive view of how different components in
your system interact. It allows DevOps teams to:

   • Correlate metrics, logs, and traces to reconstruct incidents.
   • Identify dependencies between services during real-time issues.
   • Explore anomalies without preconfigured thresholds or alerts.
```

<sub>Source: 2/DevOps Shack _ Observability vs. Monitoring in DevOps</sub>

## 13. Best Practices and Future Outlook

```text
• 8.1 Building an Observability-First Culture
   • 8.2 Combining Monitoring and Observability for Full Visibility
   • 8.3 Future Trends: AI/ML in Observability

1. Introduction to Observability and Monitoring

In the fast-paced world of DevOps, achieving reliability, performance, and rapid
issue resolution is critical. Two concepts central to these goals are Monitoring
and Observability. While often used interchangeably, they are fundamentally
different and serve complementary roles. This section lays the foundation by
defining each and explaining why the distinction is vital.
```

<sub>Source: 2/DevOps Shack _ Observability vs. Monitoring in DevOps</sub>

## 14. 1 What is Monitoring?

```text
Monitoring refers to the collection, analysis, and alerting of predefined
metrics to detect system performance issues or failures. It is typically:

   • Rule-based: You define what to monitor—like CPU usage, memory, or
       error rates.

   • Alert-driven: When a metric crosses a defined threshold, alerts are
       triggered.

   • Limited in scope: It answers "what is wrong" but often not "why it's
       wrong."

Example: Monitoring CPU usage on a server and triggering an alert if it exceeds
90% for over 5 minutes.
```

<sub>Source: 2/DevOps Shack _ Observability vs. Monitoring in DevOps</sub>

## 15. Use Cases in Real-World Scenarios

```text
• 7.1 Monitoring for SLA and Uptime Guarantees
• 7.2 Observability for Debugging Production Incidents
• 7.3 Hybrid Approaches in Large-Scale DevOps Environments
```

<sub>Source: 2/DevOps Shack _ Observability vs. Monitoring in DevOps</sub>

## 16. Introduction to Observability and Monitoring • 1.1 What is Monitoring?

```text
• 1.2 What is Observability?
• 1.3 Why This Distinction Matters in DevOps
```

<sub>Source: 2/DevOps Shack _ Observability vs. Monitoring in DevOps</sub>

## 17. Establish Monitoring and Alerts

```text
• ✅ Monitor system health with Prometheus, Grafana, CloudWatch, or Datadog
    • ✅ Set alerts for:

             o System failures
             o Backup failures
             o High latency or error rates
    • ✅ Ensure proactive detection to minimize downtime

NAVEEN R                                                                                     PAGE 36
```

<sub>Source: 2/devops-interview-part-04</sub>

## 18. Audit and Monitor Access

```text
• ✅ Enable logging and auditing of secret access
    • ✅ Detect unauthorized access or suspicious activity
```

<sub>Source: 2/devops-interview-part-04</sub>

## 19. What is Observability and how does it differ from Monitoring?

```text
Monitoring tells you when something is wrong (alerts on known failure modes).
 Observability lets you understand WHY it's wrong — enabling debugging of unknown
 failure modes. Observability has three pillars: Metrics (quantitative measurements —
 CPU, request rate, error rate), Logs (timestamped records of discrete events —
 application errors, audit trails), and Traces (end-to-end request flow across
 microservices — shows latency by service). AWS provides CloudWatch (metrics/logs),
 X-Ray (traces), and CloudWatch Container Insights, Application Insights, and
 ServiceLens for integrated observability.
```

<sub>Source: 300 aws questions; 300 devops ; devops interview; devops over all/300+ Devops scenario</sub>

## 20. How do you implement distributed tracing in a microservices architecture?

```text
Distributed tracing involves tracking requests as they flow through
         different services in a microservices architecture. To implement distributed
         tracing:

    • Instrument services: Add tracing libraries (e.g., OpenTelemetry, Jaeger) to each
         service.

    • Propagate trace context: Ensure that trace context (e.g., trace ID, span ID) is passed
         along with requests between services.

    • Collect and store traces: Use a tracing backend (e.g., Jaeger, Zipkin) to collect and
         store trace data.

    • Analyze and visualize traces: Use visualization tools (e.g., Grafana) to analyze traces
         and identify performance bottlenecks and dependencies.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 21. How do you use Grafana for visualizing metrics?

```text
Grafana is an open-source platform for monitoring and observability that
         allows users to create interactive and customizable dashboards. To use Grafana for
         visualizing metrics:

    • Install and configure Grafana: Set up Grafana and connect it to a data source (e.g.,
         Prometheus, InfluxDB).

    • Create dashboards: Use Grafana's intuitive interface to create dashboards and add
         panels for different metrics.

    • Query data: Use Grafana's query editor to fetch and visualize data from the
         connected data source.

    • Set up alerts: Configure alerting rules to notify you of critical conditions based on
         the visualized metrics.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 22. How do you implement end-to-end monitoring in a microservices architecture?

```text
Implementing end-to-end monitoring in a microservices architecture
         involves:

    • Instrumenting services: Adding monitoring agents or libraries to each microservice
         to collect metrics, logs, and traces.

    • Centralized monitoring: Aggregating monitoring data in a centralized system (e.g.,
         Prometheus, ELK stack) for analysis.

    • Distributed tracing: Using tracing tools (e.g., Jaeger, Zipkin) to track requests across
         services and identify performance bottlenecks.

    • Dashboards and alerts: Creating dashboards to visualize the health and
         performance of the entire system and setting up alerts for critical issues.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 23. How do you implement end-to-end monitoring in a

```text
microservices architecture?

Answer: Implementing end-to-end monitoring in a microservices architecture
involves:

• Instrumenting services: Adding monitoring agents or libraries to each microservice
    to collect metrics, logs, and traces.

• Centralized monitoring: Aggregating monitoring data in a centralized system (e.g.,
    Prometheus, ELK stack) for analysis.

• Distributed tracing: Using tracing tools (e.g., Jaeger, Zipkin) to track requests across
    services and identify performance bottlenecks.

• Dashboards and alerts: Creating dashboards to visualize the health and
    performance of the entire system and setting up alerts for critical issues.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 24. How do you implement log rotation and retention policies?

```text
Implementing log rotation and retention policies involves:

    • Log Rotation: Automatically archiving and compressing old log files to manage disk
         space. Tools like logrotate can be used to set up log rotation schedules.

    • Retention Policies: Defining how long logs should be retained before being deleted.
         Policies should comply with regulatory requirements and business needs.

    • Centralized Logging: Storing logs in a centralized location (e.g., ELK stack) for easy
         management and analysis.

    • Monitoring: Continuously monitoring log storage to ensure policies are enforced
         and storage limits are not exceeded.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 25. How do you use Prometheus for monitoring?

```text
To use Prometheus for monitoring:

- Install Prometheus: Set up the Prometheus server and configure it to scrape
metrics from targets.

- Instrument applications: Add Prometheus client libraries to applications to
expose metrics.

- Configure targets: Define scrape targets in the Prometheus configuration
file.

- Visualize data: Use Grafana or the Prometheus web UI to create dashboards
and visualize metrics.

- Set up alerts: Define alerting rules in Prometheus to notify you of critical
conditions.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 26. What are the benefits of using synthetic monitoring in DevOps?

```text
Synthetic monitoring involves simulating user interactions with an
         application to test its performance and availability. Benefits include:

    • Proactive detection: Identifies issues before real users are affected.
    • Baseline performance: Provides a baseline for application performance.
    • Continuous testing: Ensures the application is performing as expected 24/7.
    • SLA compliance: Helps meet service level agreements by monitoring uptime and

         performance.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 27. How do you use ELK stack for log management?

```text
To use ELK stack for log management:

        - Install ELK components: Set up Elasticsearch, Logstash, and Kibana.
        - Collect logs: Use Logstash or Beats to collect logs from applications and
        systems. - Store logs: Store the collected logs in Elasticsearch.

        - Visualize logs: Use Kibana to create dashboards and visualize log data.
        - Search and analyze: Use Kibana's query capabilities to search and analyze
        logs for troubleshooting and monitoring.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 28. What is the role of log aggregation in DevOps?

```text
Log aggregation involves collecting, centralizing, and storing logs
         from different sources (e.g., applications, servers) in a single location. This
         simplifies log management, enables comprehensive analysis, and helps
         identify and troubleshoot issues. Tools like ELK stack (Elasticsearch, Logstash,
         Kibana) are commonly used for log aggregation.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 29. What is the purpose of a service level agreement (SLA) in DevOps?

```text
A service level agreement (SLA) is a formal contract between a service
         provider and a customer that defines the expected level of service, including metrics
         such as uptime, performance, and response times. In DevOps, SLAs help ensure that
         services meet agreed-upon standards and provide a basis for measuring and
         reporting on service quality.
```

<sub>Source: 300 devops ; all devops interview; devops interview; devops over all/1785088563664; devops over all/300+ Devops scenario</sub>

## 30. How does alerting work in a monitoring system?

```text
Alerting in a monitoring system involves setting up rules that define
         when an alert should be triggered based on specific conditions (e.g., high CPU
         usage, low disk space). When these conditions are met, the system sends
         notifications to predefined channels (e.g., email, Slack) to inform the relevant
         team members.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 31. What is the role of Grafana in a monitoring stack?

```text
Grafana is a visualization and monitoring tool that allows users to
create interactive and customizable dashboards. In a monitoring stack,
Grafana integrates with data sources like Prometheus, Elasticsearch, and
InfluxDB to display real-time metrics and logs, providing insights into the
health and performance of applications and infrastructure.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 32. Explain the concept of synthetic transactions in monitoring.

```text
Synthetic transactions involve simulating user interactions with an
         application to test its functionality, performance, and availability. These
         transactions are scripted and executed at regular intervals to proactively
         monitor the application's behavior and detect issues before they impact real
         users.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 33. What is the role of observability in DevOps?

```text
Observability in DevOps involves collecting, analyzing, and visualizing
         data from applications and infrastructure to gain insights into their
         performance and behavior. It helps identify issues, optimize performance, and
         ensure the reliability of systems.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 34. What is Prometheus, and what are its main features?

```text
Prometheus is an open-source monitoring and alerting toolkit
         designed for reliability and scalability. Its main features include a multi-
         dimensional data model, flexible query language (PromQL), and integration
         with Grafana for visualization.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 35. Why is monitoring important in DevOps?

```text
Monitoring is crucial in DevOps to ensure the health, performance,
         and availability of applications and infrastructure. It helps detect issues early,
         reduce downtime, and improve user experience.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario; devops over all/Ace Your DevOps Interview</sub>

## 36. What is the ELK stack, and how is it used in DevOps?

```text
The ELK stack consists of Elasticsearch, Logstash, and Kibana. It is
         used for searching, analyzing, and visualizing log data in real-time, helping
         DevOps teams monitor and troubleshoot issues.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 37. Name some popular monitoring tools used in DevOps.

```text
Popular monitoring tools include Prometheus, Grafana, Nagios, and
         Datadog.
```

<sub>Source: 300 devops ; devops over all/300+ Devops scenario</sub>

## 38. 50 Production-Level DevOps Scenario Q&A | Muhammad Tayyab | linkedin.com/in/mtayyabsattar You're getting alert fatigue — dozens of pages a day, most not actionable. How do you fix the alerting strategy?

```text
Audit alerts and remove ones that don't require human action, consolidate related alerts,
set proper severity tiers so only true incidents page on-call at night, and tune thresholds
using historical data instead of guesswork. Route informational alerts to a
dashboard/Slack channel instead of paging.
```

<sub>Source: 50 real time production</sub>

## 39. How do you set up Prometheus and Grafana to monitor a Kubernetes-based production workload?

```text
Deploy the kube-prometheus-stack (Prometheus, Alertmanager, node-exporter,
kube-state-metrics) via Helm, scrape application metrics through a /metrics endpoint
using Prometheus annotations or ServiceMonitors, and build Grafana dashboards for
cluster health, pod resource usage, and app-level SLIs.
```

<sub>Source: 50 real time production</sub>

## 40. How would you implement centralized logging for microservices running across multiple servers/containers?

```text
Ship logs from every container/host to a central pipeline (Fluentd/Fluent Bit →
Elasticsearch/OpenSearch or a managed service like CloudWatch Logs/Loki), enforce
structured JSON logging with correlation/trace IDs, and build Kibana/Grafana views so
you can trace a single request across services.
```

<sub>Source: 50 real time production</sub>

## 41. Production is slow but no alerts fired. How do you improve your monitoring so this doesn't happen again?

```text
Move beyond basic uptime checks to SLO-based alerting on latency percentiles
(p95/p99), error rate, and saturation, not just 'is it up.' Add synthetic transaction
monitoring for critical user flows and make sure alert thresholds are based on real
historical baselines, not arbitrary numbers.
```

<sub>Source: 50 real time production</sub>

## 42. Your dashboards show CPU and memory are healthy, but users report the app is slow. What else do you check?

```text
Infra-level metrics don't show application-level bottlenecks. Check database query
latency, external API call times, connection pool exhaustion, GC pauses, and distributed
tracing (Jaeger/X-Ray) to pinpoint which downstream call is actually slow.
```

<sub>Source: 50 real time production</sub>

## 43. How do you set up custom alerts in Application Insights so that the EngiDock team gets notified when error rate exceeds 5% or response time exceeds 3 seconds?

```text
Use Azure Monitor Alert Rules connected to Application Insights metrics. Think of it as
  setting a smoke detector — define what "smoke" looks like (threshold), who to call (action
  group), and how sensitive the detector is (evaluation frequency).
  In Application Insights → Alerts → New Alert Rule, configure:

   Alert Rule Configuration for EngiDock:

       ALERT 1 — High Error Rate:
          Signal: Failed requests (percentage)
          Condition: > 5%
          Period: Last 5 minutes
          Frequency: Evaluate every 1 minute

       ALERT 2 — Slow Response:

          Signal: Server response time
          Condition: > 3000ms (p95)
          Period: Last 10 minutes
          Frequency: Evaluate every 2 minutes
          Action: PagerDuty webhook (P1 incident)

       ALERT 3 — Exception Spike:
          Signal: Exceptions (count)
          Condition: > 100 per 5 minutes (3x normal baseline)
          Dynamic Threshold: Anomaly detection (ML-based)
          Action: Teams channel notification

•••••• Memory Tip — Fire Alarm System: Alert rule = fire alarm sensor. Action group = phone numbers

 the alarm dials. Severity = how loud the alarm rings. You set the smoke level (threshold), Azure rings the
 bell automatically.
```

<sub>Source: Azure/Azure_Devops_Interview_Guide</sub>

## 44. Logging and Monitoring

```text
Prometheus
Page | 15

• prometheus – Open-source system monitoring and alerting toolkit o prometheus – Start Prometheus server (usually runs as a service in the background) o prometheus --config.file=<config_file> – Start Prometheus with a specific config file
Grafana • grafana-cli – Command-line interface for managing Grafana plugins o grafana-cli plugins install <plugin-name> – Install a plugin in Grafana
ELK Stack (Elasticsearch, Logstash, Kibana) • elasticsearch – Search engine for logging and data analytics o curl -XGET 'localhost:9200/_cluster/health?pretty' – Get cluster health status • logstash – Server-side data processing pipeline o logstash -f <config_file> – Run Logstash with the specified configuration file • kibana – Web interface for visualizing Elasticsearch data o Kibana is generally accessed through a web browser (http://localhost:5601)
Page | 16
```

<sub>Source: Essential Linux Commands for DevOps & Cloud Engineers; devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet ; devops over all/DevOps Cheat Sheet-3; devops over all/Devops Blueprint; devopscheatsheet; linux/Linux command </sub>

## 45. Monitoring, Logging, and Debugging

```text
● Kube-state-metrics: A simple service that listens to the
     Kubernetes API server and generates metrics about the state of the
     objects.

● Prometheus: An open-source system monitoring and alerting toolkit.
● Grafana: Open platform for beautiful analytics and monitoring

     (often used with Prometheus).
● ELK Stack: Elasticsearch, Logstash, and Kibana used for logging in

     Kubernetes.
● Kubernetes Dashboard: General-purpose web UI for Kubernetes

     clusters.
● Kubectl Debug: Tool for debugging pods.
● Heapster: Collects monitoring and performance metrics.
```

<sub>Source: Kubernetes/Kubernetes Complete Notes Cheat Sheet ; Kubernetes/Kubernetes Concepts</sub>

## 46. If metrics are missing, verify that the metrics server is running.

```text
Example:
       kubectl get pods -n kube-system | grep metrics-server

Error 16: Service Not Resolving DNS

Cause:
The DNS resolution within the cluster is not working.

Solution:

   1. Check the CoreDNS pod status.
       Example:
       kubectl get pods -n kube-system | grep coredns
```

<sub>Source: Kubernetes/100 kubernetes error solving solutions; Kubernetes/Kubernetes-2</sub>

## 47. What is the role of Prometheus in Kubernetes monitoring?

```text
o Answer: Prometheus is a popular open-source monitoring system that
                  scrapes metrics from configured targets (like Kubernetes components,
                  nodes, and applications) and stores them in a time-series database. It's
                  often used with Grafana for dashboards and alerts.

VI. Advanced Topics and Troubleshooting Scenarios
```

<sub>Source: Kubernetes/Kubernetes_1; Kubernetes/kubernets_interview</sub>

## 48. Alert Fatigue

```text
• Why it happens: Too many false/duplicate alerts.
• How to fix: Tune thresholds, add deduplication, categorize alerts by severity.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 49. Indexing Issues (ELK/Databases)

```text
• Why it happens: Missing indexes, unoptimized queries.
• How to fix: Add indexes, optimize queries, archive old data.
```

<sub>Source: Kubernetes/Kubernetes_scenerioa_questions; cloud_computing/Common Production Issue Q&A</sub>

## 50. Which monitoring tools are commonly used in production environments?

```text
• Prometheus — the de facto standard for Kubernetes metrics collection (pull-based,
         PromQL), almost always paired with the Prometheus Operator/kube-prometheus-
         stack for cluster deployment.

   • Grafana — visualization/dashboarding layer, typically on top of Prometheus, Loki, and
         other data sources.

   • Alertmanager — routes and deduplicates Prometheus alerts to Slack, PagerDuty,
         Opsgenie, email, etc.

   • Loki — log aggregation designed to integrate tightly with Prometheus/Grafana (label-
         based indexing, cheaper than full-text log indexes).

   • Elastic Stack (Elasticsearch/OpenSearch, Logstash/Fluentd/Fluent Bit, Kibana)
         — widely used for centralized logging and full-text search.

   • Jaeger / Tempo / Zipkin — distributed tracing backends, typically fed via
         OpenTelemetry instrumentation.

   • OpenTelemetry (OTel) — the emerging vendor-neutral standard for instrumenting
         applications to emit metrics, logs, and traces consistently.

   • Datadog, New Relic, Dynatrace, Splunk — commercial, all-in-one observability
         platforms combining metrics/logs/traces/APM with less operational overhead than
         self-hosting the above.

   • kube-state-metrics / node-exporter / cAdvisor — the standard exporters that
         expose Kubernetes object state and node/container resource usage as Prometheus
         metrics.

OpenShift bundles a built-in monitoring stack (Prometheus/Alertmanager/Grafana/Thanos
via the Cluster Monitoring Operator) and an optional Logging and Distributed Tracing
operator built on the same open-source tools above.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 51. What is the difference between metrics, logs, and traces?

```text
These are the three classic “pillars of observability,” each answering a different question:

   • Metrics — numeric, time-series measurements aggregated over time (CPU %, request
         rate, error count). Cheap to store and query at scale, great for dashboards, trending, and
         alerting (“is something wrong right now, and how bad”), but low cardinality/detail —
         they tell you that something is wrong, not why.

   • Logs — discrete, timestamped event records (often unstructured or semi-structured
         text/JSON) emitted by applications and infrastructure. Rich in detail for a specific event,
         useful for root-cause investigation, but expensive to store/search at high volume and
         harder to correlate across many services without structure/correlation IDs.

   • Traces — represent the path of a single request as it flows across multiple
         services/components, broken into timed “spans” showing where time was spent and
         where errors occurred. Essential in microservice/distributed architectures to answer
         “which specific downstream call made this particular request slow or fail,” which
         neither metrics nor logs alone can easily show.

In practice they’re complementary: a metric-based alert tells you something is degraded, logs
and traces let you drill into why, and modern observability platforms (correlated via
trace/request IDs) let you pivot directly from a metric spike to the relevant logs and traces.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 52. What metrics should monitoring systems collect?

```text
• Infrastructure/node-level: CPU, memory, disk I/O and capacity, network
         throughput/errors, node condition (Ready/DiskPressure/MemoryPressure).

   • Kubernetes object-level: Pod restarts, Pod/container status
         (Running/Pending/CrashLoopBackOff), resource requests vs. limits vs. actual usage,
         scheduler failures, node/Pod counts, PVC capacity.

   • Application/service-level (the “RED” method): Rate (requests/sec), Errors (error
         rate), Duration (latency, typically p50/p95/p99).

   • System resource (“USE” method): Utilization, Saturation, Errors — for every
         resource (CPU, memory, disk, network).

   • Business/SLO metrics: success rate against defined Service Level Objectives, error
         budgets — tying technical health to user-facing reliability commitments.

   • Control-plane health (for cluster operators): API Server latency/error rate, etcd leader
         changes and write latency, scheduler/controller-manager queue depth, admission
         webhook latency.

   • Dependency metrics: database connection pool saturation, queue depth, downstream
         service latency/error rates.

Good practice is to pick metrics that map to actionable alerts — every alert should correspond
to something an on-call engineer can meaningfully investigate or remediate, avoiding alert
fatigue from purely informational metrics.
```

<sub>Source: Kubernetes/kubernets_openshift_devops; Kubernetes/openshift </sub>

## 53. What are the main benefits of Nagios?

```text
Nagios is open source software to monitor systems, networks and infrastructure. The main benefits of Nagios are as follows:
         I. Monitor : DevOps can configure Nagios to monitor IT infrastructure components, system metrics and
               network protocols.
        II. Alert : Nagios will send alerts when a critical component in infrastructure fails.

       III. Response : DevOps acknowledges alerts and takes corrective actions.
       IV. Report : Periodically Nagios can publish/send reports on outages, events and SLAs etc.
        V. Maintenance: During maintenance windows, we can also disable alerts.
       VI. Planning : Based on past data, Nagios helps in infrastructure planning and upgrades.
```

<sub>Source: adavance interview questions; quetions </sub>

## 54. What are the popular DevOps tools that you use?

```text
We use following tools for work in DevOps:

         I. Jenkins : This is an open source automation server used as a continuous integration tool. We can build,
               deploy and run automated tests with Jenkins.

        II. GIT : It is a version control tool used for tracking changes in files and software.
       III. Docker : This is a popular tool for containerization of services. It is very useful in Cloud based deployments.
       IV. Nagios : We use Nagios for monitoring of IT infrastructure.
        V. Splunk : This is a powerful tool for log search as well as monitoring production systems.
       VI. Puppet : We use Puppet to automate our DevOps work so that it is reusable.
```

<sub>Source: adavance interview questions; quetions </sub>

## 55. What are the main features of Nagios?

```text
Some of the main features of Nagios are as follows:
         I. Visibility : Nagios provides a centralized view of the entire IT infrastructure.
        II. Monitoring : We can monitor all the mission critical infrastructure components with Nagios.

       III. Proactive Planning : With Capacity Planning and Trending we can proactively plan to scale up or scale down
               the infrastructure.

       IV. Extendable : Nagios is extendable to a third party tools in APIs.
        V. Multi-tenant : Nagios supports multi-tenants architecture.
```

<sub>Source: adavance interview questions; quetions </sub>

## 56. What is a Passive check in Nagios?

```text
In Nagios, we can monitor hosts and services by active checks. In addition, Nagios also supports Passive checks that are
initiated by external applications.
The results of Passive checks are submitted to Nagios. There are two main use cases of Passive checks:

         I. We use Passive checks to monitor asynchronous services that do not give positive result with Active checks at
               regular intervals of time.

        II. We can use Passive checks to monitor services or applications that are located behind a firewall.
```

<sub>Source: adavance interview questions; quetions </sub>

## 57. What is State Stalking in Nagios?

```text
State Stalking is a very useful feature. Though all the users do not use it all the time, it is very helpful when we want to
investigate an issue.
In State Stalking, we can enable stalking on a host. Nagios will monitor the state of the host very carefully and it will log any
changes in the state.
By this we can identify what changes might be causing an issue on the host.
```

<sub>Source: adavance interview questions; quetions </sub>

## 58. How do you monitor the health of a system in production?

```text
I track key metrics like CPU, memory, disk, response times, error rates, and throughput, run uptime checks against
real application endpoints rather than shallow pings, continuously review logs for warnings and errors, set
threshold-based alerts to get notified in real time, and keep dashboards that show overall system health at a glance.

          KEY POINTS TO MENTION
          • Key metrics, uptime checks, log review, threshold alerts, dashboards
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 59. Can you explain the ELK stack and how you've used it?

```text
Elasticsearch stores and searches large volumes of log data, Logstash collects and processes logs from different
sources before shipping them to Elasticsearch, and Kibana provides the visualization and search interface on top.
I've used it to aggregate logs across microservices, filtering and formatting them in Logstash, then building Kibana
dashboards to monitor error rates, latency, and overall service health.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 60. How do you set up alerts for monitoring systems?

```text
Prometheus rules define thresholds -- CPU usage above 80%, for example -- routed through Alertmanager to the
right channel. I set threshold-based alerts for response time and error rate, custom application-specific alerts for
things like failed transactions, Kubernetes readiness/liveness probes to catch unhealthy services, and Grafana's own
alerting for anything visualized there.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 61. What tools have you used for monitoring?

```text
Prometheus for time-series metric collection and PromQL querying, Grafana for visualizing those metrics through
dashboards, Alertmanager paired with Prometheus for routing alerts to Slack or email, the ELK stack for log
aggregation and analysis, and the Prometheus Operator specifically for Kubernetes cluster monitoring.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 62. How would you handle logging in Linux?

```text
System logs live in /var/log/, managed with rsyslog or syslog for centralized logging, journalctl for viewing and filtering
logs on systemd-based systems, logrotate for rotating and compressing large log files, and integration with a stack
like ELK or Grafana Loki for real-time log visualization and analysis at scale.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 63. How can you implement monitoring in Azure DevOps?

```text
Azure Monitor and Application Insights provide the monitoring layer -- setting up alerts for failures or performance
degradation, giving a unified view of applications, infrastructure, and networks, with Application Insights specifically
focused on application performance and user behavior.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 64. How do you use Python to monitor server health in DevOps?

```text
The psutil library gives direct access to CPU and memory usage -- psutil.cpu_percent() and psutil.virtual_memory() --
which I can extend to push those metrics into Prometheus or Grafana for ongoing monitoring rather than just a
one-off check.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 65. How do you use Python for log monitoring in DevOps?

```text
Reading and filtering log files directly in Python, or integrating with a stack like ELK for larger scale, lets me search
for patterns like "ERROR" and trigger alerts through Slack or email notifications when specific patterns show up.
```

<sub>Source: all devops interview; devops over all/1785088563664</sub>

## 66. Differentiate Basic and Detailed monitoring in cloud watch?

```text
Basic Monitoring: Basic monitoring sends data points to Amazon cloud watch every five minutes for
a limited number of preselected metrics at no charge.

Detailed Monitoring: Detailed monitoring sends data points to amazon CloudWatch every minute and
allows data aggregation for an additional charge.
```

<sub>Source: aws/250awsinterview; aws/AWS-2</sub>

## 67. Which service helps with real-time monitoring and alerts?

```text
Firewall Manager

✅ B) GuardDuty
```

<sub>Source: aws/AWS Interview Guide (Practical + Scenario Based) </sub>

## 68. There is 99.99% SLA(Service Level Agreement) for temporary storage.

```text
True
False
Ans: False
```

<sub>Source: aws/AWS Interview Questions & Answers</sub>

## 69. What is a Kibana Space?

```text
A tenant-like isolation unit in Kibana. Each Space has its own dashboards, visualizations, and

a saved searches. Used to separate different teams or projects in a shared Kibana instance.
m Q329. What is the Elastic Agent?
Ver A unified agent that replaces individual Beats agents. Managed centrally via Fleet Server in
d Kibana. One agent handles logs, metrics, security events, and more.
vin Q330. What is Elasticsearch ingest pipeline?
Ar A set of processors applied to documents before indexing. Similar to Logstash filters but
by executed inside Elasticsearch — grok, date, rename, remove, convert processors.
ed Q331. What is Elasticsearch's _cat API?
Prepar A human-readable API for cluster monitoring.

curl "localhost:9200/_cat/indices?v" # List all indices

curl "localhost:9200/_cat/nodes?v"                # Node status
curl "localhost:9200/_cat/health?v"               # Cluster health
```

<sub>Source: devops interview</sub>

## 70. What is metric cardinality?

```text
The number of unique label combinations for a metric. High cardinality (millions of unique values

a like user IDs as labels) causes memory issues and slow queries. Avoid high-cardinality labels.
m Q296. What is Grafana's $__interval variable?
Ver A built-in variable that Grafana calculates based on the dashboard time range and panel width.
d Used in rate() or increase() to automatically adjust the time window for the display resolution.
vin Q297. What is a Grafana Panel?
Ar A single visualization element in a dashboard (graph, stat, table, gauge, heatmap). Each panel has
by its own query, display settings, and thresholds.
ed Q298. What is Grafana's Explore mode?
par An ad-hoc query interface for troubleshooting — run one-off queries without creating a
Pre dashboard. Supports metrics (Prometheus), logs (Loki), and traces (Tempo) in the same view.
```

<sub>Source: devops interview</sub>

## 71. What is PagerDuty?

```text
An on-call management and incident response platform. Routes alerts to the correct on-call

a engineer, manages escalations, tracks incident history, and generates on-call schedules.
m Q497. What is the USE method?
Ver A resource analysis methodology by Brendan Gregg: Utilization, Saturation, Errors. For every
d resource (CPU, memory, disk, network), check these three metrics to identify bottlenecks.
vin Q498. What is the RED method?
Ar A service-level methodology: Rate (requests per second), Errors (failed requests per
by second), Duration (latency distribution). Applied to every service endpoint for health monitoring.
ed Q499. What is Datadog?
par A comprehensive SaaS monitoring platform covering infrastructure metrics, APM, logs, synthetics,
Pre and security. All-in-one alternative to self-managed Prometheus + Grafana + ELK stacks.
```

<sub>Source: devops interview</sub>

## 72. What is MTBF (Mean Time Between Failures)?

```text
a Average time between failures. Increased by improving reliability, adding redundancy, and

thorough testing.

erm Q490. What is toil in SRE?
d V Manual, repetitive, automatable operational work that scales with service growth. SRE teams aim
in to keep toil below 50% of their time, spending the rest on engineering to eliminate it.
Arv Q491. What is a blameless postmortem?
by A postmortem that focuses on system and process failures, not individual blame. The goal is
d learning and improvement, not punishment. Psychological safety is essential for honest reporting.
are Q492. What is synthetic monitoring?
Prep Proactive monitoring using scripted user journeys to test application functionality from external

locations. Detects issues before real users encounter them. Tools: Grafana k6 Cloud, Pingdom,
Datadog Synthetics.
```

<sub>Source: devops interview</sub>

## 73. What is Prometheus federation?

```text
a

m A hierarchical setup where one Prometheus server scrapes metrics from another. Used in large
er deployments to aggregate metrics from multiple Prometheus instances.
d V Q278. What is Prometheus remote write?
vin Allows Prometheus to forward metrics to a remote storage system (Thanos, Cortex,
Ar VictoriaMetrics) for long-term retention beyond the local TSDB retention period.
by Q279. What is Thanos?
ed A highly available Prometheus setup with long-term storage. Adds global query view across
ar multiple Prometheus instances, unlimited retention via object storage (S3), and downsampling.
Prep Q280. What is Cortex / Mimir?

Horizontally scalable, highly available Prometheus-as-a-service. Grafana Mimir is the open-source
successor to Cortex. Used when a single Prometheus instance isn't sufficient.
```

<sub>Source: devops interview</sub>

## 74. What is Kibana Lens?

```text
a A drag-and-drop visualization builder in Kibana. Suggests chart types based on the data you

select. Faster for building dashboards than the older visualization editor.

Verm Q322. What is Elasticsearch cross-cluster search (CCS)?
d Allows querying indices on remote Elasticsearch clusters from a local cluster. Used for searching
in across multiple environments or regions without merging clusters.
Arv Q323. What is curator for Elasticsearch?
by A command-line tool (now largely replaced by ILM) for managing Elasticsearch indices —
d deleting old indices, taking snapshots, closing cold indices.
are Q324. What is an Elasticsearch snapshot?
Prep A point-in-time backup of indices stored in a repository (S3, GCS, Azure Blob). Used for disaster

recovery and migrating data between clusters.
```

<sub>Source: devops interview</sub>

## 75. What is Prometheus recording rules?

```text
a

Pre-computes expensive PromQL expressions and saves results as new metrics. Speeds up

Verm dashboard loading and reduces query load.

- record: job:http_requests:rate5m

 ind expr: sum by (job) (rate(http_requests_total[5m]))
rv Q285. What is Alertmanager deduplication?
by A Alertmanager groups identical alerts from multiple Prometheus instances and sends only one
d notification. Prevents alert storms when multiple instances detect the same issue.
are Q286. What is a Grafana data source?
Prep A connection to a metrics backend (Prometheus, CloudWatch, Elasticsearch, InfluxDB). One

Grafana instance can display data from multiple data sources in the same dashboard.
```

<sub>Source: devops interview</sub>

## 76. What is a Kibana Dashboard?

```text
ind A collection of visualizations (charts, tables, maps, metrics) pinned to a shared time range. Used
rv for operational monitoring and business intelligence.
by A Q316. What is the Beats family of log shippers?
d Lightweight data shippers: Filebeat (logs), Metricbeat (system metrics), Packetbeat (network data),
re Auditbeat (audit data), Heartbeat (uptime monitoring). Written in Go, minimal resource footprint.
Prepa Q317. What is Elasticsearch Hot-Warm architecture?

Hot nodes have fast SSDs for recent, frequently queried data. Warm nodes have cheaper HDDs
for older data. ILM automatically moves indices from hot to warm based on age or size.
```

<sub>Source: devops interview</sub>

## 77. What are the three pillars of observability?

```text
a

m Metrics: numeric measurements over time (CPU, request rate, error rate). Logs: event records
er with context (structured JSON logs). Traces: end-to-end journey of a request through multiple
V services.
ind Q483. What is SRE (Site Reliability Engineering)?
Arv A discipline applying software engineering principles to infrastructure operations. Core concepts:
by SLI/SLO/SLA, error budgets, toil reduction, blameless postmortems.
d Q484. What is an SLI (Service Level Indicator)?
are A quantitative measure of service behavior: request latency, error rate, availability, throughput.
Prep The raw metric you measure.
```

<sub>Source: 100devopsinterview; devops interview</sub>

## 78. What is Elasticsearch mapping?

```text
Defines how fields in a document are stored and indexed — field data types (text, keyword, date,

d integer), analyzers, and index settings. Similar to a database schema.
rvin Q309. What is the difference between text and keyword field types?
by A text is analyzed (tokenized, lowercased) — used for full-text search. keyword is not analyzed —
used for exact matching, aggregations, and sorting.

red Q310. What is an Elasticsearch template?
epa Defines settings and mappings applied automatically to indices matching a pattern. Used to
Pr enforce consistent mapping for time-series indices like logs-*.
```

<sub>Source: devops interview</sub>

## 79. What is Grafana's alerting evaluation interval?

```text
Verm How frequently Grafana evaluates alert rules. A 1-minute interval means the alert condition is

checked every 60 seconds. Shorter intervals = faster detection but higher load.

ind Q303. What is topk() in PromQL?
by Arv Returns the K time series with the highest values.

topk(5, sum by (pod) (rate(http_requests_total[5m])))

d # Top 5 pods by request rate
pare Q304. What is label_replace() in PromQL?
Pre Adds or modifies labels on a metric result using regex.

label_replace(up, "host", "$1", "instance", "([^:]+):.*")
# Extracts hostname from "hostname:port" instance label
```

<sub>Source: devops interview</sub>

## 80. If breaking change was applied: run the rollback script (Liquibase rollback, Flyway

```text
ind undo). 3) Last resort: restore from pre-migration snapshot. Lesson: always test migrations
   v on a production-size staging copy first.
by Ar Q558. Your Prometheus alerts are firing constantly (alert fatigue). How do you fix it?
1.      Audit alerts — remove ones nobody acts on. 2) Increase for: duration on flapping alerts.

        ed 3) Add inhibition rules. 4) Group related alerts. 5) Route low-severity to Slack, critical to
        ar PagerDuty. 6) Add runbook links to every alert. Goal: every alert should be actionable and
        Prep have a documented response.
```

<sub>Source: devops interview</sub>

## 81. How do you silence an alert in Alertmanager?

```text
Create a Silence with matchers for the alert labels. The silence inhibits notifications for a defined
time period — useful during planned maintenance.

amtool silence add alertname="HighCPU" instance="web-01" --duration=2h --
comment="Planned maintenance"
```

<sub>Source: devops interview</sub>

## 82. What is New Relic?

```text
An observability platform offering APM, distributed tracing, infrastructure monitoring, and
synthetic monitoring as a SaaS solution. Strong .NET and Java monitoring capabilities.

SECTION 15: PRODUCTION PIPELINE ·
    ADDITIONAL TOOLS (20 Questions)
```

<sub>Source: devops interview</sub>

## 83. What is an Elasticsearch shard?

```text
A single Lucene instance that holds a subset of an index's documents. Primary shards handle
                                                                     a
writes; replica shards provide redundancy and read scalability.  Verm
```

<sub>Source: devops interview</sub>

## 84. What is the difference between Logstash and Fluentd?

```text
Logstash: JVM-based, rich plugin ecosystem, higher resource usage. Fluentd: written in Ruby/C,
lower memory footprint, better for Kubernetes (Fluentbit is even lighter). Both support multiple
inputs, filters, and outputs.
```

<sub>Source: devops interview</sub>

## 85. What is the Grafana Unified Alerting system?

```text
A centralized alerting engine in Grafana 8+ that consolidates alerts from multiple data sources
(Prometheus, CloudWatch, etc.) into a single pane with notification routing.

                                  a
```

<sub>Source: devops interview</sub>

## 86. What is Grafana's transformations feature?

```text
Post-processing steps applied to query results before visualization — merge queries, filter rows,
calculate new fields, rename columns. No additional query needed.

SECTION 8: ELK STACK (30 Questions)
```

<sub>Source: devops interview</sub>

## 87. What is Index Lifecycle Management (ILM) in Elasticsearch?

```text
Automates the lifecycle of indices through phases: Hot (active writes), Warm (reduced resources),
Cold (infrequent access), Frozen (compressed, searchable), Delete. Saves significant storage costs.
```

<sub>Source: devops interview</sub>

## 88. What is log correlation in ELK?

```text
Linking logs, metrics, and traces using a common trace ID. When a request generates an error,
you can jump from Kibana (logs) to Grafana (metrics) to Jaeger (traces) using the same
correlation ID.
```

<sub>Source: devops interview</sub>

## 89. What is Elasticsearch refresh_interval?

```text
How often Elasticsearch refreshes the index to make new documents searchable. Default: 1
second. Setting it higher (e.g., 30s) during bulk indexing dramatically improves write throughput.
```

<sub>Source: devops interview</sub>

## 90. What is OpenTelemetry?

```text
A CNCF project providing a standardized API, SDK, and tooling for collecting metrics, logs, and
traces. Vendor-neutral — instrument once, send to any backend (Jaeger, Grafana, Datadog).
```

<sub>Source: devops interview</sub>

## 91. What is a Prometheus exporter?

```text
A translator that converts an application's metrics format into Prometheus exposition format.
Examples: node_exporter (OS metrics), mysqld_exporter (MySQL), redis_exporter (Redis).
```

<sub>Source: devops interview</sub>

## 92. What is Grafana Loki?

```text
A horizontally scalable log aggregation system inspired by Prometheus. Uses labels for indexing
(not full-text indexing), making it much cheaper than Elasticsearch for log storage.
```

<sub>Source: devops interview</sub>

## 93. What is an Elasticsearch index?

```text
A collection of documents with similar characteristics stored in Elasticsearch — equivalent to a
database table. Documents are JSON objects. An index is distributed across shards.
```

<sub>Source: devops interview</sub>

## 94. What is Grafana OnCall?

```text
An on-call management solution (part of the Grafana stack). Manages on-call schedules,
escalation policies, and alert routing — integrates with PagerDuty, Slack, and phone calls.
```

<sub>Source: devops interview</sub>

## 95. What is a Kibana Watcher (formerly Alerting)?

```text
A scheduled job that queries Elasticsearch and triggers actions (email, webhook, Slack) when
conditions are met. Example: alert when error count exceeds 100 in 5 minutes.
```

<sub>Source: devops interview</sub>

## 96. What is Jaeger?

```text
An open-source distributed tracing platform. Collects traces, visualizes request flows through
microservices, identifies bottlenecks and failures. CNCF graduated project.
```

<sub>Source: devops interview</sub>

## 97. What is Elasticsearch doc_values?

```text
An on-disk data structure for efficient aggregations and sorting. Enabled by default for most field
types. Disabling saves space but prevents aggregations on that field.
```

<sub>Source: devops interview</sub>

## 98. What is Elasticsearch's _bulk API?

```text
a

Allows indexing, updating, or deleting multiple documents in a single API request — much more

Verm efficient than individual requests for high-volume log ingestion.
```

<sub>Source: devops interview</sub>

## 99. What is Grafana Tempo?

```text
A distributed tracing backend by Grafana Labs. Stores traces from Jaeger, Zipkin, or
OpenTelemetry. Integrates with Loki and Prometheus for correlated observability.
```

<sub>Source: devops interview</sub>

## 100. What is real user monitoring (RUM)?

```text
Collecting performance data from actual user browsers/devices. Captures real-world performance
(not synthetic) including slow networks and diverse devices.
```

<sub>Source: devops interview</sub>

## 101. What is Elasticsearch fielddata?

```text
In-memory data structure for aggregations on text fields (analyzed). Very memory-intensive —
prefer keyword fields for aggregations instead.
```

<sub>Source: devops interview</sub>

## 102. What is the scrape_timeout in Prometheus?

```text
How long Prometheus waits for a scrape response before considering it failed. Must be less
than scrape_interval. Default: 10s.
```

<sub>Source: devops interview</sub>

## 103. What is the Kibana Query Language (KQL)?

```text
A simplified query syntax for searching in Kibana. Example: status: 500 AND service: "api"
AND @timestamp > "now-1h".
```

<sub>Source: devops interview</sub>

## 104. What is an SLO (Service Level Objective)?

```text
A target value for an SLI. Example: "P99 latency < 200ms for 99.9% of requests over a rolling 30-
day window."
```

<sub>Source: devops interview</sub>

## 105. How does OpenTelemetry help with observability?

```text
o Provides unified telemetry (logs, metrics, traces) across services.
14. Security Best Practices in DevOps
```

<sub>Source: devops over all/1785088617045</sub>

## 106. What are SLAs, SLOs, and SLIs?

```text
o SLA: Service Level Agreement
o SLO: Service Level Objective
o SLI: Service Level Indicator
```

<sub>Source: devops over all/1785088617045</sub>

## 107. What is the difference between tracing and logging?

```text
o Logging captures discrete events; tracing follows a request's lifecycle.
```

<sub>Source: devops over all/1785088617045</sub>

## 108. What is observability?

```text
The ability to measure system health via logs, metrics, and traces.
```

<sub>Source: devops over all/1785088617045</sub>

## 109. What is PromQL in Prometheus?

```text
o A query language for fetching Prometheus metrics.
```

<sub>Source: devops over all/1785088617045</sub>

## 110. How do you set up alerts in Grafana?

```text
Create thresholds on panels, integrate with Slack, email, or PagerDuty.

✅ Monitoring section complete.

SECTION 7: AWS Cloud Services
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 111. What is Prometheus and why is it used?

```text
Open-source metrics-based monitoring system.
Pulls metrics from targets via HTTP.
Stores data in time-series database.
```

<sub>Source: devops over all/1785088617045; devops over all/Ace Your DevOps Interview</sub>

## 112. How does Prometheus architecture work?

```text
Server: Scrapes and stores metrics.
Exporters: Collect metrics (e.g., node_exporter).
Alertmanager: Sends alerts.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 113. What is Grafana?

```text
Visualization tool for Prometheus, InfluxDB, Elasticsearch.
Creates dashboards and alerts.
```

<sub>Source: devops over all/1785088617045; devops over all/Ace Your DevOps Interview</sub>

## 114. Explain ELK Stack.

```text
Elasticsearch: Stores logs.
Logstash: Collects & processes logs.
Kibana: Visualization UI.
```

<sub>Source: devops over all/1785088617045; devops over all/Ace Your DevOps Interview</sub>

## 115. Difference between push and pull metrics in Prometheus?

```text
Pull: Prometheus scrapes targets.
Push: Targets send metrics to Pushgateway (rare case).
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 116. What are blackbox and whitebox monitoring?

```text
Blackbox: Tests from outside (ping, HTTP).
Whitebox: Internal metrics.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 117. How do you secure Prometheus and Grafana?

```text
Enable TLS and authentication.
Use RBAC in Grafana.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 118. How do you monitor logs in microservices?

```text
Use centralized logging with ELK or Loki.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 119. What is a Prometheus Alert Rule?

```text
Defines conditions for alerts.
```

<sub>Source: devops over all/Ace Your DevOps Interview</sub>

## 120. Monitoring Application Logs

```text
● Tail logs using tail -f equivalent in Python: python import time def tail_f(file): file.seek(0, 2) # Move to the end of the file while True: line = file.readline() if not line: time.sleep(0.1) # Sleep briefly continue print(line) with open('app.log', 'r') as log_file: tail_f(log_file)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 121. Log Aggregation with ELK Stack

```text
● Sending logs to Elasticsearch: python from elasticsearch import Elasticsearch es = Elasticsearch(['http://localhost:9200']) log = {'level': 'info', 'message': 'This is a log message'} es.index(index='logs', body=log)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 122. Error Monitoring with Sentry

```text
● Sending error reports to Sentry: python

import sentry_sdk
sentry_sdk.init('your_sentry_dsn')
def divide(a, b): return a / b
try: divide(1, 0)
except ZeroDivisionError as e: sentry_sdk.capture_exception(e)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 123. Working with Prometheus Metrics

```text
● Scraping and parsing Prometheus metrics: python import requests response = requests.get('http://localhost:9090/metrics') metrics = response.text.splitlines() for metric in metrics: print(metric)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devopscheatsheet</sub>

## 124. Click **Save Alert**

```text
# Configure Slack Alerts in Grafana
1. **Grafana → Alerting → Notification Channels**
2. Click **Add New Channel**
3. Select **Slack**, enter **Webhook URL**
4. Click **Save & Test**

ELK Stack (Elasticsearch, Logstash, Kibana)

1. Elasticsearch Commands

Elasticsearch CLI Commands

elasticsearch --version          # Check Elasticsearch version

systemctl start elasticsearch    # Start Elasticsearch

systemctl stop elasticsearch     # Stop Elasticsearch

systemctl restart elasticsearch  # Restart Elasticsearch

systemctl enable elasticsearch   # Enable Elasticsearch on boot

curl -X GET "http://localhost:9200" # Check Elasticsearch status

curl -X GET "http://localhost:9200/_cluster/health?pretty" # Cluster health

curl -X GET "http://localhost:9200/_cat/nodes?v" # List cluster nodes

curl -X GET "http://localhost:9200/_cat/indices?v" # List all indices

curl -X DELETE "http://localhost:9200/index_name" # Delete an index

Index Management
curl -X PUT "http://localhost:9200/index_name" # Create an index
curl -X GET "http://localhost:9200/index_name/_search?pretty" # Search index
curl -X PUT "http://localhost:9200/index_name/_doc/1" -H "Content-Type:
application/json" -d '{"name": "DevOps"}' # Insert a document
curl -X GET "http://localhost:9200/index_name/_doc/1?pretty" # Retrieve a
document
curl -X DELETE "http://localhost:9200/index_name/_doc/1" # Delete a document

Elasticsearch Query Examples

curl -X GET "http://localhost:9200/index_name/_search?q=name:DevOps&pretty"
# Search for "DevOps"

curl -X GET "http://localhost:9200/index_name/_search" -H "Content-Type:
application/json" -d '{ "query": { "match": { "name": "DevOps" } } }' # Query
using JSON

curl -X GET "http://localhost:9200/index_name/_search?pretty" -H "Content-Type:
application/json" -d '{ "size": 10, "query": { "match_all": {} } }' # Get all
documents

2. Logstash Commands

Logstash CLI Commands

logstash --version          # Check Logstash version

logstash -f /etc/logstash/logstash.conf # Start Logstash with a config file

systemctl start logstash    # Start Logstash

systemctl stop logstash     # Stop Logstash

systemctl restart logstash  # Restart Logstash

systemctl enable logstash   # Enable Logstash on boot

Sample Logstash Configuration (logstash.conf)
yaml
input {
file {

   path => "/var/log/syslog"
   start_position => "beginning"
 }
}

filter {
 grok {
   match => { "message" => "%{SYSLOGTIMESTAMP:timestamp}
%{HOSTNAME:host} %{DATA:process}: %{GREEDYDATA:log_message}" }
 }
}

output {
 elasticsearch {
   hosts => ["http://localhost:9200"]
   index => "logstash-logs"
 }
 stdout { codec => rubydebug }
}

3. Kibana Commands

Kibana CLI Commands

kibana --version          # Check Kibana version

systemctl start kibana    # Start Kibana

systemctl stop kibana     # Stop Kibana

systemctl restart kibana  # Restart Kibana

systemctl enable kibana   # Enable Kibana on boot

Kibana API Commands
curl -X GET "http://localhost:5601/api/status" -H "kbn-xsrf: true" # Check Kibana
status
curl -X GET "http://localhost:5601/api/spaces/space" -H "kbn-xsrf: true" # List all
Kibana spaces

Kibana Dashboard Import Example
curl -X POST "http://localhost:5601/api/saved_objects/_import" -H "kbn-xsrf:
true" --form file=@dashboard.ndjson

4. Integrating ELK Stack

1. Configure Elasticsearch in Kibana

   ● Go to Kibana → Management → Stack Management → Data Views
   ● Click Create Data View
   ● Set Index Pattern as logstash-*
   ● Click Save

2. Configuring Logstash to Send Logs to Elasticsearch
   ● Open /etc/logstash/logstash.conf
   ● Ensure the output points to Elasticsearch:

yaml
output {
 elasticsearch {

   hosts => ["http://localhost:9200"]
   index => "logstash-logs"
 }
}

   ● Restart Logstash:
systemctl restart logstash

3. Visualizing Logs in Kibana
   ● Go to Kibana → Discover
   ● Select logstash-* Data View
   ● Apply Filters & View Logs

5. ELK Stack Monitoring
Monitor Elasticsearch Cluster Health
curl -X GET "http://localhost:9200/_cluster/health?pretty"

curl -X GET "http://localhost:9200/_cat/nodes?v"
curl -X GET "http://localhost:9200/_cat/indices?v"

Monitor Logstash Logs
tail -f /var/log/logstash/logstash-plain.log
journalctl -u logstash -f

Monitor Kibana Logs
tail -f /var/log/kibana/kibana.log
journalctl -u kibana -f

Datadog
# Datadog Agent Installation (Linux)
DD_API_KEY=your_api_key bash -c "$(curl -L
https://s3.amazonaws.com/dd-agent/scripts/install_script.sh)"

# Enable Log Monitoring
sudo nano /etc/datadog-agent/datadog.yaml
logs_enabled: true
systemctl restart datadog-agent

# Datadog Agent CLI Commands

datadog-agent version              # Check Datadog agent version

datadog-agent status               # Check Datadog agent status

datadog-agent check <integration>  # Run a specific check (e.g.,
`datadog-agent check cpu`)

datadog-agent flare                # Gather logs and configuration for
troubleshooting

systemctl start datadog-agent      # Start Datadog agent

systemctl stop datadog-agent       # Stop Datadog agent

systemctl restart datadog-agent    # Restart Datadog agent

systemctl enable datadog-agent     # Enable Datadog agent on boot

# Metric Queries

avg:system.cpu.user{*}             # CPU usage

top(avg:system.disk.used{*}, 5, 'mean') # Top 5 disk users

# Datadog API Commands

curl -X GET "https://api.datadoghq.com/api/v1/metrics" -H "DD-API-KEY:
<API_KEY>" # List all metrics

curl -X POST "https://api.datadoghq.com/api/v1/series" \

   -H "DD-API-KEY: <API_KEY>" \
   -H "Content-Type: application/json" \
   --data '{ "series": [{ "metric": "custom.metric", "points": [[1633000000, 10]],
"type": "gauge", "tags": ["env:prod"] }] }' # Submit a custom metric

# Datadog Configuration (/etc/datadog-agent/datadog.yaml)
api_key: "<YOUR_API_KEY>"
site: "datadoghq.com"
logs_enabled: true

apm_config:
 enabled: true

# Datadog Log Collection Setup
sudo nano /etc/datadog-agent/datadog.yaml
logs_enabled: true
systemctl restart datadog-agent

# Monitor Logs in Datadog UI
# 1. Go to Datadog → Logs → Live Tail
# 2. Filter logs by service, environment, or host

# Datadog Monitoring Commands

datadog-agent configcheck        # Check configuration validity

datadog-agent hostname           # Get the hostname recognized by Datadog

datadog-agent health             # Check agent health

# Datadog Kubernetes Agent Installation

kubectl create secret generic datadog-secret
--from-literal=api-key=<YOUR_API_KEY>

kubectl apply -f
https://raw.githubusercontent.com/DataDog/datadog-agent/main/Dockerfiles/manif
ests/agent.yaml

# Datadog Kubernetes Monitoring

kubectl get pods -n datadog      # List Datadog agent pods

kubectl logs -n datadog <pod-name> # Check logs of a Datadog agent pod

kubectl describe pod <pod-name> -n datadog # Describe Datadog agent pod

# Datadog Integrations for DevOps
datadog-agent integration install -t docker # Install Docker integration
datadog-agent integration install -t kubernetes # Install Kubernetes integration
datadog-agent integration install -t aws # Install AWS integration
datadog-agent integration install -t prometheus # Install Prometheus integration

datadog-agent integration install -t jenkins # Install Jenkins integration
datadog-agent integration install -t gitlab # Install GitLab integration

# Datadog Log Collection for Docker
docker run -d --name datadog-agent \
 -e DD_API_KEY=<YOUR_API_KEY> \
 -e DD_LOGS_ENABLED=true \
 -e DD_CONTAINER_EXCLUDE="name:datadog-agent" \
 -v /var/run/docker.sock:/var/run/docker.sock:ro \
 -v /proc/:/host/proc/:ro \
 -v /sys/fs/cgroup/:/host/sys/fs/cgroup:ro \
 datadog/agent

# Datadog APM (Application Performance Monitoring)

datadog-agent trace-agent status  # Check trace agent status

datadog-agent trace-agent config  # Show trace agent configuration

datadog-agent trace-agent restart # Restart the trace agent

# Datadog CI/CD Monitoring
curl -X POST "https://api.datadoghq.com/api/v1/series" \

   -H "DD-API-KEY: <API_KEY>" \

   -H "Content-Type: application/json" \
   --data '{ "series": [{ "metric": "ci.pipeline.duration", "points": [[1633000000,
30]], "type": "gauge", "tags": ["pipeline:deploy"] }] }' # Track CI/CD pipeline
duration

# Datadog Synthetic Monitoring (API Tests)
curl -X POST "https://api.datadoghq.com/api/v1/synthetics/tests" \

   -H "DD-API-KEY: <API_KEY>" \
   -H "Content-Type: application/json" \
   --data '{

     "config": { "request": { "method": "GET", "url": "https://example.com" },
"assertions": [{ "operator": "is", "type": "statusCode", "target": 200 }] },

     "locations": ["aws:us-east-1"],
     "message": "Website should be reachable",
     "name": "Website Availability Test",
     "options": { "monitor_options": { "renotify_interval": 0 } },
     "tags": ["env:prod"],
     "type": "api"
   }'

# Datadog Dashboard & Alerts
# Create a new dashboard

curl -X POST "https://api.datadoghq.com/api/v1/dashboard" \
   -H "Content-Type: application/json" \
   -H "DD-API-KEY: <API_KEY>" \
   --data '{
      "title": "DevOps Dashboard",
      "widgets": [
         {
            "definition": {
               "type": "timeseries",
               "requests": [
                  { "q": "avg:system.cpu.user{*}" }
               ]
            }
         }
      ]
   }'

# Create an alert
curl -X POST "https://api.datadoghq.com/api/v1/monitor" \

   -H "Content-Type: application/json" \
   -H "DD-API-KEY: <API_KEY>" \

   --data '{
      "name": "High CPU Usage",
      "type": "query alert",
      "query": "avg(last_5m):avg:system.cpu.user{*} > 80",
      "message": "CPU usage is too high!",
      "tags": ["env:prod"]

   }'

# Datadog Incident Management
curl -X POST "https://api.datadoghq.com/api/v1/incidents" \

   -H "Content-Type: application/json" \
   -H "DD-API-KEY: <API_KEY>" \
   --data '{

     "data": {
      "type": "incidents",
      "attributes": {
        "title": "Production Outage",
        "customer_impact_scope": "global",
        "customer_impact_duration": 30,
        "severity": "critical",
        "state": "active",

    "commander": "DevOps Team"
   }
 }
}'

New Relic
Install New Relic Agent
For Linux Servers
curl -Ls https://download.newrelic.com/install/newrelic-cli/scripts/install.sh |
newrelic install

   ● Query Logs & Metrics
NRQL Queries (New Relic Query Language)

SELECT average(cpuPercent) FROM SystemSample SINCE 30 minutes ago
SELECT count(*) FROM Transaction WHERE appName = 'my-app'

New Relic Agent CLI Commands

newrelic-daemon -v                # Check New Relic agent version

systemctl start newrelic-infra    # Start New Relic infrastructure agent

systemctl stop newrelic-infra     # Stop New Relic infrastructure agent

systemctl restart newrelic-infra  # Restart New Relic infrastructure agent

systemctl enable newrelic-infra   # Enable agent on boot

journalctl -u newrelic-infra -f  # View New Relic agent logs

New Relic API Commands

curl -X GET "https://api.newrelic.com/v2/applications.json" -H
"X-Api-Key:<API_KEY>" -H "Content-Type: application/json" # List all
applications

curl -X GET "https://api.newrelic.com/v2/servers.json" -H
"X-Api-Key:<API_KEY>" # List monitored servers

curl -X POST
"https://api.newrelic.com/v2/applications/<APP_ID>/deployments.json" -H
"X-Api-Key:<API_KEY>" -H "Content-Type: application/json" -d '{
"deployment": { "revision": "1.0.1", "description": "New deployment", "user":
"DevOps Team" } }' # Record a deployment

New Relic Configuration (/etc/newrelic-infra.yml)
license_key: "<YOUR_LICENSE_KEY>"
log_file: /var/log/newrelic-infra.log
custom_attributes:
 environment: production

New Relic Log Monitoring Setup
   1. Enable Log Forwarding

Edit /etc/newrelic-infra.yml:
logs:

enabled: true
include:
 - /var/log/syslog
 - /var/log/nginx/access.log

Restart the agent:
systemctl restart newrelic-infra

2. View Logs in New Relic UI
       ○ Go to New Relic → Logs
       ○ Filter logs by application, environment, or tags

New Relic Monitoring Commands

newrelic-infra --status           # Check agent status

newrelic-infra --test           
...
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 125. Disk Usage Monitoring and Alerts (Email Notification)

```text
Introduction: This script monitors disk usage and sends an alert via email if the
disk usage exceeds a specified threshold. It helps in proactive monitoring of disk
space.
#!/bin/bash

# Disk usage threshold
THRESHOLD=80

# Get current disk usage percentage
DISK_USAGE=$(df / | grep / | awk '{ print $5 }' | sed 's/%//g')

# Check if disk usage exceeds threshold
if [ $DISK_USAGE -gt $THRESHOLD ]; then
 echo "Disk usage is above threshold: $DISK_USAGE%" | mail -s "Disk Usage
fi
```

<sub>Source: devops over all/DevOps Cheat Sheet-3</sub>

## 126. Using sentry_sdk for Monitoring

```text
● Integrate Sentry for error tracking:

    python

    import sentry_sdk

    sentry_sdk.init("YOUR_SENTRY_DSN")

    try:
       # Your code that may throw an exception

       1/0
    except Exception as e:

       sentry_sdk.capture_exception(e)
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 127. Using psutil for System Monitoring

```text
● Retrieve system metrics such as CPU and memory usage:

    python

    import psutil

    print("CPU Usage:", psutil.cpu_percent(interval=1), "%")
    print("Memory Usage:", psutil.virtual_memory().percent, "%")
```

<sub>Source: devops over all/DevOps Cheat Sheet; devops over all/DevOps Cheat Sheet-3; devopscheatsheet</sub>

## 128. Observability Setup

```text
• Logs: Loki
• Metrics: Prometheus
• Traces: Jaeger

  Visualize everything in Grafana.
```

<sub>Source: devops over all/Devops Blueprint</sub>

## 129. how to log tags for logging driver?

```text
We have to use tag option
þÿ d o c k e r r u n l o g - d r i v e r = f l u e n t d l o g - o p t f l u e n t d - a d d r e s s = m y h o s t . l o c a l : 2 4 2
```

<sub>Source: docker/docker q</sub>

## 130. How would you alert the team about failed builds or system outages?

```text
• Slack/Email Integration: Use the Slack Notification Plugin or Email-ext Plugin for
         alerts.

    • Prometheus Alerts: Define alert rules in Prometheus and route them via
         Alertmanager.

    • Custom Scripts: Trigger webhooks to tools like PagerDuty.
Example Alerting in Pipeline:
post {
 failure {

  slackSend channel: '#alerts', message: "Build ${env.BUILD_NUMBER} failed:
${env.BUILD_URL}"

  emailext body: "Check logs: ${env.BUILD_URL}", subject: 'Build Failure', to:
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 131. Monitoring s Logging Q: How do you monitor Jenkins pipeline performance?

```text
• Use the Prometheus Plugin to expose metrics (e.g., build duration, queue length).
    • Visualize in Grafana with dashboards.
    • Log aggregation via ELK Stack or OpenTelemetry (OTel):
stage('Logs') {
 steps {
  sh 'docker logs my-container | tee app.log'
  otelSendLogs(file: 'app.log')
 }
}
```

<sub>Source: jenkins/Jenkins QCA For 3 – 4 Years Exp.pdf</sub>

## 132. Grafana: No data source found

```text
DESCRIPTION  A Grafana dashboard panel cannot load because the configured data source is
ROOT CAUSE   missing or unreachable.
CAUSE
SOLUTION     Grafana queries data sources by name or UID; a missing or misconfigured data
             source returns no data or an error.

             Data source deleted, Prometheus/InfluxDB unreachable, or dashboard imported
             without matching data source.

                 • Add data source: Configuration > Data Sources
                 • Verify data source URL is reachable from Grafana
                 • Re-link panels to correct data source
                 • Export/import dashboard with data source variables
```

<sub>Source: linux_troubleshoot</sub>

## 133. Elasticsearch: master_not_discovered_exception

```text
DESCRIPTION  An Elasticsearch node cannot discover a master node, causing cluster health to
ROOT CAUSE   be RED.
CAUSE
SOLUTION     Elasticsearch requires a quorum of master-eligible nodes to elect a master; if
             quorum is not met, the cluster is inoperative.

             Not enough master-eligible nodes online, split-brain, or network partition.

                 • Check cluster state: GET /_cluster/health
                 • Review discovery config: cluster.initial_master_nodes
                 • Verify minimum_master_nodes (ES 6): (N/2)+1
                 • Ensure network connectivity between nodes
                 • Restart down nodes
```

<sub>Source: linux_troubleshoot</sub>

## 134. Prometheus: many-to-many matching not allowed

```text
DESCRIPTION  A PromQL query fails because a binary operation would result in a many-to-many
ROOT CAUSE   label match.
CAUSE
SOLUTION     PromQL binary operations require one-to-one or many-to-one matching; many-to-
             many is ambiguous and disallowed.

             Missing group_left/group_right modifier, or wrong label set in on() clause.

                 • Add group_left: metric1 * on(instance) group_left(job) metric2
                 • Specify matching labels explicitly with on()
                 • Review cardinality of both sides of operation
                 • Use without() to exclude non-matching labels
```

<sub>Source: linux_troubleshoot</sub>

## 135. Monitoring (Prometheus / Grafana)

```text
Turning metrics into real SLOs, not just dashboards

curl localhost:9090/metrics             BASIC
up{job="api"}
                                       Check that a service is exposing metrics correctly
                                       PromQL: basic service health / target-up check

                                       INTERMEDIATE

rate(http_requests_total[5m])          PromQL: request rate averaged over 5 minutes

rate(container_cpu_usage_seconds_tota  PromQL: container CPU usage trend
l[1m])

                                       EXPERT

histogram_quantile(0.95, rate(http_re  PromQL: p95 latency for SLO tracking
quest_duration_seconds_bucket[5m]))

amtool silence add                     Silence a known alert during planned maintenance
alertname=HighMemory --duration=2h

curl -H "Authorization: Bearer $TOKEN" Programmatically manage Grafana dashboards via API
grafana/api/dashboards/uid/<uid>

                       Keep Building.

Commands are muscle memory — the real skill is knowing which one to reach for, and why. Practice
                              these in a sandbox before you need them in production.

                Connect with me for more DevOps content, project breakdowns, and production war stories.

Muhammad Tayyab · DevOps                                                                   Page 9
```

<sub>Source: real time devops commands</sub>

## 136. How do you set up monitoring and alerting for a production Kubernetes cluster?

```text
Category: Technical — Monitoring / Observability
I implement the full observability stack: metrics (Prometheus + Grafana), logs (ELK/Loki), and
traces (Jaeger/OpenTelemetry).

- Deploy kube-prometheus-stack via Helm for Prometheus + Grafana + AlertManager
- Configure ServiceMonitors for application metrics scraping
- Set up AlertManager with PagerDuty/Slack routing rules
- ELK: Fluent Bit as DaemonSet to ship container logs to Elasticsearch; Kibana for visualization

Sample Prometheus alert rule:

            groups:

- name: pod-alerts

               rules:

- alert: PodCrashLooping

                   expr: rate(kube_pod_container_status_restarts_total[5m]) > 0
                   for: 5m
                   labels:

                       severity: critical
                   annotations:

                       summary: 'Pod {{ $labels.pod }} is crash looping'

Real-Time Example: Set up full Prometheus+Grafana+ELK stack for a 200-node AKS cluster.
Created 15 custom dashboards. Configured tiered AlertManager routing — P1 alerts hit
PagerDuty, P2 goes to Slack. MTTR dropped from 45 minutes to 12 minutes after rollout.
```

<sub>Source: top20devopsquestions</sub>

