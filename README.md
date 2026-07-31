# 🚀 DevOps Tooling Website Solution

## Overview

A DevOps tooling solution is a collection of integrated tools that automate and streamline the software development lifecycle (SDLC). These tools enable development and operations teams to collaborate efficiently by automating code management, testing, deployment, monitoring, and infrastructure management.

Some of these tools are:

| Tool                  | Purpose                                              | Brief Explanation                                                                                                                                           |
| --------------------- | ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Jenkins**           | Continuous Integration/Continuous Deployment (CI/CD) | An open-source automation server that automates building, testing, and deploying applications through pipelines, reducing manual work.                      |
| **Kubernetes (K8s)**  | Container Orchestration                              | An open-source platform that automates the deployment, scaling, networking, and management of containerized applications across clusters.                   |
| **JFrog Artifactory** | Artifact Repository                                  | A repository manager that securely stores and manages build artifacts, Docker images, libraries, and packages, making them available for deployment.        |
| **Rancher**           | Kubernetes Management                                | A platform that simplifies deploying, managing, and monitoring multiple Kubernetes clusters through a single web interface.                                 |
| **Grafana**           | Monitoring & Visualization                           | An open-source dashboard tool that visualizes metrics and logs from various data sources, helping teams monitor application and infrastructure performance. |
| **Prometheus**        | Monitoring & Alerting                                | An open-source monitoring system that collects time-series metrics from applications and infrastructure, and generates alerts when issues occur.            |
| **Kibana**            | Log Analysis & Visualization                         | A web-based interface for Elasticsearch that allows users to search, analyze, and visualize application and system logs for troubleshooting and insights.   |

This project focuses on the following components

| Component                                           | Purpose                   | Brief Explanation                                                                                                                                                                                         |
| --------------------------------------------------- | ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Infrastructure: AWS**                             | Cloud Platform            | Amazon Web Services (AWS) provides the cloud infrastructure where all servers, networking, storage, and security resources are hosted.                                                                    |
| **Web Server: Red Hat Enterprise Linux 8 (RHEL 8)** | Hosts the Web Application | The web server runs the PHP application and handles incoming HTTP/HTTPS requests from users. RHEL 8 is chosen for its stability, security, and enterprise support.                                        |
| **Database Server: Ubuntu 24.04 + MySQL**           | Data Storage              | The database server runs MySQL, which stores and manages application data such as user accounts, products, transactions, and other records. Ubuntu provides a reliable operating system for the database. |
| **Storage Server: RHEL 8 + NFS Server**             | Shared File Storage       | The NFS (Network File System) server provides centralized file storage that multiple web servers can access simultaneously. This ensures all web servers serve the same files.                            |
| **Programming Language: PHP**                       | Application Development   | PHP is the server-side programming language used to build the web application. It processes user requests, interacts with the MySQL database, and generates dynamic web pages.                            |
| **Code Repository: GitHub**                         | Source Code Management    | GitHub stores the application's source code, tracks changes using Git, and enables collaboration among developers. It also integrates with CI/CD tools like Jenkins.  


**3-Tier Web Application Architecture with Two Web Servers, a Single Database and an NFS Server as Shared File Storage**


                    Users
                      │
             ┌────────┴────────┐
             ▼                 ▼
        Web-A (RHEL 8)    Web-B (RHEL 8)
        Apache + PHP      Apache + PHP
             │                 │
             └────────┬────────┘
                      │
          ┌───────────┴───────────┐
          ▼                       ▼
       NFS Server                MySQL Server
       RHEL 8                    Ubuntu 24.04
       /mnt/apps                 172.31.19.116
       /mnt/logs                 Database: tooling




                   


**Data Flow**
- ***The client*** sends a request to a web server.
- ***The web*** server processes the PHP application.
- If data is needed, the ***web server*** queries ***the MySQL database***.
- If files are required (e.g., images or uploaded documents), the ***web server*** accesses ***the NFS server.***
- The ***web server*** generates the response and sends it back to the ***client.***

---

# Step 1 — Launch AWS EC2 Instance

In AWS, launch a new EC2 instance named **NFS Server** with the following details:

| Configuration | Value |
|--------------|-------|
| Instance Name | NFS |
| Instance Type | t3.small |
| Operating System | Red Hat Enterprise Linux 8 |
| Region | us-east-1 |

![Launch NFS Server](images/nfs%20launch.PNG)

---

# Step 2 — Create EBS Volumes

