# How Would You Scale Your Projects for Production? — HLD Answers

This is an important system design question for your DHL Associate Trainee interview because it tests whether you can move beyond building an application that works locally and think about making it **reliable, scalable, secure, maintainable and production-ready**.

We'll cover all three projects:

1. FAQ Chatbot — FastAPI, LangChain, Ollama, ChromaDB.
    
2. Jewellery Web Catalog — React, TypeScript, Supabase, Google Drive, Gold Price API.
    
3. Full-Stack Blog Ecosystem — React, Spring Boot, Redis, JWT.
    

For each project, we'll cover:

- Existing architecture and its limitations.
    
- Production-ready high-level architecture.
    
- Request/data flow.
    
- Database design and scaling.
    
- Caching, load balancing and horizontal scaling.
    
- Fault tolerance and security.
    
- Bottlenecks and trade-offs.
    
- A structured interview answer.
    

**Important:** These are proposed production architectures, not claims that your existing projects already implement these components.

---

# 1. FAQ Chatbot — Scaling a RAG-Based Application

## 1.1 First, Understand the Scaling Problem

Your existing project allows users to upload PDFs, CSVs and websites and ask questions based on their content.

At a small scale, this works reasonably well.

However, imagine the following scenario:

- 10,000 registered users.
    
- 1,000 concurrent users.
    
- Each user uploads multiple documents.
    
- Users ask questions simultaneously.
    
- Documents can be very large.
    
- LLM inference is computationally expensive.
    

Now we encounter several bottlenecks.

|Component|Potential Bottleneck|
|---|---|
|FastAPI|Too many simultaneous requests|
|Document processing|Large files consume CPU and memory|
|Embedding generation|Computationally expensive|
|ChromaDB|Large-scale indexing and concurrent retrieval|
|Ollama / Llama|GPU/CPU inference capacity|
|Network|Large document uploads and responses|

The most important insight is that **document ingestion and question answering should not happen synchronously in the same request pipeline.**

We should separate these two workflows.

## 1.2 Proposed Production Architecture

```mermaid
flowchart TB
    U[Users] --> CDN[CDN]
    CDN --> LB[Load Balancer / API Gateway]

    LB --> API[FastAPI Instances]

    API --> AUTH[Authentication Service]
    API --> META[(PostgreSQL)]
    API --> OBJ[(Object Storage)]
    API --> Q[Message Queue]

    Q --> W[Document Processing Workers]
    W --> OBJ
    W --> EMB[Embedding Model]
    EMB --> VDB[(Vector Database)]
    W --> META

    API --> RET[Retrieval Service]
    RET --> VDB
    RET --> CACHE[(Redis Cache)]
    RET --> LLM[LLM Inference Service]
    LLM --> RET
    RET --> API
    API --> U
```

The architecture introduces separate services for ingestion, retrieval and inference.

Let's understand why.

### Component 1: Load Balancer and API Gateway

Instead of having one FastAPI instance handling every request, deploy multiple instances.

```
                    Users
                      |
                Load Balancer
                 /    |    \
                /     |     \
             API 1   API 2   API 3
```

**Why?**

Suppose one FastAPI instance can comfortably handle 100 concurrent lightweight API requests.

If we have three instances, we can distribute requests across them.

The load balancer distributes incoming traffic using strategies such as:

- Round Robin.
    
- Least Connections.
    
- Weighted Round Robin.
    

It also performs health checks and avoids routing traffic to unhealthy instances.

The API gateway can additionally handle:

- Authentication.
    
- Rate limiting.
    
- Request validation.
    
- Routing.
    
- API versioning.
    

An important point: FastAPI instances should remain stateless. We shouldn't store user sessions or uploaded documents only in the memory or local filesystem of one instance.

### Component 2: Object Storage for Uploaded Documents

In your current project, uploaded documents might be processed directly by the backend.

For production, I would introduce object storage such as Amazon S3.

```
User
  |
  v
FastAPI
  |
  v
Object Storage
  |
  v
Document Processing Queue
```

Why not store PDFs directly in PostgreSQL or Redis?

Because documents are large binary objects. Object storage is designed to store files efficiently and independently of application servers.

The database should store metadata, not necessarily the actual document contents.

For example:

**Documents Table**

|document_id|user_id|file_name|status|
|---|---|---|---|
|D101|U1|Notes.pdf|Completed|
|D102|U1|Syllabus.pdf|Processing|

The actual files reside in object storage.

We can use pre-signed upload URLs so that users upload directly to object storage rather than sending large files through FastAPI.

This reduces backend bandwidth and memory consumption.

### Component 3: Asynchronous Document Processing

This is one of the most important improvements.

Imagine a user uploads a 500-page PDF.

If the backend extracts text, generates embeddings and inserts vectors before returning a response, the request might take several minutes.

This is not a good user experience.

Instead, introduce a message queue such as RabbitMQ, Kafka or AWS SQS.

```mermaid
sequenceDiagram
    actor User
    participant API as FastAPI
    participant S3 as Object Storage
    participant Q as Message Queue
    participant W as Worker
    participant DB as Vector DB

    User->>API: Upload document
    API->>S3: Store document
    API->>Q: Publish processing job
    API-->>User: 202 Accepted + Job ID

    Q->>W: Consume job
    W->>S3: Download document
    W->>W: Extract text and split chunks
    W->>W: Generate embeddings
    W->>DB: Store vectors
    W->>API: Update document status
```

The API immediately returns:

```
HTTP/1.1 202 Accepted
```

```
{
  "document_id": "D101",
  "status": "PROCESSING"
}
```

The worker processes the document independently.

The frontend can periodically check the document status or receive an event through WebSockets or Server-Sent Events.

**Why is this better?**

- API servers are not blocked by lengthy processing.
    
- Workers can scale independently.
    
- Failed jobs can be retried.
    
- Large uploads do not affect question-answering requests.
    
- We can process multiple documents concurrently.
    

