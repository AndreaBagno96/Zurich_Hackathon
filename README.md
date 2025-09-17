# 🔍🤖 Zurich Hackathon

This is a template to help you start developing quickly for the swiss{ai} Hackathon in Zurich.

## 🚀 Quick Start

1. Clone the repository:
```bash
git clone https://github.com/AndreaBagno96/Zurich_Hackathon.git
cd repo_name
```

2. Install dependencies ([install uv first](https://docs.astral.sh/uv/getting-started/installation/)):
```bash
uv sync
```

3. Set up your environment variables (in the `local/.env` file)

Configure the agent through `local/.env` file:

```yaml
SWISS_AI_PLATFORM_API_KEY="your_swiss_ai_platform_api_key"

```

4. Run the application (via Make):
```bash
make app
```

## 🛠️ Technical Architecture

```
repo/
├── app.py              # Application entry src
├── notebooks/          # Notebooks folder to start experimenting
├── src/
│   ├── agent.py        # Main module with the agent
│   ├── utils/          # Main package with utils modules
├── Makefile            # Makefile for the project
├── pyproject.toml      # Project configuration
```