Create 3 EBS volumes, 10GB each

![Create Volumes](images/create%20volumes.PNG)

*Attach volumes to the NFS Server instance*

Attach the created volumes to the **NFS Server**

![Attach Volumes](images/attach%20volume.PNG)

---

# Step 3 — Update Packages

Update package list

```bash
sudo yum update -y
```
![Update Package](images/update%20package.PNG)

Confirm the attached volumes/disks

```bash
lsblk
```

![Confirm Disks](images/confirm%20disks.PNG)

*Partition the Three Disks*

Start with the first disk

```bash
sudo gdisk /dev/nvme1n1
```
Inside gdisk, type:

```text
n
```
 Then hit ***Enter*** for every prompt (partition number, first sector, last sector, hex code).

 Type:

 ```text
 w
 ```

 And finally:

 ```text
 y
 ```

 *Repeat the same process for the other disks:*

 ```bash
sudo gdisk /dev/nvme2n1
sudo gdisk /dev/nvme3n1
```
![Disk Partition](images/part%20disk.PNG)

![Disk Partition](images/part%20disk2.PNG)

![Disk Partition](images/part%20disk3.PNG)

*Confirm the Partitions*

```bash
lsblk
```
![Confirm Partition](images/confirm%20part.PNG)

*Create the Physical Volumes (PV)*

Install and verify ***Physical Volumes***

```bash
sudo dnf install lvm2 -y
```

Then verify

```bash
lvm version
```

![Install LVM](images/install%20lvm.PNG)

![Verify LVM](images/verify%20lvm.PNG)

## Step 4: Create the Physical Volumes (PV)

Now that we have partitioned the three disks, we need to create a Physical Volume on each partition:

```bash
sudo pvcreate /dev/nvme1n1p1
sudo pvcreate /dev/nvme2n1p1
sudo pvcreate /dev/nvme3n1p1
```

Then verify:

```bash
sudo pvs
```

![Create & Verify PV](images/create%20verify.PNG)

## Step 5: Create the Volume Group (VG)

Create a volume group named ***webdata-vg:***

Create the volume group and add the three physical volumes.

```bash
sudo vgcreate webdata-vg /dev/nvme1n1p1 /dev/nvme2n1p1 /dev/nvme3n1p1
```

Then verify the Volume Group:

```bash
sudo vgs
```

Expected Output

```text
VG          #PV #LV #SN Attr   VSize   VFree
webdata-vg    3   0   0 wz--n- 29.99g 29.99g
```

![Create Physical Group](images/create%20vgs.PNG)

## Step 6: Create the Logical Volumes (LV)

Create three logical volumes:

- ***lv-apps*** – Stores application files
- ***lv-logs*** – Stores log files
- ***lv-opt*** – Stores optional/shared application data

Run:

```bash
sudo lvcreate -n lv-apps -L 9G webdata-vg
sudo lvcreate -n lv-logs -L 9G webdata-vg
sudo lvcreate -n lv-opt  -L 9G webdata-vg
```

Then verify:

```bash
sudo lvs
```

Result:

```text
LV       VG          Attr       LSize
lv-apps webdata-vg  -wi-a----- 9.00g
lv-logs webdata-vg  -wi-a----- 9.00g
lv-opt  webdata-vg  -wi-a----- 9.00g
```
![Create & Verify Logical Volumes](images/create%20lvs.PNG)

**Format the Logical Volumes**

Instead of using ***ext4*** to format these disks, we will be using ***xfs***

```bash
sudo mkfs.xfs /dev/webdata-vg/lv-apps
sudo mkfs.xfs /dev/webdata-vg/lv-logs
sudo mkfs.xfs /dev/webdata-vg/lv-opt
```

![Format Logical Volumes](images/format%20lv.PNG)


**Create Mount Directories and Mount the Logical Volumes**

Create Mount Directories

```bash
sudo mkdir -p /mnt/apps
sudo mkdir -p /mnt/logs
sudo mkdir -p /mnt/opt
```

Mount Logical Volumes

```bash
sudo mount /dev/webdata-vg/lv-apps /mnt/apps
sudo mount /dev/webdata-vg/lv-logs /mnt/logs
sudo mount /dev/webdata-vg/lv-opt /mnt/opt
```

Verify

```bash
df -h
```

**Make the Mounts Persistent**

First, get the UUIDs:

```bash
sudo blkid
```

Then edit the ***/etc/fstab*** file:

```bash
sudo vi /etc/fstab
```

![Edit UUID](images/edit%20uuid.PNG)

Test Configuration

```bash
sudo mount -a
df -h
```
![Verify Logical Volume](images/verify%20lv.PNG)


## Step 7 : Install and Configure the NFS Server

**Install NFS utilities**

```bash
sudo yum install nfs-utils -y
```
**Start and enable the NFS service**

```bash
sudo systemctl enable --now nfs-server
sudo systemctl enable --now rpcbind
```

Verify NFS

```bash
sudo systemctl status nfs-server
```

Output:

```text
Active: active (running)
```

![Start & Enable NFS](images/verify%20nfs.PNG)


![Install Utilities](images/install%20utilities.PNG)

![Install Utilities](images/install%20utilities2.PNG)

**Set permissions on the shared directories**

Change ownership of the shared directories to allow access

```bash
sudo chown -R nobody:nobody /mnt/apps
sudo chown -R nobody:nobody /mnt/logs
sudo chown -R nobody:nobody /mnt/opt
```
And then grant permission:

```bash
sudo chmod -R 777 /mnt/apps
sudo chmod -R 777 /mnt/logs
sudo chmod -R 777 /mnt/opt
```

![Change Ownership](images/change%20owner.PNG)

**Find the subnet CIDR and configure `/etc/exports`**

Before editing ***/etc/exports***, we need to confirm the subnet CIDR used by the project servers.

In the AWS Console:

***VPC → Select your Subnets***

Look for the ***IPv4 CIDR.***

Output:

```text
172.31.16.0/20
```
Then configure ***/etc/exports***

```bash
sudo vi /etc/exports
```

![Edit CIDR](images/edit%20subnet.PNG)

![Configure CIDR](images/configure%20subnet.PNG)

**Export the shared directories**

```bash
sudo exportfs -arv
```

Then verify

```bash
sudo exportfs -s
```                        

![Export & Verify Directories](images/export%20shared.PNG)


**Configure the EC2 Security Group**

For the NFS Server, add these inbound rules:

```table
| Type       | Protocol | Port | Source                             |
| ---------- | -------- | ---- | ---------------------------------- |
| NFS        | TCP      | 2049 | `172.31.16.0/20` 

| Custom TCP | TCP      | 111  | `172.31.16.0/20`                    |
| Custom UDP | UDP      | 111  | `172.31.16.0/20`                    |
```

![Edit Securety Rules](images/edit%20rules.PNG)

## Step 8 : Launch New Instance

- Name: ***Mysql-db***
- AMI: ***Ubuntu Server 24.04 LTS***
- Instance Type: ***t3.micro***
- Security Group:
***SSH (22) → My IP***
***MySQL (3306) → 172.31.16.0/20***

![New Instance](images/new%20instance.PNG)


**Connect to the new server:**

```bash
ssh -i <key-pair> ubuntu@<mysql-db-Public-IP>
```

Update Ubuntu

```bash
sudo apt update
sudo apt upgrade -y
```

![Update Ubuntu](images/update%20ubuntu.PNG)

![Update Ubuntu](images/update%20ubuntu2.PNG)

**Install and Verify MySQL**

```bash
sudo apt install mysql-server -y
sudo systemctl status mysql
```

![Install Mysql](images/install%20db.PNG)

![Install Mysql](images/install%20db2.PNG)

![Verify Mysql](images/verify%20db.PNG)

**Log in to MySQL**

In ***Mysql-db*** server, run this command to login:

```bash
sudo mysql
```

**Create the Database**

Create a database named: ***tooling***

```SQL
CREATE DATABASE tooling;
```

Then verify if the database exists:

```SQL
SHOW DATABASES;
```

Then create the database user named **webaccess**:

```SQL
CREATE USER 'webaccess'@'172.31.16.0/20' IDENTIFIED BY 'YOUR_PASSWORD';
```

Grant privileges and flush the privileges

```SQL
GRANT ALL PRIVILEGES ON tooling.* TO 'webaccess'@'172.31.%';
FLUSH PRIVILEGES;
```

![Create User](images/create%20user.PNG)

**Edit the Mysql configuration file**

Edit the Mysql configuration file and bind it all IP addresses


```bash
sudo vi /etc/mysql/mysql.conf.d/mysqld.cnf
```
![Locate Directory](images/locate%20directory.PNG)

Add the following inbound rule on the ***Mysql-db*** server:

