Welcome to the setup guide for the Neatly frontend! This document will walk you through the steps to set up the development environment for the Neatly household management application. Follow these steps carefully to get up and running.

## Prerequisites

Before you begin, ensure you have the following installed:
- **Git**: For cloning the repository. Download from [git-scm.com](https://git-scm.com/downloads).
- A modern terminal (e.g., Bash for Linux/macOS, Csh for Unix-like systems, or Command Prompt/PowerShell for Windows).
- A code editor like [VS Code](https://code.visualstudio.com/) (recommended).

## Step-by-Step Setup

### 1. Install Node Version Manager (NVM)

Neatly requires Node.js version 23.10.0. We recommend using NVM to manage Node.js versions. Install NVM version 1.1.11 for Windows or the latest version for Linux/macOS.

#### For Windows
1. Download the NVM installer from [GitHub](https://github.com/coreybutler/nvm-windows/releases/tag/1.1.11).
2. Run `nvm-setup.exe` and follow the installation wizard. Accept the default installation paths unless you have specific requirements.
3. Verify the installation by opening a Command Prompt or PowerShell and running:
   ```cmd
   nvm --version
   ```
   You should see `1.1.11` or similar.

#### For Linux/macOS
1. Install NVM using the following command:
   **Bash**:
   ```bash
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
   ```
   **Csh**:
   ```csh
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | csh
   ```
2. Close and reopen your terminal, or source your shell configuration:
   **Bash**:
   ```bash
   source ~/.bashrc
   ```
   **Csh**:
   ```csh
   source ~/.cshrc
   ```
3. Verify the installation:
   **Bash/Csh**:
   ```bash
   nvm --version
   ```

**Note**: If you encounter issues on Windows, ensure no existing Node.js installations conflict with NVM. Uninstall Node.js and remove `C:\Program Files\nodejs` if it exists. Run `nvm debug` to troubleshoot.[](https://stackoverflow.com/questions/28313372/nvm-for-windows-not-working)

### 2. Install Node.js 23.10.0

Use NVM to install and use the required Node.js version.

**Bash**:
```bash
nvm install 23.10.0
nvm use 23.10.0
```

**Csh**:
```csh
nvm install 23.10.0
nvm use 23.10.0
```

**Windows (Command Prompt/PowerShell)**:
```cmd
nvm install 23.10.0
nvm use 23.10.0
```

Verify the Node.js version:
**Bash/Csh**:
```bash
node -v
```
**Windows**:
```cmd
node -v
```
You should see `v23.10.0`. Also, verify npm:
**Bash/Csh**:
```bash
npm -v
```
**Windows**:
```cmd
npm -v
```

### 3. Clone the Neatly Frontend Repository

Clone the Neatly frontend repository from GitHub.

**Bash**:
```bash
git clone https://github.com/neatly-app/neatly-frontend.git
cd neatly-frontend
```

**Csh**:
```csh
git clone https://github.com/neatly-app/neatly-frontend.git
cd neatly-frontend
```

**Windows**:
```cmd
git clone https://github.com/neatly-app/neatly-frontend.git
cd neatly-frontend
```

**Note**: Replace `https://github.com/neatly-app/neatly-frontend.git` with the actual repository URL if different. Ensure you have access to the repository.

### 4. Install Dependencies

Install the required npm packages.

**Bash**:
```bash
npm install
```

**Csh**:
```csh
npm install
```

**Windows**:
```cmd
npm install
```

**Troubleshooting**:
- If `npm install` fails, ensure you’re in the correct directory (`neatly-frontend`).
- Clear the npm cache if issues persist:
  **Bash/Csh**:
  ```bash
  npm cache clean --force
  ```
  **Windows**:
  ```cmd
  npm cache clean --force
  ```
- Delete `node_modules` and `package-lock.json`, then retry `npm install`.

### 5. Run the Development Server

Start the Neatly frontend development server.

**Bash**:
```bash
npm run dev
```

**Csh**:
```csh
npm run dev
```

**Windows**:
```cmd
npm run dev
```

This will start the development server, typically at `http://localhost:3000`. Open this URL in your browser to view the Neatly frontend.

**Note**: If the port is already in use, check for running processes:
**Bash/Csh**:
```bash
lsof -i :3000
kill -9 <PID>
```
**Windows**:
```cmd
netstat -a -n -o | find "3000"
taskkill /PID <PID> /F
```

## Additional Notes

- **Environment Variables**: If the Neatly frontend requires environment variables (e.g., API keys or backend URL), create a `.env` file in the `neatly-frontend` directory. Refer to the project’s documentation or `.env.example` for required variables.
- **Admin Privileges**: On Windows, some `nvm` commands may require an admin terminal. Right-click Command Prompt/PowerShell and select “Run as Administrator.”
- **Updates**: To update NVM, download the latest installer and run it, ensuring you use the same installation paths. For Node.js, use `nvm install <version>` to add new versions.
- **Common Issues**:
  - If `nvm use` doesn’t work, ensure `C:\Program Files\nodejs` is a symlink created by NVM, not a physical directory. Delete it if necessary.[](https://stackoverflow.com/questions/28313372/nvm-for-windows-not-working)
  - For npm issues, ensure the npm cache and global modules are compatible with Node.js 23.10.0.

## Getting Help

If you encounter issues, check the [Neatly GitHub Issues](https://github.com/neatly-app/neatly-frontend/issues) page or reach out to the development team. For NVM-specific problems, refer to the [NVM for Windows GitHub](https://github.com/coreybutler/nvm-windows).

Happy coding with Neatly!