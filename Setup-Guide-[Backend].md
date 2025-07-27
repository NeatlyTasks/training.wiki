This guide walks you through setting up the Neatly backend API service, which uses FastAPI, SQLAlchemy, PostgreSQL, and Pydantic. Follow these steps to clone the repository, set up the environment, and run the server or tests.

## Prerequisites

- **Python 3.10+**: Ensure Python is installed. Verify with:
  - Bash: `python3 --version`
  - Csh: `python3 --version`
  - Windows (PowerShell): `python --version`
- **Git**: Required for cloning the repository. Verify with:
  - Bash: `git --version`
  - Csh: `git --version`
  - Windows (PowerShell): `git --version`
- **Docker Desktop**: Needed for running PostgreSQL containers. Download and install from:
  - [Docker Desktop for Windows/Mac](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe?utm_source=docker&utm_medium=webreferral&utm_campaign=docs-driven-download-win-amd64&_gl=1*13eynyv*_ga*MTkyNzM2MjA3Ny4xNzUwMzgzNjQw*_ga_XJWPQMJYHQ*czE3NTAzODM2NDAkbzEkZzEkdDE3NTAzODM2NDMkajU3JGwwJGgw)
  - For Linux, follow [Docker's official installation guide](https://docs.docker.com/engine/install/).

## Setup Steps

### 1. Clone the Repository

Clone the Neatly backend repository from GitHub and navigate into the project directory.

- **Bash**:
  ```bash
  git clone --recurse-submodules <repository-url>
  cd backend/
  ```
- **Csh**:
  ```csh
  git clone --recurse-submodules <repository-url>
  cd backend/
  ```
- **Windows (PowerShell)**:
  ```powershell
  git clone --recurse-submodules <repository-url>
  cd backend/
  ```

Replace `<repository-url>` with the actual repository URL (e.g., `https://github.com/your-org/neatly.git`).

### 2. Set Up a Virtual Environment

Create and activate a Python virtual environment to isolate dependencies.

- **Bash**:
  ```bash
  python3 -m venv venv
  source venv/Scripts/activate
  ```
- **Csh**:
  ```csh
  python3 -m venv venv
  source venv/Scripts/activate.csh
  ```
- **Windows (PowerShell)**:
  ```powershell
  python -m venv venv
  .\venv\Scripts\Activate.ps1
  ```

Verify you're in the virtual environment by checking the prompt (e.g., `(venv)` in Bash) or running:
- **Bash/Csh**: `which python3` (should point to `venv/bin/python3`)
- **Windows (PowerShell)**: `Get-Command python` (should point to `venv\Scripts\python.exe`)

### 3. Install Dependencies

Install the required Python packages listed in `requirements.txt`.

- **Bash/Csh/Windows (PowerShell)**:
  ```bash
  pip install -r requirements.txt
  ```

Ensure `requirements.txt` is in the `backend/` directory. If issues arise, verify your virtual environment is active and `pip` points to the correct version (`pip --version`).

### 4. Configure Environment Variables

Set the required environment variables for the database connection and security. (WIP) Create a `.env` file in the `backend/src/utils/` directory or export them manually.

**Example `.env` file**:
```plaintext
DATABASE_URL=postgresql://devuser:devpass@localhost:5432/devdb
SECRET_KEY=your-secure-secret-key
```

To generate a secure `SECRET_KEY`, use:
- **Bash**:
  ```bash
  python -c "import secrets; print(secrets.token_hex(32))"
  ```
- **Csh**:
  ```csh
  python -c "import secrets; print(secrets.token_hex(32))"
  ```
- **Windows (PowerShell)**:
  ```powershell
  python -c "import secrets; print(secrets.token_hex(32))"
  ```

Alternatively, export variables manually:
- **Bash**:
  ```bash
  export DATABASE_URL="postgresql://devuser:devpass@localhost:5432/devdb"
  export SECRET_KEY="your-secure-secret-key"
  ```
- **Csh**:
  ```csh
  setenv DATABASE_URL "postgresql://devuser:devpass@localhost:5432/devdb"
  setenv SECRET_KEY "your-secure-secret-key"
  ```
- **Windows (PowerShell)**:
  ```powershell
  $env:DATABASE_URL = "postgresql://devuser:devpass@localhost:5432/devdb"
  $env:SECRET_KEY = "your-secure-secret-key"
  ```

### 5. Set Up PostgreSQL with Docker

The Neatly backend uses PostgreSQL. Run a PostgreSQL container for development or testing.

#### For Development
Create a Docker network and run a PostgreSQL container.

- **Bash/Csh/Windows (PowerShell)**:
  ```bash
  docker network create postgres_db
  docker run -d -p 5432:5432 --name devdb --network postgres_db -e POSTGRES_USER=devuser -e POSTGRES_PASSWORD=devpass -e POSTGRES_DB=devdb postgres:latest
  ```

Verify the container is running:
- **Bash/Csh/Windows (PowerShell)**:
  ```bash
  docker ps
  ```

#### For Testing
Run a separate PostgreSQL container for running tests.

- **Bash/Csh/Windows (PowerShell)**:
  ```bash
  docker run -d -p 5433:5432 --name testdb -e POSTGRES_USER=testuser -e POSTGRES_PASSWORD=testpass -e POSTGRES_DB=testdb postgres:latest
  ```

### 6. Run the Backend Server

Start the FastAPI server using Uvicorn.

- **Bash/Csh/Windows (PowerShell)**:
  ```bash
  uvicorn src.api.main:app --host 0.0.0.0 --port 80
  ```

Access the API at `http://localhost:80`. The interactive API docs are available at `http://localhost:80/docs`.

### 7. Run Tests

Run the test suite using pytest. Ensure the test database container is running (see step 5).

- **Bash/Csh/Windows (PowerShell)**:
  ```bash
  pytest -sv
  ```

The `-sv` flags enable verbose output and show print statements. Tests are located in the `backend/tests/` directory.

### 8. Troubleshooting

- **Docker Issues**: Ensure Docker Desktop is running. Restart it if containers fail to start (`docker ps` shows nothing).
- **Database Connection Errors**: Verify the `DATABASE_URL` matches the Docker container's credentials and port.
- **Dependency Issues**: If `pip install` fails, ensure the virtual environment is active and try `pip install --upgrade pip`.
- **Port Conflicts**: If port 80 or 5432/5433 is in use, stop conflicting services or change the port in the Docker/Uvicorn command.

### 9. Stopping the Containers

To stop and remove the Docker containers when done:

- **Bash/Csh/Windows (PowerShell)**:
  ```bash
  docker stop devdb testdb
  docker rm devdb testdb
  docker network rm postgres_db
  ```

## Next Steps

- WIP