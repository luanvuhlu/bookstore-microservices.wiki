Install OpenJDK 8
```bash
sudo apt install openjdk-8-jre
```
Download Nexus
```bash
wget https://download.sonatype.com/nexus/3/nexus-3.42.0-01-unix.tar.gz
```

Extract
```bash
sudo tar -xvzf nexus-*.tar.gz /opt/nexus
```

Add user
```bash
sudo adduser --system --no-create-home --group --disabled-login sonartypenexus
sudo chown -R sonartypenexus:sonartypenexus /opt/nexus
```
Create a service script
```bash
sudo vi /etc/systemd/system/nexus.service
```

Copy-paste these lines
```text
[Unit]
Description=SonarType Nexus service
After=syslog.target network.target
[Service]
Type=forking
ExecStart=/opt/nexus/bin/nexus start
ExecStop=/opt/nexus/bin/nexus stop
User=sonartypenexus
Group=sonartypenexus
Restart=on-failure
[Install]
WantedBy=multi-user.target
```

Reload the daemon
```bash
sudo systemctl daemon-reload
```
Enable and start the service
```bash
sudo systemctl enable nexus
sudo systemctl start nexus
```
Check status
```bash
sudo systemctl status nexus
```
