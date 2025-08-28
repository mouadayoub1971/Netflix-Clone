# 📌 Master Plan: 🎬 Netflix-Style Microservices Architecture

## 🎯 Goal

- Build a comprehensive Netflix-style video streaming platform using microservices architecture with Spring Boot, GraphQL Federation, real-time recommendations, and modern DevOps practices.

---

## 🧩 Step 1: Requirements Specifications

- **Expected concurrent user load**: 10K+ users
- **Streaming approach**: VOD only with HLS streaming from CloudFront (MinIO as backend storage)
- **Authentication**: No authentication system (open access platform)
- **Storage strategy**: AWS S3 with MinIO as object storage + CloudFront CDN
- **Deployment**: Single region AWS deployment for MVP
- **Content ingestion**: Admin dashboard for manual upload of movies, metadata, and catalog
- **Recommendations**: Spark batch mode + Spark Streaming cluster connected to Kafka
- **Monitoring**: Standard monitoring with cAdvisor, Portainer, and resource limit alerts

---

## 📑 User Stories (End-to-End in MVP)

### Frontend Experience

- As a **viewer**, I want to **browse and search movies** so that I can discover content easily.
- As a **viewer**, I want to **get personalized recommendations** so that I can find relevant content.
- As a **viewer**, I want to **stream videos in HD quality** so that I can enjoy seamless playback.
- As a **viewer**, I want to **see trending content** so that I can watch popular movies.
- As a **viewer**, I want to **track my viewing history** so that I can resume or rewatch content.

### Admin Dashboard Experience

- As an **admin**, I want to **upload video content via dashboard** so that viewers can access new movies.
- As an **admin**, I want to **manage metadata and catalog via dashboard** so that content is properly categorized.
- As an **admin**, I want to **monitor system health via dashboard** so that I can ensure platform reliability.

### System Experience

- As the **system**, I want to **process playback events** so that I can improve recommendations.
- As the **system**, I want to **generate video thumbnails** so that content is visually appealing.
- As the **system**, I want to **transcode videos** so that content plays on all devices.

---

## 🛠️ Step 2: Complete Task List

### Phase 1: Core Infrastructure Setup

- [ ] **Task 1.1**: Setup AWS VPC and networking configuration
- [ ] **Task 1.2**: Deploy Kubernetes cluster on AWS EKS
- [ ] **Task 1.3**: Install and configure Rancher for cluster management
- [ ] **Task 1.4**: Setup Kafka cluster in KRaft mode (3 brokers minimum)
- [ ] **Task 1.5**: Deploy PostgreSQL cluster with master-slave replication
- [ ] **Task 1.6**: Deploy Cassandra cluster (3 nodes minimum)
- [ ] **Task 1.7**: Setup Redis cluster for caching
- [ ] **Task 1.8**: Configure MinIO for object storage with S3 compatibility
- [ ] **Task 1.9**: Setup AWS S3 buckets for video storage
- [ ] **Task 1.10**: Configure CloudFront CDN distribution
- [ ] **Task 1.11**: Deploy Spring Cloud Gateway with load balancing
- [ ] **Task 1.12**: Setup Prometheus for metrics collection
- [ ] **Task 1.13**: Configure Grafana for dashboards
- [ ] **Task 1.14**: Deploy Loki for log aggregation
- [ ] **Task 1.15**: Install cAdvisor for container monitoring
- [ ] **Task 1.16**: Setup Portainer for container management
- [ ] **Task 1.17**: Configure Alertmanager for resource limit alerts

### Phase 2: Discovery & Catalog Foundation

- [ ] **Task 2.1**: Design Cassandra schema for catalog data
- [ ] **Task 2.2**: Implement Catalog Service with Spring Boot and Cassandra integration
- [ ] **Task 2.3**: Design Cassandra schema for metadata
- [ ] **Task 2.4**: Implement Metadata Service with CRUD operations
- [ ] **Task 2.5**: Setup GraphQL Federated Gateway using Netflix DGS
- [ ] **Task 2.6**: Define GraphQL schema for catalog operations
- [ ] **Task 2.7**: Implement Catalog DGS with resolvers and data fetchers
- [ ] **Task 2.8**: Create REST endpoints for basic movie listing
- [ ] **Task 2.9**: Install and configure Elasticsearch cluster
- [ ] **Task 2.10**: Setup Elasticsearch indices for movie search
- [ ] **Task 2.11**: Implement search indexing pipeline

### Phase 3: Content Management System

- [ ] **Task 3.1**: Design MinIO bucket structure for video storage
- [ ] **Task 3.2**: Implement Upload Service with multipart upload support
- [ ] **Task 3.3**: Setup FFmpeg container for video processing
- [ ] **Task 3.4**: Implement Transcoding Service with HLS output
- [ ] **Task 3.5**: Design thumbnail generation workflow
- [ ] **Task 3.6**: Implement Thumbnail Service with image processing
- [ ] **Task 3.7**: Create Angular admin dashboard UI
- [ ] **Task 3.8**: Implement video upload interface in admin dashboard
- [ ] **Task 3.9**: Implement metadata management interface
- [ ] **Task 3.10**: Implement catalog management interface
- [ ] **Task 3.11**: Setup automated transcoding pipeline with job queues
- [ ] **Task 3.12**: Implement upload progress tracking

