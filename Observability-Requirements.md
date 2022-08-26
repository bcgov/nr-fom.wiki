These requirements are largely written from the point of view of the FOM production support/sustainment role.
These all relate to the following observability/alerting epic: As FOM production support/sustainment, I want information on how FOM is running in production to address issues proactively or reactively so that users (public, industry, and ministry) have a great user experience.

Requirement | Corresponding Metrics/Alerts
-- | --
Is FOM currently running overall? | % failed external health checks. Alert on failing external health checks.
Are user interactions generally successful? | % of web responses with 5xx response codes (4xx response codes may be relevant as well)
Is end user performance reasonable? | Web response times, typically measured at the 90th, 95th, and 99th percentiles.
Are there particular operations that are too slow | Response times by API endpoint exceeding a threshold (e.g. 1500 ms)
Are scheduled (batch) processes running? | Alert on failed executions of scheduled processes.
Is FOM at risk for exhausting storage  | Monitor trend in % allocated storage used, alert if less than 10%. 


(storage, compute, memory, network)
troubleshooting performance
logs

