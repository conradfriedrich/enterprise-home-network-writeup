# Install wazuh on `project-x-sec-box`

On host `sec-box`:

```bash
curl -sO https://packages.wazuh.com/4.9/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i
```

For some reason, curl isn't installed on Ubuntu. 

```bash
sudo apt install curl
```

If the `sec-box` doesn't have internet, check that host `corp-srv` is online for `DHCP` and `DNS` (`sec-box` has a fixed Ip though).

```
29/11/2026 23:02:09 INFO: You can access the web interface https://<wazuh-dashboard-ip>:443
    User: admin
    Password: p3hPaSG1N2G?h.yUt9tvI9gDsLZNtedY
```

## setup agent for project-x-dc
```bash
$ sudo /var/ossec/bin/manage_agents
[sudo] password for sec-user: 

****************************************
* Wazuh v4.9.2 Agent manager.          *
* The following options are available: *
****************************************
   (A)dd an agent (A).
   (E)xtract key for an agent (E).
   (L)ist already added agents (L).
   (R)emove an agent (R).
   (Q)uit.
Choose your action: A,E,L,R or Q: a

- Adding a new agent (use '\q' to return to the main menu).
  Please provide the following:
   * A name for the new agent: project-x-dc
   * The IP Address of the new agent: 10.0.0.5
Confirm adding it?(y/n): y
Agent added with ID 002.

Agent key information for '002' is: 
MDAyIHByb2plY3QteC1kYyAxMC4wLjAuNSAwNDc1MThjNjUwNzhhZjM4YTAxYjA5YTQyOTM2Y2ZhMjJmZTIxYjY5ZThmNGEzOGRlNmMxOTk1YTM5YzYyZDE2
```

On `project-x-dc`, Install 
https://packages.wazuh.com/4.x/windows/wazuh-agent-4.9.2-1.msi 

Set Manager IP to `10.0.0.10` and Authentication key to the agent key above.

In powershell
```powershell
PS C:\Users\Administrator> net start WazuhSvc
The Wazuh service was started successfully.
```

![[Screenshot_2026-11-29_23-48-40.png]]

## setup agent for project-x-corp-svr

```shell
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.9.2-1_amd64.deb && sudo WAZUH_MANAGER='10.0.0.10' WAZUH_AGENT_NAME='project-x-linux-client' dpkg -i ./wazuh-agent_4.9.2-1_amd64.deb
```

```shell
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

![[Screenshot_2026-11-30_00-26-32.png]]

## setup groups

On `project-x-sec-box`, In the wazuh interface at http://localhost, add `project-x-dc` to a new group `Windows`. Add `project-x-corp-svr` to a new group `Linux`.

Edit the `agent.conf` of the `Windows` group:

```xml
<agent_config>
 <!-- Shared agent configuration here -->
 <localfile>
 <location>Security</location>
 <log_format>eventchannel</log_format>
 </localfile>
 <localfile>
 <location>Application</location>
 <log_format>eventchannel</log_format>
 </localfile>
</agent_config>
```

Edit the `agent.conf` of the `Linux` group: 

```xml
<agent_config>
 <localfile>
 <log_format>syslog</log_format>
 <location>/var/log/auth.log</location>
 </localfile>
 <localfile>
 <log_format>syslog</log_format>
 <location>/var/log/secure</location>
 </localfile>
 <localfile>
 <log_format>audit</log_format>
 <location>/var/log/audit/audit.log</location>
 </localfile>
