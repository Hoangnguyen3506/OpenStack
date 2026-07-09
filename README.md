# Building a Firewall and Centralized Log Monitoring System on OpenStack

## 1. Introduction

In modern IT infrastructure, deploying services in a virtualized environment helps optimize hardware resources, reduce investment costs, and increase scalability. However, as the number of services grows, security, access control, and system monitoring requirements become increasingly important.

One common solution is deploying a **Firewall** to control network traffic, combined with a **centralized logging system** to collect and monitor server activity. This model allows administrators to track system status, detect incidents, and support troubleshooting for operational or security issues.

Based on this need, this project builds a virtualized network infrastructure model on the **OpenStack MicroStack** platform, using **pfSense** as the central firewall, deploying a **Web Server** to provide web services, and a **Logging Server** using **Grafana** and **Loki** to collect and display centralized logs.

![Figure 1 – OpenStack service architecture overview](images/01-openstack-architecture.jpg)
*Figure 1 – OpenStack service architecture overview*


## 2. Technologies and Tools Used

### 2.1 OpenStack MicroStack

OpenStack is an open-source cloud computing platform that allows the deployment and management of virtualized resources such as virtual machines, networks, and storage. In this project, the **MicroStack** edition is used to simplify installation and deployment on a single physical server. OpenStack serves as the central virtualization environment where the pfSense, Web Server, and Logging Server virtual machines are deployed. Choosing OpenStack helps simulate a realistic enterprise infrastructure model while also facilitating future system expansion.

### 2.2 pfSense Firewall

pfSense is an open-source firewall solution built on the FreeBSD platform, supporting functions such as Routing, NAT, Firewall Rules, and VPN. In the deployed system, pfSense acts as the central firewall, responsible for managing traffic between internal and external networks. It also performs NAT functions to expose the Web Server and Grafana services to the WiFi network. pfSense was chosen for its flexible configuration, intuitive management interface, and widespread use in enterprise environments.

![Figure 2 – pfSense Dashboard (Status / Dashboard)](images/02-pfsense-dashboard.jpg)
*Figure 2 – pfSense Dashboard (Status / Dashboard)*


### 2.3 Ubuntu Server

Ubuntu Server is a Linux-based server operating system widely used in modern IT infrastructure systems. In this project, Ubuntu Server is used for both the physical host running OpenStack and the virtual machines deployed as services. Ubuntu was chosen for its high stability, good compatibility with open-source technologies, and large community support. In addition, administering and installing services on Ubuntu is relatively simple, making it suitable for testing and research environments.

### 2.4 Apache

Apache HTTP Server (Apache2) is an open-source web server software developed by the Apache Software Foundation. It is one of the most popular web servers today thanks to its stable operation, support for many extension modules, and ease of configuration. In this project, Apache2 is deployed on the Web Server to provide a test web service to users. Besides serving web content, Apache also generates **Access Log** and **Error Log** files, which are an important data source for the centralized log collection and monitoring process on the Logging Server.

### 2.5 Grafana + Loki

Grafana and Loki are tools developed by Grafana Labs, commonly used together to build monitoring and centralized log management systems. Loki is responsible for collecting, storing, and querying log data, while Grafana provides a visual interface that allows administrators to monitor, search, and analyze log records through dashboards.

In this project, Grafana and Loki are deployed on the Logging Server to build a centralized log management system. Log data from the Web Server is collected by Promtail and sent to Loki for storage. Grafana then connects to Loki as a data source and displays log information through a visual interface, helping administrators easily monitor system activity, detect errors, and support incident resolution.

Grafana combined with Loki was chosen for its ease of deployment, good integration between the two components, low resource requirements, and suitability for small-to-medium-scale monitoring models. It is also a widely used open-source solution in modern DevOps and Cloud systems.

### 2.6 Promtail

Promtail is the log-collection agent used together with Loki. It reads log files on the Web Server and sends the data to Loki for storage and processing. In the deployed system, Promtail is installed on the Web Server to collect Apache's access and error logs. Using Promtail ensures the log-collection process runs automatically and stably, while also guaranteeing continuous data transmission to the Logging Server.

## 3. System Design

### 3.1 Lab Architecture

The system is deployed on the OpenStack MicroStack platform with three main virtual machines: pfSense Firewall, Web Server, and Logging Server. pfSense acts as the central routing and security device, the Web Server provides website services, and the Logging Server uses Grafana and Loki to collect, store, and monitor centralized log data.

