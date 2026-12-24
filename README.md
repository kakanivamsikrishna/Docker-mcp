# Docker MCP Server – AWS EC2 & Claude Desktop Integration

## 📌 Project Overview

This project demonstrates how to deploy a **Docker MCP (Model Context Protocol) Server** on an AWS EC2 instance and integrate it with Claude Desktop.

The Docker MCP Server allows Claude Desktop to interact with Docker containers running on a remote EC2 instance through SSH.

Using this integration, Claude can inspect and manage Docker resources based on the permissions configured in the MCP server.

### Architecture

```text
                 Claude Desktop
                       |
                       |
                  MCP Protocol
                       |
                       |
                 SSH Connection
                       |
                       |
              AWS EC2 Instance
                 (Amazon Linux)
                       |
                       |
                Docker MCP Server
                       |
                       |
                 Docker Engine
                       |
          +------------+------------+
          |            |            |
        DB         Auth Service  Book Service
          |            |            |
          +------------+------------+
                       |
                 Borrow Service
                       |
                   Frontend
                       |
                 Nginx Test
```

## 🛠️ Technologies Used

- AWS EC2
- Amazon Linux
- Docker
- Docker Networking
- Node.js
- Git & GitHub
- SSH
- MCP (Model Context Protocol)
- Claude Desktop
- PowerShell

---

# 🚀 Implementation Steps

## Step 1: Launch an AWS EC2 Instance

1. Log in to the AWS Management Console.
2. Navigate to EC2 and launch a new instance.
3. Select an Amazon Linux AMI.
4. Choose the `c7i` instance type.
5. Allocate a root EBS volume greater than 15 GB.
6. Create or select an existing key pair.
7. Configure the security group.

**Security group requirements:**

| Port | Protocol | Purpose |
|---|---|---|
| 22 | TCP | SSH access |
| 5000 | TCP | Application access |

Restrict SSH access to your IP address. Restrict port 5000 to your IP address when testing the application.

Once the instance is launched, copy its public IP address.

## Step 2: Install Git and Docker on EC2

Connect to your EC2 instance and execute:

```bash
sudo dnf update -y

sudo dnf install git docker -y

sudo systemctl start docker

sudo systemctl enable docker

docker --version

git --version
```

Verify that Docker is running:

```bash
sudo systemctl status docker
```

## Step 3: Configure SSH on Windows

Open Windows PowerShell on your local machine.

Create an SSH directory:

```powershell
mkdir $env:USERPROFILE\.ssh -Force
```

Copy your downloaded PEM key into the SSH directory:

```powershell
copy $env:USERPROFILE\Downloads\Vamsi-Key.pem $env:USERPROFILE\.ssh\
```

Configure the key permissions:

```powershell
icacls $env:USERPROFILE\.ssh\Vamsi-Key.pem /inheritance:r /grant:r "$($env:USERNAME):(R)"
```

Connect to your EC2 instance:

```powershell
ssh -i $env:USERPROFILE\.ssh\Vamsi-Key.pem ec2-user@<PUBLIC_IP>
```

Replace `<PUBLIC_IP>` with your EC2 public IP address.

## Step 4: Configure Docker Permissions

Once connected to EC2, provide Docker access to the `ec2-user`.

Execute:

```bash
sudo usermod -aG docker ec2-user
```

Exit the current SSH session:

```bash
exit
```

Reconnect to EC2 using the SSH command from Step 3.

Verify Docker access:

```bash
docker ps
```

If the command executes without requiring `sudo`, Docker permissions are configured successfully.

## Step 5: Clone the Application and Build Docker Images

Clone the Python application repository:

```bash
cd ~

git clone -b master https://github.com/kakanivamsikrishna/python-code-library-app.git

cd python-code-library-app
```

Build the Docker images for each application component:

**Database Image**

```bash
docker build -t dbimage database/
```

**Authentication Service Image**

```bash
docker build -t authimage auth/
```

**Book Service Image**

```bash
docker build -t bookimage book/
```

**Borrow Service Image**

```bash
docker build -t borrowimage borrow/
```

**Frontend Application Image**

```bash
docker build -t appimage .
```

Verify the generated Docker images:

```bash
docker images
```

You should see all five application images.

## Step 6: Create a Docker Network and Run Containers

