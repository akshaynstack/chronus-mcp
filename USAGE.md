# 📖 How to Use Chronus MCP

**Chronus MCP** is a comprehensive Model Context Protocol (MCP) server for web automation and reverse engineering. This guide provides detailed instructions on how to set up, configure, and use the tools provided by Chronus MCP.

---

## 🚀 Quick Start

### 1. Installation
First, ensure you have [Node.js 18+](https://nodejs.org/) installed.

```bash
# Clone the repository
git clone https://github.com/akshaynstack/chronus-mcp.git
cd chronus-mcp

# Install dependencies
npm install

# Install Playwright browsers (Required)
npx playwright install
```

### 2. Basic Configuration
To use this with an MCP client (like Claude Desktop or VS Code), add it to your configuration file:

**Stdio (Local) Config:**
```json
{
  "mcpServers": {
    "chronus-mcp": {
      "command": "node",
      "args": ["/path/to/chronus-mcp/src/index.js"]
    }
  }
}
```

---

## 🛠️ Tool Reference

Chronus MCP provides **14 specialized tools** divided into four main categories.

### 1. Automated Reverse Engineering
| Tool | Description | Key Parameters |
| :--- | :--- | :--- |
| `reverse_engineer_chat` | One-click analysis of a chat interface. It finds input boxes, sends a message, and captures the resulting API traffic. | `url`, `message`, `captureWindowMs` |

### 2. Interactive Browser Control
Use these for multi-step tasks like logging in or handling MFA.

| Tool | Description | Key Parameters |
| :--- | :--- | :--- |
| `initialize_session` | Starts a persistent browser instance. | `url`, `headless` |
| `close_session` | Ends the session and cleans up resources. | `sessionId` |
| `navigate_to_url` | Moves to a new page within the same session. | `sessionId`, `url` |
| `switch_tab` | Switches focus between open tabs. | `sessionId`, `tabIndex` |

### 3. User Interaction
| Tool | Description | Key Parameters |
| :--- | :--- | :--- |
| `click_element` | Click buttons or links by CSS selector or inner text. | `selector` or `text` |
| `fill_form` | Enter text into fields. Supports multiple fields at once. | `fields` (array of objects) |
| `wait_for_element`| Pause until a specific element appears (important for dynamic sites). | `selector`, `timeout` |

### 4. Advanced Network Capture
| Tool | Description |
| :--- | :--- |
| `start_network_capture`| Begins logging all HTTP/WebSocket traffic. |
| `stop_network_capture` | Ends logging and returns the structured data. |
| `get_network_capture_status`| Check if capture is active. |

---

## 💡 Example Scenarios

### Scenario A: Reverse Engineering a Streaming API
**Agent Prompt:** *"Use Chronus MCP to analyze https://chat-ai.example.com. Send 'Hello' and capture the network traffic for 10 seconds to find the streaming endpoint."*

1. AI calls `reverse_engineer_chat(url="...", message="Hello", captureWindowMs=10000)`.
2. Chronus launches a browser, finds the textarea, types "Hello", hits enter.
3. It monitors every request and response.
4. It returns a JSON list of endpoints, identifying which ones used **Server-Sent Events (SSE)** or **WebSockets**.

### Scenario B: Handle Login and Dashboard Capture
**Agent Prompt:** *"Login to https://app.example.com using my credentials, wait for the dashboard, and take a full-page screenshot."*

1. AI calls `initialize_session(url="...")`.
2. AI calls `fill_form` with email and password.
3. AI calls `click_element(text="Sign In")`.
4. AI calls `wait_for_element(selector=".dashboard-nav")`.
5. AI calls `take_screenshot(fullPage=true)`.

---

## 🐳 Docker & Online Usage

### Running with Docker
```bash
docker-compose up --build
```

### Server-Sent Events (SSE) Mode
When running online, use the `sse` transport:
```bash
# Environment Variables
TRANSPORT=sse
PORT=3000

# Start server
node src/index.js
```

**Client Config for Remote Server:**
```json
{
  "mcpServers": {
    "chronus-remote": {
      "url": "https://your-deployed-mcp.com/sse"
    }
  }
}
```

---

## 🐛 Troubleshooting

*   **Browser not found?** Run `npx playwright install`.
*   **Timeout during capture?** Increase the `captureWindowMs` parameter.
*   **Element not clickable?** Use `take_screenshot` to see if a pop-up or cookie banner is blocking the view.

---

**Developed by [akshaynstack](https://github.com/akshaynstack)**