![Figure 3 – Network topology of the lab model](images/03-network-topology.jpg)
*Figure 3 – Network topology of the lab model*


The model is divided into three network zones:

| Zone | CIDR | Notes |
|---|---|---|
| WAN | `10.1.65.0/24` | External / public network |
| LAN1 | `10.0.10.0/24` | Web Server (`10.0.10.110` / `10.0.10.243`) |
| LAN2 | `10.0.20.0/24` | Logging Server (`10.0.20.226` / `10.0.20.53`) |

pfSense connects to all three networks to perform routing, NAT, and traffic control between network zones. Log data from the Web Server is sent to the Logging Server to support centralized monitoring and analysis.

### 3.2 Technical Requirements and Deployment Environment

The model is deployed on a physical server running **Ubuntu Server 24.04 LTS** with the **OpenStack MicroStack** platform. OpenStack provides the virtualization environment used to create and manage the virtual machines for the system.

The virtual machines are built from two main images: **Ubuntu Server 24.04 LTS** and **pfSense CE**. pfSense is used to deploy the firewall and network routing; the Web Server uses Apache to provide website services; the Logging Server uses Grafana and Loki to collect, store, and visualize log data. Additionally, Promtail is installed on the Web Server to collect logs and send them to Loki over the internal network.

The Grafana and Loki components are deployed using **Docker** to simplify installation, management, and upgrades. The entire system runs within OpenStack's virtual network environment, allowing a full simulation of a firewall and centralized log-monitoring model in an enterprise setting.

### 3.3 Installing MicroStack OpenStack

Download and install MicroStack from the Ubuntu snap store:

```bash
sudo snap install microstack --devmode --beta
sudo microstack init --auto --control
```

![Figure 4 – MicroStack initialization output (`microstack init --auto --control`)](images/04-microstack-init.jpg)
*Figure 4 – MicroStack initialization output (`microstack init --auto --control`)*


### 3.4 Deploying the OpenStack Infrastructure

The lab system is designed with 3 separate network zones to optimize security and isolate resources for each service. After completing the OpenStack MicroStack installation and preparing the deployment environment, the necessary resources are configured on the Horizon Dashboard to support the creation of virtual machines in the system.

![Figure 5 – Horizon Dashboard, Compute Overview](images/05-horizon-overview.jpg)
*Figure 5 – Horizon Dashboard, Compute Overview*


#### 3.4.1 Uploading Images

First, images are uploaded to OpenStack via the **Create Image** function under *Project → Compute → Images*. Two images are used in the model: **Ubuntu Server 24.04 LTS** and **pfSense CE**. Uploading images to the system allows OpenStack to use them as sources for creating virtual machines in later steps.

#### 3.4.2 Creating Virtual Networks

Next, virtual networks are created to support the system model, including one **Public** network for external connectivity and two internal networks, **LAN1** and **LAN2**, for the Web Server and Logging (SOC) Server. Each network is configured with its own subnet to manage IP address allocation for the virtual machines. The Public network uses the `10.1.65.0/24` range, LAN1 uses `10.0.10.0/24`, and LAN2 uses `10.0.20.0/24`.

![Figure 6 – Virtual networks created in OpenStack (Public, LAN1, LAN2)](images/06-networks-list.jpg)
*Figure 6 – Virtual networks created in OpenStack (Public, LAN1, LAN2)*


### 3.5 pfSense Firewall Configuration

After successfully deploying the pfSense Firewall virtual machine, the necessary network services are configured to implement routing, NAT, and access control between the network zones.

#### 3.5.1 Interface Configuration

After the first boot, pfSense automatically detects the network interfaces assigned by OpenStack. Interfaces are mapped to WAN, LAN1, and LAN2 according to the system design. The WAN interface uses an IP address from the Public network to connect externally, while LAN1 and LAN2 use the gateway addresses of the two internal networks to support routing between servers in the system.

```
WAN (wan)   -> vtnet0 -> v4: 10.1.65.46/24
LAN1 (lan)  -> vtnet1 -> v4: 10.0.10.57/24
LAN2 (opt1) -> vtnet2 -> v4: 10.0.20.51/24
```

#### 3.5.2 DHCP Server Configuration

To simplify IP address allocation for virtual machines during testing, the DHCP service is enabled on both LAN1 and LAN2. Each network is configured with its own address pool matching the system design:

- **LAN1**: `10.0.10.10 – 10.0.10.245`
- **LAN2**: `10.0.20.10 – 10.0.20.245`

