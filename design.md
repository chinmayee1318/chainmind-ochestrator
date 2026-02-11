# Design Document: ChainMind Orchestrator

## Overview

ChainMind Orchestrator is a production-ready agentic AI system for autonomous supply chain crisis management. The system architecture follows a three-agent orchestration pattern where specialized AI agents collaborate to detect, analyze, and resolve supply chain disruptions with minimal human intervention.

The system processes multimodal inputs (text, images, sensor data) through a RAG pipeline, evaluates mitigation strategies using Monte Carlo simulations, and automatically executes resolution actions including supplier communications. Built on AWS infrastructure using Bedrock and SageMaker, the system targets sub-2-second risk assessment latency and 90-second end-to-end crisis resolution.

### Key Design Principles

1. **Agent Specialization**: Each agent has a single, well-defined responsibility
2. **Sequential Orchestration**: Agents execute in a deterministic pipeline with structured handoffs
3. **Multimodal Intelligence**: Unified processing of text, image, and sensor data streams
4. **Performance-First**: Sub-second latency requirements drive architectural decisions
5. **Cost Optimization**: Every design choice evaluated against 25% cost savings target
6. **Production Readiness**: Enterprise-grade error handling, monitoring, and security

## Architecture

### High-Level System Architecture

```mermaid
graph TB
    subgraph "Input Layer"
        API[REST API Gateway]
        WEB[Streamlit Dashboard]
        WEBHOOK[Webhook Receivers]
    end
    
    subgraph "Orchestration Layer"
        ORCH[Crisis Orchestrator]
        STATE[State Manager - DynamoDB]
    end
    
    subgraph "Agent Layer"
        PLANNER[PLANNER Agent<br/>Bedrock Claude]
        EXECUTOR[EXECUTOR Agent<br/>SageMaker + Bedrock]
        NEGOTIATOR[NEGOTIATOR Agent<br/>Bedrock Claude]
    end
    
    subgraph "Data Layer"
        RAG[Multimodal RAG System]
        VECTOR[Vector Store - OpenSearch]
        CACHE[Redis Cache]
    end
    
    subgraph "External Integrations"
        WEATHER[Weather APIs]
        CAMERA[Warehouse Cameras]
        ERP[ERP System]
        SMTP[Email Service - SES]
    end
    
    API --> ORCH
    WEB --> ORCH
    WEBHOOK --> ORCH
    
    ORCH --> PLANNER
    PLANNER --> EXECUTOR
    EXECUTOR --> NEGOTIATOR
    
    ORCH <--> STATE
    
    PLANNER <--> RAG
    EXECUTOR <--> RAG
    NEGOTIATOR <--> RAG
    
    RAG <--> VECTOR
    RAG <--> CACHE
    
    RAG --> WEATHER
    RAG --> CAMERA
    RAG --> ERP
    
    NEGOTIATOR --> SMTP
```

### AWS Infrastructure Architecture


```mermaid
graph TB
    subgraph "AWS Cloud"
        subgraph "Compute"
            LAMBDA[Lambda Functions<br/>Event Processing]
            ECS[ECS Fargate<br/>Agent Orchestrator]
            STREAMLIT[ECS Fargate<br/>Streamlit Dashboard]
        end
        
        subgraph "AI/ML Services"
            BEDROCK[AWS Bedrock<br/>Claude 3.5 Sonnet]
            SAGEMAKER[SageMaker<br/>Monte Carlo Engine]
        end
        
        subgraph "Data Services"
            DYNAMO[DynamoDB<br/>State & Audit Logs]
            OPENSEARCH[OpenSearch<br/>Vector Embeddings]
            REDIS[ElastiCache Redis<br/>Hot Cache]
            S3[S3<br/>Image Storage]
        end
        
        subgraph "Networking"
            ALB[Application Load Balancer]
            APIGW[API Gateway]
            VPC[VPC with Private Subnets]
        end
        
        subgraph "Monitoring"
            CW[CloudWatch<br/>Metrics & Logs]
            XRAY[X-Ray<br/>Distributed Tracing]
        end
    end
    
    APIGW --> LAMBDA
    LAMBDA --> ECS
    ALB --> STREAMLIT
    
    ECS --> BEDROCK
    ECS --> SAGEMAKER
    ECS --> DYNAMO
    ECS --> OPENSEARCH
    ECS --> REDIS
    
    LAMBDA --> S3
    
    ECS --> CW
    ECS --> XRAY
```

### Data Flow Architecture

```mermaid
sequenceDiagram
    participant User
    participant API
    participant Orchestrator
    participant PLANNER
    participant RAG
    participant EXECUTOR
    participant NEGOTIATOR
    participant SMTP
    
    User->>API: POST /crisis {"text": "Flood blocks NH44"}
    API->>Orchestrator: Create Crisis Event
    Orchestrator->>PLANNER: Analyze Crisis
    
    PLANNER->>RAG: Query Weather Data
    RAG-->>PLANNER: Weather Conditions
    PLANNER->>RAG: Query ERP Routes
    RAG-->>PLANNER: Affected Routes
    PLANNER->>RAG: Query Historical Similar Events
    RAG-->>PLANNER: Similar Crisis Patterns
    
    PLANNER-->>Orchestrator: Risk Assessment
    Orchestrator->>EXECUTOR: Generate Strategies
    
    EXECUTOR->>RAG: Query Route Alternatives
    RAG-->>EXECUTOR: Alternative Routes
    EXECUTOR->>EXECUTOR: Run Monte Carlo (1000 iterations)
    EXECUTOR-->>Orchestrator: Ranked Strategies + Cost Savings
    
    Orchestrator->>NEGOTIATOR: Execute Top Strategy
    NEGOTIATOR->>RAG: Query Supplier Contacts
    RAG-->>NEGOTIATOR: Supplier Info
    NEGOTIATOR->>NEGOTIATOR: Generate Email
    NEGOTIATOR->>SMTP: Send Email
    SMTP-->>NEGOTIATOR: Delivery Confirmation
    
    NEGOTIATOR-->>Orchestrator: Completion Status
    Orchestrator-->>API: Crisis Resolved (28% savings)
    API-->>User: 200 OK + Resolution Details
```

