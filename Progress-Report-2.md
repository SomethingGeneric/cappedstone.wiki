## Technical Tasks:
* Bootstrap a Python server using HTTP to talk to and from clients
  * Make at least a barebones database structure for storing endpoint & task info (**NOTE: ** DB schema (syntax) is on [[Draft Methodology]], will eventually become it's own page
* Bootstraped a Go client program to ping the server, and print task data

## API function documentation
<img width="1026" height="667" alt="image" src="https://github.com/user-attachments/assets/95ef6b31-d986-4f52-a5e4-b8b6ead4d28b" />

## API Communication Flow

| Step | Direction | Description | Purpose | Implementation Details |
|------|-----------|-------------|---------|------------------------|
| **1** | Backend Server → CapyDaemon | Backend server sends task action via API call | Initiate tasks on endpoint agent (e.g., run scripts, execute commands, collect data) | • **Authentication**: Mutual TLS (mTLS) for bidirectional certificate validation<br>• CapyDaemon receives task payload with action type and parameters<br>• Task types include: powershell/cmd/bash scripts or predefined tasks<br>• Built-in retry logic in management program for failed dispatch attempts to backend API |
| **2** | CapyDaemon → Backend Server | CapyDaemon updates results and status of command to backend server | Report task execution results and maintain agent heartbeat with backend | • CapyDaemon calls backend API with task completion status (success/failure)<br>• Includes output data, logs, or error messages<br>• **Periodic status updates**: CapyDaemon regularly reports general health and checks for new tasks (heartbeat mechanism)<br>• Built-in retry logic in CapyDaemon for failed API calls to backend<br>• mTLS authentication for secure communication |
| **3** | CapyDaemon → Backend Server | CapyDaemon pulls additional resources based on task requirements | Pull-on-demand model for configuration files needed by tasks or services | • **Pull-based model**: Task payload in Step 1 may include references to required files<br>• CapyDaemon initiates separate pull request(s) to backend API to retrieve needed resources<br>• Resources may include: service configs (HTTP server, etc.), scripts, data files<br>• **State safety**: Pull model prevents unknown/inconsistent states if CapyDaemon is offline<br>• Config files delivered to monitored host's filesystem<br>• No concern for missed updates—CapyDaemon only pulls what it needs when active |
| **Debug Function** | Local (Monitored Host) | Debug function within CapyDaemon for ad-hoc command execution | Development/troubleshooting capability to execute commands without full task workflow | • Debug function built into CapyDaemon<br>• Bypasses normal task workflow<br>• Direct powershell/cmd/bash command execution<br>• **Security**: Should be disabled/restricted in production environments |