### Phase 4: Video Playback System

- [ ] **Task 4.1**: Design HLS streaming architecture
- [ ] **Task 4.2**: Implement VOD Service with HLS playlist generation
- [ ] **Task 4.3**: Configure CloudFront for HLS delivery
- [ ] **Task 4.4**: Implement Play Service with gRPC interface
- [ ] **Task 4.5**: Setup video streaming endpoints
- [ ] **Task 4.6**: Implement playback telemetry collection
- [ ] **Task 4.7**: Design Kafka topics for playback events
- [ ] **Task 4.8**: Implement Playback Event Producer
- [ ] **Task 4.9**: Implement Playback Events Processor
- [ ] **Task 4.10**: Connect playback events to Kafka streams
- [ ] **Task 4.11**: Implement video quality adaptation logic

### Phase 5: Search & Discovery Engine

- [ ] **Task 5.1**: Design Elasticsearch mapping for movie content
- [ ] **Task 5.2**: Implement Search Engine with Spring Boot and Elasticsearch
- [ ] **Task 5.3**: Create search API endpoints
- [ ] **Task 5.4**: Implement Search DGS service for GraphQL federation
- [ ] **Task 5.5**: Setup FAISS vector database
- [ ] **Task 5.6**: Implement Vector Indexing Service with Flask
- [ ] **Task 5.7**: Integrate Cohere API for content embeddings
- [ ] **Task 5.8**: Implement Embedding Generation service
- [ ] **Task 5.9**: Implement Similarity Service with gRPC
- [ ] **Task 5.10**: Create content-based recommendation logic
- [ ] **Task 5.11**: Implement search result ranking algorithms

### Phase 6: Recommendation System

- [ ] **Task 6.1**: Design Cassandra schema for user viewing history
- [ ] **Task 6.2**: Implement User History Service with Spring Boot
- [ ] **Task 6.3**: Setup Apache Spark cluster for batch processing
- [ ] **Task 6.4**: Setup Spark Streaming cluster connected to Kafka
- [ ] **Task 6.5**: Implement Real-Time Feature Service with Redis
- [ ] **Task 6.6**: Connect Feature Service to Kafka streams
- [ ] **Task 6.7**: Implement ML Model Scoring with Flask and gRPC
- [ ] **Task 6.8**: Create recommendation algorithms (collaborative filtering)
- [ ] **Task 6.9**: Implement Top Trends Service with Kafka integration
- [ ] **Task 6.10**: Setup Batch Recommender with Spark and Cassandra
- [ ] **Task 6.11**: Implement recommendation model training pipeline
- [ ] **Task 6.12**: Create Recommendation DGS for GraphQL federation
- [ ] **Task 6.13**: Implement real-time recommendation serving

### Phase 7: Frontend Development

- [ ] **Task 7.1**: Setup Angular project structure
- [ ] **Task 7.2**: Implement responsive UI components
- [ ] **Task 7.3**: Create movie browsing interface
- [ ] **Task 7.4**: Implement video player component
- [ ] **Task 7.5**: Create search interface
- [ ] **Task 7.6**: Implement recommendation display
- [ ] **Task 7.7**: Create trending movies section
- [ ] **Task 7.8**: Implement viewing history tracking
- [ ] **Task 7.9**: Integrate GraphQL client (Apollo)
- [ ] **Task 7.10**: Implement API integration for all services
- [ ] **Task 7.11**: Add error handling and loading states
- [ ] **Task 7.12**: Implement responsive design for all screen sizes

### Phase 8: Production Readiness & Monitoring

- [ ] **Task 8.1**: Configure comprehensive monitoring dashboards
- [ ] **Task 8.2**: Setup alerting rules for resource limits
- [ ] **Task 8.3**: Implement circuit breaker patterns in services
- [ ] **Task 8.4**: Add retry and timeout configurations
- [ ] **Task 8.5**: Configure Kubernetes auto-scaling policies
- [ ] **Task 8.6**: Setup horizontal pod autoscaling
- [ ] **Task 8.7**: Implement database backup strategies
- [ ] **Task 8.8**: Setup disaster recovery procedures
- [ ] **Task 8.9**: Conduct load testing with 10K concurrent users
- [ ] **Task 8.10**: Optimize service performance based on testing
- [ ] **Task 8.11**: Implement security best practices
- [ ] **Task 8.12**: Setup logging aggregation and analysis
- [ ] **Task 8.13**: Configure health checks for all services
- [ ] **Task 8.14**: Implement graceful shutdown procedures

---

## 🧱 Step 3: System Design Outline

### Architecture Pattern

**Event-Driven Microservices with GraphQL Federation (No Authentication)**

- Microservices communicate via Kafka for async events
- GraphQL Federation for unified API layer
- gRPC for high-performance inter-service communication
- CQRS pattern for read/write separation
- Open access platform (no user authentication required)

