# Automated ELK Stack Deployment

Ansible playbooks that deploy an ELK (Elasticsearch, Logstash, Kibana) server on Azure and ship logs and system metrics from a pool of load-balanced DVWA web servers to it with Filebeat and Metricbeat.

![Network diagram](Images/Network_Diagram.png)

The whole environment can be rebuilt from these files. Individual playbooks can also be run on their own, for example to add Filebeat to a new web server.

## Contents

- [Topology](#topology)
- [Access policies](#access-policies)
- [Web servers](#web-servers)
- [ELK configuration](#elk-configuration)
- [Beats and monitored machines](#beats-and-monitored-machines)
- [Repository layout](#repository-layout)
- [Deploying](#deploying)
- [Verifying](#verifying)

## Topology

The network hosts DVWA (Damn Vulnerable Web Application) on three web servers behind an Azure load balancer. The load balancer spreads requests across the servers so the application stays available if one VM fails, and it keeps the web servers off the public internet: clients only ever reach the load balancer's front-end IP.

The ELK server sits in its own virtual network, peered with the web VNet, and collects data from every web server:

- **Filebeat** ships system and application log files (syslog, auth logs) to Elasticsearch.
- **Metricbeat** ships host and container metrics: CPU, memory, filesystem, network and Docker stats.

| Name               | Function            | IP address | OS           |
|--------------------|---------------------|------------|--------------|
| JumpBoxProvisioner | Gateway / Ansible   | 10.0.0.4   | Linux        |
| Web-1              | DVWA web server     | 10.0.0.5   | Linux        |
| Web-2              | DVWA web server     | 10.0.0.6   | Linux        |
| Web-3              | DVWA web server     | 10.0.0.7   | Linux        |
| Elk-VM             | ELK server          | 10.1.0.4   | Linux        |

## Access policies

Only the jump box accepts connections from the internet, and only over SSH from a single allowlisted home IP. All administration of the internal machines goes through the jump box, which also serves as the Ansible control node.

Kibana (port 5601) on the ELK server is also reachable from the same allowlisted home IP. Everything else is restricted by Azure network security groups.

| Name               | Publicly accessible | Allowed sources        |
|--------------------|---------------------|------------------------|
| JumpBoxProvisioner | Yes (SSH)           | Home IP                |
| Web-1 / 2 / 3      | Via load balancer   | 10.0.0.4 (SSH)         |
| Elk-VM             | Kibana only         | Home IP, 10.0.0.4      |

## Web servers

`dvwa-playbook.yml` installs Docker on each web server and runs the `cyberxsecurity/dvwa` container on port 80, set to restart automatically.

## ELK configuration

The ELK server is configured entirely by Ansible; nothing is set up by hand. That makes the build repeatable, keeps it documented as code, and lets the same playbook rebuild the server or deploy more of them.

`install_elk.yml`:

1. Installs `docker.io` and `python3-pip`
2. Installs the Docker Python module (needed by Ansible's Docker modules)
3. Raises `vm.max_map_count` to 262144, persistently, as Elasticsearch requires
4. Enables the Docker service on boot
5. Launches the `sebp/elk:761` container (ELK 7.6.1), publishing ports 5601, 9200 and 5044

The result of `sudo docker ps` on the ELK server after the playbook runs:

![docker ps output](Images/sudo_docker_ps.png)

## Beats and monitored machines

Filebeat and Metricbeat 7.6.1 (matching the ELK version) are installed on Web-1, Web-2 and Web-3.

| Beat       | Module enabled | What it collects                                                  |
|------------|----------------|-------------------------------------------------------------------|
| Filebeat   | `system`       | Syslog and authentication logs (logins, sudo use, SSH attempts)   |
| Metricbeat | `docker`       | Per-container CPU, memory, network and disk I/O for DVWA          |

Kibana dashboard built from the collected data:

![Kibana dashboard](Images/kibana_dashboard.png)

## Repository layout

```
Playbooks/
├── ansible.cfg              # remote user and inventory path
├── hosts                    # inventory: [webservers] and [elk]
├── dvwa-playbook.yml        # deploys DVWA to the web servers
├── install_elk.yml          # builds the ELK server
├── filebeat-playbook.yml    # installs Filebeat on the web servers
├── filebeat-config.yml      # filebeat.yml pushed to each web server
├── metricbeat-playbook.yml  # installs Metricbeat on the web servers
└── metricbeat-config.yml    # metricbeat.yml pushed to each web server
Images/                      # diagram and screenshots
```

## Deploying

**Requirements:** an Ansible control node (here, the jump box) with SSH key access to every host as `sysadmin`, and the full `ansible` package installed (not just `ansible-core`, since the playbooks use `docker_container` and `sysctl` from the bundled collections).

1. Copy the `Playbooks/` folder to the control node.
2. If your IPs differ from the table above, update:
   - `hosts`: web server and ELK server addresses
   - `filebeat-config.yml`: `output.elasticsearch.hosts` and `setup.kibana.host`
   - `metricbeat-config.yml`: the same two settings
3. From inside `Playbooks/`, run the playbooks in order:

   ```bash
   ansible-playbook dvwa-playbook.yml
   ansible-playbook install_elk.yml
   ansible-playbook filebeat-playbook.yml
   ansible-playbook metricbeat-playbook.yml
   ```

The playbooks are idempotent, so they're safe to re-run after a change.

## Verifying

1. On the ELK server, confirm the container is up: `sudo docker ps`. If it isn't, start it with `sudo docker start elk`.
2. Browse to `http://<ELK public IP>:5601` from the allowlisted IP.
3. In Kibana, open **Add log data → System logs → DEB**, scroll to **Module status** and click **Check data**. Incoming Filebeat data confirms the log pipeline.
4. Do the same under **Add metric data → Docker metrics** to confirm Metricbeat.
5. Open **Discover** and filter on `agent.type: filebeat` or `agent.type: metricbeat` to see events from each web server.

> **Note:** this was a lab environment. The `sebp/elk` image runs with Elastic security disabled, which is acceptable only on an isolated network. In anything real, enable security, set credentials in the Beats configs, and use TLS.