## Components and Interfaces

### 1. Crisis Orchestrator

**Responsibility**: Manages the end-to-end crisis resolution workflow, coordinates agent execution, and maintains state.

**Implementation**: Python service running on ECS Fargate with auto-scaling (2-10 tasks).

**Key Methods**:


```python
class CrisisOrchestrator:
    def handle_crisis_event(crisis_input: CrisisInput) -> CrisisResolution:
        """
        Main orchestration method for crisis resolution workflow.
        
        Args:
            crisis_input: Multimodal crisis description (text, images, metadata)
            
        Returns:
            CrisisResolution with selected strategy, cost savings, and actions taken
            
        Raises:
            OrchestratorTimeout: If workflow exceeds 90 second limit
            AgentFailure: If any agent fails and fallback is unavailable
        """
        
    def execute_agent_pipeline(crisis_id: str, agents: List[Agent]) -> Dict:
        """Execute agents sequentially with state persistence between stages."""
        
    def handle_agent_failure(agent_name: str, error: Exception) -> FallbackStrategy:
        """Implement circuit breaker and fallback logic for agent failures."""
```

**State Management**:
- DynamoDB table: `crisis_events` (partition key: crisis_id, sort key: timestamp)
- State transitions: RECEIVED → ANALYZING → SIMULATING → EXECUTING → RESOLVED/FAILED
- TTL: 90 days for audit compliance

### 2. PLANNER Agent

**Responsibility**: Analyze multimodal inputs to identify supply chain risks and generate structured risk assessments.

**Implementation**: AWS Bedrock Claude 3.5 Sonnet with structured output mode.

**Prompt Template**:
```
You are a supply chain risk analysis expert. Analyze the following crisis event and provide a structured risk assessment.

CRISIS INPUT:
{crisis_description}

CONTEXT DATA:
Weather: {weather_data}
Current Routes: {active_routes}
Inventory Levels: {inventory_status}
Historical Similar Events: {similar_events}

OUTPUT FORMAT (JSON):
{
  "risk_severity": "LOW|MEDIUM|HIGH|CRITICAL",
  "affected_routes": [{"route_id": "...", "impact": "..."}],
  "affected_suppliers": [{"supplier_id": "...", "criticality": "..."}],
  "estimated_delay_hours": <number>,
  "recommended_urgency": "STANDARD|URGENT|EMERGENCY",
  "reasoning": "..."
}

Analyze the situation and provide your assessment in the specified JSON format.
```

**Key Methods**:
```python
class PlannerAgent:
    def analyze_crisis(crisis_input: CrisisInput, rag_context: RAGContext) -> RiskAssessment:
        """
        Generate risk assessment from multimodal inputs.
        
        Performance: Must complete within 2 seconds.
        """
        
    def extract_entities(text: str) -> List[Entity]:
        """Extract locations, routes, suppliers from unstructured text."""
        
    def calculate_risk_score(factors: Dict) -> float:
        """Compute numerical risk score (0-100) from multiple factors."""
```

**Input Schema**:
```python
@dataclass
class CrisisInput:
    text_description: str
    images: List[str]  # S3 URIs
    sensor_data: Optional[Dict]
    timestamp: datetime
    source: str  # "api", "webhook", "dashboard"
```

**Output Schema**:
```python
@dataclass
class RiskAssessment:
    crisis_id: str
    risk_severity: Literal["LOW", "MEDIUM", "HIGH", "CRITICAL"]
    affected_routes: List[AffectedRoute]
    affected_suppliers: List[AffectedSupplier]
    estimated_delay_hours: float
    recommended_urgency: Literal["STANDARD", "URGENT", "EMERGENCY"]
    reasoning: str
    confidence_score: float
    processing_time_ms: int
```

### 3. EXECUTOR Agent

**Responsibility**: Generate mitigation strategies, run Monte Carlo simulations, and select optimal strategy based on cost and risk.

**Implementation**: Hybrid approach - Bedrock for strategy generation + SageMaker endpoint for Monte Carlo simulations.

**Strategy Generation Prompt**:
```
You are a logistics optimization expert. Given the following risk assessment, generate 3-5 alternative mitigation strategies.

RISK ASSESSMENT:
{risk_assessment_json}

AVAILABLE RESOURCES:
Alternative Routes: {alternative_routes}
Backup Suppliers: {backup_suppliers}
Warehouse Capacity: {warehouse_capacity}

For each strategy, provide:
1. Strategy name and description
2. Required actions (route changes, supplier switches, etc.)
3. Estimated cost impact
4. Estimated time impact
5. Risk factors

Output as JSON array of strategies.
```

**Monte Carlo Simulation Engine**:


```python
class MonteCarloSimulator:
    def simulate_strategy(strategy: MitigationStrategy, iterations: int = 1000) -> SimulationResult:
        """
        Run Monte Carlo simulation for a mitigation strategy.
        
        Variables randomized:
        - Transit times (normal distribution based on historical data)
        - Weather conditions (probability distribution)
        - Supplier response times (exponential distribution)
        - Cost fluctuations (±10% variance)
        
        Returns:
            SimulationResult with percentile distributions for cost, time, success rate
        """
        
    def calculate_cost_savings(strategy_cost: float, baseline_cost: float) -> float:
        """Calculate percentage cost savings vs baseline."""
        return ((baseline_cost - strategy_cost) / baseline_cost) * 100
```

**Key Methods**:
```python
class ExecutorAgent:
    def generate_strategies(risk_assessment: RiskAssessment) -> List[MitigationStrategy]:
        """Generate 3-5 alternative mitigation strategies using Bedrock."""
        
    def simulate_all_strategies(strategies: List[MitigationStrategy]) -> List[SimulationResult]:
        """Run Monte Carlo simulations for all strategies in parallel."""
        
    def select_optimal_strategy(results: List[SimulationResult]) -> MitigationStrategy:
        """
        Select best strategy based on multi-objective optimization:
        - Maximize cost savings (weight: 0.5)
        - Minimize time to resolution (weight: 0.3)
        - Minimize risk (weight: 0.2)
        """
```