```text
| Type         | Protocol | Port | Source           |
| ------------ | -------- | ---- | ---------------- |
| MySQL/Aurora | TCP      | 3306 | `172.31.16.0/20` |
```
![Add Rule](images/add%20rule.PNG)

## Step 9 : Create Web Servers

Launch two instances:

1. Web A
2. Web B

**Update both servers**

```bash
sudo dnf update -y
```
![Update Webs](images/update%20webs.PNG)

**Install Apache**

```bash
sudo dnf install httpd -y
sudo systemctl enable --now httpd
```

Verify

```bash
sudo systemctl status httpd
```
![Install Apache](images/install%20apache.PNG)

![Verify Apache](images/verify%20apache.PNG)

**Install PHP**

```bash
sudo dnf module enable php:8.2 -y
sudo dnf install php php-mysqlnd php-cli php-json php-common php-gd php-mbstring -y
```

Then verify

```bash
php -v
```

![Install & Verify PHP](images/verify%20php.PNG)


**Install the NFS client**

```bash
sudo dnf install nfs-utils -y
```

**Create the web directory**

```bash
sudo mkdir -p /var/www
```

Verify

```bash
ls /var
```
![Create & Verify Directory](images/verify%20directory.PNG)

**Mount the NFS Share**

Use the private IP of the NFS server

```bash
sudo mount -t nfs4 -o rw,nosuid 172.31.21.177:/mnt/apps /var/www
```

Then verify

```bash
df -h
```

![Mount & Verify](images/verify%20mount.PNG)

**Make the mount persistent**

```bash
sudo vi /etc/fstab
```

Add this line at the end:

```text
172.31.21.177:/mnt/apps /var/www nfs4 defaults,_netdev 0 0
```

Reload and mount

```bash
sudo systemctl daemon-reload
sudo umount /var/www
sudo mount -a
```

Then run:

```bash
df -h /var/www
```

![Test Mount](images/test%20mount.PNG)

![Mount Consistent](images/test%20consistent.PNG)



**Mount Log Folder**

Stop Apache temporarily

```bash
sudo systemctl stop httpd
```

**Back up the existing Apache logs**

Because ***/var/log/httpd*** already contains ***access_log*** and ***error_log,*** we are to copy them to the NFS share first:

```bash
sudo cp -a /var/log/httpd/. /mnt/logs/
```

Then verify that they are copied:

```bash
sudo ls -la /mnt/logs
```
![Copy Logs Files](images/copy%20logs.PNG)

**Mount the NFS logs directory**

We are to use NFSv4, just like we did for ***/var/www***:

```bash
sudo mount -t nfs4 172.31.21.177:/mnt/logs /var/log/httpd
```

Then verify

```bash
df -h /var/log/httpd
```

![Mount & Verify Logs](images/verify%20logs.PNG)

**Reload Servers and Start Apache**

```bash
sudo systemctl daemon-reload
sudo systemctl start httpd
```

Then check

```bash
sudo systemctl status httpd
```

![Start and Verify Apache](images/start%20apache.PNG)

**Test Shared Storage**

On the ***Web-Servers***, run

```bash
sudo touch /var/www/test.txt
```

The on ***NFS-Server***, 

```bash
ls -l /mnt/apps/test.txt
```

The file was visible on the NFS server, confirming that the share was working.

![Test Shared Storage](images/test%20storage.PNG)

**Fork the Tooling Repository**

```bash
https://github.com/Kayhub2/tooling-project-7
```


![Fork Tooling](images/fork%20tooling.PNG)

**Deploy this fork to the Web Server**

Because ***/var/www*** is NFS-mounted, we'll deploy it from Web-A, and Web-B will automatically see the files.

On Web-A, first verify:

```bash
df -h /var/www
```

Then

```bash
cd /var/www
ls -la
```

This showed the old deployment. We removed the old application directory while keeping `test.txt` for the NFS sharing test.

```text
/var/www/html
/var/www/test.txt
```

Remove it:

```bash
cd /var/www
sudo rm -rf html
```

![Check Directory](images/confirm%20directory.PNG)

**Clone the correct fork**

```bash
sudo git clone https://github.com/Kayhub2/tooling-project-7.git tooling-project-7
```

Then check:

```bash
ls -la /var/www/tooling-project-7
```

Output:

```text
html
Dockerfile
Jenkinsfile
LICENSE
...
```

![Clone & Verify Fork](images/clone%20fork.PNG)