I would also implement idempotent job processing so that retrying a failed job does not create duplicate document chunks or vectors.

### Component 4: Separate Embedding and LLM Inference Services

This is another critical design decision.

Embedding generation and LLM inference are computationally expensive, but they perform different tasks.

I would separate them:

```
             AI Processing Layer
              /              \
             /                \
    Embedding Service     LLM Service
             |                |
             v                v
       Vector Database     Llama Model
```

**Embedding Service:**

- Converts document chunks into vectors.
    
- Converts user queries into vectors.
    
- Can use a dedicated embedding model.
    
- Can scale independently based on ingestion and retrieval load.
    

**LLM Inference Service:**

- Receives the user's question and retrieved context.
    
- Generates the final answer.
    
- Can run on GPU-enabled machines.
    
- Can use a model-serving system such as vLLM or another compatible inference server.
    

You can still use Ollama for a smaller deployment, but at higher inference concurrency, I would evaluate a dedicated model-serving architecture.

Why?

Because LLM inference is generally more resource-intensive than ordinary API requests.

If we scale FastAPI from 3 to 10 instances, that does not automatically increase LLM generation capacity.

The inference layer needs its own capacity planning, queueing and scaling strategy.

### Component 5: Scale the Vector Database

In your project, you used ChromaDB.

For a small application, ChromaDB is perfectly reasonable.

For a production deployment with a large number of documents and vectors, I would evaluate a managed or distributed vector database such as:

- Qdrant.
    
- Milvus.
    
- Weaviate.
    
- PostgreSQL with pgvector.
    

The choice depends on vector count, query throughput, filtering requirements, operational complexity and budget.

We also need metadata filtering.

For example:

```
User U1 asks a question.

Search only vectors where:
user_id = U1
document_id belongs to U1's accessible documents
```

Without access-control filtering, one user could retrieve another user's private document chunks.

This is both a security and data-isolation problem.

### Component 6: Introduce Redis Caching

Consider this situation:

A student asks:

"What is the admission eligibility criteria?"

Multiple students might ask the same question against the same college documents.

We could cache the retrieval results or final answers.

```
User Query
    |
    v
Redis Cache
    |
    +---- Cache Hit ----> Return Cached Result
    |
    +---- Cache Miss
             |
             v
       Vector Search
             |
             v
          LLM
             |
             v
       Store in Redis
```

However, caching needs care.

A cache key should account for:

- Normalised question.
    
- User or tenant identity.
    
- Document collection/version.
    
- Relevant model and prompt version.
    

Otherwise, we might return an answer generated from a different user's documents or outdated content.

I would generally prefer caching retrieval results initially because caching generated answers can be more difficult to invalidate safely.

---

## 1.3 How Would You Handle Failures?

|Failure|Proposed Solution|
|---|---|
|Document upload fails|Retry upload or resume using multipart upload|
|Worker crashes|Message queue retry and dead-letter queue|
|Embedding service is unavailable|Keep jobs queued and retry|
|Vector DB is unavailable|Return controlled error and use service recovery|
|LLM is overloaded|Queue requests, apply concurrency limits|
|Redis is unavailable|Fall back to retrieval without cache|
|User sends too many requests|Rate limiting|

I would also monitor:

- Average document processing time.
    
- Embedding throughput.
    
- Vector retrieval latency.
    
- LLM time-to-first-token.
    
- Total response latency.
    
- Failed job percentage.
    
- GPU utilisation.
    

## 1.4 How Would You Scale It Horizontally?

|Component|Scaling Strategy|
|---|---|
|FastAPI|Multiple stateless replicas|
|Document workers|Increase worker replicas|
|Embedding service|Separate compute instances|
|LLM inference|More GPU capacity / model replicas|
|Vector DB|Sharding and replication, if supported by the chosen deployment|
|Redis|Replication and clustering|
|Object storage|Managed storage scaling|

For orchestration, I would consider Docker for containerisation and Kubernetes for deploying, scaling and managing multiple services.

But I would not immediately introduce Kubernetes for a small application. A simpler container-based deployment would be sufficient initially.

## 1.5 Interview-Ready Answer

**Question: How would you scale your FAQ Chatbot for production?**

"If I had to scale my RAG-based FAQ chatbot for production, I would focus on separating document ingestion from question answering because both have different computational requirements.

First, I would deploy multiple stateless FastAPI instances behind a load balancer to handle concurrent API requests.

For document uploads, I would use object storage such as S3 and introduce a message queue. Document processing would happen asynchronously through independent workers responsible for text extraction, chunking, embedding generation and vector storage.

I would separate the embedding service and LLM inference service so that they can scale independently. Since LLM inference is computationally expensive, I would use dedicated GPU-enabled infrastructure and introduce concurrency limits.

I would also evaluate migrating from a basic ChromaDB deployment to a production-grade vector database such as Qdrant or Milvus, depending on the scale and requirements.

Redis could be used for caching frequently accessed retrieval results, while PostgreSQL would store user information, document metadata and processing status.

Finally, I would introduce authentication, tenant-level data isolation, rate limiting, monitoring, retries and proper error handling.

The key idea is to make the ingestion pipeline asynchronous and independently scalable, while keeping the question-answering path optimised for low latency."

---

# 2. Jewellery Web Catalog — Scaling an E-Commerce Application

This project is interesting from a system design perspective because it involves three different types of external dependencies:

1. A database (Supabase/PostgreSQL).
    
2. An external API (live gold prices).
    
3. External file storage (Google Drive).
    

The biggest production challenge is not simply handling more users. It is ensuring that **product information, prices and images remain consistent and available even when external services fail.**

## 2.1 Understand the Scaling Problem

Your current application provides a jewellery catalog with dynamically adjusted prices.

Imagine the application grows to:

- 100,000 registered users.
    
- 10,000 products.
    
- 5,000 concurrent visitors during a sale.
    
- Thousands of product-page requests per minute.
    
- Frequent changes in gold prices.
    