**Output Schema**:
```python
@dataclass
class SimulationResult:
    strategy: MitigationStrategy
    cost_p50: float  # Median cost
    cost_p90: float  # 90th percentile cost
    time_p50: float  # Median resolution time
    time_p90: float  # 90th percentile time
    success_rate: float  # Probability of successful resolution
    cost_savings_pct: float  # vs baseline
    iterations: int
    
@dataclass
class StrategySelection:
    selected_strategy: MitigationStrategy
    simulation_result: SimulationResult
    alternatives: List[SimulationResult]
    selection_reasoning: str
```

### 4. NEGOTIATOR Agent

**Responsibility**: Generate personalized supplier communication emails and send them via AWS SES.

**Implementation**: AWS Bedrock Claude 3.5 Sonnet with email template system.

**Email Generation Prompt**:
```
You are a professional procurement communication specialist. Generate a supplier notification email for the following situation.

CRISIS CONTEXT:
{crisis_summary}

SELECTED MITIGATION STRATEGY:
{strategy_details}

SUPPLIER INFORMATION:
Name: {supplier_name}
Relationship Tier: {tier}  # STRATEGIC, PREFERRED, STANDARD
Contract Terms: {contract_summary}
Historical Performance: {performance_metrics}

EMAIL REQUIREMENTS:
- Professional and concise tone
- Clearly state the issue and impact
- Explain the alternative arrangement
- Provide specific timeline expectations
- Include contact information for questions
- Maintain positive relationship tone

Generate the email subject and body.
```

**Key Methods**:
```python
class NegotiatorAgent:
    def generate_email(strategy: MitigationStrategy, supplier: Supplier) -> Email:
        """Generate personalized email content using Bedrock."""
        
    def send_email(email: Email, supplier: Supplier) -> DeliveryStatus:
        """Send email via AWS SES and track delivery."""
        
    def log_communication(email: Email, status: DeliveryStatus) -> None:
        """Store communication record in DynamoDB for audit."""
```

**Output Schema**:
```python
@dataclass
class Email:
    subject: str
    body: str
    recipient: str
    cc: List[str]
    attachments: List[str]
    
@dataclass
class CommunicationLog:
    crisis_id: str
    supplier_id: str
    email: Email
    sent_timestamp: datetime
    delivery_status: Literal["SENT", "DELIVERED", "BOUNCED", "FAILED"]
    ses_message_id: str
```

### 5. Multimodal RAG System

**Responsibility**: Provide unified access to multimodal data sources with vector similarity search and caching.

**Implementation**: Python service with OpenSearch for vector storage, Redis for caching, S3 for images.

**Architecture**:


```python
class MultimodalRAG:
    def query(query: str, modalities: List[str], top_k: int = 5) -> RAGContext:
        """
        Unified query interface for multimodal data retrieval.
        
        Args:
            query: Natural language query or structured filter
            modalities: ["text", "image", "sensor"] - which data types to include
            top_k: Number of results per modality
            
        Returns:
            RAGContext with retrieved data from all requested modalities
            
        Performance: Must complete within 500ms
        """
        
    def ingest_weather_data(api_response: Dict) -> None:
        """Ingest weather API data every 5 minutes."""
        
    def process_camera_feed(image_uri: str) -> ImageAnalysis:
        """Process warehouse camera image using Bedrock Vision."""
        
    def sync_erp_data(erp_endpoint: str) -> None:
        """Sync ERP data (routes, inventory, suppliers) every 10 minutes."""
```

**Data Sources**:

1. **Weather APIs**:
   - Provider: OpenWeatherMap + NOAA
   - Refresh: Every 5 minutes
   - Data: Current conditions, forecasts, alerts
   - Storage: DynamoDB with TTL, vector embeddings in OpenSearch

2. **Warehouse Camera Feeds**:
   - Input: Images uploaded to S3 via API
   - Processing: Bedrock Claude 3.5 Sonnet (vision) for object detection
   - Extracted: Inventory levels, damage assessment, congestion
   - Storage: S3 (images), DynamoDB (metadata), OpenSearch (embeddings)

3. **ERP System Integration**:
   - Protocol: REST API with OAuth 2.0
   - Sync: Every 10 minutes + real-time webhooks for critical updates
   - Data: Routes, shipments, inventory, supplier contracts
   - Storage: DynamoDB (operational data), OpenSearch (searchable)

**Vector Embedding Strategy**:
```python
class EmbeddingService:
    def embed_text(text: str) -> List[float]:
        """Generate embeddings using Bedrock Titan Embeddings (1536 dimensions)."""
        
    def embed_image(image_uri: str) -> List[float]:
        """Generate image embeddings using Bedrock Titan Multimodal."""
        
    def similarity_search(query_embedding: List[float], index: str, top_k: int) -> List[Document]:
        """Perform vector similarity search in OpenSearch."""
```

**Caching Strategy**:
- Redis cache for frequently accessed data (routes, supplier info)
- TTL: 5 minutes for weather, 10 minutes for ERP data
- Cache invalidation on real-time webhook updates
- Cache hit target: >80% for sub-500ms latency

### 6. REST API Endpoints

**Base URL**: `https://api.chainmind.example.com/v1`

**Authentication**: API Key in header `X-API-Key: <key>`

**Endpoints**:

