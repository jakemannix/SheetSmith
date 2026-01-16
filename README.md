# SheetSmith

An LLM-powered assistant for automating Google Sheets formula updates across multiple sheets.

## Installation

```bash
git clone https://github.com/jakemannix/SheetSmith.git
cd SheetSmith
pip install -e .
```

## Setup

### 1. Google Sheets API Credentials

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project (or select existing)
3. Enable the **Google Sheets API**
4. Go to **Credentials** → **Create Credentials** → **OAuth client ID**
5. Choose **Desktop app**, download the JSON
6. Save as `credentials.json` in the project root

### 2. Anthropic API Key

Get your API key from [console.anthropic.com](https://console.anthropic.com/)

### 3. Environment Variables

```bash
cp .env.example .env
```

Edit `.env`:
```
ANTHROPIC_API_KEY=sk-ant-...
GOOGLE_CREDENTIALS_PATH=credentials.json
```

### 4. Authenticate with Google

```bash
sheetsmith auth
```

This opens a browser window to authorize access.

## Usage

### Web UI

```bash
sheetsmith serve
```

Open http://localhost:8000

### CLI Mode

```bash
sheetsmith interactive
```

## Example

```
You: Update the Corruption ratio from 28.6% to 30.0% everywhere

SheetSmith: I found 12 formulas containing "Corruption", 28.6%.
            Here's a diff of the proposed changes:

            --- Sheet1!D4
            +++ Sheet1!D4
            - SWITCH(TRIM(status), "Corruption", 28.6%, ...
            + SWITCH(TRIM(status), "Corruption", 30.0%, ...

            [11 more changes...]

            Reply 'approve' to apply these changes.

You: approve

SheetSmith: Applied 12 changes successfully.
```

## Features

- **Search formulas** across all sheets using regex patterns
- **Batch updates** with diff preview before applying
- **Audit logging** of all changes
- **Memory** for storing rules and known formula patterns

## Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `ANTHROPIC_API_KEY` | Claude API key | Required |
| `GOOGLE_CREDENTIALS_PATH` | OAuth credentials file | `credentials.json` |
| `MODEL_NAME` | Claude model | `claude-sonnet-4-20250514` |
| `PORT` | Server port | `8000` |

## Documentation

- [DESIGN.md](DESIGN.md) - Architecture and motivation
- [SETUP.md](SETUP.md) - Detailed setup instructions
- [sample_data/](sample_data/) - Example spreadsheets and patches

## License

MIT