- Multiple administrators updating products.
    

We might encounter these problems:

|Component|Potential Bottleneck|
|---|---|
|React frontend|Large product lists and unnecessary rendering|
|Supabase|Too many database queries|
|Gold Price API|Rate limits and external API failures|
|Google Drive|Image delivery latency and access restrictions|
|Pricing calculation|Inconsistent prices across users|
|Product search|Slow queries over a large catalog|

The most important design decision here is:

**Separate product management, pricing management and image delivery instead of making every product request depend on all three services.**

## 2.2 Proposed Production Architecture

```mermaid
flowchart TB
    U[Users] --> CDN[CDN]
    CDN --> FE[React Application]
    FE --> LB[Load Balancer / API Gateway]

    LB --> API[Backend API Service]

    API --> CACHE[(Redis Cache)]
    API --> DB[(Supabase / PostgreSQL)]
    API --> PRICE[Pricing Service]
    API --> SEARCH[Search Service]

    PRICE --> GOLD[Gold Price Provider]
    PRICE --> DB
    PRICE --> CACHE

    ADMIN[Admin Dashboard] --> API
    API --> Q[Message Queue]

    Q --> WORKER[Background Workers]
    WORKER --> DRIVE[Image Storage]
    DRIVE --> CDN
```

Let's break down the design.

### Component 1: Frontend Delivery Using CDN

Your React application consists of static resources:

- HTML.
    
- JavaScript bundles.
    
- CSS.
    
- Product thumbnails and images.
    

Instead of serving all these files directly from the application server, I would deploy the frontend to a static hosting service and distribute assets through a CDN.

A CDN (Content Delivery Network) stores copies of static resources at geographically distributed edge locations.

For example:

```
                    User in India
                         |
                         v
                    CDN Edge
                         |
              +----------+----------+
              |                     |
          Cached JS              Cached CSS
              |                     |
              v                     v
           Browser               Browser
```

When a user visits the website, the CDN serves cached files from a nearby location.

**Benefits:**

- Reduced latency.
    
- Less load on origin servers.
    
- Faster initial page loading.
    
- Better handling of traffic spikes.
    

For product images, I would use image optimisation and multiple resolutions.

For example:

```
Product Image
     |
     +---- Thumbnail (200px)
     |
     +---- Medium (600px)
     |
     +---- Large (1200px)
```

The frontend should load the appropriate resolution based on the screen size.

I would also implement lazy loading so that images below the visible area are not downloaded immediately.

### Component 2: Introduce a Backend API Layer

Your current stack includes React and Supabase.

Supabase can expose database APIs directly to the frontend. However, as the application grows, I would consider introducing a dedicated backend service for sensitive business logic.

For example, we could use Spring Boot or FastAPI.

Why?

Suppose the frontend directly performs this operation:

```
Frontend
   |
   v
Calculate Jewellery Price
   |
   v
Update Database
```

This is problematic if critical pricing logic is implemented entirely on the client.

A user could modify frontend JavaScript and manipulate the calculation.

Instead:

```
Frontend
   |
   | Request product price
   v
Backend API
   |
   v
Pricing Service
   |
   v
Database / Gold Rate
   |
   v
Calculated Price
```

The backend becomes the trusted location for business logic.

It also allows us to centralise:

- Authentication and authorisation.
    
- Pricing calculations.
    
- Input validation.
    
- Product management.
    
- API rate limiting.
    
- Audit logging.
    

For a small catalog, Supabase Edge Functions or database-side logic could fulfil some of these responsibilities without introducing a completely separate backend.

### Component 3: Design a Dedicated Pricing Service

This is probably the most interesting part of your jewellery project.

Let's say 10,000 users are browsing the catalog.

If every product request independently calls the external gold-price API, we could quickly exceed the provider's rate limits.

This is an example of an architectural mistake: making user traffic directly dependent on an external API.

Instead, I would introduce a dedicated pricing service.

```mermaid
flowchart TB
    CRON[Scheduled Job] --> PS[Pricing Service]
    PS --> API[External Gold Price API]
    API --> PS
    PS --> VALIDATE[Validate and Normalise Rate]
    VALIDATE --> DB[(PostgreSQL)]
    VALIDATE --> REDIS[(Redis)]
    U[Users] --> APP[Backend API]
    APP --> REDIS
    REDIS --> APP
    APP --> U
```

The workflow would be:

1. A scheduled job runs periodically.
    
2. The pricing service calls the gold-price provider.
    
3. It validates the returned rate.
    
4. It stores the latest rate in PostgreSQL.
    
5. It updates the cached rate in Redis.
    
6. User requests retrieve the latest approved rate from Redis.
    

For example:

```
Gold Price API
      |
      v
Pricing Service
      |
      v
Gold Rate = ₹7,000 / gram
      |
      +------> PostgreSQL
      |
      +------> Redis
                    |
                    v
               User Requests
```

Now, thousands of users can access the latest rate without generating thousands of external API calls.

**Why store the rate in both Redis and PostgreSQL?**

- Redis provides fast reads.
    
- PostgreSQL provides durable storage and historical records.
    

We should also store metadata such as:

```
rate_id
purity
currency
price_per_gram
source
fetched_at
effective_at
```

This helps with auditing and reproducing historical prices.

### Component 4: Price Calculation and Consistency

An important question is: should we store the final price of every product or calculate it every time?

I would separate the two concepts.

**Product Information:**

```
product_id
name
weight
purity
making_charge
wastage_percentage
```

**Gold Rate Information:**

```
purity
rate_per_gram
updated_at
```

Then the pricing service calculates the final price.

A simplified formula:

[  
P = (W \times R) + M + T  
]

Where:

- (W) = Jewellery weight.
    
- (R) = Gold rate per gram.
    
- (M) = Making charges and other applicable charges.
    
- (T) = Applicable taxes.
    

For example, if the displayed gold rate is for 24K gold, the 22K rate must account for the purity difference.

