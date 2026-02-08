# Setup and Installation Guide

This guide will walk you through setting up the Stock Market Trading System from scratch.

---

## Prerequisites

Before you begin, ensure you have the following installed:

- **Docker Desktop** (v20.10+) - [Download](https://www.docker.com/products/docker-desktop)
- **Node.js** (v16+) and npm - [Download](https://nodejs.org/)
- **Python** (v3.9+) and pip - [Download](https://www.python.org/downloads/)
- **Git** - [Download](https://git-scm.com/downloads)

### Verify Installations

```bash
# Check Docker
docker --version
docker-compose --version

# Check Node.js
node --version
npm --version

# Check Python
python --version
pip --version

# Check Git
git --version
```

---

## Step 1: Clone the Repository

```bash
git clone <your-repository-url>
cd stock-trading-system
```

---

## Step 2: Set Up Infrastructure (Kafka & PostgreSQL)

We'll use Docker Compose to run Kafka, Zookeeper, and PostgreSQL.

### Create `docker-compose.yml`

```yaml
version: '3.8'

services:
  zookeeper:
    image: confluentinc/cp-zookeeper:latest
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000
    ports:
      - "2181:2181"

  kafka:
    image: confluentinc/cp-kafka:latest
    depends_on:
      - zookeeper
    ports:
      - "9092:9092"
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1

  postgres:
    image: postgres:14
    environment:
      POSTGRES_USER: trading_user
      POSTGRES_PASSWORD: trading_pass
      POSTGRES_DB: trading_db
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

### Start Infrastructure Services

```bash
docker-compose up -d
```

### Verify Services are Running

```bash
# Check Docker containers
docker-compose ps

# Test Kafka (should return metadata)
docker exec -it stock-trading-system-kafka-1 kafka-broker-api-versions --bootstrap-server localhost:9092

# Test PostgreSQL
docker exec -it stock-trading-system-postgres-1 psql -U trading_user -d trading_db -c "SELECT version();"
```

---

## Step 3: Create Kafka Topics

Create a script to set up Kafka topics.

### Create `kafka-setup/create-topics.sh`

```bash
#!/bin/bash

KAFKA_CONTAINER="stock-trading-system-kafka-1"
BOOTSTRAP_SERVER="localhost:9092"

echo "Creating Kafka topics..."

# Create order-input topic
docker exec $KAFKA_CONTAINER kafka-topics.sh --create \
  --bootstrap-server localhost:9092 \
  --topic order-input \
  --partitions 3 \
  --replication-factor 1 \
  --if-not-exists

# Create order-output topic
docker exec $KAFKA_CONTAINER kafka-topics.sh --create \
  --bootstrap-server localhost:9092 \
  --topic order-output \
  --partitions 3 \
  --replication-factor 1 \
  --if-not-exists

echo "Topics created successfully!"

# List topics to verify
docker exec $KAFKA_CONTAINER kafka-topics.sh --list --bootstrap-server localhost:9092
```

### Make Script Executable and Run

```bash
chmod +x kafka-setup/create-topics.sh
./kafka-setup/create-topics.sh
```

**Windows PowerShell Alternative**:
```powershell
# Create topics manually
docker exec stock-trading-system-kafka-1 kafka-topics.sh --create --bootstrap-server localhost:9092 --topic order-input --partitions 3 --replication-factor 1
docker exec stock-trading-system-kafka-1 kafka-topics.sh --create --bootstrap-server localhost:9092 --topic order-output --partitions 3 --replication-factor 1
```

---

## Step 4: Set Up Database Schema

### Create `database/migrations/schema.sql`

```sql
-- Create trades table
CREATE TABLE IF NOT EXISTS trades (
    trade_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    execution_id UUID NOT NULL,
    symbol VARCHAR(10) NOT NULL,
    buyer_order_id UUID NOT NULL,
    seller_order_id UUID NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    quantity INTEGER NOT NULL,
    trade_time TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Create indexes for performance
CREATE INDEX IF NOT EXISTS idx_trades_symbol_time ON trades(symbol, trade_time);
CREATE INDEX IF NOT EXISTS idx_trades_time ON trades(trade_time);

-- Create order book snapshots table
CREATE TABLE IF NOT EXISTS order_book_snapshots (
    snapshot_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    symbol VARCHAR(10) NOT NULL,
    snapshot_time TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    bid_levels JSONB,
    ask_levels JSONB,
    spread DECIMAL(10, 2)
);

CREATE INDEX IF NOT EXISTS idx_orderbook_symbol_time ON order_book_snapshots(symbol, snapshot_time);

-- Create market data ticks table
CREATE TABLE IF NOT EXISTS market_data_ticks (
    tick_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    symbol VARCHAR(10) NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    volume INTEGER NOT NULL,
    tick_time TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_ticks_symbol_time ON market_data_ticks(symbol, tick_time);
```

### Run Database Migration

```bash
# Using psql
docker exec -i stock-trading-system-postgres-1 psql -U trading_user -d trading_db < database/migrations/schema.sql

# Or connect interactively
docker exec -it stock-trading-system-postgres-1 psql -U trading_user -d trading_db
# Then paste the SQL commands
```

---

## Step 5: Set Up Crossing Engine

### Create Project Structure

```bash
mkdir -p crossing-engine/src/{matching,kafka,database}
cd crossing-engine
```

### Create `requirements.txt`

```txt
kafka-python==2.0.2
psycopg2-binary==2.9.9
python-dotenv==1.0.0
pydantic==2.5.0
fastapi==0.104.1
uvicorn==0.24.0
```

### Install Dependencies

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Mac/Linux
source venv/bin/activate

pip install -r requirements.txt
```

### Create `.env` File

```env
KAFKA_BOOTSTRAP_SERVERS=localhost:9092
KAFKA_ORDER_INPUT_TOPIC=order-input
KAFKA_ORDER_OUTPUT_TOPIC=order-output
KAFKA_CONSUMER_GROUP=crossing-engine-group

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=trading_db
DATABASE_USER=trading_user
DATABASE_PASSWORD=trading_pass
```

### Basic Crossing Engine Structure

Create `src/main.py`:

```python
from kafka import KafkaConsumer, KafkaProducer
import json
import os
from dotenv import load_dotenv

load_dotenv()

def main():
    # Initialize Kafka consumer and producer
    consumer = KafkaConsumer(
        os.getenv('KAFKA_ORDER_INPUT_TOPIC'),
        bootstrap_servers=os.getenv('KAFKA_BOOTSTRAP_SERVERS'),
        value_deserializer=lambda m: json.loads(m.decode('utf-8')),
        group_id=os.getenv('KAFKA_CONSUMER_GROUP')
    )
    
    producer = KafkaProducer(
        bootstrap_servers=os.getenv('KAFKA_BOOTSTRAP_SERVERS'),
        value_serializer=lambda v: json.dumps(v).encode('utf-8')
    )
    
    print("Crossing Engine started. Waiting for orders...")
    
    for message in consumer:
        order = message.value
        print(f"Received order: {order}")
        
        # TODO: Implement order matching logic
        # For now, just echo back
        execution = {
            "execution_id": "exec-123",
            "order_id": order.get("order_id"),
            "status": "FILLED",
            "executed_quantity": order.get("quantity"),
            "executed_price": order.get("price")
        }
        
        producer.send(os.getenv('KAFKA_ORDER_OUTPUT_TOPIC'), value=execution)
        print(f"Sent execution: {execution}")

if __name__ == "__main__":
    main()
```

### Run Crossing Engine

```bash
python src/main.py
```

---

## Step 6: Set Up Frontend UI

### Create Project Structure

```bash
cd ..
mkdir frontend-ui
cd frontend-ui
```

### Initialize React App

```bash
npx create-react-app . --template typescript
# Or use Vite for faster setup
npm create vite@latest . -- --template react
```

### Install Dependencies

```bash
npm install kafkajs axios
npm install @mui/material @emotion/react @emotion/styled  # Optional: Material-UI
```

### Create `.env` File

```env
REACT_APP_KAFKA_BROKER=localhost:9092
REACT_APP_ORDER_INPUT_TOPIC=order-input
REACT_APP_ORDER_OUTPUT_TOPIC=order-output
```

### Basic Kafka Service

Create `src/services/kafkaService.js`:

```javascript
import { Kafka } from 'kafkajs';

const kafka = new Kafka({
  clientId: 'frontend-ui',
  brokers: [process.env.REACT_APP_KAFKA_BROKER || 'localhost:9092']
});

const producer = kafka.producer();
const consumer = kafka.consumer({ groupId: 'frontend-ui-group' });

export const connectKafka = async () => {
  await producer.connect();
  await consumer.connect();
  await consumer.subscribe({ 
    topic: process.env.REACT_APP_ORDER_OUTPUT_TOPIC || 'order-output' 
  });
};

export const sendOrder = async (order) => {
  await producer.send({
    topic: process.env.REACT_APP_ORDER_INPUT_TOPIC || 'order-input',
    messages: [{ 
      key: order.user_id,
      value: JSON.stringify(order) 
    }]
  });
};

export const consumeExecutions = async (callback) => {
  await consumer.run({
    eachMessage: async ({ topic, partition, message }) => {
      const execution = JSON.parse(message.value.toString());
      callback(execution);
    }
  });
};

export const disconnectKafka = async () => {
  await producer.disconnect();
  await consumer.disconnect();
};
```

### Run Frontend UI

```bash
npm start
```

The app should open at `http://localhost:3000`

---

## Step 7: Set Up Market Dashboard

### Create Project Structure

```bash
cd ..
mkdir market-dashboard
cd market-dashboard
```

### Initialize React App

```bash
npm create vite@latest . -- --template react
```

### Install Dependencies

```bash
npm install
npm install chart.js react-chartjs-2 axios
npm install @mui/material @emotion/react @emotion/styled  # Optional
```

### Create Basic Dashboard Component

Create `src/components/MarketDepth.jsx`:

```javascript
import React, { useEffect, useState } from 'react';
import axios from 'axios';

const MarketDepth = ({ symbol }) => {
  const [orderBook, setOrderBook] = useState({ bids: [], asks: [] });

  useEffect(() => {
    const fetchOrderBook = async () => {
      try {
        // TODO: Replace with actual API endpoint
        const response = await axios.get(`/api/orderbook/${symbol}`);
        setOrderBook(response.data);
      } catch (error) {
        console.error('Error fetching order book:', error);
      }
    };

    fetchOrderBook();
    const interval = setInterval(fetchOrderBook, 1000); // Poll every second
    return () => clearInterval(interval);
  }, [symbol]);

  return (
    <div>
      <h2>Market Depth - {symbol}</h2>
      <div>
        <h3>Bids (Buy Orders)</h3>
        {orderBook.bids.map((bid, idx) => (
          <div key={idx}>{bid.price} x {bid.quantity}</div>
        ))}
      </div>
      <div>
        <h3>Asks (Sell Orders)</h3>
        {orderBook.asks.map((ask, idx) => (
          <div key={idx}>{ask.price} x {ask.quantity}</div>
        ))}
      </div>
    </div>
  );
};

export default MarketDepth;
```

### Run Dashboard

```bash
npm run dev
```

The dashboard should open at `http://localhost:5173` (or similar port)

---

## Step 8: Testing the System

### Test Order Flow

1. **Start all services**:
   - Infrastructure: `docker-compose up -d`
   - Crossing Engine: `python crossing-engine/src/main.py`
   - Frontend UI: `npm start` (in frontend-ui/)
   - Dashboard: `npm run dev` (in market-dashboard/)

2. **Place a test order** via Frontend UI

3. **Verify in Kafka**:
   ```bash
   # Consume from order-input topic
   docker exec -it stock-trading-system-kafka-1 kafka-console-consumer.sh \
     --bootstrap-server localhost:9092 \
     --topic order-input \
     --from-beginning
   
   # Consume from order-output topic
   docker exec -it stock-trading-system-kafka-1 kafka-console-consumer.sh \
     --bootstrap-server localhost:9092 \
     --topic order-output \
     --from-beginning
   ```

4. **Check database**:
   ```bash
   docker exec -it stock-trading-system-postgres-1 psql -U trading_user -d trading_db
   SELECT * FROM trades ORDER BY trade_time DESC LIMIT 10;
   ```

---

## Troubleshooting

### Kafka Connection Issues

**Problem**: Cannot connect to Kafka

**Solutions**:
- Verify Kafka is running: `docker-compose ps`
- Check Kafka logs: `docker-compose logs kafka`
- Ensure `KAFKA_ADVERTISED_LISTENERS` is set to `PLAINTEXT://localhost:9092`

### Database Connection Issues

**Problem**: Cannot connect to PostgreSQL

**Solutions**:
- Verify PostgreSQL is running: `docker-compose ps`
- Check connection string in `.env` file
- Test connection: `docker exec -it stock-trading-system-postgres-1 psql -U trading_user -d trading_db`

### Frontend Cannot Connect to Kafka

**Problem**: Browser cannot connect to Kafka directly

**Solutions**:
- KafkaJS requires a WebSocket proxy or backend API
- Create a backend API that proxies Kafka messages
- Or use WebSocket server to bridge Kafka and frontend

### Port Conflicts

**Problem**: Ports already in use

**Solutions**:
- Change ports in `docker-compose.yml`
- Find and stop conflicting services:
  ```bash
  # Windows
  netstat -ano | findstr :9092
  # Mac/Linux
  lsof -i :9092
  ```

---

## Next Steps

1. Implement full order matching logic in crossing engine
2. Add user authentication
3. Implement order cancellation
4. Add more sophisticated market data visualization
5. Add error handling and logging
6. Set up monitoring and alerts

---

## Additional Resources

- [Kafka Documentation](https://kafka.apache.org/documentation/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [React Documentation](https://react.dev/)
- [Docker Documentation](https://docs.docker.com/)

---

## Getting Help

If you encounter issues:

1. Check service logs: `docker-compose logs [service-name]`
2. Verify all services are running: `docker-compose ps`
3. Review error messages in application logs
4. Check network connectivity between services
5. Consult the troubleshooting section above

