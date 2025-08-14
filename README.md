Monitor System Resources Using Netdata

Installed and ran Netdata using Docker with the command:

 docker run -d --name=netdata \
  -p 19999:19999 \
  --cap-add SYS_PTRACE \
  --security-opt apparmor=unconfined \
  netdata/netdata

Pulled the latest Netdata image from Docker Hub and started it on port 19999.

Accessed the Netdata dashboard via http://localhost:19999.

Monitored real-time CPU usage, memory consumption, disk I/O, and network traffic.

Explored detailed charts and performance KPIs for different system components.

Checked the Alerts section to understand how Netdata sends notifications when thresholds are crossed.

Viewed log files in /var/log/netdata to analyze monitoring activity.

Learned how lightweight monitoring can be used for servers and applications.

Included screenshots of the dashboard and metrics in this repository for reference.
