# Gyan Nidhi AWS Competition

# Architecture

![Gyan Nidhi Complete AWS Architecture.png](Images/Gyan_Nidhi_Complete_AWS_Architecture.png)

# Task 1

## 1. Create VPC

### 1.1 Create Subnets

Public Subnet

![image.png](Images/image.png)

Private Subnet 1

![image.png](Images/image%201.png)

Private Subnet 2

![image.png](Images/image%202.png)

### 1.2 Make `Public-Subnets` Public

Select `Public-Subnet` → Click Actions → Edit Subnet Settings

Enable Auto-Assign Public IPv4 Address

![image.png](Images/image%203.png)

### 1.3 Create Internet Gateway

![image.png](Images/image%204.png)

Attach To VPC

![image.png](Images/image%205.png)

Attach `GN-VPC`

![image.png](Images/image%206.png)

### 1.4 Go To Route Tables

Change Name

```jsx
GN-Public-RT
```

![image.png](Images/image%207.png)

Click On Edit Route Table

![image.png](Images/image%208.png)

Edit Subnet Associations

![image.png](Images/image%209.png)

Create Private Route Table

Edit Subnet Associations

![image.png](Images/image%2010.png)

## 2. Launch Instance

Name:

```jsx
Gyan Nidhi
```

![image.png](Images/image%2011.png)

![image.png](Images/image%2012.png)

## 3. Create Amazon RDS

![image.png](Images/image%2013.png)

Name:

```jsx
GN-DB
```

![image.png](Images/image%2014.png)

![image.png](Images/image%2015.png)

## 4. Connect EC2

![image.png](Images/image%2016.png)

Install Apache

```jsx
 sudo apt install apache2
```

![image.png](Images/image%2017.png)

**Go To Apache Default Web File Path**

```jsx
cd /var/www/html
```

## **Create Signup.html**

```
sudo vim signup.html
```

![image.png](Images/image%2018.png)

## **Create Submit.php**

```
sudo vim submit.php
```

![image.png](Images/image%2019.png)

Connect To RDS

Copy Endpoint & Password

![image.png](Images/image%2020.png)

```jsx
 mysql -h gn-db.ca5ew4gskx4q.us-east-1.rds.amazonaws.com -P 3306 -u admin -p
 43GCi5mBxo8OTWZa6Lvi
```

![image.png](Images/image%2021.png)

Create Database FCT

```
create database FCT;
```

**Use FCT Database**

```
use FCT;
```

**Create Table Inside FCT**

```
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(20),
    email VARCHAR(100),
    website VARCHAR(255),
    gender VARCHAR(6),
    comment VARCHAR(100)
);
```

**Describe Table And Exit**

```
desc users;
```

![image.png](Images/image%2022.png)

Verify

![image.png](Images/image%2023.png)

![image.png](Images/image%2024.png)

![image.png](Images/image%2025.png)

# Task 2

## 1. Create 3 Instance

1. Web
2. Application
3. DB

![image.png](Images/image%2026.png)

Create NAT Gateway

![image.png](Images/image%2027.png)

Name:

```jsx
GN-NAT
```

Availability Mode:

```jsx
Zonal
```

Subnet:

```jsx
Public-Subnet
```

Connectivity Type:

```jsx
Public
```

Allocate Elastic IP 

![image.png](Images/image%2028.png)

Attach In Private Subnet

![image.png](Images/image%2029.png)

Move Key To Bastion Host 

```jsx
scp -i Terra-Key.pem Terra-Key.pem  ec2-user@44.220.81.164:/home/ec2-user
```

![image.png](Images/image%2030.png)

Configure All 3 Instances Security Group

To Connect Each Other Using ICMP Type And Use Source Security Group Of Another Instance

![image.png](Images/image%2031.png)

Change Key Permission

```jsx
 chmod 400 Terra-Key.pem  
```

![image.png](Images/image%2032.png)

Connect To App Server

```jsx
 ssh -i "Terra-Key.pem" ec2-user@10.0.2.158
```

![image.png](Images/image%2033.png)

Connect DB Server 

![image.png](Images/image%2034.png)

After Configure The Web Application  In Application Server

Hit Web Server Public IP

```jsx
http://44.220.81.164/signup.html
```

![image.png](Images/image%2035.png)

Check DB Server

![image.png](Images/image%2022.png)

# Task 3

## 1. Create Load Balancer

![image.png](Images/image%2036.png)

![image.png](Images/image%2037.png)

Create Target Group

![image.png](Images/image%2038.png)

![image.png](Images/image%2039.png)

Create Another Target Group For DB

![image.png](Images/image%2040.png)

![image.png](Images/image%2041.png)

![image.png](Images/image%2042.png)

ADD Target Group In Load Balancer

![image.png](Images/image%2043.png)

![image.png](Images/image%2044.png)

![image.png](Images/image%2045.png)

## VPC Resource Map

![image.png](Images/image%2046.png)
