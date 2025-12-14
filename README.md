# 🚀 User Management System - AWS Cloud Project

A complete **full-stack cloud application** deployed on **AWS EC2 + RDS** with Apache web server and MySQL database.

![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20RDS-FF9900?style=for-the-badge&logo=amazon-aws)
![Apache](https://img.shields.io/badge/Apache-D22128?style=for-the-badge&logo=Apache)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

---

## 🌟 **Live Demo**

🔗 **Access Application:** `http://YOUR_EC2_PUBLIC_IP`

> **Note:** EC2 instance runs on-demand to save costs. Contact me if the demo is down.

---

## 📋 **Project Overview**

This project demonstrates a **production-ready cloud deployment** with:
- ✅ Frontend hosted on **AWS EC2** with Apache
- ✅ Backend API built with **Node.js + Express**
- ✅ Database on **AWS RDS MySQL**
- ✅ Beautiful 3D neumorphic UI design
- ✅ Complete CRUD operations

---

## 🏗️ **Architecture**

```
┌─────────────────┐         ┌─────────────────┐         ┌─────────────────┐
│   User Browser  │────────▶│   AWS EC2       │────────▶│   AWS RDS       │
│   (Frontend)    │         │   Apache Server │         │   MySQL DB      │
│                 │◀────────│   Node.js API   │◀────────│                 │
└─────────────────┘         └─────────────────┘         └─────────────────┘
```

---

## 🛠️ **Tech Stack**

### **Frontend**
- HTML5 with 3D CSS animations
- Vanilla JavaScript (No frameworks)
- Responsive design

### **Backend**
- Node.js + Express.js
- RESTful API
- MySQL2 driver

### **Cloud Infrastructure**
- **AWS EC2** (t2.micro) - Web server
- **AWS RDS** (MySQL) - Database
- **Apache** - HTTP server
- **Security Groups** - Firewall configuration

---

## 📂 **Project Structure**

```
aws-cloud-project/
├── frontend/
│   └── index.html                    # Frontend (deployed at /var/www/html/)
├── backend/
│   ├── server.js                     # Express API server
│   ├── package.json
│   └── .env.example
├── database/
│   └── schema.sql                    # Database structure
├── screenshots/
│   ├── ui-demo.png
│   └── architecture.png
└── README.md
```

---

## 🚀 **Deployment Steps**

### **1. AWS EC2 Setup**

```bash
# Connect to EC2
ssh -i your-key.pem ec2-user@YOUR_EC2_IP

# Install Apache
sudo yum update -y
sudo yum install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd

# Install Node.js
curl -sL https://rpm.nodesource.com/setup_16.x | sudo bash -
sudo yum install -y nodejs

# Deploy Frontend
sudo cp index.html /var/www/html/
sudo systemctl restart httpd
```

### **2. AWS RDS Configuration**

```sql
-- Database: userdb
-- Engine: MySQL 8.0
-- Instance: db.t2.micro (Free Tier)

CREATE DATABASE userdb;
USE userdb;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    firstName VARCHAR(100) NOT NULL,
    lastName VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    phone VARCHAR(15) NOT NULL,
    age INT,
    gender VARCHAR(10),
    city VARCHAR(100),
    country VARCHAR(100),
    address TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### **3. Backend Deployment**

```bash
# On EC2 instance
mkdir backend
cd backend
npm init -y
npm install express mysql2 cors dotenv

# Create .env file
nano .env
# Add:
# DB_HOST=your-rds-endpoint.rds.amazonaws.com
# DB_USER=admin
# DB_PASSWORD=your_password
# DB_NAME=userdb
# PORT=3000

# Run backend (using PM2 for production)
sudo npm install -g pm2
pm2 start server.js
pm2 startup
pm2 save
```

---

## 🔐 **AWS Security Configuration**

### **EC2 Security Group**
```
Inbound Rules:
- HTTP (80)    → 0.0.0.0/0
- HTTPS (443)  → 0.0.0.0/0  
- SSH (22)     → Your IP only
- Custom (3000)→ 0.0.0.0/0 (for API)
```

### **RDS Security Group**
```
Inbound Rules:
- MySQL (3306) → EC2 Security Group only
```

---

## 💰 **Cost Management**

### **AWS Free Tier (12 months)**
- ✅ 750 hours/month EC2 (t2.micro)
- ✅ 750 hours/month RDS (db.t2.micro)
- ✅ 20 GB EBS storage
- ✅ 20 GB RDS storage

### **Money Saving Tips**
1. **Stop instances when not demoing**
   ```bash
   # Stop EC2
   aws ec2 stop-instances --instance-ids i-xxxxx
   
   # Stop RDS (auto-restarts after 7 days)
   aws rds stop-db-instance --db-instance-identifier mydb
   ```

2. **Set Billing Alerts**
   - AWS Console → Billing → Budgets
   - Set alert at $5

3. **Use CloudWatch Alarms**
   - Auto-stop after certain hours
   - Lambda function for scheduling

---

## 🔄 **How to Update Code**

### **Update Frontend:**
```bash
ssh -i your-key.pem ec2-user@YOUR_EC2_IP
sudo nano /var/www/html/index.html
# Make changes
sudo systemctl restart httpd
```

### **Update Backend:**
```bash
ssh -i your-key.pem ec2-user@YOUR_EC2_IP
cd backend
nano server.js
# Make changes
pm2 restart server
```

---

## 📸 **Screenshots**

### Frontend UI
![UI Screenshot](screenshots/ui-demo.png)

### Database Connection
![Database](screenshots/architecture.png)

---

## 🧪 **API Endpoints**

### **Save User**
```http
POST http://YOUR_EC2_IP:3000/save
Content-Type: application/json

{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com",
  "phone": "1234567890",
  "age": 25,
  "gender": "male",
  "city": "Delhi",
  "country": "India",
  "address": "123 Street"
}
```

**Response:**
```json
{
  "message": "User saved successfully",
  "userId": 1
}
```

---

## 🐛 **Troubleshooting**

### **Issue: Cannot connect to database**
```bash
# Check RDS endpoint
# Check security group allows EC2
# Test connection:
mysql -h your-rds-endpoint.rds.amazonaws.com -u admin -p
```

### **Issue: Frontend not loading**
```bash
# Check Apache status
sudo systemctl status httpd

# Check file permissions
ls -la /var/www/html/

# Restart Apache
sudo systemctl restart httpd
```

### **Issue: Backend API not working**
```bash
# Check Node.js process
pm2 list

# Check logs
pm2 logs server

# Restart backend
pm2 restart server
```

---

## 📝 **Environment Variables**

Create `.env` file in backend directory:

```env
# Database Configuration
DB_HOST=your-rds-endpoint.rds.amazonaws.com
DB_USER=admin
DB_PASSWORD=your_secure_password
DB_NAME=userdb

# Server Configuration
PORT=3000
NODE_ENV=production

# CORS (optional)
ALLOWED_ORIGINS=http://YOUR_EC2_IP
```

---

## 🔒 **Security Best Practices**

- ✅ Never commit `.env` files
- ✅ Use IAM roles for EC2-RDS connection
- ✅ Enable SSL/HTTPS (Let's Encrypt)
- ✅ Regular security group audits
- ✅ Database backups enabled
- ✅ Implement rate limiting on API
- ✅ Use prepared statements (SQL injection prevention)

---

## 📊 **Monitoring**

### **CloudWatch Metrics**
- CPU Utilization
- Network traffic
- Database connections
- Disk usage

### **Set Alarms:**
```bash
# Example: High CPU alert
aws cloudwatch put-metric-alarm \
  --alarm-name high-cpu \
  --alarm-description "Alert when CPU exceeds 80%" \
  --metric-name CPUUtilization \
  --threshold 80
```

---

## 🎓 **Learning Outcomes**

This project demonstrates:
- ☑️ AWS EC2 instance management
- ☑️ AWS RDS database setup
- ☑️ Apache web server configuration
- ☑️ Node.js backend development
- ☑️ RESTful API design
- ☑️ Cloud security best practices
- ☑️ Full-stack deployment
- ☑️ Cost optimization strategies

---

## 📞 **Contact**

**Project By:** Your Name  
**GitHub:** [Yogeshwar Saini](https://github.com/yogismash)  
**LinkedIn:** [https://www.linkedin.com/in/yogeshwarsaini/]  
**Email:** yogismash123@gmail.com

---

## 📄 **License**

MIT License - Free to use for learning and projects

---

## 🙏 **Acknowledgments**

- AWS Free Tier for cloud resources
- Community tutorials and documentation
- Stack Overflow community

---

## ⭐ **Star This Repo**

If this project helped you learn AWS deployment, please give it a ⭐!

---

## 📌 **Notes for Recruiters/Viewers**

> **Important:** This is a **live production deployment** on AWS cloud. The EC2 instance may be stopped to save costs. If you want to see the demo:
> 1. Contact me, and I'll start the instance
> 2. Or watch the video demo: [YouTube Link]
> 3. Or see screenshots in `/screenshots` folder

**Total Project Cost:** $0 (AWS Free Tier)  
**Uptime:** On-demand (to avoid unnecessary charges)

---

**Last Updated:** December 2024
