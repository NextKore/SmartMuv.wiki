

# SmartMuv Overall Architecture

This document provides a clear, high-level architecture view of **SmartMuv**, designed for maintainability, scalability, and integration with partner platforms.

---

## Overview

SmartMuv is a **Smart Contract Deep Storage & Data Analysis Platform** that enables users (auditors, dApp developers, and researchers) to analyze Ethereum contracts, extract on-chain storage data, and visualize contract structures and variable mappings.

---

## 🧩 Core Components

### 1. **Frontend Layer (Explorer UI)**
- Displays contract analytics: storage layout, storage data, mapping data query, and proxy contracts.

### 2. **Backend Layer **
- Handles contract data queries and API calls.
- Integrates with MongoDB for storing analysis results.
- Exposes REST endpoints for frontend, third-party integrations, and internal automation.

### 3. **Analyzer Engine (FastAPI )**
- Performs contract slot layout calculations.
- Detects mapping keys, slot collisions, and storage overlaps.
- Communicates asynchronously with Python backend using **Celery + Redis**.

### 4. **Task Queue & Broker (Celery + Redis)**
- Handles distributed computation for heavy analysis jobs.
- Ensures scalability and fault tolerance for multiple user requests.

### 5. **Database Layer (MongoDB)**
- Stores contract analysis results, slot data, and visualization metadata.

- Collections:
  - `analysis_results`
  - `storage_data`
  - `card_data`
  - `proxy_contracts`
  
- Example document of `analysis_results` collection:

  ```json
  {
    "address": "0xabc...",
    "proxy_address": "0xdef...",
    "variables": [
      { "slot": "0x1", "name": "owner", "type": "address" },
      { "slot": "0x2", "name": "balances", "type": "mapping(address => uint256)" }
    ],
    "analysis": { "mappings": 4, "collisions": 0, "complexity": "medium" }
  }
  ```



---

## Data Flow Diagram

```mermaid
graph TD
    A[User / dApp Owner] --> B[SmartMuv Frontend]
    B --> C[Express.js Backend]
    C --> D[FastAPI Analyzer]
    D --> E[Redis Queue]
    E --> F[MongoDB Storage]
    F --> G[Visualization UI]
    G --> B
```



## Architecture Diagram

The SmartMuv platform combines blockchain data indexing, deep storage analysis, and AI reasoning within a modular cloud setup.

- **SmartMuv Core** orchestrates all backend workflows between blockchain nodes, analytics engines, and the data repository.
- **Crawler Services** fetch contract data via RPC node and trigger analysis jobs.
- **Storage & Source Code Analytics** perform slot calculation, data extraction, and static analysis.
- **Data Repository** (MongoDB) stores indexed results, analysis data, and storage data.
- **SmartMuv Explorer & App** provide user-facing dashboards and APIs for querying indexed data.
- **AI Agent + MCP Server** enable Gemini-powered reasoning using SmartMuv’s smart contract data.
- **Nodes Infra & APIs** connect directly with EVM chains for live data ingestion.

<img width="1043" height="737" alt="smartmuv_architecture" src="https://github.com/user-attachments/assets/6348ae63-6ac5-45c6-944a-616b6adb877b" />
