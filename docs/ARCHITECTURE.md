# Technical Architecture Document

## System Overview

The Stock Market Trading System is a distributed, event-driven application designed to handle real-time order matching and market data visualization. The architecture follows microservices principles with clear separation of concerns.

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client Layer                             │
├──────────────────────┬──────────────────────────────────────────┤
│   Frontend UI        │        Market Dashboard                  │
│   (React/Vue)        │        (React + Charts)                  │
│   Port: 3000         │        Port: 3001                        │
└──────────┬───────────┴──────────────┬───────────────────────────┘
           │                          │
           │ HTTP/WebSocket            │ HTTP/WebSocket
           │                          │
┌──────────▼──────────────────────────▼───────────────────────────┐
│                    Message Broker Layer                          │
│                         Apache Kafka                             │
│  ┌──────────────┐              ┌──────────────┐                 │
│  │ order-input  │              │ order-output │                 │
│  │   (topic)    │              │   (topic)    │                 │
│  └──────────────┘              └──────────────┘                 │
└──────────┬──────────────────────────┬───────────────────────────┘
           │                          │
           │ Consume                  │ Produce
           │                          │
┌──────────▼──────────────────────────┴───────────────────────────┐
│                    Business Logic Layer                           │
│                      Crossing Engine                              │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  Order Consumer  →  Order Matcher  →  Execution Producer  │  │
│  │                                                             │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │  │
│  │  │ Validation   │  │ Order Book   │  │ Trade Logger │    │  │
│  │  │              │  │ Management   │  │              │    │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘    │  │
│  └────────────────────────────────────────────────────────────┘  │
└──────────┬───────────────────────────────────────────────────────┘
           │
           │ Write
           │
┌──────────▼───────────────────────────────────────────────────────┐
│                        Data Layer                                 │
│                      PostgreSQL/TimescaleDB                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │   trades     │  │  order_book  │  │ market_data  │           │
│  │   table      │  │   snapshots  │  │   ticks      │           │
│  └──────────────┘  └──────────────┘  └──────────────┘           │
└───────────────────────────────────────────────────────────────────┘
```

---

## Component Details

### 1. Crossing Engine

#### Responsibilities
- Consume orders from `order-input` Kafka topic
- Validate order parameters (price, quantity, symbol, user_id)
- Maintain in-memory order book for each symbol
- Execute matching algorithm (price-time priority)
- Generate execution reports
- Publish executions to `order-output` Kafka topic
- Persist market data to database

#### Internal Architecture

```
Crossing Engine
├── Kafka Consumer Service
│   ├── Subscribes to: order-input
│   ├── Consumer Groups: crossing-engine-group
│   └── Error Handling: Dead Letter Queue
│
├── Order Processing Pipeline
│   ├── Order Validator
│   │   ├── Schema validation
│   │   ├── Business rule checks
│   │   └── Duplicate detection
│   │
│   ├── Order Book Manager
│   │   ├── Symbol-specific order books
│   │   ├── Bid/Ask price levels
│   │   ├── Price-time priority queues
│   │   └── Order state management
│   │
│   └── Matching Engine
│       ├── Price matching logic
│       ├── Partial fill handling
│       ├── Trade generation
│       └── Order book updates
│
├── Execution Service
│   ├── Execution report generation
│   ├── Kafka producer (order-output)
│   └── Execution confirmation
│
└── Data Persistence Service
    ├── Trade persistence
    ├── Order book snapshots
    └── Market data aggregation
```

#### Order Matching Algorithm

**Price-Time Priority**:
1. Orders sorted by price (best price first)
2. Within same price, sorted by timestamp (earliest first)
3. Buy orders match with sell orders when:
   - Buy price >= Sell price (for limit orders)
   - Market orders match immediately at best available price

**Matching Process**:
```
1. New order arrives (e.g., BUY 100 shares @ $50)
2. Check opposite side of order book (SELL orders)
3. Find matching orders:
   - SELL @ $50 or lower
   - Sort by price (lowest first), then time
4. Execute matches:
   - Full match: Order fully filled
   - Partial match: Remaining quantity added to order book