```yaml
POST /crisis
  Description: Submit a new crisis event for processing
  Request Body:
    {
      "text_description": "Flood blocks NH44 highway",
      "images": ["s3://bucket/image1.jpg"],
      "sensor_data": {"temperature": 35, "humidity": 90},
      "priority": "HIGH"
    }
  Response: 202 Accepted
    {
      "crisis_id": "crisis_20240115_001",
      "status": "RECEIVED",
      "estimated_resolution_time_seconds": 90
    }

GET /crisis/{crisis_id}
  Description: Get status and details of a crisis event
  Response: 200 OK
    {
      "crisis_id": "crisis_20240115_001",
      "status": "RESOLVED",
      "risk_assessment": {...},
      "selected_strategy": {...},
      "cost_savings_pct": 28.5,
      "resolution_time_seconds": 87,
      "communications_sent": 3
    }

GET /crisis
  Description: List crisis events with filtering
  Query Parameters:
    - status: RECEIVED|ANALYZING|SIMULATING|EXECUTING|RESOLVED|FAILED
    - start_date: ISO 8601 timestamp
    - end_date: ISO 8601 timestamp
    - min_cost_savings: float
  Response: 200 OK
    {
      "crises": [...],
      "total": 150,
      "page": 1,
      "page_size": 20
    }

POST /webhook/register
  Description: Register webhook for crisis resolution notifications
  Request Body:
    {
      "url": "https://client.example.com/webhook",
      "events": ["crisis.resolved", "crisis.failed"],
      "secret": "webhook_secret_key"
    }
  Response: 201 Created

GET /metrics
  Description: Get system performance metrics
  Response: 200 OK
    {
      "avg_resolution_time_seconds": 85,
      "avg_cost_savings_pct": 27.3,
      "total_crises_resolved": 1250,
      "success_rate": 0.96
    }
```

## Data Models

### Core Domain Models

```python
@dataclass
class CrisisEvent:
    crisis_id: str
    text_description: str
    images: List[str]  # S3 URIs
    sensor_data: Optional[Dict]
    status: Literal["RECEIVED", "ANALYZING", "SIMULATING", "EXECUTING", "RESOLVED", "FAILED"]
    priority: Literal["LOW", "MEDIUM", "HIGH", "CRITICAL"]
    created_at: datetime
    updated_at: datetime
    resolved_at: Optional[datetime]
    
@dataclass
class AffectedRoute:
    route_id: str
    route_name: str
    blocked_segment: str
    impact_severity: Literal["MINOR", "MODERATE", "SEVERE", "BLOCKED"]
    affected_shipments: List[str]
    estimated_delay_hours: float
    
@dataclass
class AffectedSupplier:
    supplier_id: str
    supplier_name: str
    criticality: Literal["LOW", "MEDIUM", "HIGH", "CRITICAL"]
    affected_orders: List[str]
    relationship_tier: Literal["STRATEGIC", "PREFERRED", "STANDARD"]
    
@dataclass
class MitigationStrategy:
    strategy_id: str
    name: str
    description: str
    actions: List[Action]
    estimated_cost: float
    estimated_time_hours: float
    risk_factors: List[str]
    
@dataclass
class Action:
    action_type: Literal["ROUTE_CHANGE", "SUPPLIER_SWITCH", "INVENTORY_REALLOCATION", "EXPEDITE_SHIPPING"]
    description: str
    parameters: Dict
    responsible_party: str
```

### Database Schemas

**DynamoDB Table: crisis_events**


```
Partition Key: crisis_id (String)
Sort Key: timestamp (Number)

Attributes:
- crisis_id: String
- status: String
- text_description: String
- images: List<String>
- sensor_data: Map
- risk_assessment: Map
- strategies: List<Map>
- selected_strategy: Map
- communications: List<Map>
- cost_savings_pct: Number
- resolution_time_seconds: Number
- created_at: String (ISO 8601)
- updated_at: String (ISO 8601)
- ttl: Number (90 days)

GSI: status-created_at-index
- Partition Key: status
- Sort Key: created_at
```

**DynamoDB Table: communication_logs**
```
Partition Key: crisis_id (String)
Sort Key: sent_timestamp (Number)

Attributes:
- crisis_id: String
- supplier_id: String
- email_subject: String
- email_body: String
- recipient: String
- delivery_status: String
- ses_message_id: String
- sent_timestamp: String
- delivered_timestamp: String
```