</agent_config>
```

## Setup indexing policy

In index management on wazug, create a `wazuh-alert-retention-policy` with content:

```json
{
    "policy": {
        "policy_id": "wazuh-alert-retention-policy",
        "description": "Delete Wazuh alerts, monitoring, and statistics indices after the retention window",
        "default_state": "retention_state",
        "states": [
            {
                "name": "retention_state",
                "actions": [],
                "transitions": [
                    {
                        "state_name": "delete_alerts",
                        "conditions": {
                            "min_index_age": "7d"
                        }
                    }
                ]
            },
            {
                "name": "delete_alerts",
                "actions": [
                    {
                        "retry": {
                            "count": 3,
                            "backoff": "exponential",
                            "delay": "1m"
                        },
                        "delete": {}s data is enough to fill the virtual disk.

The Wazuh indexer automates this with one Index State Management (ISM) policy. The policy keeps each matching index for a set number of days, then deletes it. Indexes created after the policy exists inherit it, so retention rolls forward every day.

Pick one window before you create the policy:

- `7d` keeps about a week of alerts, monitoring, and statistics. Use this when disk space on `[project-x-sec-box]` is tight.
                    }
                ],
                "transitions": []
            }
        ],
        "ism_template": [
            {
                "index_patterns": [
                    "wazuh-alerts-*",
                    "wazuh-monitoring-*",
                    "wazuh-statistics-*"
                ],
                "priority": 1
            }
        ]
    }
}
```

Next, apply the policy:

Click the upper left menu ➔ **Indexer management** ➔ **Index Management** ➔ **Indices**.

Select every index whose name starts with `wazuh-alerts-`, `wazuh-monitoring-`, or `wazuh-statistics-`.

Click Actions, then apply policy.

Choose `wazuh-alert-retention-policy` from Policy ID, then click Apply.

Finally, take snapshot:"

```bash
sudo virsh snapshot-create-as project-x-sec-box configured-wazuh --disk-only --atomic
```

%%# Add a wazuh alert on `project-x-sec-box`

Under explore, then alerting, create a new monitor that has filters: `decoder.name` is `sshd` and the `rule.groups` contain `authentication_failed`. Add a trigger to alert when above, say, 5.%%


# Configure ssh on `project-x-corp-svr`

Install and start `openssh`
```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl start ssh
sudo systemctl enable ssh

```

Allow port 22 in the firewall
```bash
sudo ufw allow 22
sudo ufw enable
sudo ufw status
```

Set the password to  `november` (so we can brute force it later).

```bash
project-x-admin@corp-svr:~$ sudo passwd root
New password: 
BAD PASSWORD: The password fails the dictionary check - it is based on a dictionary word
Retype new password: 
passwd: password updated successfully
```

In `/etc/ssh/sshd_config`, set `PasswordAuthentication` to `yes` and `PermitRootLogin` to `yes`.

Verify that the connection works, from, for example, `project-x-sec-box`:
```bash
sec-user@sec-box:~$ ssh root@10.0.0.8
The authenticity of host '10.0.0.8 (10.0.0.8)' can't be established.
ED25519 key fingerprint is SHA256:5mQxyQkj1Z2PWCEfjEi01eMifdsN8aMf6OU3Ze5UBpM.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.0.0.8' (ED25519) to the list of known hosts.
root@10.0.0.8's password: 
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 6.8.0-149-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

Expanded Security Maintenance for Applications is not enabled.

0 updates can be applied immediately.

2 additional security updates can be applied with ESM Apps.
Learn more about enabling ESM Apps service at https://ubuntu.com/esm


The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

root@corp-svr:~# 

```




























```bash

$ sudo /var/ossec/bin/manage_agents
[sudo] password for sec-user: 
****************************************
* Wazuh v4.9.2 Agent manager.          *
* The following options are available: *
****************************************
   (A)dd an agent (A).
   (E)xtract key for an agent (E).
   (L)ist already added agents (L).
   (R)emove an agent (R).
   (Q)uit.
Choose your action: A,E,L,R or Q: a

- Adding a new agent (use '\q' to return to the main menu).
  Please provide the following:
   * A name for the new agent: project-x-win-client
   * The IP Address of the new agent: 10.0.0.100
Confirm adding it?(y/n): y
Agent added with ID 001.

Agent key information for '001' is: 
MDAxIHByb2plY3QteC13aW4tY2xpZW50IDEwLjAuMC4xMDAgY2QyMjkzYjE5MWIyZjVmZjBiMDE4ODY3ZjYyMTM3N2E2ODg1N2I4ZWRjZmY1MWEyYzBiMThjODFiOTAzZDJlOA==

```