Create a custom Docker network:

```bash
docker network create mynet
```

Run the database container:

```bash
docker run -d --name db --network mynet dbimage
```

Run the authentication service:

```bash
docker run -d --name auth_service --network mynet authimage
```

Run the book service:

```bash
docker run -d --name book_service --network mynet bookimage
```

Run the borrow service:

```bash
docker run -d --name borrow_service --network mynet borrowimage
```

Run the frontend application:

```bash
docker run -d --name frontend --network mynet -p 5000:5000 appimage
```

All application containers are now connected through the custom Docker network.

## Step 7: Run an Additional Nginx Test Container

Run an Nginx container to verify Docker container management:

```bash
docker run -d --name nginx-test nginx
```

Check all running containers:

```bash
docker ps --format "table {{.Names}}\t{{.Status}}"
```

**Expected Result:**

You should see six running containers:

1. db
2. auth_service
3. book_service
4. borrow_service
5. frontend
6. nginx-test

Verify that all containers show an `Up` status.

### Access the Application

Open your browser and navigate to:

```text
http://<PUBLIC_IP>:5000
```

Replace `<PUBLIC_IP>` with your EC2 public IP address.

**Note:** Allow approximately one minute for the database to initialize before testing the application.

---

# 🔌 Docker MCP Server Installation

## Step 8: Install Node.js on EC2

The Docker MCP Server requires Node.js 20 or later.

Install Node.js 22:

```bash
curl -fsSL https://rpm.nodesource.com/setup_22.x | sudo bash -

sudo dnf install -y nodejs
```

Verify the installation:

```bash
node -v

npm -v
```

## Step 9: Clone and Configure the Docker MCP Server

Navigate to the EC2 user's home directory:

```bash
cd /home/ec2-user
```

Clone the Docker MCP repository:

```bash
git clone https://github.com/kakanivamsikrishna/Docker-mcp.git
```

Navigate to the project directory:

```bash
cd Docker-mcp
```

Install the Node.js dependencies:

```bash
npm install
```

The Docker MCP Server is now installed on the EC2 instance.

## Step 10: Start the Docker MCP Server Through SSH

**Important:** Execute this command from your local Windows PowerShell, not from the EC2 terminal.

```powershell
ssh -i $env:USERPROFILE\.ssh\Vamsi-Key.pem ec2-user@<PUBLIC_IP> "cd /home/ec2-user/Docker-mcp && exec node script.js"
```

Replace `<PUBLIC_IP>` with your EC2 public IP address.

If the installation and configuration are successful, you should see a message similar to:

```json
{
  "level": "info",
  "message": "Production Docker MCP server started",
  "writeToolsEnabled": false
}
```

This indicates that the Docker MCP Server has started successfully with write operations disabled.

**Note:** This command runs the server in the foreground. Claude Desktop will establish and manage the SSH-based MCP connection in the next step.

---

# 🤖 Claude Desktop Integration

## Step 11: Configure Claude Desktop

Open Claude Desktop.

Navigate to:

```text
Settings → Developer → Edit Config
```

Open the `claude_desktop_config.json` file using a text editor.

**Important:** Create a backup of the existing configuration before making changes.

If the configuration file is empty or contains only `{}`, replace its contents with the following complete JSON configuration:

```json
{
  "mcpServers": {
    "docker-mcp": {
      "command": "ssh",
      "args": [
        "-T",
        "-o", "BatchMode=yes",
        "-o", "ConnectTimeout=15",
        "-o", "IdentitiesOnly=yes",
        "-o", "ServerAliveInterval=30",
        "-o", "ServerAliveCountMax=3",
        "-i", "C:\\Users\\<WINDOWS_USERNAME>\\.ssh\\Vamsi-Key.pem",
        "ec2-user@<PUBLIC_IP>",
        "cd /home/ec2-user/Docker-mcp && exec node script.js"
      ]
    }
  }
}
```

**Configuration details:**