**OpenSearch Index: supply_chain_vectors**
```json
{
  "mappings": {
    "properties": {
      "doc_id": {"type": "keyword"},
      "doc_type": {"type": "keyword"},
      "text_content": {"type": "text"},
      "embedding": {
        "type": "knn_vector",
        "dimension": 1536,
        "method": {
          "name": "hnsw",
          "engine": "nmslib"
        }
      },
      "metadata": {"type": "object"},
      "timestamp": {"type": "date"}
    }
  }
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: Agent Sequential Execution

*For any* crisis event, when the orchestrator processes it, all three agents (PLANNER, EXECUTOR, NEGOTIATOR) should execute in sequential order, with each agent receiving the structured output from the previous agent, and state should be persisted between agent transitions.

**Validates: Requirements 1.2, 1.3, 1.4**

### Property 2: Multimodal Input Processing

*For any* crisis input containing a combination of text, images, and sensor data, the PLANNER agent should process all provided modalities and integrate data from all three sources (weather APIs, camera feeds, ERP system).

**Validates: Requirements 2.1, 2.2**

### Property 3: Risk Assessment Schema Completeness

*For any* risk assessment generated by the PLANNER agent, the output should contain all required fields: risk severity score, affected routes list, impacted suppliers list, estimated delay hours, and recommended urgency level.

**Validates: Requirements 2.3, 13.3**

### Property 4: Crisis Prioritization Ordering

*For any* set of concurrent crisis events, when the PLANNER agent prioritizes them, the resulting order should be sorted by severity score (descending) with business impact as a tiebreaker.

**Validates: Requirements 2.5**

### Property 5: Entity Extraction from Unstructured Text

*For any* unstructured text input describing a supply chain disruption, the PLANNER agent should extract structured entities including locations, route identifiers, and supplier names.

**Validates: Requirements 2.6**

### Property 6: Minimum Strategy Generation Count

*For any* risk assessment input, the EXECUTOR agent should generate at least three distinct mitigation strategies with different action plans.

**Validates: Requirements 3.1**

### Property 7: Monte Carlo Iteration Minimum

*For any* mitigation strategy simulation, the EXECUTOR agent should run at least 1000 Monte Carlo iterations and return percentile distributions (p50, p90) for cost and time metrics.

**Validates: Requirements 3.2**

### Property 8: Strategy Ranking Correctness

*For any* set of simulation results, when the EXECUTOR agent ranks strategies, they should be ordered by a weighted score combining cost savings (weight 0.5), time to resolution (weight 0.3), and risk (weight 0.2).

**Validates: Requirements 3.3**

### Property 9: Cost Savings Calculation

*For any* mitigation strategy, the cost savings metric should be calculated as ((baseline_cost - strategy_cost) / baseline_cost) * 100, and should include transportation costs, delay penalties, and opportunity costs in the calculation.

**Validates: Requirements 3.4, 7.1, 7.3**

### Property 10: Optimal Strategy Selection

*For any* set of strategies meeting time constraints, the EXECUTOR agent should select the strategy with the highest cost savings percentage.

**Validates: Requirements 3.5**

### Property 11: Email Content Completeness

*For any* supplier communication email generated by the NEGOTIATOR agent, the email body should contain: affected shipment identifiers, alternative arrangement details, timeline expectations, and supplier-specific information based on relationship tier.

**Validates: Requirements 4.2, 4.3, 13.5**

### Property 12: Communication Audit Logging

*For any* email sent by the NEGOTIATOR agent, an audit log entry should be created containing: crisis ID, supplier ID, email content, delivery status, timestamp, and SES message ID.

**Validates: Requirements 1.5, 4.5, 11.5**

### Property 13: Data Normalization Schema Conformance

*For any* sensor data processed by the Multimodal RAG system, the normalized output should conform to the unified schema with standardized field names and data types.

**Validates: Requirements 5.4**

### Property 14: Vector Embedding Persistence

*For any* historical crisis event, vector embeddings should be stored in OpenSearch and retrievable via similarity search with the crisis ID as a reference.

**Validates: Requirements 5.5**

### Property 15: End-to-End Workflow Latency

*For any* crisis event input, the complete workflow from submission to resolution (PLANNER → EXECUTOR → NEGOTIATOR) should complete within 90 seconds.

**Validates: Requirements 6.2**

### Property 16: Risk Assessment Latency

*For any* crisis input, the PLANNER agent should complete risk assessment and return structured output within 2 seconds of receiving the input.

**Validates: Requirements 2.4, 6.1**

### Property 17: RAG Query Latency

*For any* data retrieval query to the Multimodal RAG system, the response should be returned within 500 milliseconds.

**Validates: Requirements 5.6, 6.3**

### Property 18: Concurrent Crisis Handling

*For any* set of up to 10 concurrent crisis events, the system should process all events with latency metrics (risk assessment < 2s, total workflow < 90s) remaining within specified bounds for each event.

**Validates: Requirements 6.4**

### Property 19: Overload Queue Management

*For any* crisis submission when system load exceeds capacity (>10 concurrent events), the request should be queued and the response should include an estimated processing time.

**Validates: Requirements 6.5**

### Property 20: Historical Baseline Data Retention

*For any* crisis type, historical baseline cost data should be maintained and retrievable for cost comparison calculations.

**Validates: Requirements 7.4**

### Property 21: Cost Savings Report Aggregation

*For any* time period query, the system should generate cost savings reports correctly aggregated by crisis type and affected routes.

**Validates: Requirements 7.5**

### Property 22: API Response Schema Validation

*For any* API endpoint response, the JSON structure should validate against the OpenAPI 3.0 specification schema for that endpoint.

**Validates: Requirements 10.5**

### Property 23: API Authentication and Rate Limiting

*For any* API request without a valid API key, the system should return 401 Unauthorized, and for any client exceeding rate limits, the system should return 429 Too Many Requests.

**Validates: Requirements 10.4**

### Property 24: Webhook Callback Delivery

*For any* completed crisis resolution, if webhooks are registered for the "crisis.resolved" event, the system should POST resolution data to all registered webhook URLs.

**Validates: Requirements 10.6**

### Property 25: API Filtering Correctness

*For any* historical crisis query with filters (status, date range, min cost savings), the returned results should match all specified filter criteria.

**Validates: Requirements 10.3**

### Property 26: Role-Based Access Control

*For any* user with a specific role, API and dashboard access should be restricted to only the resources permitted for that role.

**Validates: Requirements 11.4**

### Property 27: Credential Rotation Compliance

*For any* ERP system authentication credential, the credential should be rotated according to the configured schedule (e.g., every 90 days).

**Validates: Requirements 11.3**

### Property 28: External API Retry with Exponential Backoff

*For any* failed external API call, the system should retry up to 3 times with exponentially increasing delays (e.g., 1s, 2s, 4s) between attempts.

**Validates: Requirements 12.1**

### Property 29: PLANNER Failure Handling

*For any* PLANNER agent failure during risk assessment, the system should send an alert notification to operators and queue the crisis event for manual review.

**Validates: Requirements 12.2**

### Property 30: EXECUTOR Fallback Strategy

*For any* EXECUTOR agent simulation failure, the system should fall back to rule-based strategy selection and still produce a valid mitigation strategy.

**Validates: Requirements 12.3**

### Property 31: NEGOTIATOR Email Retry Queue

*For any* email sending failure by the NEGOTIATOR agent, the email should be added to a retry queue and an operator notification should be sent.

**Validates: Requirements 12.4**

### Property 32: Circuit Breaker State Transitions

*For any* external service dependency, when failure rate exceeds threshold, the circuit breaker should transition to OPEN state, and after a timeout period, transition to HALF_OPEN for recovery testing.

**Validates: Requirements 12.5**

### Property 33: Graceful Degradation

*For any* non-critical component failure (e.g., dashboard, metrics collection), the core crisis resolution workflow (PLANNER → EXECUTOR → NEGOTIATOR) should continue operating.

**Validates: Requirements 12.6**

### Property 34: Prompt Template Variable Substitution

*For any* agent prompt template with variables, when the template is rendered with a context dictionary, all variables should be correctly substituted with their corresponding values.

**Validates: Requirements 13.1**

### Property 35: Prompt Version Control and Rollback

*For any* prompt template update, a new version should be created with metadata (version number, timestamp, author), and rollback to any previous version should restore that version's content.

**Validates: Requirements 13.2**

### Property 36: Risk Tolerance Configuration Impact

*For any* two EXECUTOR agent runs with different risk tolerance parameters on the same risk assessment, the selected strategies should differ in a way that reflects the risk tolerance difference.

**Validates: Requirements 13.4**

### Property 37: Dashboard Active Crisis Display

*For any* active crisis event, the Streamlit dashboard should display the crisis with its current status, assigned agent, and progress indicators.

**Validates: Requirements 9.1**

### Property 38: Dashboard Route Visualization

*For any* crisis with affected routes, the dashboard should highlight those routes on the supply chain network topology visualization.

**Validates: Requirements 9.2**

### Property 39: Dashboard Simulation Results Display

*For any* selected mitigation strategy, the dashboard should display the Monte Carlo simulation results including cost projections and percentile distributions.

**Validates: Requirements 9.3**

### Property 40: Dashboard Manual Override Functionality

*For any* active crisis, the dashboard should provide functional override controls that allow operators to pause, modify, or cancel the automated resolution workflow.

**Validates: Requirements 9.5**

### Property 41: Dashboard Historical Metrics Display

*For any* dashboard view, historical performance metrics (average resolution time, cost savings trends) should be calculated from stored crisis data and displayed with correct aggregations.

**Validates: Requirements 9.6**


## Error Handling

### Error Classification

The system implements a three-tier error classification:

1. **Recoverable Errors**: Temporary failures that can be resolved through retry
   - External API timeouts
   - Network connectivity issues
   - Rate limiting from external services
   - **Handling**: Exponential backoff retry (up to 3 attempts)

2. **Degradable Errors**: Failures in non-critical components
   - Dashboard rendering failures
   - Metrics collection failures
   - Webhook delivery failures
   - **Handling**: Log error, continue core workflow, notify operators

3. **Critical Errors**: Failures that prevent crisis resolution
   - Agent execution failures (PLANNER, EXECUTOR, NEGOTIATOR)
   - Database unavailability
   - Authentication failures
   - **Handling**: Activate fallback mechanisms, alert operators, queue for manual intervention

### Circuit Breaker Pattern

Implemented for all external service dependencies:

```python
class CircuitBreaker:
    def __init__(self, failure_threshold: int = 5, timeout_seconds: int = 60):
        self.state = "CLOSED"  # CLOSED, OPEN, HALF_OPEN
        self.failure_count = 0
        self.failure_threshold = failure_threshold
        self.timeout_seconds = timeout_seconds
        self.last_failure_time = None
        
    def call(self, func, *args, **kwargs):
        if self.state == "OPEN":
            if time.time() - self.last_failure_time > self.timeout_seconds:
                self.state = "HALF_OPEN"
            else:
                raise CircuitBreakerOpen("Service unavailable")
                
        try:
            result = func(*args, **kwargs)
            if self.state == "HALF_OPEN":
                self.state = "CLOSED"
                self.failure_count = 0
            return result
        except Exception as e:
            self.failure_count += 1
            self.last_failure_time = time.time()
            if self.failure_count >= self.failure_threshold:
                self.state = "OPEN"
            raise