**A critical design decision:** The price displayed in the catalog and the price used during checkout should follow the same pricing rules.

If the rate changes between browsing and checkout, we need an explicit business policy.

For example:

- Display indicative prices on the catalog.
    
- Revalidate the price at checkout.
    
- Show the updated price to the customer before confirmation.
    
- Preserve the agreed price for a confirmed order.
    

Even if your current project is only a catalog, this is a good production-design consideration.

### Component 5: Redis Caching for Product Information

Product information is generally read much more frequently than it is updated.

For example, 1,000 users might request the same product details, but the product may only be updated once.

This is a good use case for caching.

I would implement cache-aside:

```mermaid
flowchart TD
    U[User Requests Product] --> R{Redis Cache Hit?}
    R -->|Yes| RESP[Return Cached Product]
    R -->|No| DB[(PostgreSQL)]
    DB --> CACHE[Store in Redis]
    CACHE --> RESP
    RESP --> U
```

Example:

```
GET /products/101
```

The backend:

1. Checks `product:101` in Redis.
    
2. If available, returns the cached result.
    
3. Otherwise, queries PostgreSQL.
    
4. Stores the result in Redis with a TTL.
    
5. Returns the product.
    

When an administrator updates a product, we invalidate the relevant cache key.

```
Admin updates product
       |
       v
Update PostgreSQL
       |
       v
Delete product:101 from Redis
```

This prevents stale product information from being served indefinitely.

### Component 6: Image Storage and Delivery

Your existing project uses Google Drive for centralised image management.

For production, I would evaluate dedicated object storage such as:

- Amazon S3.
    
- Google Cloud Storage.
    
- Cloudinary.
    

Google Drive can still be used for administrative workflows, but it is not necessarily the best primary delivery infrastructure for a high-traffic product catalog.

The proposed workflow:

```mermaid
sequenceDiagram
    actor Admin
    participant API as Backend
    participant S as Object Storage
    participant CDN
    participant U as Customer

    Admin->>API: Upload product image
    API->>S: Store image
    S-->>API: Return object key
    API->>API: Save object key in database
    API-->>Admin: Upload successful

    U->>CDN: Request product image
    CDN->>S: Fetch if not cached
    S-->>CDN: Return image
    CDN-->>U: Serve image
```

An important design decision is to store the image's object key or stable URL in the database, not the binary image itself.

For example:

```
product_id: 101
image_key: products/101/main.webp
```

This makes it easier to change the storage provider later.

### Component 7: Database Scaling

Supabase uses PostgreSQL, so we can apply standard relational database scaling techniques.

**First: Indexing**

Frequently queried columns should have appropriate indexes.

For example:

```
CREATE INDEX idx_products_category
ON products(category_id);
```

If the catalog frequently filters by category and availability:

```
CREATE INDEX idx_products_category_active
ON products(category_id, is_active);
```

Indexes speed up suitable reads but introduce additional storage and write overhead, so they should be based on actual query patterns.

**Second: Read Replicas**

If reads significantly exceed writes, we can introduce read replicas.

```
                Backend
                   |
             Database Router
               /       \
              /         \
        Primary DB    Read Replica
           |               |
         Writes           Reads
```

- Primary database handles writes.
    
- Read replicas serve eligible read queries.
    

One consideration is replication lag. Immediately after a write, a read replica might not yet contain the updated value.

Therefore, critical operations should read from the primary database when strong read-after-write consistency is required.

**Third: Connection Pooling**

A large number of application instances can exhaust PostgreSQL connections.

Connection pooling allows multiple application requests to reuse a managed pool of database connections.

For Supabase, I would use its appropriate connection-pooling configuration, especially for serverless or highly concurrent deployments.

---

## 2.3 Handling Failures and Consistency

|Failure|Proposed Solution|
|---|---|
|Gold API unavailable|Use last known rate with freshness indicator|
|Gold API returns invalid data|Validate and reject update|
|Redis unavailable|Fall back to PostgreSQL|
|PostgreSQL unavailable|Controlled failure and database recovery|
|Google Drive unavailable|Use durable object storage/CDN|
|Image upload partially fails|Retry and clean up orphaned files|
|Product cache becomes stale|Cache invalidation and TTL|
|High traffic|CDN, caching and horizontal API scaling|

I would also maintain an audit trail of gold-price updates.

This is particularly important because incorrect pricing can have direct business consequences.

## 2.4 How Would You Scale It Horizontally?

|Component|Scaling Strategy|
|---|---|
|React frontend|CDN and static hosting|
|Backend API|Multiple stateless replicas|
|Pricing service|Independent service instances|
|PostgreSQL|Indexing, pooling and read replicas|
|Redis|Replication and clustering|
|Image storage|Managed object storage|
|Background workers|Increase worker replicas|

For monitoring, I would track:

- API response latency.
    
- Database query latency.
    
- Cache hit ratio.
    
- External gold API failures.
    
- Price freshness.
    
- Image delivery latency.
    
- Product page loading time.
    

## 2.5 Interview-Ready Answer

**Question: How would you scale your Jewellery Web Catalog for production?**

"For my jewellery catalog, I would focus on three important areas: product data management, dynamic pricing and image delivery.

First, I would deploy the React application through a CDN so that static assets and product images can be served efficiently from geographically distributed locations.

On the backend, I would introduce a dedicated API layer to handle business logic, authentication and product operations rather than placing critical pricing logic in the frontend.

One important improvement would be introducing a separate pricing service. Instead of every user request calling the external gold-price API, a scheduled background job would periodically fetch the latest rates, validate them and store them in PostgreSQL and Redis.

Redis would also cache frequently accessed product information to reduce database load. For the database, I would use appropriate indexes, connection pooling and read replicas if the read traffic becomes sufficiently high.

Regarding images, I would evaluate moving from Google Drive to object storage such as S3 or Google Cloud Storage, with a CDN in front of it.

Finally, I would introduce monitoring, error handling, API rate limiting and a fallback mechanism for external API failures.