**Deploy the repository's ***html*** folder**

Copy the contents of the repository's `html` folder into ***/var/www/html***:

```bash
sudo mkdir -p /var/www/html
sudo cp -a /var/www/tooling-project-7/html/. /var/www/html/
```

Then verify

```bash
ls -la /var/www/html
```

Expected Output

```text
admin_tooling.php
create_user.php
functions.php
img/
index.php
login.php
register.php
style.css
tooling_stylesheets.css
```
```

![Copy & Verify Html Contents](images/copy%20html.PNG)

**Let's verify that Web-B sees the same application through the NFS mount.**

On Web-B, run:

```bash
df -h /var/www
```

Then:

```bash
ls -la /var/www/html
```

Output

```text
admin_tooling.php
create_user.php
functions.php
index.php
login.php
register.php
...
```

![Confirm Web-B](images/confirm%20webb.PNG)

**Verify the files are actually on the NFS server**

```bash
ls -la /mnt/apps
```

Output

```text
html
test.txt
```

Then inspect the deployed application:

```bash
ls -la /mnt/apps/html
```

The deployed application is the **StegTechHub Tooling** version used for this project. The deployed files include:


```text
admin_tooling.php
create_user.php
functions.php
index.php
login.php
register.php
style.css
tooling_stylesheets.css
img/
```

![Deployed Files on NFS](images/deployed%20files.PNG)

The following screenshots show that both Web-A and Web-B are reading the same application from the NFS server.


![Confirm Web-A](images/show%20web-a.PNG)

![Confirm Web-B](images/show%20web-b.PNG)

![Confirm NFS](images/show%20nfs.PNG)


## Step 10 : Updating the Website's Configuration

Update the website's configuration to connect to the database in ***/var/www/html/functions.php***.

Login to **Mysql-db**

```bash
sudo mysql
```

![Login Mysqldb](images/log%20db.PNG)

Check whether the `tooling` database already has tables:

```sql
USE tooling;
SHOW TABLES;
```

If the database is empty, import the schema. In this implementation, the schema import produced the required `users` table.

**Download the SQL file on the ***Mysql-db*** Server**

On the ***Mysql-db***, run:

```bash
cd /tmp
wget https://raw.githubusercontent.com/Kayhub2/tooling-project-7/main/tooling-db.sql
```

Then verify

```bash
ls -l /tmp/tooling-db.sql
```

- **NOTE:** The SQL file in the StegTechHub repository defines the `users` table and includes an initial admin record.


![Download SQL](images/download%20mysql.PNG)

**Import the SQL file into ***tooling*****

```bash
sudo mysql tooling < /tmp/tooling-db.sql
```

Verify the file

```bash
sudo mysql -e "USE tooling; SHOW TABLES;"
```

Output

```text
users
```

And verify the initial record:

```bash
sudo mysql -e "USE tooling; SELECT id,username,email,user_type,status FROM users;"
```

![Import SQL & Verify Record](images/import%20sql.PNG)

**Verify the remote MySQL user**

Run to verify the created user, ***webaccess***:

```bash
sudo mysql -e "SELECT User,Host FROM mysql.user WHERE User='webaccess';"
```

![Verify User](images/verify%20user.PNG)

## Step 11: Configure ***functions.php***

On Web-A, because ***/var/www*** is NFS-mounted, edit.

Run:

```bash
sudo vi /var/www/html/functions.php
```

Then update the database connection values to:

```text
Database host: 172.31.19.116
Database name: tooling
Username: webaccess
Password: your webaccess password
```

![Edit Function](images/edit%20function.PNG)

Then on ***Mysql-db*** server, run:

```SQL
USE tooling;
SHOW TABLES;
```

![Use Tooling](images/use%20tooling.PNG)

**Verify the existing user records**

On ***Mysql-db***, run 

```SQL
SELECT id, username, email, user_type, status FROM users;
```

Then we need to verify the remote application user:

```SQL
SELECT User, Host FROM mysql.user WHERE User = 'webaccess';
```

![Verify Existing & Remote Users](images/verify%202users.PNG)

**Update ***functions.php*****

Before moving forward, we changed the MySQL `webaccess` account from the wildcard host pattern to the exact project subnet CIDR `172.31.16.0/20`.

Run:

```bash
DROP USER 'webaccess'@'172.31.16.%';
```

Then run:

```bash
CREATE USER 'webaccess'@'172.31.16.0/20' IDENTIFIED BY 'YOUR_PASSWORD';
```

Grant access and flush privileges

```bash
GRANT ALL PRIVILEGES ON tooling.* TO 'webaccess'@'172.31.16.0/20';
FLUSH PRIVILEGES;
```

Then verify

```bash
SELECT User, Host FROM mysql.user WHERE User = 'webaccess';
```

Expected result:

```text
webaccess | 172.31.16.0/20
```
![Fix Webacces Account](images/fix%20webaccess.PNG)

**Test MySQL connectivity from Web-A**

On Web-A, run:

```bash
nc -zv 172.31.19.116 3306
```

Output
```text
Connected to 172.31.19.116:3306
```

![Test Connectivity](images/test%20connect.PNG)

## Troubleshooting Notes

During implementation, the following issues were encountered and resolved:

- **NFS mount failure:** The initial NFS mount used NFSv3 semantics and returned `No route to host`. Testing TCP port `2049` confirmed connectivity, so the web servers were switched to **NFSv4**, which uses TCP `2049`.
- **Apache failed after moving logs to NFS:** SELinux blocked Apache from accessing the NFS-backed log directory. The appropriate SELinux setting was enabled with:
  ```bash
  sudo setsebool -P httpd_use_nfs 1
  ```
- **PHP returned HTTP 500:** The application could not connect to MySQL through the Apache/PHP-FPM SELinux context. The database network permission was enabled with:
  ```bash
  sudo setsebool -P httpd_can_network_connect_db 1
  ```
- **MySQL authentication failure:** The `webaccess` account was corrected and verified from both Web-A and Web-B.
- **PHP source displayed in the browser:** The opening PHP tag in `functions.php` was corrected to `<?php`, after which PHP-FPM executed the file correctly.
- **NFS shared-storage verification:** A test file created on a web server was confirmed on the NFS server, proving that Web-A and Web-B were using the same shared application storage.

## Step 12: Test the Application

**Restart Apache**

```bash
sudo systemctl restart httpd
```

Then:

```bash
sudo systemctl status httpd --no-pager
```

![Restart Apache](images/restart%20apache.PNG)

**Test Application**

Open Web-A's public IP in your browser:

Enter:

```text
http://<Web-A-PUBLIC-IP> >> http://18.234.226.133
```

Also Web-B public Ip to test:

```text
http://<Web-B-PUBLIC-IP> >> http://34.229.74.56
```


![Test Login](images/success%20login.PNG)

![Test Login](images/webb%20login.PNG)

## Step 13: Create ***myuser***

On ***Mysql-db***, 

Run:

```bash
sudo mysql
```

Then

```SQL
USE tooling;
```

Confirm the existing user

```SQL
SELECT id, username, email, user_type, status FROM users;
```

Output

```text
1 | admin | admin@steghub.com | admin | 1
```

Create ***myuser***

```SQL
INSERT INTO users
(username, password, email, user_type, status)
VALUES
('myuser', '5f4dcc3b5aa765d61d8327deb882cf99', 'user@mail.com', 'admin', '1');
```
Then verify

```SQL
SELECT id, username, email, user_type, status FROM users;
```

![Create Myuser](images/create%20user.PNG)

## Step 14: Log in through the website

Use Web-A's public IP:

```text
http://18.234.226.133/index.php
```

Then enter:

```text
Username: myuser
Password: password
```

Then on use Web-B's public IP:

```text
http://34.229.74.56/index.php
```

Then enter:

```text
Username: myuser
Password: password
```

![Website Login](images/weba%20success.PNG)

![Website Login](images/webb%20success.PNG)

































---

# Project Outcome

The final solution consists of:

```text
                         Internet
                            │
                   ┌────────┴────────┐
                   ▼                 ▼
              Web-A (RHEL 8)    Web-B (RHEL 8)
              Apache + PHP      Apache + PHP
                   │                 │
                   └────────┬────────┘
                            │
              ┌─────────────┴─────────────┐
              ▼                           ▼
       NFS Server (RHEL 8)         MySQL Server
       /mnt/apps                    Ubuntu 24.04
       /mnt/logs                    172.31.19.116
              │                      Database: tooling
              └──────────┬───────────────┘
                         │
                  Shared application
                    and log storage