```

### Fallback Strategies

**PLANNER Agent Failure**:
- Fallback: Use rule-based risk assessment based on keyword matching
- Alert: Send PagerDuty alert to on-call engineer
- Queue: Store event in manual review queue (DynamoDB table)

**EXECUTOR Agent Failure**:
- Fallback: Use predefined strategy templates based on crisis type
- Strategy: Select conservative option (higher cost but lower risk)
- Continue: Proceed to NEGOTIATOR with fallback strategy

**NEGOTIATOR Agent Failure**:
- Fallback: Use static email templates without personalization
- Retry: Queue emails for retry with exponential backoff
- Alert: Notify operators of communication failures

**RAG System Failure**:
- Fallback: Use cached data (Redis) even if stale
- Degraded Mode: Proceed with limited context
- Alert: Log warning, continue workflow

### Error Response Formats

**API Error Response**:
```json
{
  "error": {
    "code": "AGENT_FAILURE",
    "message": "PLANNER agent failed to complete risk assessment",
    "details": {
      "crisis_id": "crisis_20240115_001",
      "agent": "PLANNER",
      "timestamp": "2024-01-15T10:30:45Z",
      "retry_available": true
    },
    "request_id": "req_abc123"
  }
}
```

### Monitoring and Alerting

**CloudWatch Alarms**:
- Agent execution failures (threshold: 3 in 5 minutes)
- End-to-end latency > 90 seconds (threshold: 5% of requests)
- RAG query latency > 500ms (threshold: 10% of queries)
- Circuit breaker OPEN state (immediate alert)
- DynamoDB throttling events
- SES bounce rate > 5%

**Alert Channels**:
- Critical: PagerDuty (immediate escalation)
- Warning: Slack channel #chainmind-alerts
- Info: CloudWatch Logs Insights dashboard

## Testing Strategy

### Dual Testing Approach

The ChainMind Orchestrator employs both unit testing and property-based testing to ensure comprehensive correctness validation:

**Unit Tests**: Focus on specific examples, edge cases, and integration points
- Specific crisis scenarios (highway flood, port closure, supplier bankruptcy)
- Edge cases (empty inputs, malformed data, extreme values)
- Error conditions (API failures, timeouts, invalid responses)
- Integration between components (agent handoffs, database operations)

**Property-Based Tests**: Verify universal properties across all inputs
- Generate random crisis inputs with varying characteristics
- Test properties that should hold for ALL valid inputs
- Comprehensive coverage through randomization (minimum 100 iterations per property)
- Catch edge cases that manual test design might miss

### Property-Based Testing Configuration

**Framework**: Hypothesis (Python)

**Configuration**:
```python
from hypothesis import given, settings, strategies as st

