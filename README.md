# Real-Time Stock Price API with Server-Sent Events (SSE)

## Overview
This repository contains an ASP.NET Core API that demonstrates real-time data streaming using **Server-Sent Events (SSE)**. It simulates live stock price updates and pushes them directly to connected clients over a single, long-lived HTTP connection.

---

## Features
- Implements SSE for real-time, one-way server-to-client updates.
- Simulates stock price changes every few seconds.
- Sends structured JSON data for easy consumption by any frontend.
- Lightweight, text-based streaming with no complex WebSocket setup.

---

## Tech Stack
- **Backend Framework:** ASP.NET Core (.NET 9+)
- **Protocol:** Server-Sent Events (HTTP)
- **Data Format:** JSON

---

## How It Works
1. Clients connect to the SSE endpoint (`/StockPrice/stream`).
2. The server keeps the HTTP connection open and pushes updates periodically.
3. Clients receive data instantly without polling.
4. Data contains:
   - Updated stock prices
   - Direction indicator (up or down)

---

## When to Use SSE
SSE is ideal for:
- Live dashboards (e.g., stock prices, crypto prices)
- Real-time notifications
- Live event tracking
- Activity feeds

---

## Advantages Over Alternatives
- **Simplicity:** Native browser support via `EventSource` — no extra libraries.
- **Efficiency:** Single persistent HTTP connection per client.
- **Text-based:** Easy debugging and parsing.
- **One-way stream:** Perfect for server → client only updates.

---

## Related Article
For the complete guide, read:  
[Implementing Real-Time Updates with SSE in C# .NET — A Complete Guide](https://dev.to/mayank_agarwal/implementing-real-time-updates-with-server-sent-events-sse-in-c-net-a-complete-guide-248l)

---

## License
This project is licensed under the MIT License.
