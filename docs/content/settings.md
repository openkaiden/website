---
id: settings
title: Settings
sidebar_label: Settings
sidebar_position: 9
---

Settings is accessible from the gear icon at the bottom of the left navigation bar. It has four sections: **Resources**, **Proxy**, **CLI Tools**, and **Preferences**.

---

## Resources

The Resources page lists every AI provider extension that is installed. Each provider appears as a card. The right column of each card shows the named connections that have already been configured for that provider, or a **Create new ...** button to configure it for the first time.

Provider extensions available:

| Provider | What it connects to |
|---|---|
| **Vertex AI** | Google Cloud Vertex AI |
| **RamaLama** | Local RamaLama inference server |
| **Podman AI Lab** | Models served by Podman AI Lab on your machine |
| **OpenShift AI** | Red Hat OpenShift AI cluster |
| **OpenAI** | OpenAI API (or any OpenAI-compatible endpoint) |
| **Ollama** | Local Ollama inference server |
| **Mistral** | Mistral AI API |
| **Milvus** | Milvus / Zilliz vector database (used by Knowledges) |
| **Gemini** | Google Gemini API |
| **Docling** | Docling document parser (used by Knowledges) |
| **Cursor** | Cursor API |
| **Container** | Container registry for sandbox images |
| **Claude** | Anthropic Claude API |

Clicking **Create new ...** on a provider card asks for the following fields:

| Provider | Fields |
|---|---|
| **Vertex AI** | Google Cloud project ID where Anthropic models are enabled (not the ADC quota_project_id); Google Cloud region (e.g. us-east5, europe-west1); Path to gcloud credentials file (e.g. ~/.config/gcloud/application_default_credentials.json) |
| **OpenShift AI** | OpenShift AI cluster API endpoint URL; Enter your OpenShift AI token |
| **OpenAI** | baseURL (leave empty to use the OpenAI API); apiKey |
| **Mistral** | Enter your Mistral API key (MISTRAL_API_KEY) |
| **Milvus** | Name for the Milvus connection |
| **Gemini** | Enter your Gemini API key (GEMINI_API_KEY) |
| **Docling** | Name for the Docling chunk provider connection |
| **Cursor** | Enter your Cursor API key (CURSOR_API_KEY) |
| **Claude** | Custom base URL (leave empty for https://api.anthropic.com); Enter your Claude API key (ANTHROPIC_API_KEY) |

Configured connections appear alongside the provider card with a delete icon. To manage the full detail of an extension — including API keys, base URLs, and model selection — click through to **Extensions** in the main navigation.

---

## Proxy

Proxy settings apply to outbound traffic from Kaiden itself (not from sandboxes — sandbox network policy is set per project).

- **Proxy configuration** — shows the current proxy source. The default value is `System`, meaning Kaiden reads the OS proxy settings.
- **Web Proxy (HTTP)** — override the HTTP proxy URL (e.g. `http://myproxy.domain.com:8080`). Leave blank to use the system value.
- **Secure Web Proxy (HTTPS)** — override the HTTPS proxy URL. Leave blank to use the system value.
- **Bypass proxy settings for these hosts and domains** — comma-separated hostnames and CIDR ranges that skip the proxy (default: `local,169.254/16`).

Click **Update** to apply changes.

---

## CLI Tools

Shows the OpenShell binaries bundled with Kaiden and their versions.

| Binary | Description |
|---|---|
| **openshell** | OpenShell CLI for managing sandboxed workspaces |
| **openshell-image-builder** | CLI for building custom container images for OpenShell sandboxes |
| **openshell-gateway** | OpenShell Gateway server for managing sandbox connections |

Each entry shows the detected version and a delete icon. The bundled binaries are updated with Kaiden releases. To use a custom build, configure a custom path under **Preferences → Extension: OpenShell**.

---

## Preferences

Preferences has a search field and a set of sub-sections accessible from the left sub-navigation:

### ACP Sessions

Settings for ACP sessions.

### Agent Workspace

- **Runtime** — override the container runtime used when creating agent workspaces.
- **Default Base Image** — default sandbox image used when the agent does not request a specific one.

### Appearance

- **Appearance** — choose between light mode, dark mode, or system setting.
- **Zoom Level** — adjust UI zoom. Positive values zoom in (e.g. `1` = 20% larger), negative values zoom out. Accepts decimals for fine control.
- **Navigation Bar Layout** — show icon and label, or icon only, in the navigation bar.

### Chat

- **Show Chat Window** — show or hide the chat panel.
- **Max Attachment File Size** — maximum size in MB for file attachments in chat.

### Docker Compatibility

Docker compatibility settings.

### Editor

Settings for the built-in code editor.

### Exit On Close

Controls whether Kaiden quits or minimises when the window is closed.

### Extension: Addons catalog

- **URL** — URL of the addons catalog (Default is https://addons.openkaiden.ai/api/addons.json). Changes take effect after a restart.

### Extension: OpenShell

Custom binary paths for the OpenShell toolchain. Leave blank to use the bundled versions shown in CLI Tools.

- **Path** — custom path to OpenShell binary (Default is blank).
- **Path** — custom path to openshell-build-image binary (Default is blank).
- **Path** — custom path to openshell-gateway binary (Default is blank).
- **Path** — custom path to MXC wxc-exec binary (Default is blank). Only shown on Windows.
- **Resolution** — binary resolution priority order. Custom config path is always checked first regardless of this setting. The default order is `bundled,storage,system`; any ordering of `bundled`, `storage`, and `system` can be selected.
- **Poll Interval** — interval in seconds between OpenShell gateway state checks (default: `5`, range `1`–`3600`).

### Extensions

Settings that apply across all installed extensions.

### Feedback reminder

- **Dialog** — whether to show the feedback dialog when using experimental features.

### Kubernetes

Kubernetes cluster connection settings.

### Local API server

Settings for the local API server.

### MCP

Model Context Protocol (MCP) settings.

### Minimize on login / Start on login

Controls whether Kaiden launches at login and whether it starts minimised.

### Onboarding

Re-run or reset the onboarding flow.

### Open Dev Tools

Developer tools settings.

### Registries

Registry settings.

### Skills

Settings for skills.

### Tasks

Background task settings.

### Telemetry

Telemetry settings.

### Terminal

Settings for the built-in terminal.

### Tray Icon Color

Tray icon color settings.

### User Confirmation

User confirmation settings.

### Welcome

Settings for the welcome screen.

### Window

Window settings.