@settings(max_examples=100, deadline=None)
@given(
    crisis_input=st.builds(CrisisInput, ...)
)
def test_property_1_agent_sequential_execution(crisis_input):
    """
    Feature: chainmind-orchestrator, Property 1: Agent Sequential Execution
    
    For any crisis event, when the orchestrator processes it, all three agents
    (PLANNER, EXECUTOR, NEGOTIATOR) should execute in sequential order.
    """
    # Test implementation
```

**Test Tagging Convention**:
Every property-based test must include a docstring with:
- Feature name: `chainmind-orchestrator`
- Property number and title from design document
- Property statement (the "for any" statement)

### Unit Testing Strategy

**Test Organization**:
```
tests/
├── unit/
│   ├── test_planner_agent.py
│   ├── test_executor_agent.py
│   ├── test_negotiator_agent.py
│   ├── test_orchestrator.py
│   ├── test_rag_system.py
│   └── test_api_endpoints.py
├── integration/
│   ├── test_agent_pipeline.py
│   ├── test_end_to_end_workflow.py
│   └── test_external_integrations.py
├── property/
│   ├── test_properties_agents.py
│   ├── test_properties_performance.py
│   ├── test_properties_data.py
│   └── test_properties_api.py
└── fixtures/
    ├── sample_crisis_events.json
    ├── mock_weather_data.json
    └── mock_erp_responses.json
```

**Key Unit Test Examples**:

1. **Highway Flood Scenario** (Requirement 14):
```python
def test_nh44_flood_scenario():
    """Test the specific NH44 highway flood use case from requirements."""
    crisis_input = CrisisInput(
        text_description="Flood blocks NH44 highway",
        images=[],
        sensor_data=None,
        timestamp=datetime.now(),
        source="api"
    )
    
    result = orchestrator.handle_crisis_event(crisis_input)
    
    assert result.resolution_time_seconds <= 90
    assert result.cost_savings_pct >= 25
    assert "Nagpur" in result.selected_strategy.description
    assert len(result.communications_sent) > 0
```

2. **Empty Input Handling**:
```python
def test_empty_crisis_description():
    """Test that empty crisis descriptions are rejected."""
    crisis_input = CrisisInput(
        text_description="",
        images=[],
        sensor_data=None,
        timestamp=datetime.now(),
        source="api"
    )
    
    with pytest.raises(ValidationError):
        orchestrator.handle_crisis_event(crisis_input)
```

3. **Agent Failure Fallback**:
```python
def test_planner_failure_triggers_fallback():
    """Test that PLANNER failure activates fallback mechanism."""
    with mock.patch('planner_agent.analyze_crisis', side_effect=Exception("Bedrock timeout")):
        crisis_input = create_sample_crisis()
        result = orchestrator.handle_crisis_event(crisis_input)
        
        assert result.fallback_used == True
        assert result.alerts_sent > 0
        assert result.status == "QUEUED_FOR_MANUAL_REVIEW"
```

### Property-Based Test Examples

**Property 1: Agent Sequential Execution**:
```python
@settings(max_examples=100)
@given(crisis_input=crisis_input_strategy())
def test_property_1_agent_sequential_execution(crisis_input):
    """
    Feature: chainmind-orchestrator, Property 1: Agent Sequential Execution
    """
    execution_log = []
    
    with mock.patch.object(PlannerAgent, 'analyze_crisis', wraps=planner.analyze_crisis) as planner_spy, \
         mock.patch.object(ExecutorAgent, 'generate_strategies', wraps=executor.generate_strategies) as executor_spy, \
         mock.patch.object(NegotiatorAgent, 'generate_email', wraps=negotiator.generate_email) as negotiator_spy:
        
        orchestrator.handle_crisis_event(crisis_input)
        
        # Verify call order
        planner_call_time = planner_spy.call_args_list[0][1]['timestamp']
        executor_call_time = executor_spy.call_args_list[0][1]['timestamp']
        negotiator_call_time = negotiator_spy.call_args_list[0][1]['timestamp']
        
        assert planner_call_time < executor_call_time < negotiator_call_time
```

**Property 9: Cost Savings Calculation**:
```python
@settings(max_examples=100)
@given(
    baseline_cost=st.floats(min_value=1000, max_value=100000),
    strategy_cost=st.floats(min_value=500, max_value=100000)
)
def test_property_9_cost_savings_calculation(baseline_cost, strategy_cost):
    """
    Feature: chainmind-orchestrator, Property 9: Cost Savings Calculation
    """
    expected_savings = ((baseline_cost - strategy_cost) / baseline_cost) * 100
    
    strategy = MitigationStrategy(estimated_cost=strategy_cost)
    result = executor.calculate_cost_savings(strategy, baseline_cost)
    
    assert abs(result.cost_savings_pct - expected_savings) < 0.01
```

### Integration Testing

**End-to-End Workflow Test**:
```python
@pytest.mark.integration
def test_complete_crisis_resolution_workflow():
    """Test the complete workflow from API submission to email delivery."""
    # Submit crisis via API
    response = client.post('/v1/crisis', json={
        "text_description": "Severe weather delays at Port of Mumbai",
        "priority": "HIGH"
    })
    crisis_id = response.json()['crisis_id']
    
    # Wait for resolution (with timeout)
    start_time = time.time()
    while time.time() - start_time < 120:  # 2 minute timeout
        status_response = client.get(f'/v1/crisis/{crisis_id}')
        if status_response.json()['status'] == 'RESOLVED':
            break
        time.sleep(1)
    
    # Verify resolution
    final_status = client.get(f'/v1/crisis/{crisis_id}').json()
    assert final_status['status'] == 'RESOLVED'
    assert final_status['resolution_time_seconds'] <= 90
    assert final_status['cost_savings_pct'] >= 25
    assert len(final_status['communications_sent']) > 0
```

### Performance Testing

**Load Testing** (using Locust):
```python
class CrisisLoadTest(HttpUser):
    wait_time = between(1, 3)
    
    @task
    def submit_crisis(self):
        self.client.post('/v1/crisis', json={
            "text_description": f"Crisis event {uuid.uuid4()}",
            "priority": random.choice(["LOW", "MEDIUM", "HIGH"])
        })