The most important design decision would be decoupling the pricing process from user requests so that high traffic does not translate into excessive external API calls."

---

# 3. Full-Stack Blog Ecosystem — Scaling a Backend-Heavy Application

This project is particularly useful for demonstrating traditional backend system design.

Your architecture already contains three important components:

- React frontend.
    
- Spring Boot REST API.
    
- Redis caching.
    

You also implemented JWT authentication.

Now imagine the blogging platform grows to:

- 1 million registered users.
    
- 100,000 daily active users.
    
- 10,000 concurrent users.
    
- Thousands of blog posts.
    
- Heavy read traffic.
    
- Multiple users creating and updating posts simultaneously.
    

The challenge becomes handling high traffic without making the database or application servers bottlenecks.

## 3.1 Understand the Scaling Problem

Initially, you might have a single Spring Boot application.

```
          React Frontend
                 |
                 v
          Spring Boot API
                 |
           +-----+-----+
           |           |
           v           v
        MySQL        Redis
```

At a small scale, this is sufficient.

But at a larger scale:

1. A single Spring Boot instance may become overloaded.
    
2. The database may receive too many queries.
    
3. Popular blog posts may create hot spots.
    
4. JWT validation and authentication need to be handled consistently.
    
5. Large blog feeds may become expensive to generate.
    
6. A failure in one component may affect the entire application.
    

We need to improve the architecture without unnecessarily introducing complexity.

## 3.2 Proposed Production Architecture

```mermaid
flowchart TB
    U[Users] --> CDN[CDN]
    CDN --> FE[React Frontend]
    FE --> LB[Load Balancer / API Gateway]

    LB --> AUTH[Authentication]
    LB --> BLOG[Blog Service]
    LB --> USER[User Service]
    LB --> COMMENT[Comment Service]

    BLOG --> REDIS[(Redis Cache)]
    BLOG --> DB[(PostgreSQL / MySQL)]

    USER --> DB
    COMMENT --> DB

    BLOG --> Q[Message Queue]
    Q --> WORKER[Background Workers]
    WORKER --> NOTIFY[Notification Service]
    WORKER --> SEARCH[Search Index]

    DB --> REPLICA[(Read Replica)]
```

Let's understand each component.

### Component 1: Horizontal Scaling of Spring Boot

Initially, you might have a single Spring Boot application.

If 10,000 users send requests simultaneously, the server may run out of available resources.

Instead, I would deploy multiple Spring Boot instances behind a load balancer.

```
                   Users
                     |
                     v
                Load Balancer
                /     |     \
               /      |      \
              v       v       v
          Spring   Spring   Spring
          Boot 1   Boot 2   Boot 3
```

All instances execute the same application code.

The load balancer distributes requests among healthy instances.

However, there is one important requirement:

**The application must be stateless.**

For example, if user login sessions are stored only in the memory of Spring Boot instance 1, the next request might reach instance 2, which does not know about that session.

JWT helps here because each request carries a token that can be validated independently by any instance.

Shared state, such as cached data, should be kept in an external system like Redis rather than local application memory.

### Component 2: API Gateway

An API gateway provides a central entry point to the backend.

```
                    React
                      |
                      v
                 API Gateway
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
      Blog API     User API    Comment API
```

It can handle:

- Request routing.
    
- Authentication verification.
    
- Rate limiting.
    
- Logging.
    
- API versioning.
    
- Request-size restrictions.
    

For example:

```
GET /api/blogs
    -> Blog Service

POST /api/blogs
    -> Blog Service

POST /api/auth/login
    -> Authentication Service

GET /api/users/101
    -> User Service
```

One nuance: an API gateway does not necessarily replace security checks inside the services. Services should still enforce authorisation for sensitive operations.

### Component 3: Redis Caching

You already used Redis in your project. Now let's think about how to use it properly at scale.

Blogging applications generally have read-heavy traffic.

For example:

- Thousands of users read popular blog posts.
    
- A much smaller number of users create or update posts.
    

This makes caching particularly useful.

I would introduce cache-aside for frequently accessed blog posts.

```mermaid
sequenceDiagram
    actor User
    participant API as Blog Service
    participant R as Redis
    participant DB as Database

    User->>API: GET /blogs/101
    API->>R: GET blog:101

    alt Cache Hit
        R-->>API: Blog data
    else Cache Miss
        R-->>API: Null
        API->>DB: Fetch blog
        DB-->>API: Blog data
        API->>R: SET blog:101 with TTL
    end

    API-->>User: Blog response
```

For example:

```
blog:101
blog:102
blog:103
```

Each key can contain the corresponding blog data.

When a blog is updated:

```
User updates blog
        |
        v
Update Database
        |
        v
Invalidate Redis key
        |
        v
Next request loads latest data
```

We can also cache:

- Popular blog lists.
    
- Category information.
    
- User profile information.
    
- Frequently requested metadata.
    

However, I would not cache every endpoint indiscriminately.

For example, personalised feeds and user-specific private content need carefully designed cache keys and invalidation policies.

### Component 4: Database Optimisation

The database is often one of the first bottlenecks in a backend-heavy application.

I would start with query optimisation and indexing.

Suppose we have these tables:

**Users**

```
user_id
name
email
password_hash
created_at
```

**Blogs**

```
blog_id
author_id
title
content
created_at
updated_at
status
```

**Comments**

```
comment_id
blog_id
user_id
content
created_at
```

Now consider a query that fetches all published blogs by a particular author:

```
SELECT *
FROM blogs
WHERE author_id = 101
AND status = 'PUBLISHED'
ORDER BY created_at DESC;
```

We can introduce a suitable composite index:

```
CREATE INDEX idx_blogs_author_status_created
ON blogs(author_id, status, created_at DESC);
```

This can reduce the amount of data the database needs to scan for this query pattern.

We should also avoid returning unnecessary data.

For example, the blog listing page might need:

- Blog ID.
    
- Title.
    
- Author name.
    