#### 3.5.3 NAT Port Forwarding and Firewall Rules

To allow VMs inside the LAN to expose services externally and allow administrators to remotely access configuration, pfSense is configured with the following NAT and Firewall rules:

![Figure 7 – pfSense NAT Port Forward rules](images/07-nat-port-forward.jpg)
*Figure 7 – pfSense NAT Port Forward rules*


**1. NAT Port Forwarding** — maps service ports from the WAN interface (external access) to the correct internal IP addresses of the VMs:

- **Web service:** All traffic to port 80 (HTTP) and 443 (HTTPS) on the pfSense WAN IP is forwarded to the Web Server IP (`10.0.10.243`).
- **Administrative access (SSH):** Custom ports are used to separate control traffic:
  - WAN port `2222` → NAT to port 22 on the Web Server
  - WAN port `2223` → NAT to port 22 on the Logging Server (`10.0.20.53`)

**2. Firewall Rules** — after NAT is configured, the system automatically generates firewall rules allowing traffic into the internal VMs. For pfSense itself, an additional rule is created on the WAN interface allowing TCP on the standard port 22 directly to the firewall (WAN Address), so administrators can SSH directly into it.

![Figure 8 – pfSense Firewall Rules on the WAN interface](images/08-firewall-rules-wan.jpg)
*Figure 8 – pfSense Firewall Rules on the WAN interface*


## 4. Web Server Configuration

### 4.1 IP Address Configuration

First, the Web Server is configured with an IP address on the LAN1 network so it can communicate with pfSense and other system components. The default gateway is set to pfSense's LAN1 address, allowing the server to reach other networks when needed.

```yaml
network:
  ethernets:
    enp0s3:
      addresses:
        - 10.0.10.110/24
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
        search: []
      routes:
        - to: default
          via: 10.0.10.57
  version: 2
```

After network configuration, connectivity between the Web Server and pfSense is tested to ensure system stability before deploying the web service.

### 4.2 Installing the Apache Web Server

After successful network configuration, Apache is installed on the Ubuntu server via the APT package manager:

```bash
sudo apt install apache2
```

Apache is used as the primary web service in the model to serve website content to users. After installation, the Apache service is started and configured to run automatically with the system. Its status is checked to confirm normal operation, and finally the website is accessed from a browser to verify the service — the result shows Apache responding successfully with the correct content.

### 4.3 Deploying and Configuring Promtail

To collect log data from Apache and send it to the centralized monitoring system, Promtail is deployed on the Web Server as a **Docker container**. Using Docker simplifies the deployment, management, and upgrade process compared to installing directly on the OS.

Before starting the container, a Promtail configuration file is created and edited to declare the Loki address on the Logging Server, along with the log paths to monitor. In this model, Promtail is configured to collect data from two Apache log files: `access.log` and `error.log`.

```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://10.0.20.226:3100/loki/api/v1/push

scrape_configs:
  - job_name: system
    static_configs:
      - targets:
          - localhost
        labels:
          job: varlogs
          host: ubuntu-server
          __path__: /var/log/*.log
```

```bash
sudo docker run -d \
  --name promtail \
  --restart unless-stopped \
  -v /var/log:/var/log:ro \
  -v /opt/promtail/promtail-config.yml:/etc/promtail/config.yml \
  grafana/promtail:latest \
  --config.file=/etc/promtail/config.yml
```

After the configuration is complete, the Promtail container is started via Docker and linked to the directory containing Apache's logs on the Web Server. This allows Promtail to continuously monitor changes in the log files and send data to Loki in real time. The container's status is then checked via Docker to confirm Promtail is running normally and able to connect to Loki.

## 5. Deploying the Centralized Log Monitoring System

### 5.1 IP Address Configuration

First, the Logging Server is configured with an IP address on the LAN2 network so it can communicate with pfSense and other system components. The default gateway is set to pfSense's LAN2 address, allowing the server to reach other networks when needed. After configuration, connectivity between the Logging Server and pfSense is verified before deploying the logging services.

### 5.2 Installing Docker and Deploying Grafana + Loki

The Log Server runs **Ubuntu Server 24.04 LTS** with IP address `10.0.20.226`. To simplify deployment and management, Grafana and Loki are installed as Docker containers.

First, Docker Engine and Docker Compose are installed on the server. A working directory is then created, along with a `docker-compose.yml` configuration file.

