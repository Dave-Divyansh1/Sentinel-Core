# Sentinel-Core

A lightweight, low-latency **Active Defense Intrusion Detection System (IDS)** written in C, paired with automated Discord incident alerts and a real-time web telemetry dashboard.

## How It Works
Sentinel-Core ingests server traffic logs with near-zero runtime overhead, inspects request streams for malicious payloads, and bridges threat telemetry to a browser dashboard without requiring a heavy database server.

* **Core Detection Engine (`sentinel.c`):** High-throughput C parser that scans log streams (`traffic.log`) to detect **SQL Injection**, **Authentication Brute-Force**, and **Path Traversal** attempts while benchmarking execution latency via `clock()`.
* **Automated Incident Response:** Immediately dispatches formatted critical alerts to a security operations Discord channel via webhook when threat signatures trigger.
* **Asynchronous Telemetry Bridge (`alerts.json`):** Decouples the C detection daemon from the presentation layer using a lightweight JSON state file.
* **Live Monitoring Dashboard (`dashboard.html`):** Responsive frontend built with Tailwind CSS and JavaScript that polls `alerts.json` to visualize request volume and attack breakdowns in real time.

## Project Structure
```text
Sentinel-Core/
├── sentinel.c       # Core C log parser, signature engine, and webhook dispatcher
├── dashboard.html   # Real-time Tailwind CSS & JS threat monitoring UI
├── traffic.log      # Sample server access log dataset for testing
└── alerts.json      # Generated telemetry bridge consumed by the dashboard
```

## Quickstart

### 1. Configure Webhook
Open `sentinel.c` and set your Discord webhook endpoint on line 10:
```c
const char* webhook_url = "YOUR_DISCORD_WEBHOOK_URL";
```

### 2. Compile & Run
```bash
# Compile the C engine using GCC
gcc sentinel.c -o sentinel.exe

# Run analysis against the traffic log
./sentinel.exe traffic.log
```

### 3. Launch the Dashboard
Open `dashboard.html` using a local server (such as the **Live Server** extension in VS Code) to view live threat metrics updated from `alerts.json`.

## Future Roadmap
* Transition from static log parsing to live packet capture using raw sockets / `libpcap`.
* Add POSIX multi-threading for concurrent log buffer processing under high traffic loads.
* Migrate flat JSON telemetry to SQLite for historical attack auditing.