5. Generate execution reports
6. Update order book
7. Persist trade data
```

#### Data Models

**Order Schema** (Kafka Message):
```json
{
  "order_id": "uuid",
  "user_id": "string",
  "symbol": "string",
  "side": "BUY" | "SELL",
  "quantity": "integer",
  "price": "decimal",
  "order_type": "LIMIT" | "MARKET",
  "timestamp": "iso8601"
}
```

**Execution Schema** (Kafka Message):
```json
{
  "execution_id": "uuid",
  "order_id": "uuid",
  "user_id": "string",
  "symbol": "string",
  "side": "BUY" | "SELL",
  "executed_quantity": "integer",
  "executed_price": "decimal",
  "execution_time": "iso8601",
  "status": "FILLED" | "PARTIAL"
}
```

---

### 2. Frontend UI

#### Responsibilities
- Provide order entry interface
- Display execution feed in real-time
- Show order history and status
- Manage user session (if authentication is added)

#### Component Structure

```
Frontend UI
├── Order Entry Component
│   ├── Order form (symbol, side, quantity, price)
│   ├── Order type selector
│   ├── Validation
│   └── Submit handler
│
├── Execution Feed Component
│   ├── Real-time execution list
│   ├── Filter by symbol/user
│   └── Execution details modal
│
├── Order History Component
│   ├── Pending orders
│   ├── Filled orders
│   └── Cancelled orders
│
└── Kafka Service
    ├── Producer (order-input)
    ├── Consumer (order-output, filtered by user_id)
    └── Connection management
```

#### Kafka Integration

**Producer Configuration**:
- Topic: `order-input`
- Key: `user_id` (for partitioning)
- Serialization: JSON

**Consumer Configuration**:
- Topic: `order-output`
- Consumer Group: `frontend-ui-{user_id}`
- Filter: Messages where `user_id` matches current user
- Offset Management: Latest (for new users) or stored offset

---

### 3. Market Dashboard

#### Responsibilities
- Visualize market depth (order book)
- Display real-time price charts
- Show trade ticker
- Display market statistics

#### Component Structure

```
Market Dashboard
├── Market Depth Component
│   ├── Bid ladder (price levels, quantities)
│   ├── Ask ladder (price levels, quantities)
│   ├── Spread indicator
│   └── Real-time updates
│
├── Price Chart Component
│   ├── Candlestick chart
│   ├── Volume bars
│   ├── Technical indicators (optional)
│   └── Time range selector
│
├── Trade Ticker Component
│   ├── Recent executions list
│   ├── Price change indicators
│   └── Auto-scroll
│
└── Market Statistics Component
    ├── High/Low/Open/Close
    ├── Volume
    ├── VWAP (Volume Weighted Average Price)
    └── Last trade price
```

#### Data Source Strategy

**Option 1: Database Queries**
- Poll database at intervals (e.g., 1 second)
- Query aggregated data (order book snapshots, OHLCV)
- Pros: Simple, reliable
- Cons: Higher latency

**Option 2: Kafka Stream Processing**
- Consume from `order-output` topic
- Aggregate in real-time (client-side or via separate service)
- Pros: Lower latency, real-time
- Cons: More complex

**Option 3: WebSocket Server**
- Separate service aggregates Kafka data
- Pushes updates via WebSocket
- Pros: Efficient, low latency
- Cons: Additional service to maintain

**Recommended**: Start with Option 1, upgrade to Option 3 for production.

---

## Database Schema

### Trades Table
```sql
CREATE TABLE trades (
    trade_id UUID PRIMARY KEY,
    execution_id UUID NOT NULL,
    symbol VARCHAR(10) NOT NULL,
    buyer_order_id UUID NOT NULL,
    seller_order_id UUID NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    quantity INTEGER NOT NULL,
    trade_time TIMESTAMP NOT NULL,
    INDEX idx_symbol_time (symbol, trade_time),
    INDEX idx_trade_time (trade_time)
);
```

### Order Book Snapshots
```sql
CREATE TABLE order_book_snapshots (
    snapshot_id UUID PRIMARY KEY,
    symbol VARCHAR(10) NOT NULL,
    snapshot_time TIMESTAMP NOT NULL,
    bid_levels JSONB,  -- [{price, quantity}, ...]
    ask_levels JSONB,  -- [{price, quantity}, ...]
    spread DECIMAL(10, 2),
    INDEX idx_symbol_time (symbol, snapshot_time)
);
```

### Market Data Ticks
```sql
CREATE TABLE market_data_ticks (
    tick_id UUID PRIMARY KEY,
    symbol VARCHAR(10) NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    volume INTEGER NOT NULL,
    tick_time TIMESTAMP NOT NULL,
    INDEX idx_symbol_time (symbol, tick_time)
);
```

**Note**: For production, consider TimescaleDB (PostgreSQL extension) for better time-series performance.

---

## Kafka Topics Configuration

### order-input Topic
- **Partitions**: 3-5 (for parallel processing)
- **Replication Factor**: 2-3
- **Retention**: 7 days
- **Key**: `user_id` (for partitioning)
- **Message Format**: JSON

### order-output Topic
- **Partitions**: 3-5
- **Replication Factor**: 2-3
- **Retention**: 7 days
- **Key**: `user_id` (for partitioning)
- **Message Format**: JSON

### Topic Creation Script
```bash
# Create topics
kafka-topics.sh --create \
  --bootstrap-server localhost:9092 \
  --topic order-input \
  --partitions 3 \
  --replication-factor 1

