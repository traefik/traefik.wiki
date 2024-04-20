# Suggested Read Timeouts for Applications

## Why

Due to [CVE-2024-28869](https://github.com/traefik/traefik/security/advisories/GHSA-4vwx-54mw-vqfw) there have been changes made to the long standing behaviour of Traefik as a mitigation for the risk posed. Because of this, applications or services provided via Traefik will be impacted. The [readTimeout documentation](https://doc.traefik.io/traefik/routing/entrypoints/#respondingtimeouts) shows (currently) a default of 60 seconds may work for many applications out of the box, but you may need to adapt accordingly.

| Application     | readTimeout | Notes                                                                      |
|-----------------|-------------|----------------------------------------------------------------------------|
| [Odoo](https://www.odoo.com/)            | 0           | Open-source ERP. Constant connection for real-time updates; no timeout.    |
| [Portainer](https://www.portainer.io/)       | 0           | Container management tool; needs a constant connection for monitoring.     |
| PostgreSQL      | 0           | Database; often requires persistent connections for transactions.          |
| Redis           | 0           | In-memory data structure store; benefits from persistent connections.      |
| Dovecot         | 0           | IMAP/POP3 server. Clients reading many and/or large messages easily hit any timeout |
| NGINX           | 60s         | Web server and reverse proxy. Default timeout is usually adequate.         |
| Apache HTTP Server | 60s      | Popular web server; can usually handle the default timeout setting.       |
| Node.js         | 120s        | Runtime environment for JavaScript applications; timeout will need to be adjusted for your app.  |
| [Jenkins](https://www.jenkins.io/)         | 300s        | Automation server for CI/CD; may require longer timeouts for builds.       |
| [Elasticsearch](https://www.elastic.co/elasticsearch)   | 0           | Search engine; benefits from persistent connections for continuous queries.|
| [RabbitMQ](https://www.rabbitmq.com/)        | 0           | Message broker; requires persistent connections for message streaming.     |
| [Kafka](https://kafka.apache.org/)           | 0           | Distributed event streaming platform that uses long-lived connections.     |
| [Grafana](https://grafana.com/)         | 300s        | Analytics and monitoring platform; may need longer timeouts for queries.   |
| [Audiobookshelf](https://github.com/advplyr/audiobookshelf)  | 0           | App constantly reconnects, is unable to reliably save a book on the device unless set to zero.   |
| [Home Assistant](https://github.com/home-assistant)  | 300           | Frontend app constantly reconnects, is unable to reliably see camera feed or status of a device.   |

## Specific Application Notes

### Portainer

I've tried setting it to 300 but some of our swarm applications take longer than this to deploy. Portainer does still seem to run the task completely when set to `300` but the UI shows errors.

### Odoo

Seems to work with 300, but seeing some issues with chat.