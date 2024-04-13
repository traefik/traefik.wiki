# Suggested Read Timeouts for Applications

| Application     | readTimeout | Notes                                                                      |
|-----------------|-------------|----------------------------------------------------------------------------|
| Odoo            | 0           | Open-source ERP. Constant connection for real-time updates; no timeout.    |
| Portainer       | 0           | Container management tool; needs a constant connection for monitoring.     |
| PostgreSQL      | 0           | Database; often requires persistent connections for transactions.          |
| Redis           | 0           | In-memory data structure store; benefits from persistent connections.      |
| NGINX           | 60s         | Web server and reverse proxy. Default timeout is usually adequate.         |
| Apache HTTP Server | 60s      | Popular web server; can usually handle the default timeout setting.       |
| Node.js         | 120s        | Runtime environment for JavaScript applications; timeout will need to be adjusted for your app.  |
| Jenkins         | 300s        | Automation server for CI/CD; may require longer timeouts for builds.       |
| Elasticsearch   | 0           | Search engine; benefits from persistent connections for continuous queries.|
| RabbitMQ        | 0           | Message broker; requires persistent connections for message streaming.     |
| Kafka           | 0           | Distributed event streaming platform that uses long-lived connections.     |
| Grafana         | 300s        | Analytics and monitoring platform; may need longer timeouts for queries.   |

## Specific Application Notes

### Portainer

I've tried setting it to 300 but some of our swarm applications take longer than this to deploy. Portainer does still seem to run the task completely when set to `300` but the UI shows errors.

### Odoo

Seems to work with 300, but seeing some issues with chat.