```

Web-A and Web-B serve the same PHP application from the NFS server, while both web servers connect to the same remote MySQL database. This provides a simple and practical multi-server architecture with centralized application storage.

# What I Learnt

This project gave me practical experience across infrastructure, Linux administration, networking, storage, web servers, databases, security and application deployment.

### 1. AWS Infrastructure

I learnt how to launch and configure EC2 instances, select appropriate operating systems and instance types, attach EBS volumes, and configure Security Groups for controlled network access.

### 2. Linux Storage and LVM

I learnt how to work with additional EBS disks on RHEL 8, partition disks, create Physical Volumes (PV), create a Volume Group (VG), create Logical Volumes (LV), format them with XFS, and make mounts persistent through `/etc/fstab`.

### 3. NFS Shared Storage

I learnt how to configure a centralized NFS server and expose shared directories such as `/mnt/apps` and `/mnt/logs` to multiple web servers. I also learnt how NFSv4 can be used for reliable network file sharing and how to verify that files created on one web server are visible from the NFS server and another web server.

### 4. Apache and PHP-FPM

I learnt how to install and configure Apache on RHEL 8, install PHP 8.2 and PHP-FPM, verify PHP execution, and troubleshoot HTTP 500 errors.

### 5. MySQL Remote Access

I learnt how to install MySQL on Ubuntu 24.04, create a database and database user, bind MySQL to all network interfaces, configure remote access, and test connectivity from separate web servers.

### 6. SELinux Troubleshooting

I learnt that SELinux can affect applications even when the underlying network connection is working. In this project I used:

```bash
sudo setsebool -P httpd_use_nfs 1
sudo setsebool -P httpd_can_network_connect_db 1
```

to allow Apache/PHP-FPM to work correctly with NFS and the remote MySQL server.

### 7. Git and GitHub

I learnt how to fork a repository from StegTechHub, clone my own fork to the server, and deploy the application's `html` directory to the web root.

### 8. Application Troubleshooting

I learnt how to troubleshoot real deployment failures by checking `systemctl status`, Apache logs, PHP-FPM, NFS mounts, MySQL authentication, network connectivity and SELinux settings rather than changing configurations blindly.

### 9. Multi-Web-Server Architecture

I learnt how two stateless web servers can serve the same application while sharing centralized application files and logs through NFS and using one common MySQL database.

### 10. End-to-End DevOps Thinking

Most importantly, I learnt how individual components—AWS, RHEL, NFS, Apache, PHP, MySQL, GitHub and SELinux—fit together to deliver a working application. A problem in one layer can affect the entire application, so systematic troubleshooting and verification are essential.

# Read More

The following official resources provide additional information about the technologies used in this project:

- **AWS EC2 Documentation**  
  https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/LaunchingAndUsingInstances.html

- **Red Hat Enterprise Linux 8 — NFS Server**  
  https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/deploying_different_types_of_servers/deploying-an-nfs-server_deploying-different-types-of-servers

- **Red Hat Enterprise Linux 8 — Managing File Systems**  
  https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/managing_file_systems/

- **MySQL 8.0 — Account Names and Host Matching**  
  https://dev.mysql.com/doc/refman/8.0/en/account-names.html

- **MySQL 8.0 — Connection Verification**  
  https://dev.mysql.com/doc/refman/8.0/en/connection-access.html

- **Apache HTTP Server Documentation**  
  https://httpd.apache.org/docs/2.4/

- **PHP Manual**  
  https://www.php.net/manual/en/

- **GitHub — Fork a Repository**  
  https://docs.github.com/en/pull-requests/how-tos/work-with-forks/fork-a-repo

- **GitHub — Working with Forks**  
  https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks

---

## Final Verification Checklist

- [x] AWS EC2 infrastructure created
- [x] RHEL 8 NFS server configured
- [x] Three EBS volumes attached and configured with LVM
- [x] XFS logical volumes created and mounted
- [x] NFS exports configured
- [x] NFS Security Group configured
- [x] Ubuntu 24.04 MySQL server configured
- [x] MySQL bound to all IP addresses
- [x] `tooling` database created and populated
- [x] Web-A and Web-B configured with Apache and PHP-FPM
- [x] `/var/www` mounted from NFS
- [x] Apache logs mounted to NFS
- [x] StegTechHub Tooling repository forked
- [x] Application deployed to `/var/www/html`
- [x] Web-A and Web-B verified against shared NFS storage
- [x] Remote MySQL access verified from both web servers
- [x] SELinux permissions configured for NFS and database access
- [x] Application tested from both Web-A and Web-B
- [x] `myuser` created and login verified