- `command`: Uses SSH to establish a connection with the EC2 instance.
- `-T`: Disables pseudo-terminal allocation.
- `BatchMode=yes`: Prevents interactive authentication prompts.
- `ConnectTimeout=15`: Sets the connection timeout.
- `IdentitiesOnly=yes`: Uses the specified SSH identity.
- `ServerAliveInterval=30`: Sends periodic keepalive messages.
- `ServerAliveCountMax=3`: Defines the maximum number of missed keepalive responses.
- `-i`: Specifies the PEM key location.
- `ec2-user@<PUBLIC_IP>`: Connects to the EC2 instance.
- `exec node script.js`: Starts the Docker MCP Server.

Replace `<WINDOWS_USERNAME>` and `<PUBLIC_IP>` with your actual Windows username and EC2 public IP address.

**Important:** Ensure the SSH executable is available in your Windows PATH and that the SSH key is accessible.

## Step 12: Restart Claude Desktop

After saving the configuration:

1. Completely quit Claude Desktop.
2. Start Claude Desktop again.
3. Navigate to Settings → Developer.
4. Verify that `docker-mcp` is running.

Closing only the application window may not completely terminate Claude Desktop.

On Windows, right-click the Claude Desktop system tray icon and select **Quit**, then reopen the application.

On macOS, use `Command + Q`.

## Step 13: Test Docker MCP Integration

Once the Docker MCP Server is running, open a new conversation in Claude Desktop.

Claude Desktop should now be able to discover the Docker MCP tools.

Try asking Claude:

```text
List all the running Docker containers on my EC2 instance.
```

You can also try:

```text
Show me all the Docker images available on my EC2 instance.
```

```text
Show the Docker networks configured on my EC2 instance.
```

Claude Desktop will request permission before executing tools.

**Security Recommendation:**

- Review every tool permission request before approving it.
- Avoid selecting "Always Allow" for sensitive operations.
- Be particularly careful with container start, stop, restart, pause and unpause operations.
- Keep write and delete operations disabled unless they are genuinely required.

---

# 🔐 Optional: Enable Docker Write and Delete Permissions

By default, the Docker MCP Server starts with write operations disabled.

If you want Claude Desktop to perform write and delete operations, you can modify the MCP server configuration.

Navigate to the Docker MCP project directory on EC2:

```bash
cd /home/ec2-user/Docker-mcp
```

Locate the hidden `.env` file:

```bash
ls -la
```

Open the `.env` file:

```bash
nano .env
```

Find the following configuration:

```env
writeToolsEnabled=false
```

Change it to:

```env
writeToolsEnabled=true
```

Save the file and restart the MCP server connection by completely quitting and reopening Claude Desktop.

**Important Security Considerations:**

Enabling write operations allows Claude to perform additional Docker management operations, potentially including destructive actions.

- Only enable write permissions when required.
- Review every operation before granting permission.
- Do not expose Docker management access to untrusted users.
- Keep your EC2 SSH key and `.env` file private.
- Never commit `.env`, PEM keys, or other credentials to GitHub.

---

# 🧪 Verification and Testing

Use the following commands on your EC2 instance to verify the Docker environment.

| Verification | Command |
|---|---|
| Running containers | `docker ps` |
| All containers | `docker ps -a` |
| Docker images | `docker images` |
| Docker networks | `docker network ls` |
| Container logs | `docker logs <container_name>` |
| Docker version | `docker --version` |
| Node.js version | `node -v` |

### Expected Outcome

After completing all the steps:

- AWS EC2 instance is configured with Docker.
- Five application Docker images are built.
- Five application containers and one Nginx test container are running.
- All containers are connected through a custom Docker network.
- Node.js and Docker MCP Server are installed.
- Claude Desktop is connected to the remote Docker MCP Server through SSH.
- Claude can discover and interact with Docker management tools according to the configured permissions.

---

# 🏗️ Project Architecture Summary

This implementation demonstrates how to connect an AI assistant to a remote Docker environment using the Model Context Protocol.

The overall workflow is:

1. Provision an AWS EC2 instance.
2. Install and configure Docker.
3. Build and deploy a multi-container application.
4. Install the Docker MCP Server on EC2.
5. Establish SSH communication between Windows and EC2.
6. Configure Claude Desktop to use the remote MCP Server.
7. Interact with Docker resources through Claude Desktop.

## 👨‍💻 Author

**Vamsi Krishna**

GitHub: https://github.com/kakanivamsikrishna

---

⭐ If you find this project useful, feel free to explore the repository and try implementing the Docker MCP integration yourself!