kafka-topics.sh --create \
  --bootstrap-server localhost:9092 \
  --topic order-output \
  --partitions 3 \
  --replication-factor 1
```

---

## Performance Considerations

### Latency Requirements
- **Order Processing**: < 100ms (end-to-end)
- **Execution Notification**: < 200ms
- **Dashboard Updates**: < 500ms

### Throughput Requirements
- **Orders per second**: 100-1000 (depending on scale)
- **Concurrent users**: 10-100
- **Market data updates**: 10-100 per second

### Optimization Strategies
1. **In-Memory Order Book**: Keep active order book in memory
2. **Batch Database Writes**: Write trades in batches
3. **Connection Pooling**: Reuse database connections
4. **Kafka Batching**: Batch Kafka messages when possible
5. **Caching**: Cache market statistics in dashboard

---

## Error Handling

### Order Validation Errors
- Invalid price/quantity → Reject order, send error message
- Insufficient balance → Reject order (if balance checking implemented)
- Invalid symbol → Reject order

### System Errors
- Kafka connection failure → Retry with exponential backoff
- Database connection failure → Queue writes, retry later
- Order book corruption → Restore from database snapshot

### Dead Letter Queue
- Failed orders → Send to `order-input-dlq` topic
- Log errors for debugging
- Manual review and reprocessing

---

## Security Considerations

### Authentication & Authorization
- User authentication (JWT tokens)
- Order ownership validation
- API rate limiting

### Data Validation
- Input sanitization
- SQL injection prevention
- Schema validation on Kafka messages

### Network Security
- HTTPS for frontend
- TLS for Kafka (in production)
- Database connection encryption

---

## Monitoring & Observability

### Metrics to Track
- Order processing latency
- Order matching rate
- Kafka consumer lag
- Database query performance
- Error rates

### Logging
- Structured logging (JSON format)
- Log levels: DEBUG, INFO, WARN, ERROR
- Centralized logging (ELK stack or similar)

### Health Checks
- Crossing engine health endpoint
- Kafka connectivity check
- Database connectivity check

---

## Deployment Architecture

### Development
- All services on local machine
- Docker Compose for infrastructure (Kafka, PostgreSQL)
- Services run directly (not containerized)

### Production (Recommended)
- Containerized services (Docker)
- Kubernetes orchestration (optional)
- Load balancer for frontend
- Kafka cluster (3+ brokers)
- PostgreSQL with replication

---

## Scalability Considerations

### Horizontal Scaling
- **Crossing Engine**: Multiple instances (partition by symbol)
- **Frontend UI**: Stateless, scale horizontally
- **Dashboard**: Stateless, scale horizontally

### Vertical Scaling
- Increase Kafka partitions
- Database read replicas
- Caching layer (Redis)

---

## Technology Choices Rationale

| Technology | Rationale |
|------------|-----------|
| **Kafka** | Industry standard for event streaming, high throughput, durability |
| **PostgreSQL** | Reliable, ACID compliance, good for structured data |
| **React** | Popular, component-based, good ecosystem |
| **Python/Java** | Python: Easier for learning, Java: Better performance |

---

## Future Architecture Enhancements

1. **Microservices Split**: Separate order validation, matching, and persistence
2. **CQRS Pattern**: Separate read/write models
3. **Event Sourcing**: Store all events, rebuild state from events
4. **GraphQL API**: More flexible data fetching for dashboard
5. **WebSocket Support**: Lower latency for real-time updates
6. **Redis Cache**: Cache order book and market statistics

