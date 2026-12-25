# MCP Client and Server -- Learning Project

A hands-on project to understand the **Model Context Protocol (MCP)** by
building a Python MCP server, connecting an MCP client, testing the
server with MCP Inspector, and packaging the server with Docker.

## 1. What is MCP?

**Model Context Protocol (MCP)** is an open protocol that standardizes
how AI applications connect to external tools, data sources, and
services.

Before MCP, an application often needed custom integrations for every
external service. MCP provides a common interface so an MCP-compatible
host can discover and use capabilities exposed by different MCP servers.

Examples of what an MCP server can expose: - **Tools** -- actions the
model can request, such as fetching weather alerts or querying a
service. - **Resources** -- read-only context or data exposed to the
client, similar to GET-style endpoints. - **Prompts** -- reusable prompt
templates that help structure interactions with the model.

## 2. Core architecture

``` text
User
  |
  v
MCP Host (Claude Desktop, an IDE, or a custom application)
  |
  +-- MCP Client
         |
         | MCP protocol
         v
      MCP Server
         |
         +---- API / remote service
         |
         +---- Database / local files
```

-   **MCP Host:** The AI application that the user interacts with.
-   **MCP Client:** The component inside the host that manages the
    connection to an MCP server and exchanges MCP messages.
-   **MCP Server:** Exposes tools, resources, and prompts to the client.
    It can call APIs, databases, or local systems to fulfil requests.
-   **LLM:** The model interprets the user request and decides whether
    an available tool is useful. The host/client manages the protocol
    interaction; the server executes the requested capability.

A host can connect to multiple MCP servers, each exposing different
capabilities and data sources.

## 3. How a tool call works

1.  The MCP host connects to an MCP server through an MCP client.
2.  The client discovers the server's available tools, resources, and
    prompts.
3.  The host provides the relevant tool descriptions and user context to
    the LLM.
4.  The LLM decides whether a tool is needed and requests a tool call
    through the host.
5.  The MCP client sends the tool request to the MCP server.
6.  The server executes the operation, for example calling an external
    API or querying a database.
7.  The server returns the result to the client.
8.  The host provides the result to the LLM, which generates the
    response for the user.

The LLM does not directly connect to the database or API in this flow.
The MCP server performs the operation and returns the result.

## 4. Tools, resources, and prompts

  -----------------------------------------------------------------------
  Capability              Purpose                 Example
  ----------------------- ----------------------- -----------------------
  Tool                    Performs an action or   `get_alerts(state)`
                          computation; may have   
                          side effects            

  Resource                Exposes data or context `config://app` or an
                          for the client/model to echo resource
                          read                    

  Prompt                  Provides a reusable     A template for asking
                          prompt template         about weather in a
                                                  state
  -----------------------------------------------------------------------

For the weather example: - A `get_alerts` tool accepts a US state code
and fetches active weather alerts. - The tool calls the National Weather
Service API. - The server formats the response and returns it to the
client.

## 5. Transports

MCP uses a transport to carry messages between the client and server.

### STDIO

-   Communication happens through standard input and standard output.
-   Common when the host launches the MCP server as a local subprocess.
-   Useful for local tools and integrations.
-   Do not print ordinary debugging messages to standard output; use
    standard error for logs.

Example development command:

``` bash
uv run mcp dev server/weather.py
```

### SSE (Server-Sent Events)

-   Uses HTTP and an SSE stream for server-to-client events, with HTTP
    requests for client-to-server messages.
-   Useful when the client and server run as separate processes or need
    network communication.
-   In the legacy SSE setup used in this learning project, the server
    advertises a message endpoint such as `/messages/?session_id=...`.

The Docker demo starts an HTTP server on port `8000`. The SSE endpoint
used in the demo is:

``` text
http://localhost:8000/sse
```

The root URL (`http://localhost:8000/`) may return `404`. That is
expected if the application does not define a root route; it does not by
itself mean the MCP server is down.

> Note: This project uses the MCP Python SDK v1-style `FastMCP` API and
> legacy SSE transport examples. MCP SDK v2 changes APIs, and newer MCP
> transport guidance may differ. Keep the SDK version aligned with the
> code in this repository.

## 6. Project setup

### Prerequisites

-   Python 3.11 or a compatible version supported by the project
-   `uv`
-   Docker Desktop (for the container section)
-   Node.js / `npx` (for MCP Inspector)

### Install dependencies

The project uses `requirements.txt`. For the v1-style FastMCP code, pin
MCP below version 2:

``` text
httpx
mcp<2
```

Create and activate a virtual environment, then install dependencies:

``` bash
uv venv
source .venv/bin/activate
uv pip install -r requirements.txt
```

Check the installed MCP version:

``` bash
uv pip show mcp
```

The version should be `1.x`, not `2.x`, when using:

``` python
from mcp.server.fastmcp import FastMCP
```

## 7. Run and test the MCP server locally

For the weather server example:

``` bash
uv run mcp dev server/weather.py
```

This starts the development workflow and opens MCP Inspector. Use
Inspector to: 1. Connect to the server. 2. List available tools,
resources, and prompts. 3. Select a tool. 4. Provide its arguments and
run it. 5. Inspect the response.

If using the standalone Inspector:

``` bash
npx -y @modelcontextprotocol/inspector
```

The default Inspector UI is usually available at:

``` text
http://localhost:6274
```

If the default port is already occupied, choose free ports:

``` bash
CLIENT_PORT=6290 SERVER_PORT=6291 MCP_SANDBOX_PORT=6292 MCP_APP_ORIGIN_PORT=6293 npx -y @modelcontextprotocol/inspector
```

Then open `http://localhost:6290`.

For a remote/containerized SSE server, select **SSE** in Inspector and
connect to:

``` text
http://localhost:8000/sse
```

## 8. Run the server with Claude Desktop

Claude Desktop can launch a local MCP server using its MCP server
configuration. A typical macOS configuration entry for a project using
`uv` is:

``` json
{
  "mcpServers": {
    "weather": {
      "command": "/absolute/path/to/uv",
      "args": [
        "run",
        "--directory",
        "/absolute/path/to/project",
        "mcp",
        "run",
        "server/weather.py"
      ]
    }
  }
}
```

Use the actual absolute paths on your machine. Keep the project's
`mcp<2` dependency pin so Claude launches the compatible SDK from the
project environment. Restart Claude Desktop after changing its
configuration.

## 9. Docker

Docker packages the server and its Python dependencies so it can run in
an isolated container.

### Example Dockerfile

The Dockerfile must match the actual files and startup command in this
repository. For a project containing `server.py`, `client-sse.py`, and
`requirements.txt`, an example is:

``` dockerfile
FROM python:3.11-slim

WORKDIR /demo

COPY requirements.txt .

RUN pip install --no-cache-dir uv \
    && uv venv \
    && uv pip install -r requirements.txt

COPY server.py .
COPY client-sse.py .

EXPOSE 8000

CMD ["uv", "run", "server.py"]
```

Ensure `requirements.txt` includes all imports used by `server.py`,
including `httpx` and the compatible MCP SDK version. The Docker image
has its own Python environment; packages installed in your Mac's `.venv`
are not automatically available inside the container.

### Build the image

Run this from the directory containing the Dockerfile:

``` bash
docker build -t mcp-server .
```

### Run the container and publish its port

``` bash
docker run --rm -it --name mcp-container -p 8000:8000 mcp-server:latest
```

-   `-p 8000:8000` maps port `8000` on the Mac to port `8000` inside the
    container.
-   `--rm` removes the container automatically when it stops.
-   Keep the terminal open while the server is running.

### Verify

In another terminal:

``` bash
docker ps
docker logs mcp-container
docker port mcp-container
```

Expected port mapping:

``` text
8000/tcp -> 0.0.0.0:8000
```

If `docker ps` only shows `8000/tcp`, the port has not been published.
Recreate the container with `-p 8000:8000`.

## 10. Stop the services

Stop the Docker container with `Ctrl+C` in its running terminal. If it
was started in detached mode, use:

``` bash
docker stop mcp-container
```

Remove a stopped container if needed:

``` bash
docker rm mcp-container
```

Stop MCP Inspector with `Ctrl+C` in the terminal where it is running.

To check for remaining containers:

``` bash
docker ps
```

To check whether Inspector is still listening on its default port:

``` bash
lsof -nP -iTCP:6274 -sTCP:LISTEN
```

## 11. Git setup

Create a `.gitignore` file so local environments, caches, and secrets
are not committed:

``` gitignore
.venv/
__pycache__/
*.py[cod]
.env
.env.*
!.env.example
.DS_Store
.pytest_cache/
.mypy_cache/
.ruff_cache/
```

Review the files before committing:

``` bash
git status
```

Initialize Git and commit:

``` bash
git init
git add README.md Dockerfile requirements.txt server.py client-sse.py .gitignore
git status
git commit -m "Add MCP client and server learning project"
```

If your project has a different structure, adjust the `git add` paths.
Do not commit secrets, virtual environments, or local configuration
files.

Create an empty repository on GitHub (without adding a README there),
then connect and push:

``` bash
git branch -M main
git remote add origin https://github.com/<your-username>/<repository-name>.git
git push -u origin main
```

If Git is already initialized or a remote already exists, inspect it
first:

``` bash
git status
git remote -v
```

## 12. Key takeaways

-   MCP standardizes how AI hosts connect to external tools and data
    through MCP clients and servers.
-   The host contains the MCP client; the server exposes capabilities
    such as tools, resources, and prompts.
-   The LLM decides when a tool is useful; the MCP client handles
    protocol communication and the server executes the operation.
-   STDIO is commonly used for local subprocess integrations; SSE is an
    HTTP-based transport used in this project's legacy example.
-   MCP Inspector helps discover and test server capabilities.
-   Claude Desktop can launch a local MCP server through its
    configuration.
-   Docker isolates the server and its dependencies. Publish container
    ports with `-p host:container`.
-   Pin dependency versions when your code depends on a specific SDK
    API.

## Learning scope

This repository is a learning project covering: 1. MCP concepts and
architecture. 2. Building a Python MCP server. 3. Exposing and testing
tools, resources, and prompts. 4. Connecting an MCP server to an MCP
host/client. 5. Using STDIO and SSE transports. 6. Testing with MCP
Inspector and Claude Desktop. 7. Packaging and running the server with
Docker.
