## Open issues
1. do we need network viz as a separate manifest?

2. errors in the machine agent pod log:
  appd-netviz-agent 2020-07-14 20:42:44 DEBUG adns_resolve: unable to resolve ip 192.168.2.114: Name or service not known
  appd-netviz-agent 2020-07-14 20:42:44 INFO AS Event header: Network Visibility Agent started successfully, PID: 13821
  appd-netviz-agent 2020-07-14 20:42:44 INFO Successfully dropped privileges temporarily

3. container tab in the Node dashboard is still empty

4. Container details - memory and network metrics are not present, CPU is!

5. What's the use case to build your own images of machine and  cluster agents?

6. something about K8S events. Is special config required?

7. according to docs App Agents to Correlate with Cluster Agent requires Docker runtime to get HOST ID

