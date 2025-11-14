# AWS EC2
Login to AWS Console

Open browser → go to console.aws.amazon.com

Enter your AWS login ID and password.

You will reach the AWS Management Console Dashboard.

2️⃣ Create an EC2 Instance
Step A: Open EC2 Service

In the search bar → type EC2 → click EC2.

Click Instances on left sidebar.

Click Launch Instance (orange button).

3️⃣ Instance Configuration
Step A: Name and Tags

At the top:
• Instance Name → YourName (or whatever they ask)

Now scroll to Tags section below:
Click Add additional tags and add these 5 tags:

Key	Value
name	YOUR NAME
project	Cloud-Intro
roll_no	YOUR ROLL NO
date	Exam date
teacher_name	Prof. Meera Kumar
4️⃣ Choose AMI (Image)

Under Application and OS Images, click Ubuntu.

Select: Ubuntu Server 22.04 LTS (free-tier eligible).

5️⃣ Choose Instance Type

Scroll down.

Choose: t2.micro (Free tier eligible).

6️⃣ Create a Key Pair

Under Key pair, click Create new key pair.

Name: your_roll_number
Example: 23BCA110

Key pair type: RSA

File format:
• Choose .pem (for SSH from Linux/Mac)
OR
• Choose .ppk (for Windows PuTTY)

Click Create key pair → it downloads automatically.

7️⃣ Configure Storage
Root Volume

Scroll to Configure Storage.

Root volume will show default 8 GB.

Change it to 10 GB.

Add Additional Disk

Click Add new volume.

Volume type: gp3

Size: 8 GB

Device name: leave default (usually /dev/sdf)

8️⃣ Launch the Instance

Leave networking and other settings default.

Scroll down → click Launch Instance.

Wait till status becomes running and 2/2 checks passed.

📸 Screenshot 1 to take:
→ Instance list showing:

instance id

running status

instance type

root volume size

tags

9️⃣ Verify Volumes
Step A: Check volumes

On left: go to Elastic Block Store → Volumes.

You will see two volumes:

10 GB (root)

8 GB (additional)

📸 Screenshot 2 to take:
→ Both volumes listed.

🔟 Connect to the Instance Using SSH
Step A: Get public IP

Click your instance.

Copy Public IPv4 address.

Step B: Open Terminal (or PuTTY if Windows)

If using Linux/Mac:

Navigate to downloaded key:

cd Downloads


Set permissions:

chmod 400 your_roll_number.pem


Connect:

ssh -i your_roll_number.pem ubuntu@PUBLIC_IP


Example:

ssh -i 23BCA110.pem ubuntu@13.233.115.29


If using Windows PuTTY:

Convert .pem to .ppk (if needed).

Open PuTTY → Hostname = ubuntu@PUBLIC_IP

Under SSH → Auth → Browse to your .ppk file.

Click Open.

Once connected, you will see:
Welcome to Ubuntu 22.04 LTS ...
ubuntu@ip-xxx:~$


📸 Screenshot 3 to take:
→ Your SSH terminal window showing the login screen.

1️⃣1️⃣ Mount Additional 8GB Disk (Optional if exam requires)

You may not need this, but in case:

Step A: Check disk
lsblk

Step B: Create filesystem
sudo mkfs.ext4 /dev/sdf

Step C: Create mount folder
sudo mkdir /data

Step D: Mount disk
sudo mount /dev/sdf /data


📸 Screenshot 4 (optional):
→ lsblk showing both disks mounted.

1️⃣2️⃣ Create Google Doc

Open Google Docs → New document.

Add heading: AWS EC2 – Cloud Intro Exam

Insert the screenshots:

Instance details

Tags section

Volumes

SSH login

Save with name: Cloud-Exam-YourRollNo

Done! ✔

#AWS RDS
ques:Create an RDS MySQL instance (db.t3.micro) in us-east-1. No backup retention, no auto-scaling, no read replica. Tag with (name), (project) – mysql-lab-01, (roll_no), (date). Enable public access and connect via MySQL Workbench. Import classicmodels.sql from the dataset. Export as classicmodels_export_01.sql . Create S3 bucket rollno-bucket-01 in us-east-1, up
load export, and download it. Tag bucket with (name, roll_no, project, date, teacher_name). Take screenshots and upload to Google Doc.
1️⃣ Download Dataset to Your Laptop

