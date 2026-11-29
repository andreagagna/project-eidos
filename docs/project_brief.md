# Project Eidos and its practice projects

Eidos is a self-paced data engineering project for 2026–2028. Its aim is to develop the judgment to design a data system, explain why it behaves as it does, and revise a choice when the evidence changes. Eidos keeps the learning roadmap and a record of what the learner can demonstrate. Implementation and practice live in the projects below.

## Scope and roadmap

The four pillars are **Foundations & Craft**, **Data Systems & Infrastructure**, **Streaming & Scalability**, and **Intelligence & Lifecycle Integration**. Year 1 develops the first three through four ordered stages. Each stage has a checkpoint tied to work the learner can inspect. Reading, implementation, and review can take place in different weeks. [Year 1 roadmap](year1_plan.md)

| Year 1 stage | Reading resources | Planned work and checkpoint |
| --- | --- | --- |
| Craft & Flow | *The Pragmatic Programmer* and *Accelerate* | **A01 — Engineering Ethos & CI Metrics.** Document a change that improved maintainability. Trace one change through delivery and choose a useful CI/CD measure. |
| Systems & Warehousing | *Fundamentals of Data Engineering* and *The Data Warehouse Toolkit* | **A02 — Energy Flex Operator Hourly Power.** Trace a reading into the report. Reproduce each operator's rows as of each cutoff after a replacement and a retroactive handover. |
| Distributed Processing | *Designing Data-Intensive Applications* and *Spark: The Definitive Guide* | **A03 — Spark & Kafka Integration Demo, batch component.** Build a Spark pipeline and use a replay test to check its recovery behavior. |
| Streaming Integration | *Kafka: The Definitive Guide*, with *Streaming Systems* as an optional follow-up | **A03, streaming component.** Extend the pipeline with Kafka ingestion and an orchestration DAG. Choose a sink (Exasol is optional). Defend the design against a freshness target and record how it recovers from interruption. |

The YAML plan records books, checkpoints, planned artifacts, and links to learning evidence. A small Python CLI reads it with PyYAML. Its `summary` command shows evidence and reading progress, and `list-books` lists the reading resources. For implementation details, pair the readings with the documentation for the runtime in use. [Growth plan](../data_engineering_growth_plan.yaml) · [Tracker](../growth_tracker.py) · [Apache Spark documentation](https://spark.apache.org/documentation/)

## Learning method

1. **Choose a question.** Start with the current reading or a decision from a project. Write down the assumption behind your choice and what you expect to observe.
2. **Test the choice.** Use a small implementation, query, measurement, or design review. Compare the result with your prediction and explain a discrepancy or trade-off.
3. **Keep the evidence where the work lives.** When a result demonstrates a skill, add its link and a one-sentence claim to Eidos. Use the short review to capture what you decided, what tested it, and what would change your mind. [Review template](review_template.md)
4. **Leave a place to resume.** End a session with the next page, question, or command. Return to the stage checkpoint when you have evidence for its question.

## Workspace capability map

| Discipline | Where to practice and what to demonstrate |
| --- | --- |
| Data engineering | Energy Flex is the active build this quarter. Reproduce the DuckDB report and recover it after interruption. If time permits, compare the same fixture and recovery test in local Spark and Delta. [Frontier Lab](https://github.com/andreagagna/data-engineeering-frontier-lab) |
| Software engineering and delivery | Use Spending's CLI and data contracts for interface design, and Cinema Monitor's scheduled runner fix for a delivery trace. [Cinema Monitor fix](https://github.com/andreagagna/cinema-monitor/pull/2) |
| Machine learning | Draw on prior segmentation pipeline experience. Revisit forecasting when a target role warrants it and historical inputs can be reconstructed as of prediction time. |
| Applied AI and evaluation | CineSieve is a candidate for the following quarter. Compare a corrected title-matching baseline with model suggestions on held-out titles, including false matches and abstentions. |

Keep company-specific prompts, timed attempts, and examiner feedback in the private Data Engineering Interview Practice repository. Frontier Lab also hosts standalone exercises that use its capstone fixtures. When a result supports a checkpoint, link the specific commit, run, or decision from Eidos and say what it demonstrates. [Data Engineering Interview Practice (private)](https://github.com/andreagagna/data-engineering-interview-practice)
