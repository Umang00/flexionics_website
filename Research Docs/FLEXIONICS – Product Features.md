1. Iceberg – Edge (Local Site Controller)
Real-time activation execution (automatic & manual)
Receives activation signals via API (Hansen/Broker)
Controls miners and power targets instantly
Ramping profile management (90% ramp tracking)
Local telemetry collection (miners every 1 min, power meters every 10 sec)
Event logging and activation history
Health validation before activation
Local NoSQL data storage for resilience

2. Iceberg – Harbour (Cloud Platform)
Cross-site monitoring (Boden, Utansjo, others)
Market bidding screen & participation tracking
Accepted vs rejected bid comparison
Capacity obligation tracking (MW / Direction)
Setpoint vs actual activation validation
Ramp curve visualization and deviation detection
Compliance status monitoring
Site allocation logic & multi-site optimization

3. Compass – Business Analytics
Executive dashboards (Power, Hashrate, Revenue)
Cross-business reporting
Activation performance analytics
Reliability & compliance metrics
Early Warning System (NorthWatch integration)
Revenue stream optimization insights
AI-driven prompt reporting

4. Market Operations & Integration
Day-ahead and reserve market participation (mFRR, aFRR, FCR)
API integration with Hansen / Bixia / SVK
Email confirmation ingestion via workflow automation
Bid tracking and audit trail
Evidence generation for regulators

5. Site Operations & Asset Management
Site map visualization
Server-level monitoring
Miner inventory & maintenance tracking
Ticket management system
Power meter monitoring (14 meters supported)
24/7 operational monitoring (Follow-the-Sun model)

6. Risk & Reliability Management
Proactive risk monitoring
Asset degradation tracking (e.g., 12MW → 9MW)
Heartbeat & connectivity monitoring
Stress test handling (server reboot, network failure)
Early warning alerts and notifications