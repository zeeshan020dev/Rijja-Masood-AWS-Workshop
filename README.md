# Rijja-Masood-AWS-Workshop: AWS To-Do App

A full-stack web application demonstrating AWS cloud deployment. This project showcases how to build, deploy, and manage a task management application using Amazon Web Services (AWS).

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Deployment Guide](#deployment-guide)
- [Running the Application](#running-the-application)
- [Project Structure](#project-structure)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## 📖 Project Overview

This is a **To-Do Task Management Application** built with the MERN stack (MongoDB, Express.js, React/Vanilla JS, Node.js) and deployed on AWS. It demonstrates core AWS services and best practices for cloud deployment.

### Key Highlights:
- **Frontend**: Static HTML/CSS/JavaScript hosted on S3 (or served via CloudFront)
- **Backend**: Node.js/Express.js API running on EC2
- **Storage**: Task data stored in a backend database
- **Infrastructure**: AWS EC2, S3, Security Groups, and optional CloudFront CDN

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     AWS Cloud Environment                    │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────────────────┐      ┌──────────────────────┐  │
│  │   S3 Bucket / Browser    │      │   CloudFront CDN     │  │
│  │   (Frontend Hosting)     │◄─────┤   (Optional)         │  │
│  │                          │      │                      │  │
│  │  - index.html            │      └──────────────────────┘  │
│  │  - CSS/JavaScript        │                                │
│  └──────┬───────────────────┘                                │
│         │                                                     │
│         │ HTTP Request                                        │
│         │ (Load Tasks, Add, Delete, Update)                 │
│         ▼                                                     │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │    EC2 Instance (Backend API)                            │ │
│  │                                                          │ │
│  │  ┌────────────────────────────────────────────────────┐ │ │
│  │  │  Node.js + Express.js Server                      │ │ │
│  │  │                                                    │ │ │
│  │  │  Endpoints:                                        │ │ │
│  │  │  - GET    /tasks      (Retrieve all tasks)        │ │ │
│  │  │  - POST   /tasks      (Create new task)           │ │ │
│  │  │  - PUT    /tasks/:id  (Update task)               │ │ │
│  │  │  - DELETE /tasks/:id  (Delete task)               │ │ │
│  │  │                                                    │ │ │
│  │  └────────────────────────────────────────────────────┘ │ │
│  │                                                          │ │
│  │  ┌────────────────────────────────────────────────────┐ │ │
│  │  │  Database (Local or External)                      │ │ │
│  │  │  - Stores task data                               │ │ │
│  │  └────────────────────────────────────────────────────┘ │ │
│  └──────────────────────────────────────────────────────────┘ │
│                           ▲                                    │
│                           │                                    │
│         Security Group: Allow port 3000                        │
│         from frontend origin                                   │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

## ✨ Features

- ✅ **Add Tasks**: Create new to-do items
- ✅ **View Tasks**: Display all tasks in a clean list
- ✅ **Mark Complete**: Check off completed tasks
- ✅ **Delete Tasks**: Remove unwanted tasks
- ✅ **Real-time Updates**: Instant UI updates on state changes
- ✅ **Connection Status**: Visual indicator for backend connectivity
- ✅ **Responsive Design**: Works on desktop and mobile devices
- ✅ **AWS Best Practices**: Security groups, CORS, API validation

## 📋 Prerequisites

Before deploying this project to AWS, ensure you have:

### Local Requirements:
- **AWS Account** with appropriate permissions
- **AWS CLI** installed and configured
  - [Install AWS CLI](https://aws.amazon.com/cli/)
  - Configure credentials: `aws configure`
- **SSH Client** (PuTTY on Windows, ssh on Linux/Mac)
- **Git** (optional, for version control)
- **Node.js 14+** and **npm** (for local testing)

### AWS Requirements:
- **VPC** (Virtual Private Cloud) - Use default VPC
- **Security Group** - For EC2 instance access
- **EC2 Key Pair** - For SSH access to instances
- **IAM User** with permissions for EC2, S3, and CloudFront (optional)

### Files Included:
- `index.html` - Frontend application
- `backend script.docx` - Backend setup instructions
- `S3 Permissions.docx` - S3 bucket configuration guide
- `Zee.pem` - EC2 SSH key pair

## 🚀 Deployment Guide

### Step 1: Create an EC2 Instance

1. **Log in to AWS Console**: https://console.aws.amazon.com/
2. **Navigate to EC2 Dashboard**: Services → EC2 → Instances
3. **Click "Launch Instance"**:
   - **Name**: `Todo-Backend-Server`
   - **AMI**: Ubuntu Server 20.04 LTS (free tier eligible)
   - **Instance Type**: `t2.micro` (free tier)
   - **Key Pair**: 
     - Select existing key pair or create new
     - Download `.pem` file securely (this is provided as `Zee.pem`)
   - **Network Settings**:
     - VPC: Default VPC
     - Subnet: Default subnet
     - Auto-assign public IP: Enable
   - **Security Group**: Create new security group
     - Inbound Rules:
       - SSH (Port 22) from 0.0.0.0/0 (or your IP for security)
       - Custom TCP (Port 3000) from 0.0.0.0/0 or specific origin
     - Outbound Rules: Allow all
   - **Storage**: 8 GB gp2 (free tier)
   - **Launch Instance**

4. **Note the Public IP**: After instance starts, copy the public IPv4 address (e.g., `3.26.101.158`)

### Step 2: Set Up Backend on EC2

1. **Connect via SSH**:
   ```bash
   # Windows (using Git Bash or WSL)
   ssh -i Zee.pem ubuntu@<your-public-ip>
   
   # Linux/Mac
   ssh -i Zee.pem ubuntu@<your-public-ip>
   ```

2. **Install Node.js and npm**:
   ```bash
   sudo apt-get update
   sudo apt-get install -y nodejs npm
   node --version
   npm --version
   ```

3. **Create Backend Application**:
   ```bash
   mkdir -p ~/todo-backend
   cd ~/todo-backend
   npm init -y
   npm install express cors
   ```

4. **Create `server.js`**:
   ```bash
   cat > server.js << 'EOF'
   const express = require('express');
   const cors = require('cors');
   
   const app = express();
   app.use(cors());
   app.use(express.json());
   
   // In-memory task storage (replace with database in production)
   let tasks = [
     { id: 1, task: 'Welcome to AWS Workshop', done: false }
   ];
   let nextId = 2;
   
   // GET all tasks
   app.get('/tasks', (req, res) => {
     res.json(tasks);
   });
   
   // POST new task
   app.post('/tasks', (req, res) => {
     const { task } = req.body;
     if (!task || !task.trim()) {
       return res.status(400).json({ error: 'Task is required' });
     }
     const newTask = { id: nextId++, task: task.trim(), done: false };
     tasks.push(newTask);
     res.status(201).json(newTask);
   });
   
   // PUT update task (toggle done status)
   app.put('/tasks/:id', (req, res) => {
     const id = parseInt(req.params.id);
     const task = tasks.find(t => t.id === id);
     if (!task) {
       return res.status(404).json({ error: 'Task not found' });
     }
     task.done = !task.done;
     res.json(task);
   });
   
   // DELETE task
   app.delete('/tasks/:id', (req, res) => {
     const id = parseInt(req.params.id);
     const index = tasks.findIndex(t => t.id === id);
     if (index === -1) {
       return res.status(404).json({ error: 'Task not found' });
     }
     const deletedTask = tasks.splice(index, 1);
     res.json(deletedTask[0]);
   });
   
   // Health check
   app.get('/health', (req, res) => {
     res.json({ status: 'Backend is running!' });
   });
   
   const PORT = 3000;
   app.listen(PORT, () => {
     console.log(`🚀 Server running on http://localhost:${PORT}`);
   });
   EOF
   ```

5. **Start the Backend Server**:
   ```bash
   # Run directly (for testing)
   node server.js
   
   # Or use PM2 for production (install first)
   sudo npm install -g pm2
   pm2 start server.js --name "todo-api"
   pm2 startup
   pm2 save
   ```

6. **Test Backend** (in another terminal):
   ```bash
   curl http://localhost:3000/tasks
   curl http://<your-public-ip>:3000/health
   ```

### Step 3: Deploy Frontend

#### Option A: Using S3 + CloudFront (Recommended for Production)

1. **Create S3 Bucket**:
   ```bash
   aws s3 mb s3://rijja-masood-todo-app-$(date +%s) --region us-east-1
   ```

2. **Enable Static Website Hosting**:
   - AWS Console → S3 → Your Bucket → Properties
   - Enable "Static website hosting"
   - Index document: `index.html`

3. **Update Frontend API URL** in `index.html`:
   - Change `const API_URL = "http://3.26.101.158:3000";` to your EC2 public IP
   - Save the file

4. **Upload `index.html` to S3**:
   ```bash
   aws s3 cp index.html s3://your-bucket-name/
   ```

5. **Make S3 Objects Public** (Bucket Policy):
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "PublicRead",
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::your-bucket-name/*"
       }
     ]
   }
   ```

6. **Access Frontend**:
   - S3 Static URL: `http://your-bucket-name.s3.amazonaws.com/index.html`
   - Or via CloudFront (create a distribution for CDN benefits)

#### Option B: Direct S3 URL
After uploading to S3, access via:
```
http://your-bucket-name.s3.us-east-1.amazonaws.com/index.html
```

### Step 4: Configure CORS on Backend

Ensure your backend allows requests from your frontend:

```javascript
// In server.js, update CORS middleware:
const corsOptions = {
  origin: [
    'http://localhost:3000',
    'http://your-bucket-name.s3.amazonaws.com',
    'https://your-cloudfront-url.cloudfront.net'
  ],
  credentials: true
};
app.use(cors(corsOptions));
```

### Step 5: Test the Full Application

1. **Open Frontend**: Navigate to S3 URL or CloudFront URL in browser
2. **Verify Status**: Should show "✅ Connected to backend"
3. **Add Task**: Type a task and click "Add"
4. **Test Features**: 
   - ✅ Check/uncheck tasks
   - ✅ Delete tasks
   - ✅ Refresh page (data persists)

## 🏃 Running the Application

### Local Development:

```bash
# Backend (Terminal 1)
cd backend
npm install
node server.js

# Frontend (Terminal 2)
# Open index.html in browser or use a simple HTTP server:
python3 -m http.server 8000
# Then visit http://localhost:8000
```

### Production on AWS:

1. **Backend**: Running on EC2 via PM2 (persistent)
2. **Frontend**: Served from S3 + CloudFront
3. **Monitoring**: Use CloudWatch for logs and metrics

## 📁 Project Structure

```
Rijja-Masood-AWS-Workshop/
├── index.html                    # Frontend (HTML/CSS/JavaScript)
├── README.md                     # This file
├── LICENSE                       # License information
├── Zee.pem                       # EC2 SSH key pair
├── backend script.docx           # Backend setup documentation
├── S3 Permissions.docx           # S3 configuration guide
└── .git/                         # Git version control
```

## 🐛 Troubleshooting

### Backend Connection Issues

**Problem**: "❌ Cannot reach backend" message

**Solutions**:
1. **Verify EC2 Instance is Running**:
   ```bash
   aws ec2 describe-instances --query 'Reservations[0].Instances[0].State.Name'
   ```

2. **Check Security Group**:
   - Ensure port 3000 inbound rule is open
   - Verify CIDR block includes frontend origin

3. **Test Backend Directly**:
   ```bash
   curl http://<your-ip>:3000/health
   ```

4. **Check Server Logs** (on EC2):
   ```bash
   pm2 logs todo-api
   ```

### CORS Errors

**Problem**: Browser console shows CORS error

**Solution**: Update CORS origin in `server.js` to match your S3/CloudFront URL

### S3 Access Denied

**Problem**: Can't access S3 file

**Solutions**:
1. Verify bucket policy allows public read
2. Ensure file URL is correct
3. Check S3 block public access settings (unblock if needed)

### EC2 SSH Connection Issues

**Problem**: "Permission denied (publickey)"

**Solutions**:
1. Verify key pair file permissions: `chmod 400 Zee.pem`
2. Confirm you're using correct username (`ubuntu` for Ubuntu AMI)
3. Check security group allows SSH (port 22)

## 📚 AWS Services Used

| Service | Purpose | Free Tier? |
|---------|---------|-----------|
| EC2 | Backend hosting | ✅ t2.micro (750 hours/month) |
| S3 | Frontend hosting | ✅ 5 GB storage |
| CloudFront | CDN (optional) | ✅ 1 TB data transfer |
| CloudWatch | Monitoring | ✅ Basic metrics |

## 🔐 Security Best Practices

1. **Security Groups**: Restrict SSH to known IPs
2. **SSH Keys**: Keep `.pem` file secure, never commit to Git
3. **CORS**: Only allow origins you control
4. **Input Validation**: Validate all user inputs on backend
5. **Database**: Use managed databases (RDS) in production
6. **HTTPS**: Use CloudFront with SSL/TLS certificates
7. **IAM**: Create limited-permission users for deployments

## 📖 Resources

- [AWS EC2 Documentation](https://docs.aws.amazon.com/ec2/)
- [AWS S3 Documentation](https://docs.aws.amazon.com/s3/)
- [Node.js Express Guide](https://expressjs.com/)
- [AWS CLI Reference](https://docs.aws.amazon.com/cli/latest/userguide/)
- [AWS Free Tier](https://aws.amazon.com/free/)

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit changes: `git commit -m 'Add your feature'`
4. Push to branch: `git push origin feature/your-feature`
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 📞 Support

For issues or questions:
- Check the [Troubleshooting](#troubleshooting) section
- Review AWS documentation links in [Resources](#resources)

---

Deploy your first application on AWS with this workshop.

## Author ✍️

Click the box below to visit the author's GitHub profile and explore more projects, open-source work, and contributions.

<table>
  <tbody>
    <tr>
      <td align="center" valign="top" width="220px">
        <a href="https://github.com/zeeshan020dev">
          <img src="https://github.com/zeeshan020dev.png?size=100" width="100px;" alt="Muhammad Zeeshan Islam"/>
          <br />
          <sub><b>Muhammad&nbsp;Zeeshan&nbsp;Islam</b></sub>
        </a>
        <br />
        <a href="https://github.com/zeeshan020dev" title="GitHub Profile">💻</a>
        <a href="https://github.com/zeeshan020dev" title="Documentation">📖</a>
      </td>
    </tr>
  </tbody>
</table>