- Thumbnail.
    
- Creation date.
    

It does not necessarily need the complete blog content.

This reduces data transfer and database work.

### Component 5: Read Replicas

Suppose your platform receives 100,000 database operations:

- 90,000 reads.
    
- 10,000 writes.
    

The primary database might become overloaded by read traffic.

We can introduce read replicas.

```
                 Spring Boot
                      |
                Database Router
                 /          \
                /            \
               v              v
         Primary DB       Read Replica
               |              |
            Writes          Reads
```

The primary handles:

- Creating blogs.
    
- Updating blogs.
    
- Deleting blogs.
    
- User registration.
    

The read replica handles suitable operations:

- Fetching published blogs.
    
- Reading blog details.
    
- Reading categories.
    

This reduces the read workload on the primary.

However, there can be replication lag, so read-after-write operations may need to use the primary.

### Component 6: Pagination and Efficient Feed Generation

Imagine the platform contains 1 million blog posts.

A request like:

```
SELECT *
FROM blogs
ORDER BY created_at DESC;
```

is inefficient if we try to return all records.

Instead, we should use pagination.

A basic approach is offset pagination:

```
SELECT *
FROM blogs
ORDER BY created_at DESC
LIMIT 20 OFFSET 0;
```

The next page:

```
SELECT *
FROM blogs
ORDER BY created_at DESC
LIMIT 20 OFFSET 20;
```

However, large offsets become increasingly expensive because the database may need to scan and skip many rows.

For large datasets, I would prefer cursor-based pagination.

Example:

```
SELECT *
FROM blogs
WHERE created_at < :last_seen_created_at
ORDER BY created_at DESC
LIMIT 20;
```

In production, use a stable tie-breaker such as `blog_id` along with `created_at` to avoid missing or duplicating records when timestamps match.

Cursor pagination is particularly useful for continuously scrolling blog feeds.

### Component 7: Background Processing Using Message Queues

Not every operation needs to happen during the user's HTTP request.

Imagine a user publishes a blog post.

The main request needs to:

1. Validate the user.
    
2. Save the blog.
    
3. Return success.
    

But other tasks might include:

- Sending email notifications.
    
- Updating search indexes.
    
- Generating thumbnails.
    
- Notifying followers.
    
- Updating analytics.
    

These tasks can be processed asynchronously.

```mermaid
sequenceDiagram
    actor User
    participant API as Spring Boot
    participant DB as Database
    participant Q as Message Queue
    participant W as Background Worker

    User->>API: Publish blog
    API->>DB: Save blog
    DB-->>API: Success
    API-->>User: 201 Created

    API->>Q: Publish BlogCreated event
    Q->>W: Consume event
    W->>W: Send notifications
    W->>W: Update search index
    W->>W: Update analytics
```

We could use RabbitMQ or Kafka.

**Which one would I choose?**

- RabbitMQ is a good fit for task queues and routing messages to background consumers.
    
- Kafka is useful when we need durable event streams, replayability and high-throughput event processing.
    

For a typical blog application, RabbitMQ or even a simpler managed queue may be sufficient.

One important production consideration: database writes and event publishing should be coordinated safely. A transactional outbox pattern can prevent the situation where a blog is successfully saved but its event is never published because the application crashes immediately afterwards.

### Component 8: Search Functionality

If users can search thousands or millions of blog posts, running complex text searches directly against the primary relational database may become inefficient.

I would consider introducing a dedicated search engine such as Elasticsearch or OpenSearch.

```
       Blog Database
             |
             v
       Search Indexer
             |
             v
     Elasticsearch
             |
             v
       Search API
             |
             v
           User
```

The search index stores an optimised representation of blog content.

It supports:

- Full-text search.
    
- Relevance ranking.
    
- Filters.
    
- Fuzzy matching.
    
- Autocomplete.
    

The search index can be updated asynchronously whenever a blog is created or modified.

The database remains the source of truth; the search index is a derived representation.

---

## 3.3 JWT Authentication at Production Scale

Since JWT is already part of your project, this is an important discussion point.

When multiple backend instances are deployed, we need all of them to validate tokens consistently.

I would:

1. Use a trusted signing algorithm and securely manage signing keys.
    
2. Validate token signatures.
    
3. Validate expiration (`exp`).
    
4. Validate issuer (`iss`) and audience (`aud`) where applicable.
    
5. Enforce roles and permissions.
    
6. Use short-lived access tokens.
    
7. Use a secure refresh-token strategy.
    

For example:

```
             User Login
                 |
                 v
          Authentication
                 |
          +------+------+
          |             |
          v             v
       Access        Refresh
        Token          Token
          |             |
          v             v
    API Requests    Token Renewal
          |
          v
    Spring Boot
          |
          v
    JWT Validation
```

One important distinction:

JWT validation itself does not automatically solve token revocation.

If a user logs out or their account is compromised, a previously issued JWT may remain valid until expiration unless we implement a revocation strategy.

Possible approaches include:

- Short-lived access tokens.
    
- Refresh-token rotation.
    
- Token denylisting for exceptional revocation cases.
    
- Centralised identity management.
    

Refresh tokens should be stored securely, and their handling should be different from ordinary access tokens.

---

## 3.4 What If Redis Goes Down?

This is a classic interview follow-up.

Redis is a caching layer, not the primary source of truth.

If Redis becomes unavailable, I would allow the application to fall back to the database where practical.

```
User Request
     |
     v
Redis
     |
     +---- Available ----> Return Cached Data
     |
     +---- Unavailable
                 |
                 v
             Database
                 |
                 v
            Return Data
```

However, there is a catch.

If Redis suddenly becomes unavailable, every request may start hitting the database.

This is called a cache stampede or cache avalanche scenario, depending on the circumstances.

To prevent the database from being overwhelmed, I would introduce:

- Request throttling.
    
- Database connection limits.
    
- Circuit breakers where appropriate.
    
- Controlled fallback behaviour.
    