![Figure 9 – docker-compose.yml defining the Loki, Promtail, and Grafana services](images/09-docker-compose-yml.jpg)
*Figure 9 – docker-compose.yml defining the Loki, Promtail, and Grafana services*


The Docker Compose file declares the services to be deployed on the Log Server. In this model, two main services — Grafana and Loki — run simultaneously within the same Docker environment.

Grafana is configured to use port **3000/TCP**, providing an administration and log-visualization interface via a web browser. Loki uses port **3100/TCP** to receive, store, and process log data sent from Promtail on the Web Server. The containers are configured to start automatically with the system, ensuring the services are always available and maintaining continuity of log collection, storage, and monitoring.

```bash
sudo docker compose up -d
```

Docker automatically pulls the required images from the registry, creates the containers, and starts the services according to the declared configuration.

### 5.3 Connecting Grafana to Loki

After deploying Grafana and Loki on the Log Server, Grafana is configured to use Loki as a data source for querying and displaying logs.

The Grafana interface is accessed via a web browser and logged into. Under **Data Sources**, a new data source is added and **Loki** is selected. The Loki service address on the Log Server is then declared via port 3100/TCP (`http://loki:3100`).

After configuration, Grafana tests the connection to Loki to confirm query capability. The test succeeds, confirming Grafana is connected to Loki and ready to accept log queries.

## 6. System Testing

### 6.1 Testing Website Access via NAT

After completing the NAT Port Forwarding configuration on pfSense, the Firewall's WAN address is accessed from a computer connected to the WiFi network. The result shows the website hosted on the Web Server displays successfully in the browser, confirming Apache is running stably and the NAT rule from WAN to the Web Server has been configured correctly.

### 6.2 Testing Grafana Access via NAT

To test the ability to expose the log-administration service externally, the Grafana interface is accessed via pfSense's WAN address.

![Figure 10 – Grafana login page accessed via the pfSense WAN address (NAT)](images/10-grafana-login-nat.jpg)
*Figure 10 – Grafana login page accessed via the pfSense WAN address (NAT)*


The result shows the Grafana login screen displaying normally, and the administrator can log in via the firewall's IP to monitor log data. This confirms the NAT Port Forwarding configuration for the Log Server is working as designed.

### 6.3 Testing Connectivity from Web Server to Log Server

To confirm the ability to transmit logs between the two servers, connectivity from the Web Server to the Loki service on the Log Server is tested over port 3100:

```bash
ubuntu@web-server:~$ curl http://10.0.20.226:3100/ready
ready
```

The system responds with a **Ready** status, confirming the Firewall Rule between LAN1 and LAN2 allows traffic through, and Loki is ready to receive log data from Promtail.

### 6.4 Testing Centralized Log Collection

After confirming connectivity between the two servers, the website is accessed multiple times to generate Apache logs. Next, logging into Grafana and using the **Explore** or **Drilldown Logs** feature queries data from Loki. Log entries are displayed in near real time, including access time, source IP address, HTTP method, and requested resource.

![Figure 11 – Log query results in Grafana (Drilldown Logs / Dashboard)](images/11-grafana-log-dashboard.jpg)
*Figure 11 – Log query results in Grafana (Drilldown Logs / Dashboard)*


The results show that new log entries appear on the Grafana interface almost in real time. Log information includes access time, source IP address, HTTP method, access path, and the Web Server's response code. Grafana can also accurately query and display these records, allowing administrators to monitor website activity through a centralized interface.

### 6.5 Result Evaluation

Testing results show the system fully meets the requirements set out for this project. The website and Grafana interface can both be accessed from the WiFi network via the NAT Port Forwarding mechanism. Log data from the Web Server is collected and stored centrally on the Log Server, and can be queried and monitored through Grafana. The Firewall Rules configured on pfSense function correctly, ensuring effective control of traffic between the network zones in the system.

## 7. Limitations of the Model

Although the system meets the project's requirements, the model still has some limitations. It has only been deployed at a small scale, with a single Web Server and a single Log Server, so it has not been evaluated for behavior under high traffic load. In addition, the system only collects logs from the Apache service and has not yet integrated other log sources or automatic alerting features when incidents are detected.

## 8. Conclusion

This project successfully built a Firewall and centralized log-collection model on the OpenStack platform. The system uses pfSense to perform NAT and access control, a Web Server to provide website services, and a Log Server using Grafana and Loki to collect, store, and display centralized log data. Testing results show that all components operate stably and fully meet the requirements set out for the project.
