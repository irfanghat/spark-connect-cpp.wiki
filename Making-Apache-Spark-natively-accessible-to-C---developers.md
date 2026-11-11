# Spark Connect C++

A **C++ client for Apache Spark** via **Spark Connect**, enabling C++ applications to execute Spark SQL workloads against remote Spark clusters without requiring JVM dependencies.

Spark Connect introduced a **decoupled client–server architecture** for Apache Spark, where client applications construct logical query plans that are executed remotely by a Spark server. This project delivers an **idiomatic, high-performance C++ interface** for building and submitting Spark queries, with efficient **Apache Arrow–based columnar data exchange** over gRPC.

The library is intended for environments where:

* Native C++ integration is required
* High-throughput data movement is necessary
* Tight control over memory and system resources is important
* Existing performance-critical C++ systems need to integrate with Spark

**Status:** *Work in Progress*

![Architecture Diagram](https://github.com/irfanghat/spark-connect-cpp/blob/branch-4.1-dev/docs/ARCHITECTURE_DIAGRAM.png?raw=true)


## Design Goals

* Native-first Spark integration for C++ ecosystems
* ~~Efficient Arrow-based columnar data transfer~~ _Spark 4.x.x^ will natively support Arrow.._
* Clear separation between client logic and remote Spark execution
* Compatibility with evolving Spark Connect protocols
* Compatibility with Spark versions **3.x.x** - **4.x.x**
* Predictable performance characteristics suitable for production systems
* Minimal runtime dependencies outside standard native infrastructure


## Use Cases

### Native Data Producers and High-Throughput Pipelines

Enable C++ services to run Spark workfloads.

### Integration with Legacy, Industrial, and Scientific Systems

Connect existing C++ infrastructure such as Industrial Control Systems, Financial Engines, Robotics Platforms, HPC pipelines, or Scientific Instrumentation directly to Spark for large-scale analytics.

### AI/ML and Inference Pipelines

Run high-speed inference using native libraries (e.g., TensorRT, ONNX Runtime, CUDA pipelines) and stream features, embeddings, or predictions into Spark for downstream analytics, feature engineering, and training workflows (Distributed ML).

### Distributed Graph Processing

Run Distributed Graph Algorithms at scale with [GraphFrames](https://graphframes.io/) natively.

### Interactive Analytics Clients

Develop native dashboards, monitoring tools, and backend services that execute Spark SQL queries through Spark Connect with minimal client-side overhead.

### Edge Gateways and Data Aggregation Services (IOT)

Use C++ aggregation services or gateway nodes to collect telemetry from distributed environments and forward metrics to remote Spark clusters for processing.


## When Should You need to use the C++ Client?

The Spark Connect C++ client is **not a replacement** for Python or Scala Spark APIs. Instead, it enables Spark integration in environments where native execution, performance constraints, or system-level integration are required.

### Use the C++ Client When

* You are integrating Spark into an existing **C++ application or platform**
* Your environment cannot depend on a **JVM runtime**
* You are building **high-performance ingestion or producer services**
* You require integration with:

  * HPC systems
  * Scientific Computing pipelines
  * Robotics or Industrial Platforms
  * Embedded gateways or Native backend services

* You run **AI/ML inference pipelines** in C++ and need to forward structured outputs into Spark (Most common use case)
* You are implementing Proprietary Data Connectors or Binary Protocols

Running a sample application:

```cpp
#include <spark_connect_cpp/session.h>

int main()
{
    auto spark = &SparkSession::builder()
                     .master("sc://localhost")
                     .appName("demo")
                     .getOrCreate();

    auto df = spark->sql("SELECT 1 AS id");

    df.show();
}
```

Compile the sample application:

```sh
g++ src/main.cpp $(pkg-config --cflags --libs spark_connect_cpp) -o spark_app
```

Run the sample application:

```sh
./spark_app
```

**Output:**

```
+----------------------+
| id                   |
+----------------------+
| 1                    |
+----------------------+
```

For detailed development setup instructions, see:

* [Setup Guide](/docs/SETUP.md)
* [API Reference](/docs/API_REFERENCE.md)