```

**Latency Benchmarks**:
- Risk assessment: < 2 seconds (p95)
- RAG queries: < 500ms (p95)
- End-to-end workflow: < 90 seconds (p95)
- API response time: < 200ms (p95)

### Test Data Generation

**Hypothesis Strategies**:
```python
crisis_input_strategy = st.builds(
    CrisisInput,
    text_description=st.text(min_size=10, max_size=500),
    images=st.lists(st.text(regex=r's3://[\w-]+/[\w-]+\.jpg'), max_size=5),
    sensor_data=st.one_of(st.none(), st.dictionaries(
        keys=st.sampled_from(['temperature', 'humidity', 'pressure']),
        values=st.floats(min_value=-50, max_value=150)
    )),
    timestamp=st.datetimes(min_value=datetime(2024, 1, 1)),
    source=st.sampled_from(['api', 'webhook', 'dashboard'])
)
```

### Continuous Integration

**GitHub Actions Workflow**:
```yaml
name: ChainMind CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: '3.11'
      - name: Install dependencies
        run: pip install -r requirements.txt
      - name: Run unit tests
        run: pytest tests/unit/ -v
      - name: Run property-based tests
        run: pytest tests/property/ -v --hypothesis-show-statistics
      - name: Run integration tests
        run: pytest tests/integration/ -v
      - name: Check coverage
        run: pytest --cov=chainmind --cov-report=xml
      - name: Upload coverage
        uses: codecov/codecov-action@v2
```

### Test Coverage Goals

- Unit test coverage: > 85%
- Property-based test coverage: All 41 properties implemented
- Integration test coverage: All critical paths (agent pipeline, API endpoints, error handling)
- End-to-end test coverage: All user-facing workflows

### Mocking Strategy

**External Services**:
- AWS Bedrock: Mock with predefined responses for deterministic testing
- Weather APIs: Use fixture data from `tests/fixtures/`
- ERP System: Mock REST API with configurable responses
- AWS SES: Mock email sending, verify call arguments

**Example Mock**:
```python
@pytest.fixture
def mock_bedrock():
    with mock.patch('boto3.client') as mock_client:
        bedrock_mock = mock.Mock()
        bedrock_mock.invoke_model.return_value = {
            'body': json.dumps({
                'risk_severity': 'HIGH',
                'affected_routes': [...]
            })
        }
        mock_client.return_value = bedrock_mock
        yield bedrock_mock
```

## Deployment Architecture

### Infrastructure as Code

**Terraform Modules**:
```
terraform/
├── modules/
│   ├── agents/          # ECS services for agents
│   ├── api/             # API Gateway + Lambda
│   ├── data/            # DynamoDB, OpenSearch, Redis
│   ├── ml/              # Bedrock, SageMaker
│   └── monitoring/      # CloudWatch, X-Ray
├── environments/
│   ├── dev/
│   ├── staging/
│   └── production/
└── main.tf
```

### Deployment Pipeline

```mermaid
graph LR
    A[Git Push] --> B[GitHub Actions]
    B --> C[Run Tests]
    C --> D{Tests Pass?}
    D -->|No| E[Fail Build]
    D -->|Yes| F[Build Docker Images]
    F --> G[Push to ECR]
    G --> H[Deploy to Dev]
    H --> I[Integration Tests]
    I --> J{Tests Pass?}
    J -->|No| K[Rollback]
    J -->|Yes| L[Deploy to Staging]
    L --> M[Manual Approval]
    M --> N[Deploy to Production]
    N --> O[Health Checks]
    O --> P{Healthy?}
    P -->|No| Q[Auto Rollback]
    P -->|Yes| R[Complete]
```

### Monitoring Dashboard

**Key Metrics**:
- Crisis resolution rate (per hour)
- Average resolution time
- Average cost savings percentage
- Agent success rates (PLANNER, EXECUTOR, NEGOTIATOR)
- API latency (p50, p95, p99)
- Error rates by component
- External service health (weather API, ERP, SES)

### Scaling Configuration

**ECS Auto-Scaling**:
- Min tasks: 2
- Max tasks: 10
- Scale up: CPU > 70% for 2 minutes
- Scale down: CPU < 30% for 5 minutes

**DynamoDB Auto-Scaling**:
- Read capacity: 5-100 units
- Write capacity: 5-100 units
- Target utilization: 70%

## Security Considerations

### Authentication and Authorization

- API Gateway: API key authentication with AWS WAF
- Dashboard: Cognito user pools with MFA
- Inter-service: IAM roles with least privilege
- ERP integration: OAuth 2.0 with token refresh

### Data Protection

- At rest: AES-256 encryption for all storage services
- In transit: TLS 1.3 for all connections
- Secrets: AWS Secrets Manager with automatic rotation
- PII handling: Tokenization for supplier contact information

### Compliance

- Audit logging: All data access logged to CloudWatch
- Data retention: 90-day retention for audit logs
- Data residency: Configurable AWS region deployment
- Access control: Role-based access with regular reviews

## Capstone Demonstration Plan

### Demo Scenario

**Input**: "Flood blocks NH44 highway"

**Expected Flow**:
1. Submit via Streamlit dashboard (t=0s)
2. PLANNER identifies affected routes (t=2s)
3. EXECUTOR simulates 3 strategies, selects Nagpur route (t=45s)
4. NEGOTIATOR sends 2 supplier emails (t=75s)
5. Dashboard shows 28% cost savings (t=87s)

### Demo Preparation

1. Pre-load ERP system with NH44 route data
2. Configure weather API with flood alert for NH44 region
3. Set up test supplier email addresses
4. Enable detailed logging for replay
5. Prepare dashboard with network topology visualization

### Success Criteria

- ✓ End-to-end resolution < 90 seconds
- ✓ Cost savings ≥ 25%
- ✓ All three agents execute successfully
- ✓ Emails delivered to suppliers
- ✓ Dashboard visualizes alternative route
- ✓ Complete audit trail in logs
