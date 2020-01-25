Monitoring an application's health and metrics helps us manage it better, notice unoptimized behavior and get closer to its performance. This especially holds true when we're developing a system with many microservices, where monitoring each service can prove to be crucial when it comes to maintaining our system.
Based on this information, we can draw conclusions and decide which microservice needs to scale if further performance improvements can't be achieved with the current setup.


### used technologies 

- Micrometer: Exposes the metrics from our application
- Prometheus: Stores our metric data
- Grafana: Visualizes our data in graphs



Proper matrices and monitoring systems are required to maintain better availability for the system. Metrics can help in the short term to monitor the health of systems and get alerts to be proactive to failure scenarios. Also, metrics data can be used to identify long term trends but this might not be fairly accurate depending on the way the data is compacted.
Springboot has out-of-the-box metrics support, and this article is to show how it can be configured with Graphite/Grafana and how to add custom application-specific metrics followed by alerts. Graphite will act as the data source, where the Spring boot application will publish the statistics and Grafana will consume the stats from the Graphite and display in dashboard panels.


We can extend the monitoring to send automated alerts as well, which will help the owners to detect system problems early and increase the availability.


### Steps:

- Configure the Graphite as the data source
- Run the Springboot application and publish some stats to the Graphite data source
- Configure Grafana to consume data from Graphite and display
- Add a custom metric in the application and view it in the Grafana
- Add Latency and Throughput metrics for the Springboot Application
- Configure thresholds and alerts for automated monitoring
       
