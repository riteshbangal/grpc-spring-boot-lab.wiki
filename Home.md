<html><head></head><body><h1>gRPC Spring Boot Lab</h1><blockquote><p>A diagram-first learning project for understanding gRPC with Spring Boot—from Protocol Buffers and unary RPCs to production-oriented patterns.</p></blockquote><p><a href="https://github.com/riteshbangal/grpc-spring-boot-lab">View Repository</a> · [[Learning Roadmap]] · [[Project Architecture]]</p><h2>Learning Path</h2><pre><code class="language-mermaid">flowchart TD
    A[Protocol Buffers] --&gt; B[HTTP/2 Fundamentals]
    B --&gt; C[gRPC Fundamentals]
    C --&gt; D[Unary RPC]
    D --&gt; E[Streaming RPC]
    E --&gt; F[Production Patterns]
</code></pre><h2>Project Architecture</h2><pre><code class="language-mermaid">flowchart LR
    Client[grpc-client] --&gt;|Generated stubs| Contracts[grpc-contracts]
    Server[grpc-server] --&gt;|Generated base classes| Contracts
    Client --&gt;|gRPC over HTTP/2| Server
</code></pre>
Module | Responsibility
-- | --
grpc-contracts | .proto contracts and generated Java classes
grpc-server | Spring Boot gRPC service implementations
grpc-client | Spring Boot client and generated-stub usage

<h2>Current Status</h2><p>🚧 <strong>Phase 1 — Project foundation</strong></p><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Maven multi-module structure</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Shared Protobuf contracts</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Spring Boot gRPC server</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Spring Boot gRPC client</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> First unary RPC</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Automated build and tests</p></li></ul><h2>Technology Baseline</h2><ul><li><p>Java 17</p></li><li><p>Maven 3.9+</p></li><li><p>Spring Boot</p></li><li><p>Official Spring gRPC</p></li><li><p>Protocol Buffers</p></li><li><p>JUnit 5</p></li><li><p>Mermaid diagrams</p></li></ul><h2>Planned Production Simulation</h2><p>Future phases will explore:</p><ul><li><p>Deadlines, cancellation and metadata</p></li><li><p>Error handling and validation</p></li><li><p>Interceptors and authentication</p></li><li><p>TLS and mutual TLS</p></li><li><p>Retries, resilience and load balancing</p></li><li><p>Metrics, logging and distributed tracing</p></li><li><p>Performance and throughput testing</p></li><li><p>Docker and Kubernetes deployment concepts</p></li></ul><h2>Quick Start</h2><p>After the Phase 1 project structure is committed:</p><pre><code class="language-bash">./mvnw clean verify
</code></pre><p>Run the server:</p><pre><code class="language-bash">./mvnw -pl grpc-server spring-boot:run
</code></pre><p>Run the client in another terminal:</p><pre><code class="language-bash">./mvnw -pl grpc-client spring-boot:run
</code></pre><h2>Project Philosophy</h2><blockquote><p>Learn one concept at a time, visualize how it works, implement it, test it, and then move toward production.</p></blockquote></body></html># gRPC Spring Boot Lab

> A diagram-first learning project for understanding gRPC with Spring Boot—from Protocol Buffers and unary RPCs to production-oriented patterns.

[[View Repository](https://github.com/riteshbangal/grpc-spring-boot-lab)](https://github.com/riteshbangal/grpc-spring-boot-lab) · [[Learning Roadmap]] · [[Project Architecture]]

## Learning Path

```mermaid
flowchart TD
    A[Protocol Buffers] --> B[HTTP/2 Fundamentals]
    B --> C[gRPC Fundamentals]
    C --> D[Unary RPC]
    D --> E[Streaming RPC]
    E --> F[Production Patterns]
```

## Project Architecture

```mermaid
flowchart LR
    Client[grpc-client] -->|Generated stubs| Contracts[grpc-contracts]
    Server[grpc-server] -->|Generated base classes| Contracts
    Client -->|gRPC over HTTP/2| Server
```

| Module           | Responsibility                                |
| ---------------- | --------------------------------------------- |
| `grpc-contracts` | `.proto` contracts and generated Java classes |
| `grpc-server`    | Spring Boot gRPC service implementations      |
| `grpc-client`    | Spring Boot client and generated-stub usage   |

## Concept Notes

The Wiki uses diagrams, small comparison tables, and concise revision notes.

* [[Protocol Buffers]]
* [[HTTP 1.1 vs HTTP 2]]
* [[REST vs gRPC]]
* [[gRPC Communication Types]]
* [[Latency vs Throughput]]
* [[Project Architecture]]

## gRPC Communication Types

| Type                    | Request | Response |
| ----------------------- | ------: | -------: |
| Unary RPC               |     One |      One |
| Server streaming        |     One |   Stream |
| Client streaming        |  Stream |      One |
| Bidirectional streaming |  Stream |   Stream |

## Current Status

🚧 **Phase 1 — Project foundation**

* [ ] Maven multi-module structure
* [ ] Shared Protobuf contracts
* [ ] Spring Boot gRPC server
* [ ] Spring Boot gRPC client
* [ ] First unary RPC
* [ ] Automated build and tests

## Technology Baseline

* Java 17
* Maven 3.9+
* Spring Boot
* Official Spring gRPC
* Protocol Buffers
* JUnit 5
* Mermaid diagrams

## Planned Production Simulation

Future phases will explore:

* Deadlines, cancellation and metadata
* Error handling and validation
* Interceptors and authentication
* TLS and mutual TLS
* Retries, resilience and load balancing
* Metrics, logging and distributed tracing
* Performance and throughput testing
* Docker and Kubernetes deployment concepts

## Quick Start

After the Phase 1 project structure is committed:

```bash
./mvnw clean verify
```

Run the server:

```bash
./mvnw -pl grpc-server spring-boot:run
```

Run the client in another terminal:

```bash
./mvnw -pl grpc-client spring-boot:run
```

## Project Philosophy

> Learn one concept at a time, visualize how it works, implement it, test it, and then move toward production.