- Cache warming after recovery.
    
- Staggered cache expiration.
    

This is a good example of why fault tolerance is not just about having a backup. The backup itself must be able to handle the additional workload.

## 3.5 How Would You Scale It Horizontally?

|Component|Scaling Strategy|
|---|---|
|React|CDN and static hosting|
|Spring Boot|Multiple stateless instances|
|API Gateway|Multiple gateway instances / managed gateway|
|Redis|Replication and clustering|
|Database|Indexing, read replicas, partitioning if justified|
|Background workers|Independent worker scaling|
|Search|Distributed search cluster|
|Images|Object storage and CDN|

For observability, I would use:

- Centralised application logs.
    
- Metrics through Prometheus.
    
- Dashboards through Grafana.
    
- Distributed tracing through OpenTelemetry.
    
- Alerts for high error rates and latency.
    

## 3.6 Interview-Ready Answer

**Question: How would you scale your Full-Stack Blog Ecosystem for production?**

"For my blogging application, I would focus primarily on scaling the backend, optimising database access and handling read-heavy traffic.

First, I would deploy multiple stateless Spring Boot instances behind a load balancer. Since I already used JWT authentication, multiple instances could independently validate tokens without depending on local server sessions.

Next, I would use Redis as a distributed caching layer for frequently accessed blog posts, user profiles and other suitable read-heavy data. I would implement cache invalidation whenever the underlying data changes.

At the database level, I would introduce appropriate indexes, optimise queries and use pagination. If read traffic becomes significantly higher than write traffic, I would consider read replicas.

I would also introduce a message queue for operations that don't need to block the main request, such as notifications, search indexing and analytics.

For a larger application, I would consider separating functionality into services such as Blog Service, User Service and Notification Service. I would also evaluate a dedicated search engine such as Elasticsearch for full-text blog search.

Finally, I would introduce monitoring, centralised logging, rate limiting, database connection pooling and fault-tolerance mechanisms.

My overall approach would be to first optimise the existing monolithic application and introduce additional services only when there is a clear scaling or maintainability requirement."

---

# 4. Comparing the Three Architectures

This is where you should understand the fundamental differences between your projects.

Although all three applications use APIs, databases and caching, their primary scaling challenges are different.

## 4.1 Architecture Comparison

|Aspect|FAQ Chatbot|Jewellery Catalog|Blog Ecosystem|
|---|---|---|---|
|Primary workload|AI inference and retrieval|Product reads and pricing|Content reads and writes|
|Main bottleneck|GPU / LLM inference|External gold API and DB|Database and API|
|Database|Vector DB + PostgreSQL|PostgreSQL|MySQL / relational DB|
|Caching|Retrieval results|Gold rates and products|Blogs and user data|
|Async processing|Document ingestion|Price updates and image processing|Notifications and indexing|
|Object storage|Uploaded documents|Product images|Blog images|
|Horizontal scaling|API, workers, inference|API and pricing service|Spring Boot and workers|
|Important concern|Retrieval accuracy|Price consistency|Cache consistency|

## 4.2 Which Architecture Would Benefit Most from Microservices?

A common interview question could be:

**"Would you convert all three projects into microservices?"**

My answer would be:

"No, I wouldn't automatically convert every application into microservices.

Microservices introduce additional complexity, including network communication, distributed transactions, service discovery, monitoring and deployment management.

For the FAQ Chatbot, I would initially separate document ingestion and LLM inference because they have significantly different computational requirements.

For the Jewellery Catalog, I would consider separating the pricing service because it has an independent responsibility and depends on an external API.

For the Blog Ecosystem, I would initially retain a modular monolith and extract services only when specific components, such as notifications or search, need independent scaling.

I believe architecture should evolve according to actual requirements rather than introducing complexity prematurely."

This is a particularly good answer because it shows engineering judgement.

---

# 5. Important HLD Concepts You Should Know for Follow-Up Questions

After presenting your architecture, an interviewer might ask you to explain some of your design choices.

These are the concepts I would prioritise.

## 5.1 Vertical Scaling vs Horizontal Scaling

**Vertical Scaling (Scale Up)** means increasing the resources of an existing machine.

For example:

```
Before:
4 CPU cores
8 GB RAM

After:
16 CPU cores
64 GB RAM
```

**Horizontal Scaling (Scale Out)** means adding more machines or instances.

```
Before:
      Server 1

After:
      Load Balancer
       /       \
  Server 1   Server 2
```

Vertical scaling is simpler initially, but has hardware limits and can leave you dependent on a single machine.

Horizontal scaling improves capacity and can improve availability, but requires distributed-system considerations.

## 5.2 Load Balancing

A load balancer distributes incoming requests among multiple backend instances.

Common algorithms:

- Round Robin: Distributes requests sequentially.
    
- Least Connections: Sends requests to the instance with fewer active connections.
    
- Weighted Round Robin: Assigns more requests to higher-capacity instances.
    
- IP Hash: Uses client IP information to select an instance.
    

For your projects, I would generally start with Round Robin or Least Connections, depending on request characteristics.

## 5.3 SQL vs NoSQL

|SQL|NoSQL|
|---|---|
|Relational data model|Multiple data models|
|Usually predefined schema|Often flexible schema|
|Supports joins|Join support depends on database|
|Strong relational integrity|Consistency models vary|
|PostgreSQL, MySQL|MongoDB, Cassandra|

Don't say NoSQL is automatically faster or more scalable. The choice depends on access patterns, consistency requirements and data structure.

For your projects:

- Jewellery Catalog: PostgreSQL is a natural fit for relational product and pricing data.
    
- Blog Ecosystem: MySQL or PostgreSQL works well for users, posts and comments.
    
- FAQ Chatbot: A vector database is useful for semantic retrieval, with a relational database for metadata.
    

## 5.4 CAP Theorem

CAP theorem states that during a network partition, a distributed data system cannot simultaneously guarantee both strong consistency and availability for every operation.

The three properties are:

- Consistency: Reads see a consistent view of data.
    
- Availability: Requests receive a response.
    
- Partition tolerance: The system continues operating despite network communication failures.
    

For your Jewellery Catalog, pricing consistency matters because displaying incorrect prices can cause business problems.

For the FAQ Chatbot, temporary unavailability of a particular retrieval component might be preferable to returning information from another user's documents.

Remember: CAP is specifically about behaviour during network partitions, not a simple rule that every database must permanently choose two out of three.

## 5.5 Database Replication vs Sharding

**Replication:** Maintaining copies of data across multiple database nodes.

```
        Primary DB
         /     \
        v       v
    Replica 1  Replica 2
```

Useful for read scaling and availability.

**Sharding:** Dividing data across multiple database nodes.

```
             Database Router
              /     |     \
             v      v      v
          Shard 1 Shard 2 Shard 3
           U1-U3   U4-U6   U7-U9
```

Useful when a single database cannot efficiently handle the total data volume or workload.

For your projects, I would not introduce sharding as an initial requirement. It adds complexity and should be justified by actual database capacity limitations.

## 5.6 Rate Limiting

Rate limiting controls how many requests a user or client can make within a specified period.

For example:

```
User: U101

Maximum:
100 requests / minute

Request 101:
429 Too Many Requests
```

It is particularly useful for:

- FAQ Chatbot: Preventing expensive LLM abuse.
    
- Jewellery Catalog: Protecting APIs and external pricing integrations.
    
- Blog Ecosystem: Preventing excessive API calls and abusive traffic.
    

## 5.7 Circuit Breaker

A circuit breaker prevents an application from repeatedly calling an external service that is failing.

It typically has three states:

```
CLOSED
  |
  | Failure threshold reached
  v
OPEN
  |
  | Wait period completed
  v
HALF-OPEN
  |
  +---- Success ----> CLOSED
  |
  +---- Failure ----> OPEN
```

**CLOSED — Normal Operation**

Requests are allowed through. Failures are monitored.

**OPEN — Service Temporarily Blocked**

Requests fail fast rather than repeatedly calling the unhealthy dependency.

**HALF-OPEN — Recovery Testing**

A limited number of requests are allowed to test whether the dependency has recovered.

Examples:

- Gold Price API becomes unavailable.
    
- LLM inference service becomes overloaded.
    
- External image service stops responding.
    

This prevents one failing dependency from bringing down the entire application.

---

# 6. How to Approach This Question During the Actual Interview

One thing I would strongly advise: don't immediately start listing technologies like Kubernetes, Kafka, Redis, Elasticsearch and microservices.

Instead, structure your answer around the following five steps.

1. **Identify the bottleneck**
    
    "First, I would identify which component is likely to become the bottleneck based on the workload."
    
2. **Separate responsibilities**
    
    "I would separate components that have different computational or operational requirements."
    
3. **Scale horizontally**
    
    "I would deploy multiple stateless instances behind a load balancer."
    
4. **Optimise data access**
    
    "I would introduce caching, database indexing, connection pooling and asynchronous processing where appropriate."
    
5. **Ensure reliability**
    
    "Finally, I would introduce monitoring, retries, rate limiting, fault tolerance and security."
    

---

# 7. A Very Important Follow-Up: How Do You Know When to Scale?

Suppose the interviewer asks:

**"You have proposed all these improvements. How would you know when they are actually required?"**

A good answer:

"I would first establish baseline performance metrics and conduct load testing to understand how the application behaves under increasing traffic.

I would monitor CPU and memory utilisation, API latency, request throughput, database query latency, error rates and resource utilisation.

For example, if API response times increase significantly under load while CPU utilisation is high, I would investigate application capacity.

If the application servers are healthy but database query latency increases, I would investigate database indexes, query patterns and connection usage.

For the FAQ Chatbot, I would additionally monitor inference latency and GPU utilisation.

I would use tools such as Prometheus and Grafana for monitoring, and load-testing tools such as JMeter or k6 to simulate concurrent users.

I would scale the component responsible for the actual bottleneck rather than scaling the entire application unnecessarily."

---

# 8. Final Preparation Checklist

## FAQ Chatbot

- Explain the RAG pipeline end to end.
    
- Explain why ingestion should be asynchronous.
    
- Explain object storage and message queues.
    
- Explain vector database scaling.
    
- Explain LLM inference bottlenecks.
    
- Explain multi-tenant data isolation.
    

## Jewellery Catalog

- Explain the dedicated pricing service.
    
- Explain how to avoid excessive gold API calls.
    
- Explain Redis caching and invalidation.
    
- Explain CDN and object storage.
    
- Explain database indexing and read replicas.
    
- Explain price consistency and API failures.
    

## Blog Ecosystem

- Explain horizontal scaling of Spring Boot.
    
- Explain cache-aside and cache invalidation.
    
- Explain read replicas and indexing.
    
- Explain cursor-based pagination.
    
- Explain background processing with queues.
    
- Explain JWT validation across multiple instances.
    

## General HLD

- Vertical vs horizontal scaling.
    
- Load balancing.
    
- SQL vs NoSQL.
    
- Replication vs sharding.
    
- CAP theorem.
    
- Rate limiting and circuit breakers.
    

---

# Final Advice

For DHL, I would pay particular attention to the **Blog Ecosystem and FAQ Chatbot**.

The Blog Ecosystem demonstrates traditional enterprise backend engineering: APIs, databases, authentication, caching and scalability.

The FAQ Chatbot demonstrates adaptability and your ability to integrate newer technologies into practical applications.

The Jewellery Catalog demonstrates business-oriented engineering: external integrations, data consistency, automation and reliability.

One thing to remember in an interview:

**A good system design answer is not the one with the most components; it is the one where you can justify every component you introduce.**

If you can explain why you need a message queue, why you need Redis, why you need a load balancer and what happens when each component fails, you'll be in a much stronger position than someone who simply memorises architecture diagrams.