### Core Services & Responsibilities

#### 1. Gateway & Routing Layer

- **Spring Cloud Gateway**: Request routing, load balancing, rate limiting (no authentication)
- **Client Application**: Angular web application (responsive design)

#### 2. Discovery Area (GraphQL Federation)

- **GraphQL Federated Gateway**: Schema composition and query planning
- **List of Movies DGS**: Movie catalog federation, recommendations integration
- **SS Services DGS**: Search and similarity federation
- **Catalog DGS**: Metadata and catalog federation

#### 3. Recommendation & Personalization

- **Recommendation Engine**: ML model serving with gRPC
- **Real-Time Feature Service**: Feature extraction from Kafka streams
- **Model Scoring & Ranking**: Python-based ML inference
- **Batch Recommender**: Spark batch mode for offline training
- **Spark Streaming Cluster**: Connected to Kafka for real-time processing and analysis
- **Top Trends Service**: Real-time trending analysis
- **User History Service**: Viewing history and preferences (anonymous tracking)

#### 4. Search & Similarity

- **Search Engine**: Full-text search with Elasticsearch
- **Similarity Service**: Vector similarity with FAISS
- **Vector Indexing Service**: Embedding indexing and retrieval
- **Embedding Generation**: Content embeddings via Cohere API

#### 5. Catalog & Metadata

- **Metadata Service**: Movie metadata management
- **Catalog Service**: Content catalog and categorization
- **Thumbnail Service**: Image processing and serving

#### 6. Central Data / Streaming Backbone

- **Kafka Cluster**: Event streaming and message bus
- **Spark Streaming Cluster**: Real-time stream processing
- **Event Topics**: playback-events, user-interactions, recommendations

#### 7. Play Area

- **Play Service**: Video playback orchestration
- **VOD Service**: Video on demand with HLS streaming via CloudFront (MinIO backend)
- **Playback Event Producer**: Telemetry collection
- **Playback Events Processor**: Event normalization and routing

#### 8. Admin / Back Office

- **Admin Dashboard**: Angular-based content management interface
- **Upload Service**: Video ingestion and validation via dashboard
- **Transcoding Service**: Video processing with FFmpeg
- **Content Pipeline**: Automated processing workflow for uploaded content

#### 9. Infrastructure & Observability

- **Kubernetes + Rancher**: Container orchestration
- **Prometheus + Grafana**: Metrics and dashboards
- **Loki**: Centralized logging
- **Alertmanager**: Resource limit alerts and incident management
- **cAdvisor**: Container monitoring
- **Portainer**: Container management portal

### Technology Stack

#### Backend Services

- **Framework**: Spring Boot 3.x with WebFlux (reactive)
- **API Gateway**: Spring Cloud Gateway
- **GraphQL**: Netflix DGS Framework
- **gRPC**: High-performance service communication
- **ML Services**: Flask + scikit-learn + TensorFlow

#### Frontend

- **Framework**: Angular (latest version)
- **UI Components**: Angular Material or PrimeNG
- **State Management**: NgRx (if needed)
- **HTTP Client**: Angular HttpClient with GraphQL integration

#### Databases

- **Primary**: PostgreSQL (transactional data)
- **Time-Series**: Cassandra (user history, events)
- **Cache**: Redis (session, features)
- **Search**: Elasticsearch (content search)
- **Vector**: FAISS (similarity search)

#### Messaging & Streaming

- **Event Bus**: Apache Kafka (KRaft mode)
- **Batch Processing**: Apache Spark (batch mode)
- **Stream Processing**: Apache Spark Streaming connected to Kafka
- **Message Formats**: Avro schemas

#### Storage & CDN

- **Object Storage**: MinIO (S3-compatible) + AWS S3
- **CDN**: AWS CloudFront for video delivery
- **Video Format**: HLS (HTTP Live Streaming)

#### DevOps & Infrastructure

- **Cloud Platform**: AWS
- **Orchestration**: Kubernetes (EKS) + Rancher
- **Monitoring**: Prometheus + Grafana + Loki
- **Container Monitoring**: cAdvisor
- **Container Management**: Portainer
- **CI/CD**: GitLab CI or GitHub Actions
- **Alerting**: Alertmanager with resource limit monitoring

### Key Architectural Features

#### Video Streaming Flow

1. **Admin uploads video** → MinIO storage → S3 backup
2. **Transcoding** → HLS segments → CloudFront distribution
3. **User requests video** → Play Service → CloudFront URL
4. **Streaming** → Direct from CloudFront (MinIO backend)

#### Recommendation Processing

1. **Spark Batch Mode** → Offline model training and recommendations
2. **Spark Streaming** → Real-time event processing from Kafka
3. **Feature Service** → Real-time feature extraction and serving

#### Content Management

1. **Admin Dashboard** → Upload interface (Angular)
2. **Content Pipeline** → Automated transcoding and metadata extraction
3. **Catalog Management** → Direct database operations via dashboard

This architecture supports 10K+ concurrent users with scalable microservices, efficient video delivery via CloudFront, and comprehensive monitoring without authentication complexity.
