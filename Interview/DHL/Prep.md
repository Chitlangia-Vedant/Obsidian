For your DHL IT Services Associate Trainee interview, I would prepare particularly well for questions about your **three projects: FAQ Chatbot, Jewellery Web Catalog, and Full-Stack Blog Ecosystem.**

Your interviewer will probably not just ask what you built. They may try to understand:

- Whether you genuinely implemented the projects yourself.
- Why you chose particular technologies.
- Whether you understand the underlying concepts.
- How you handled errors, performance and design decisions.
- Whether you can explain technical concepts clearly.

I'll structure this as interview questions with sample answers that you can practise speaking aloud.

**Important:** Your CV gives the technologies and high-level features, but not every implementation detail. Where the exact implementation is unknown, I'll give you a technically sound answer framework. Make sure it matches what you actually built.

# **1. FAQ Chatbot (FastAPI, LangChain, Ollama, ChromaDB)**

Highest priority

Mar 2026 – Apr 2026

[Best RAG Stack for Large Document Sets](https://images.openai.com/static-rsc-4/71x9Zxaz8fj2D913_5QdgORw3_FLhIoZ58emvTGkyFTJfTN9AV2cVTZN2Rcs8DJKzrVI46Q1HN_ZaWxDUxXzfyyfrrgkGwyPalMdk5i2RbPVGniN7h1NDWCzSNtZP0nxlOTRbEyc1Aga5Foic8jRScFuZCjhsnBHGWspRw2TxWc?purpose=inline)

[chitika.com](https://www.chitika.com/best-rag-stack-large-pdf-sets/?utm_source=chatgpt.com)

Your CV says you developed a RAG-based chatbot that allows users to upload college PDFs, CSVs and websites and ask document-specific questions. You also implemented local AI processing and vector storage using Llama and ChromaDB.

This project is likely to attract questions about AI, APIs, databases and architecture.

### **Q1. Tell me about your FAQ Chatbot project.**

**Sample answer:**

"I developed a Retrieval-Augmented Generation-based chatbot that allows users to upload documents such as PDFs, CSV files and websites and ask questions based on their content.

The main objective was to provide accurate, context-specific answers rather than relying entirely on the language model's pre-trained knowledge.

I used FastAPI for the backend, LangChain to manage the RAG pipeline, Ollama to run the Llama model locally, and ChromaDB for storing document embeddings.

When a user asks a question, the system retrieves relevant information from the uploaded documents and passes that context to the language model to generate an answer.

One of the interesting aspects of this project was integrating document processing, vector search and local LLM inference into a single application."

### **Q2. What is RAG, and why did you use it instead of directly querying an LLM?**

**Sample answer:**

"RAG stands for Retrieval-Augmented Generation. It combines information retrieval with the text-generation capabilities of an LLM.

A traditional LLM generates answers based on the knowledge acquired during training. This means it might not know about private documents or recent information, and it can sometimes hallucinate.

RAG addresses this by retrieving relevant information from an external knowledge source and providing it to the LLM as context.

The process generally involves:

1. Document ingestion and text extraction.
2. Splitting documents into smaller chunks.
3. Generating vector embeddings for those chunks.
4. Storing embeddings in a vector database.
5. Converting the user's question into an embedding.
6. Retrieving the most relevant chunks.
7. Passing the retrieved context to the LLM to generate an answer.

I used RAG because the chatbot needed to answer questions based on user-provided documents rather than just general knowledge."

### **Q3. What are embeddings?**

**Sample answer:**

"Embeddings are numerical representations of text in a multidimensional vector space.

They capture the semantic meaning of text, allowing us to compare different pieces of text based on their meaning rather than just matching exact keywords.

For example, the sentences 'How can I apply for admission?' and 'What is the admission procedure?' have different words but similar meanings.

Their embeddings should be relatively close in vector space.

In my project, embeddings were used to represent document chunks and user queries so that ChromaDB could retrieve semantically relevant information."

### **Q4. Why did you use ChromaDB? Why not a traditional database like MySQL?**

**Sample answer:**

"MySQL is primarily designed for structured data and relational queries, whereas ChromaDB is designed for storing and searching vector embeddings.

In a RAG application, the main requirement is to retrieve document chunks that are semantically similar to a user's query.

A vector database provides similarity-search capabilities for this purpose.

I could use MySQL to store metadata such as document names, users and upload information, but ChromaDB is more suitable for the vector retrieval component."

### **Q5. What is the difference between a traditional keyword search and vector search?**

**Sample answer:**

"Keyword search primarily looks for matching words or phrases in the documents.

Vector search compares the semantic representations of the query and stored documents.

For example, if someone searches for 'How do I pay my college fees?', keyword search might miss a document containing 'Tuition fee payment procedure'.

Vector search can identify the semantic similarity between these two phrases even though they use different words.

However, vector search is not always better. Keyword search can be more effective for exact identifiers, names or codes. A hybrid approach can combine both."

### **Q6. What is the role of LangChain in your project?**

**Sample answer:**

"LangChain provides abstractions and components for building applications around language models.

I used it to organise the RAG workflow, including document loading, text processing, embeddings, retrieval and interaction with the language model.

Instead of implementing every integration independently, LangChain made it easier to connect the different components into a pipeline."

### **Q7. Why did you use Ollama?**

**Sample answer:**

"Ollama allows us to run supported language models locally instead of depending entirely on external LLM APIs.

I used it to run the Llama model locally, which helped with privacy because uploaded documents and prompts could be processed locally.

It also avoided dependence on paid external inference APIs.

The trade-off is that local inference depends on the available hardware and may have limitations in terms of speed and model size."

### **Q8. What happens if the chatbot cannot find relevant information in the uploaded documents?**

**Sample answer:**

"The system should avoid generating an answer based on unrelated context.

Ideally, I would introduce a relevance threshold for retrieved chunks. If the retrieved results do not meet that threshold, the chatbot should inform the user that the answer could not be found in the provided documents.

This is important because the objective of a document-specific chatbot is to provide grounded answers rather than confidently generating unsupported information."

### **Q9. What challenges did you face while building this project?**

**Sample answer:**

"One of the main engineering challenges in this type of application is ensuring that the retrieved context is relevant to the user's question.

If documents are split into chunks that are too small, important context may be lost. If chunks are too large, retrieval can become less precise and unnecessary information may be passed to the LLM.

Another challenge is handling different document formats because PDFs, CSVs and websites require different extraction and preprocessing approaches.

It also requires balancing retrieval quality, response time and the computational resources needed for local LLM inference."

### **Q10. How would you improve this project?**

**Sample answer:**

"I would focus on three areas.

First, improve retrieval quality using hybrid search, combining semantic vector search with keyword search.

Second, introduce better evaluation mechanisms to measure retrieval accuracy and answer faithfulness.

Third, improve scalability by introducing asynchronous document processing and background jobs, especially for large PDF uploads.

I would also add source citations so that users can identify exactly which document sections were used to generate an answer."

# **2. Jewellery Web Catalog (React, TypeScript, Supabase)**

May 2025 – Present

[8848 DIGITAL LLP - B2C DIGITAL CATALOG](https://images.openai.com/static-rsc-4/rLSPio3rl30LGPfYInFfjdHkOAPAMlojuS3AHatPDsvAc_gvIyyS2wcOjyWnkMgtveeRXnmVwFfnbbEWaqUl4uSST03raGU26IefZ5Zr7Rwt4AiXmW-q5bb05Q2TeRiNiOQnVHNdRi_WPKpxsqVxS36oy8WzWkhUqGRceNRXxBs?purpose=inline)

[8848digital.com](https://8848digital.com/emr/catalog-b2c?utm_source=chatgpt.com)

Your CV mentions three important features:

- Automated real-time price adjustments using live gold API integrations.
- Database integration using Supabase.
- Automated Google Drive image uploads.

### **Q1. Explain your Jewellery Web Catalog project.**

**Sample answer:**

"I developed a dynamic web-based jewellery catalog using React, TypeScript and Supabase.

The main objective was to create a centralised platform for displaying jewellery products while keeping their prices updated based on changing gold rates.

I integrated a live gold-price API so that the displayed prices could be adjusted automatically rather than manually updating each product.

I also integrated Supabase for database management and Google Drive for centralised image storage.

This project helped me understand how frontend applications interact with external APIs, databases and third-party services."

### **Q2. How does the automatic jewellery price calculation work?**

**Sample answer:**

"The basic idea is to calculate the jewellery price using the current gold rate and product-specific information.

For example, a simplified calculation could be:

$\text{Gold Cost} = \text{Weight} \times \text{Gold Rate per Gram}$

The final price can then include making charges, wastage charges and applicable taxes.

For example, if a jewellery item weighs 10 grams and the gold rate is ₹7,000 per gram:

$10 \times 7000 = ₹70,000$

This is only the gold component, not necessarily the final selling price.

The important part of the integration is retrieving the latest available gold rate and using it in the calculation."

### **Q3. What is Supabase? Why did you use it?**

**Sample answer:**

"Supabase is an open-source backend-as-a-service platform built around PostgreSQL.

It provides features such as a relational database, authentication, storage and APIs.

I used it because it provided database functionality without requiring me to build and maintain a completely separate backend for the catalog.

It also integrates conveniently with frontend applications."

### **Q4. What is the difference between SQL and NoSQL databases?**

**Sample answer:**

"SQL databases are relational databases that generally store data in structured tables with predefined schemas and relationships.

NoSQL databases use different data models, such as documents, key-value pairs or wide-column structures.

SQL databases are particularly useful when data relationships and consistency are important.

For example, a jewellery catalog can have separate tables for products, categories and pricing information, with relationships between them.

Since Supabase uses PostgreSQL, my project uses a relational database."

### **Q5. Why did you use TypeScript instead of JavaScript?**

**Sample answer:**

"TypeScript is a superset of JavaScript that introduces static typing.

In JavaScript, many type-related errors are discovered only at runtime. TypeScript helps identify these issues during development.

It also provides better IDE support, autocomplete and maintainability.

For a project involving product data, API responses and database records, defining interfaces and types makes the code more predictable."

### **Q6. How did you integrate the external gold-price API?**

**Sample answer:**

"The application communicates with an external API to retrieve the latest gold-price information.

The API response is processed and the relevant rate is used in the pricing calculation.

One important consideration when working with external APIs is that they may fail, return unexpected data or become temporarily unavailable.

Therefore, the application should validate responses and handle errors appropriately.

It is also important to avoid unnecessarily calling the API for every individual product, so caching or periodically refreshing the rate can improve efficiency."

### **Q7. How would you handle an API failure?**

**Sample answer:**

"I would handle API failures using proper error handling and fallback mechanisms.

For example, if the gold-price API becomes unavailable, the application could temporarily use the last successfully retrieved rate, provided it clearly indicates when that rate was last updated.

I would also introduce timeouts, retry mechanisms with appropriate limits, and logging to help identify failures.

The application should never silently present an outdated price as a live price."

### **Q8. Why did you use Google Drive for image uploads?**

**Sample answer:**

"The purpose was to centralise image management instead of keeping product images scattered across different devices or manually managing individual files.

Integrating Google Drive allowed images to be uploaded and managed through a central location.

It also made the process of managing product images more convenient.

One consideration is that file access permissions and image URLs need to be managed properly so that the images can be displayed reliably in the catalog."

### **Q9. What is the difference between authentication and authorisation?**

**Sample answer:**

"Authentication verifies who a user is, whereas authorisation determines what that user is allowed to access.

For example, authentication might verify that a user is an administrator.

Authorisation determines whether that administrator can add, edit or delete jewellery products.

Both are important for securing an application."

# **3. Full-Stack Blog Ecosystem (React, Spring Boot, Redis)**

Jan 2026 – Mar 2026

[GitHub - modiraa/modira_FE: http://modira.co.kr/ · GitHub](https://images.openai.com/static-rsc-4/IhNxcXiYF5IuhZAOuOw66hfpLjJx09OSav4gHqYrPpvnTVBlyBstXRrW0S6sqptg-BGhN7LS-6oBTNU1dMXnkB9Ju6HbLJ_NPs0iag_HC7yO5LoXdbbtKBrhWoQFXhyYkHS00Tk6qpnR8NbhODvsUcBsQEEmtgHmPl9ta14Dfzg?purpose=inline)

[github.com](https://github.com/modiraa/modira_FE?utm_source=chatgpt.com)

This project is particularly relevant to DHL because it demonstrates backend development, APIs, authentication, databases and performance optimisation.

### **Q1. Explain the architecture of your blogging platform.**

**Sample answer:**

"I developed a full-stack blogging platform using React for the frontend and Java Spring Boot for the backend.

I followed a decoupled architecture in which the frontend and backend were independent applications communicating through REST APIs.

The React frontend handled the user interface and user interactions, while Spring Boot handled business logic, authentication and database operations.

I also integrated JWT-based authentication to provide stateless access control and Redis caching to reduce repeated database queries and improve performance.

This separation made the application easier to maintain and allowed the frontend and backend to evolve independently."

### **Q2. What is a REST API?**

**Sample answer:**

"REST stands for Representational State Transfer. It is an architectural style for designing web APIs.

A REST API allows different applications to communicate over HTTP using resources and standard HTTP methods.

For example, in a blogging application:

- GET retrieves blog posts.
- POST creates a new blog post.
- PUT or PATCH updates an existing post.
- DELETE removes a post.

The frontend sends HTTP requests to the Spring Boot backend, which processes them and returns responses, usually in JSON format."

### **Q3. What is Spring Boot, and how is it different from Spring Framework?**

**Sample answer:**

"Spring Framework is a Java framework that provides features such as dependency injection, web development and transaction management.

Spring Boot builds on top of Spring Framework and simplifies application development by providing auto-configuration, starter dependencies and embedded servers.

Without Spring Boot, developers often need to configure many components manually.

Spring Boot reduces this boilerplate and makes it easier to develop and deploy standalone applications."

### **Q4. What is dependency injection?**

**Sample answer:**

"Dependency Injection is a design principle in which an object's dependencies are provided externally instead of the object creating them itself.

For example, suppose a BlogService requires a BlogRepository.

Instead of manually creating the repository inside BlogService, Spring can inject the required dependency.

This reduces tight coupling and makes the application easier to test and maintain.

Spring commonly manages dependencies through its IoC container."

### **Q5. What is JWT authentication? How does it work?**

**Sample answer:**

"JWT stands for JSON Web Token. It is a compact token format commonly used for authentication and authorisation.

The typical flow is:

1. A user submits their login credentials.
2. The backend validates the credentials.
3. If valid, the backend generates a signed JWT.
4. The frontend stores the token according to the application's security design.
5. For subsequent protected requests, the frontend sends the token, usually through the Authorization header.
6. The backend validates the token and identifies the user without needing to maintain a traditional server-side session.

This is called stateless authentication because the server does not need to store a session for every authenticated user."

### **Q6. What are the three parts of a JWT?**

**Sample answer:**

"A JWT consists of three parts separated by dots:

1. Header: Contains information about the token type and signing algorithm.
2. Payload: Contains claims such as the user ID, role and expiration time.
3. Signature: Used to verify that the token has not been tampered with.

The payload is Base64URL encoded, not encrypted by default. Therefore, sensitive information such as passwords should never be stored inside it."

### **Q7. What is Redis, and why did you use it?**

**Sample answer:**

"Redis is an in-memory data store that supports different data structures such as strings, hashes, lists and sets.

Since it stores data primarily in memory, it provides very fast read and write operations.

In my blogging application, I used Redis as a caching layer to reduce repeated database queries.

For example, if multiple users request the same popular blog post, the backend can retrieve the post from Redis instead of querying the database every time.

This reduces database load and improves response time."

### **Q8. What is caching? Explain cache-aside strategy.**

**Sample answer:**

"Caching means temporarily storing frequently accessed data in a faster storage layer to reduce the cost of repeatedly retrieving it from the original data source.

One common approach is the cache-aside strategy.

The flow is:

1. The application checks whether the requested data exists in the cache.
2. If it exists, it returns the cached data. This is called a cache hit.
3. If it does not exist, it retrieves the data from the database.
4. It stores the retrieved data in the cache.
5. It returns the data to the user.

This is useful for frequently accessed information that does not change on every request."

### **Q9. What happens when a blog post is updated but its old version is still present in Redis?**

**Sample answer:**

"This is a cache invalidation problem.

If the database is updated but the corresponding cached value is not updated or removed, users may receive stale information.

One solution is to invalidate the cache whenever the blog post is updated or deleted.

For example, after updating a blog post in the database, the application can delete its corresponding Redis key.

The next request will fetch the latest version from the database and populate the cache again.

Another approach is to update the cache directly after a successful database update."

### **Q10. What is the difference between PUT and PATCH?**

**Sample answer:**

"Both are HTTP methods used to update resources.

PUT is generally used to replace the complete representation of a resource.

PATCH is used to make partial updates.

For example, if a blog post has a title, description and content, a PUT request may replace the complete post, whereas a PATCH request may update only its title."

### **Q11. How would you improve the performance of your blogging application?**

**Sample answer:**

"I would consider improvements at different layers.

At the database level, I would optimise queries and add indexes to frequently queried columns.

At the backend level, I would use caching for frequently accessed data and avoid unnecessary database calls.

At the frontend level, I would use lazy loading, pagination and efficient rendering.

I would also introduce monitoring and profiling to identify actual bottlenecks instead of optimising based on assumptions."

### **Q12. Why did you choose a decoupled architecture?**

**Sample answer:**

"I chose a decoupled architecture because it separates the responsibilities of the frontend and backend.

The frontend focuses on user interaction and presentation, while the backend handles business logic, authentication and data management.

Both components can be developed, tested and maintained independently.

It also allows us to build different clients, such as a mobile application, that can communicate with the same backend APIs."

# **4. Questions comparing your projects**

These are particularly important because interviewers often use comparison questions to check whether you understand the technologies beyond having used them.

### **Q1. You have worked with both FastAPI and Spring Boot. Which one would you prefer and why?**

**Sample answer:**

"Both frameworks are useful, but they serve slightly different ecosystems.

FastAPI is a Python framework that makes it easy to build high-performance APIs. It is particularly convenient for applications involving machine learning and AI because of Python's ecosystem.

Spring Boot is a Java framework that is widely used for enterprise backend development. It provides a mature ecosystem for building scalable applications with features such as dependency injection, security and transaction management.

I would choose based on the project requirements. For an AI-focused application, I might prefer FastAPI, whereas for a large enterprise application in Java, Spring Boot would be a strong choice."

### **Q2. You have worked with MySQL and Supabase. What is the difference?**

**Sample answer:**

"MySQL is a relational database management system, whereas Supabase is a backend-as-a-service platform built around PostgreSQL.

Both support relational data, SQL queries and structured schemas.

The main difference is that Supabase provides additional backend services, including authentication, storage and APIs, while MySQL primarily provides database management functionality."

### **Q3. Which of your three projects was the most challenging?**

**Sample answer:**

"I would say the FAQ Chatbot was particularly challenging because it involved integrating multiple components that work differently.

I had to bring together document processing, embeddings, vector storage, retrieval and language model inference.

Understanding how information flows through the RAG pipeline and ensuring that the retrieved information is relevant to the user's question required considerable attention.

It also helped me understand how different technologies can work together to solve a real-world problem."

### **Q4. Which project are you most proud of?**

**Sample answer:**

"I'm particularly proud of my FAQ Chatbot because it combines several technologies to solve a practical problem.

I like the fact that users can provide their own documents and interact with them using natural language.

It also introduced me to concepts like embeddings, vector databases and retrieval-augmented generation, which expanded my understanding beyond traditional full-stack development."

### **Q5. If you had to rebuild one of your projects from scratch, what would you do differently?**

**Sample answer:**

"I would focus more on architecture, testing and scalability from the beginning.

For example, in the FAQ Chatbot, I would separate document ingestion, retrieval and generation into independent components.

This would make the application easier to test and maintain.

I would also introduce proper logging, error handling and performance monitoring early in development rather than treating them as later improvements."

# **5. Questions about software engineering fundamentals**

Because DHL's JD explicitly mentions designing, coding, testing, documenting and debugging programs, these are worth preparing.

### **Q1. What is the software development life cycle (SDLC)?**

**Sample answer:**

"SDLC stands for Software Development Life Cycle. It is a structured process used to develop and maintain software.

The typical phases are:

1. Requirement analysis.
2. Planning and design.
3. Implementation or coding.
4. Testing.
5. Deployment.
6. Maintenance.

It helps ensure that software is developed systematically and meets the required business and technical requirements."

### **Q2. What is the difference between unit testing and integration testing?**

**Sample answer:**

"Unit testing checks individual components or functions independently.

For example, testing whether a function correctly calculates the price of a jewellery item.

Integration testing checks whether multiple components work correctly together.

For example, testing whether a Spring Boot API correctly interacts with the database and returns the expected response.

Both are important because individual components may work correctly but fail when integrated."

### **Q3. What is debugging? How do you approach it?**

**Sample answer:**

"Debugging is the process of identifying, analysing and fixing errors in a program.

My approach is:

1. Reproduce the issue consistently.
2. Understand the expected and actual behaviour.
3. Examine error messages and logs.
4. Use debugging tools or breakpoints to identify the problematic section.
5. Identify the root cause.
6. Implement a fix and test it.
7. Check whether the fix has introduced any other issues.

I prefer identifying the root cause instead of just fixing the visible symptom."

### **Q4. What are the four pillars of OOP?**

**Sample answer:**

"The four fundamental pillars of Object-Oriented Programming are:

- **Encapsulation:** Bundling data and methods together and controlling access to the internal state.
- **Abstraction:** Hiding implementation details and exposing only essential functionality.
- **Inheritance:** Allowing a class to acquire properties and methods from another class.
- **Polymorphism:** Allowing the same interface or method call to exhibit different behaviours depending on the object."

### **Q5. What is the difference between an interface and an abstract class in Java?**

**Sample answer:**

"An interface primarily defines a contract that implementing classes must follow. A class can implement multiple interfaces.

An abstract class can contain both abstract and concrete methods, instance variables and constructors. A class can extend only one class.

I would use an interface when I want to define common behaviour across potentially unrelated classes, and an abstract class when I want to share common state or implementation among closely related classes."

### **Q6. What is Git, and why is it useful?**

**Sample answer:**

"Git is a distributed version control system used to track changes in source code.

It allows multiple developers to work on a project, maintain different branches, review changes and merge their work.

It also provides a history of modifications, making it easier to identify when a particular change was introduced and revert problematic changes if necessary."

### **Q7. What is the difference between concurrency and parallelism?**

**Sample answer:**

"Concurrency means managing multiple tasks that make progress during overlapping periods.

Parallelism means actually executing multiple tasks simultaneously, typically using multiple CPU cores.

Concurrency is about structuring multiple tasks, whereas parallelism is about executing tasks at the same time."

# **6. Questions about your achievements and experience**

Your CV also contains achievements that can lead to behavioural and technical follow-ups.

### **Q1. Tell me about your experience at HackTheSpace 2.0, where you secured first place.**

**Sample answer:**

"It was a hackathon organised by Major League Hacking, where I participated with my team.

The experience taught me how to work under time constraints, divide responsibilities and focus on delivering a working solution within a limited period.

Securing first place was rewarding because it validated our teamwork and problem-solving approach."

**Prepare for this follow-up:** What problem did your team solve? What was your individual contribution? What technologies did you use? What made your solution different?

Your CV doesn't specify the hackathon project, so make sure you can explain its actual implementation.

### **Q2. You were a Senior Coordinator at HackIndore 3.0. How will that experience help you in a technical role?**

**Sample answer:**

"As a Senior Coordinator and Head of Video Editing, I was responsible for coordinating team activities, distributing tasks and ensuring timely execution.

This experience helped me develop communication, ownership and time-management skills.

I believe these qualities are important in software engineering because development is not just about writing code. It also involves collaborating with team members, communicating technical issues and ensuring that work is completed on time."

### **Q3. You have a minor in Machine Learning. Why are you interested in software engineering?**

**Sample answer:**

"I see machine learning and software engineering as complementary fields.

Machine learning helps develop intelligent solutions, while software engineering provides the foundation to build, integrate, deploy and maintain those solutions.

My projects have allowed me to explore both areas. For example, my FAQ Chatbot combines AI concepts with backend development and database integration.

I want to develop strong software engineering fundamentals while continuing to explore emerging technologies."

### **Q4. What are your strengths as a developer?**

**Sample answer:**

"I would say my biggest strengths are problem-solving, adaptability and willingness to learn.

I enjoy understanding how things work internally rather than just using a technology without understanding its concepts.

Working on different projects has also made me comfortable learning unfamiliar technologies and integrating different components into a working application."

### **Q5. What is one weakness you are working on?**

**Sample answer:**

"Sometimes I spend more time than necessary exploring different possible approaches before settling on one.

Although this helps me understand the problem more deeply, I have realised that in a professional environment, balancing technical exploration with time constraints is equally important.

I'm working on improving this by setting clearer priorities and evaluating approaches based on requirements and trade-offs."

# **7. Technical follow-up questions you should not get caught off guard by**

These are questions where interviewers may go one level deeper to check whether you actually implemented the projects.

| Project           | Question you should be able to answer                     |
| ----------------- | --------------------------------------------------------- |
| FAQ Chatbot       | Which embedding model did you use?                        |
| FAQ Chatbot       | How did you split documents into chunks?                  |
| FAQ Chatbot       | Did you use cosine similarity or another distance metric? |
| FAQ Chatbot       | How did you handle multiple uploaded documents?           |
| FAQ Chatbot       | How did you extract text from PDFs and CSVs?              |
| Jewellery Catalog | How frequently was the gold rate refreshed?               |
| Jewellery Catalog | How did you handle API rate limits?                       |
| Jewellery Catalog | How did you manage Google Drive permissions?              |
| Jewellery Catalog | How did you prevent unauthorised database modifications?  |
| Blog Ecosystem    | Which database did you use?                               |
| Blog Ecosystem    | How did you implement JWT validation in Spring Security?  |
| Blog Ecosystem    | How did you handle expired JWTs?                          |
| Blog Ecosystem    | How did you invalidate Redis cache entries?               |
| Blog Ecosystem    | How did you decide which API responses to cache?          |

**Be especially careful:** These details aren't specified in your CV. Don't memorise invented implementation details. Know what you actually used and be prepared to explain why.