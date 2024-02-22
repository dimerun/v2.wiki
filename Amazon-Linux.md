Tested on AWS region `us-east-1`.

### Launch an instance

**Application and OS Images (Amazon Machine Image)**

`ami-0440d3b780d96b29d` Amazon Linux 2023 AMI 2023.3.20240219.0 x86_64 HVM kernel-6.1 (Free tier)

**Instance type**

t2.micro (Free tier) or something with at least 1 GB RAM

**Network settings**

Choose "Create security group"

Security group name: dimerunv2

Description: dimerunv2 firewall rules

Inbound Security Group Rules

| # | Type       | Protocol | Port range | Source type | Source    | Description    |
| - | ---------- | -------- | ---------- | ----------- | --------- | -------------- |
| 1 | ssh        | TCP      | 22         | Anywhere    | 0.0.0.0/0 | Default SSH    |

### Run as a service

1. `ssh` into the instance as `ec2-user` (default user).

2. Create a config file in `/home/ec2-user/config.json`, and make sure to copy your GitHub App `.pem` key file in the corresponding path specified in the config file.

3. Download dimerunv2 by running the following commands:

```
wget -O dimerunv2 https://github.com/dimerun/v2/releases/download/v2.0.0/dimerun-2.0.0-linux-x86_64
chmod +x ./dimerunv2
```

4. Run `sudo -i` to become `root` user.

4. Create a file under `/etc/systemd/system/dimerunv2.service` with the following contents:

```
[Unit]
Description=DimeRun v2
After=network.target

[Service]
User=ec2-user
ExecStart=/home/ec2-user/dimerunv2 --config /home/ec2-user/config.json
Restart=always
OOMPolicy=continue

[Install]
WantedBy=multi-user.target
```

6. Enable and start the service:

```
systemctl daemon-reload
systemctl enable --now dimerunv2.service
```

To tail its logs with color:

```
journalctl --output cat -fu dimerunv2.service
```