Open:
https://www.mysqltutorial.org/wp-content/uploads/2023/10/mysqlsampledatabase.zip

Extract ZIP.

Inside, you will find:

classicmodels.sql

You will need this to import into RDS.

2️⃣ Open AWS Console

Login at: console.aws.amazon.com

Select region: us-east-1 (N. Virginia).

3️⃣ Create RDS MySQL Instance
Step A: Open RDS

On the top search bar → type RDS → open service.

Click Databases on left.

Click Create database.

Step B: Choose Engine

Choose: MySQL

Choose Free Tier template

Step C: Settings

DB instance identifier: mysql-lab-01

Master username: admin

Master password: YourPassword123

Confirm password.

Step D: Instance type

DB instance class: db.t3.micro

Step E: Storage

Keep default storage.

Disable: Storage auto-scaling (important).

Step F: Connectivity

VPC: default

Public Access: YES (Enable temporarily)

VPC security group:

Create new security group named mysql-sg

Add inbound rule:

Type: MySQL/Aurora

Port: 3306

Source: My IP

➡ This ensures you can connect from your laptop.

Step G: Additional configuration

Initial database name: leave empty

Backup retention period: 0 days

Enable auto minor version upgrade: optional

Monitoring: leave default

Delete protection: Disable (important for cleanup)

Step H: Add Required Tags

Click Add tag and enter:

Key	Value
name	YOUR NAME
project	mysql-lab-01
roll_no	YOUR ROLL NUMBER
date	EXAM DATE
Step I: Create Database

Scroll and click Create database.
Wait until status becomes Available.

📸 Screenshot 1: RDS instance details page.

4️⃣ Get the Endpoint

After RDS is available:

Click the DB instance.

Under Connectivity & security, copy the Endpoint.

5️⃣ Connect Using MySQL Workbench

Open MySQL Workbench.

Click + under MySQL Connections.

Enter:

Connection Name: mysql-lab-01

Hostname: RDS endpoint

Port: 3306

Username: admin

Click Store in Vault → enter password.

Click Test Connection → then OK.

📸 Screenshot 2: Successful connection in Workbench.

6️⃣ Import classicmodels.sql into RDS

In MySQL Workbench, open connection.

Go to Server → Data Import.

Choose Import from Self-Contained File.

Select file: classicmodels.sql

Default target schema → create the schema (Workbench will do automatically)

Click Start Import.

📸 Screenshot 3: Import completed.

To verify:

SHOW TABLES;

7️⃣ Export Database: classicmodels_export_01.sql

In Workbench:

Go to: Server → Data Export

Select schema: classicmodels

Select all tables.

Export to:

Filename: classicmodels_export_01.sql

Click Start Export.

📸 Screenshot 4: Export completed.

The file is saved to your laptop.

8️⃣ Create an S3 Bucket
Step A: Open S3

Search for S3 in AWS Console.

Click Create Bucket.

Step B: Bucket Settings

Bucket name: yourrollno-bucket-01
(Example: 23BCA110-bucket-01)

Region: us-east-1

Block all public access: keep ON

Leave all other settings default.

Step C: Add Tags to Bucket
Key	Value
name	YOUR NAME
roll_no	YOUR ROLL NUMBER
project	mysql-lab-01
date	EXAM DATE
teacher_name	Prof. Meera Kumar

Click Create Bucket.

📸 Screenshot 5: Bucket list with your bucket.

9️⃣ Upload the Export File to S3

Open the bucket.

Click Upload.

Upload classicmodels_export_01.sql.

Click Upload.

📸 Screenshot 6: Object uploaded.

1️⃣0️⃣ Download File from S3

Click the uploaded file.

Click Download.

📸 Screenshot 7: Download window.

1️⃣1️⃣ Add All Screenshots to Google Doc

Create a Google Doc and include:

RDS instance page

Tags

Endpoint section

MySQL Workbench connection

Import success

Export success

S3 bucket creation

Uploaded file

Download window

Name the doc:
mysql-lab-01-rollno

1️⃣2️⃣_cleanup (VERY IMPORTANT FOR EXAM)

After saving screenshots:

Delete RDS:

Go to RDS → Databases → Select instance.

Click Actions → Delete.

Confirm delete.

Uncheck “Create final snapshot”.

Delete S3 bucket:

Empty bucket.

Delete bucket.
