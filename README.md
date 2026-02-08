# TNG MCP Server

> **Model Context Protocol server for TNG - Bring AI-powered test generation and code auditing to any AI assistant**

This MCP server exposes [TNG](https://tng.sh)'s test generation and code auditing capabilities to AI assistants like Claude Desktop, Cursor, Antigravity, and any other MCP-compatible tool.

## What is MCP?

The [Model Context Protocol](https://modelcontextprotocol.io) allows AI assistants to interact with external tools and services. With this MCP server, you can ask your AI assistant questions like:

- *"Audit the `process_payment` method in `app/services/payment_processor.rb`"*
- *"Generate comprehensive tests for the UserController#create method"*
- *"What methods are defined in `app/models/user.rb`?"*

And the AI will use TNG automatically to provide detailed, actionable results.

## Features

-  **Method Auditing** - Deep analysis for bugs, security issues, and performance problems
-  **Test Generation** - Automatic test creation for Ruby, Python, and JavaScript
-  **Method Listing** - Quick overview of all methods in a file
-  **X-Ray Visualization** - Generate Mermaid flowcharts to visualize method logic
-  **Symbolic Trace** - Execution path analysis for debugging and understanding code flow
-  **Clone Detection** - Find duplicate code with token-based, structural, and fuzzy matching
-  **Dead Code Detection** - Identify unused imports, variables, functions, and unreachable code
-  **Multi-Language Support** - Works with Ruby, Python, JavaScript/TypeScript
-  **Universal Integration** - Works with any MCP-compatible AI assistant

## Prerequisites

**IMPORTANT:** The TNG MCP server works just like the VSCode extension - it assumes you already have TNG installed and configured in your project.

### Step 1: Install TNG in Your Project

Choose based on your project type:

#### For Ruby Projects
1. Add to your `Gemfile`:
   ```ruby
   gem 'tng'
   ```
2. Run: `bundle install`
3. Get API key from [tng.sh](https://tng.sh)
4. Configure: `rails generate tng:install` or set `TNG_API_KEY` environment variable

####For Python Projects
1. Install TNG:
   - **pip**: `pip install tng-python`
   - **uv**: `uv add tng-python`
   - **Poetry**: `poetry add tng-python`
2. Get API key from [tng.sh](https://tng.sh)
3. Configure: Run `tng init` or set `TNG_API_KEY` environment variable

#### For Node.js Projects
1. Install TNG: `npm install tng-js`
2. Get API key from [tng.sh](https://tng.sh)
3. Configure: Set `TNG_API_KEY` in your `.env` file

### Step 2: Install MCP Server

After TNG is working in your project:

### Option 1: Install from npm (when published)

```bash
npm install -g @tng-sh/mcp-server
```

### Option 2: Install from source (for development)

```bash
cd /path/to/tng-mcp
npm install
npm run build
npm link
```

## Configuration

### For Claude Desktop

Add to `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{
  "mcpServers": {
    "tng": {
      "command": "tng-mcp"
    }
  }
}
```

### For Cursor

Add to your project's `.cursor/mcp_config.json`:

```json
{
  "mcpServers": {
    "tng": {
      "command": "npx",
      "args": ["-y", "@tng-sh/mcp-server"]
    }
  }
}
```

### For Other MCP Clients

The server runs on stdio, so configure it as:

```
Command: tng-mcp
```

### Environment Configuration (Ruby/Python/JS + Version Managers)

If you use version managers like **mise**, **asdf**, **rbenv**, **pyenv**, or **uv**, the MCP server might not find the correct language environment by default. You can fix this by adding environment variables to your MCP config.

The most reliable setup is to specify the TNG command per language, so mixed Ruby + JS + Python repos work correctly:

```json
{
  "mcpServers": {
    "tng": {
      "command": "tng-mcp",
      "env": {
        "TNG_COMMAND_RUBY": "bundle",
        "TNG_COMMAND_RUBY_ARGS": "exec,tng",
        "TNG_COMMAND_PYTHON": "uv",
        "TNG_COMMAND_PYTHON_ARGS": "run,tng",
        "TNG_COMMAND_JS": "npx",
        "TNG_COMMAND_JS_ARGS": "-p,@tng-sh/js,tng",
        "PATH": "/Users/USERNAME/.local/share/mise/shims:/usr/local/bin:/usr/bin:/bin"
      }
    }
  }
}
```

If you only use a single language, you can also set a global command:

```json
{
  "mcpServers": {
    "tng": {
      "command": "tng-mcp",
      "env": {
        "TNG_COMMAND": "bundle",
        "TNG_COMMAND_ARGS": "exec,tng",
        "PATH": "/usr/local/bin:/usr/bin:/bin"
      }
    }
  }
}
```

If you do not set any `TNG_COMMAND*` variables, the server will auto-detect based on file extension.

```json
{
  "mcpServers": {
    "tng": {
      "command": "tng-mcp",
      "env": {
        "PATH": "/Users/USERNAME/.local/share/mise/shims:/usr/local/bin:/usr/bin:/bin",
        "GEM_HOME": "/Users/USERNAME/.local/share/mise/installs/ruby/3.4.1/lib/ruby/gems/3.4.0",
        "GEM_PATH": "/Users/USERNAME/.local/share/mise/installs/ruby/3.4.1/lib/ruby/gems/3.4.0",
        "PYTHONPATH": "/path/to/your/python/libs"
      }
    }
  }
}
```

This ensures that `bundle exec tng` or `uv run tng` use the correct version and find all installed gems/packages.

## Usage Examples

Once configured, interact naturally with your AI assistant:

### Audit a Method

```
You: Audit the process_payment method in app/services/payment_processor.rb

AI: I'll audit that method for you.
    [*calls audit_method tool*]

    # Audit Results for PaymentProcessor#process_payment

    ## Issues Found (3)

    ### 1. Security - Severity: High
    **Description:** Potential SQL injection vulnerability
    **Location:** Line 52
    **Suggested Fix:** Use parameterized queries instead of string interpolation
    ...
```

## One-Time Setup Helper

Generate a ready-to-paste MCP config by running:

```bash
npx @tng-sh/mcp-server init
```

This prints configuration blocks for Claude, Cursor, ChatGPT Desktop, Antigravity, and OpenCode. Copy the block for your client and paste it into your MCP config file.

### Generate Tests

```
You: Generate tests for the User model's validate_email method

AI: I'll generate comprehensive tests for that method.
    [*calls generate_test tool*]

    ✅ Test Generated Successfully

    **Test File:** test/models/user_test.rb
    **Command to Run:** bundle exec rails test

    ## Generated Test Code
    ...
```

### Visualize with X-Ray

```
You: Show me a flowchart of the authenticate_user method

AI: I'll generate an X-Ray visualization for that method.
    [*calls xray_method tool*]

    # X-Ray Visualization for UserController#authenticate_user

    ## Mermaid Flowchart
    ```mermaid
    graph TD
        A[Start] --> B{User exists?}
        B -->|Yes| C[Check password]
        B -->|No| D[Return error]
        C -->|Valid| E[Create session]
        C -->|Invalid| D
    ```
```

### Trace Execution

```
You: Trace the execution path of calculate_discount

AI: I'll generate a symbolic trace for that method.
    [*calls trace_method tool*]

    # Symbolic Trace for PricingService#calculate_discount

    ### Step 1
    **Action:** Initialize base_price from params
    **Location:** Line 12
    **State:** base_price = 100.0
    ...
```

### Detect Code Clones

```
You: Find duplicate code in app/services/report_generator.rb

AI: I'll check for code clones in that file.
    [*calls detect_clones tool*]

    # Clone Detection Results

    **Detection Level:** All Levels (Comprehensive detection)
    **Total Clone Groups Found:** 2

    ### Clone Group 1 (structural)
    **Similarity:** 95%
    **Instances (3):**
    1. **Location:** Lines 45-52
    2. **Location:** Lines 78-85
    3. **Location:** Lines 112-119
```

### Find Dead Code

```
You: Check for unused code in src/utils/helpers.js

AI: I'll analyze that file for dead code.
    [*calls detect_deadcode tool*]

    # Dead Code Analysis for src/utils/helpers.js

    ## Summary
    - **Total Issues:** 5
    - **Unused Imports:** 2
    - **Unused Functions:** 3

    ### Unused Imports (2)
    1. **lodash**
       - Location: Line 3
       - Suggestion: Remove unused import
```

## Available Tools

The MCP server exposes six tools:

### 1. `audit_method`

Audit a method for issues and behaviors.

**Parameters:**
- `file_path` (required) - Path to the source file
- `method_name` (required) - Name of the method to audit
- `test_type` (optional) - Component type for JS/Python (e.g., "react_component", "utility")

**Returns:**
- Detailed issues with severity levels
- Suggested fixes
- Behavioral analysis

### 2. `generate_test`

Generate comprehensive tests for a method.

**Parameters:**
- `file_path` (required) - Path to the source file
- `method_name` (required) - Name of the method
- `test_type` (optional) - Test framework or component type hint

**Returns:**
- Generated test code
- Test file path
- Command to run tests

### 3. `xray_method`

Generate X-Ray visualization (Mermaid flowchart) for a method.

**Parameters:**
- `file_path` (required) - Path to the source file
- `method_name` (required) - Name of the method to visualize

**Returns:**
- Mermaid flowchart diagram
- Visual representation of method logic flow

### 4. `trace_method`

Generate symbolic trace execution path for a method.

**Parameters:**
- `file_path` (required) - Path to the source file
- `method_name` (required) - Name of the method to trace

**Returns:**
- Step-by-step execution path
- Variable states at each step
- Control flow analysis

### 5. `detect_clones`

Detect code duplication within a file.

**Parameters:**
- `file_path` (required) - Path to the source file
- `level` (optional) - Detection level: "1" (token), "2" (structural), "3" (fuzzy), or "all" (default)

**Returns:**
- Clone groups with similarity scores
- Locations of duplicated code
- Refactoring recommendations

### 6. `detect_deadcode`

Detect dead code in a file.

**Parameters:**
- `file_path` (required) - Path to the source file

**Returns:**
- Unused imports, variables, and functions
- Unreachable code blocks
- Cleanup recommendations

## Development

### Building

```bash
npm install
npm run build
```

### Development Mode (with watch)

```bash
npm run dev
```

### Testing the Server

You can test the MCP server using the MCP Inspector:

```bash
npx @modelcontextprotocol/inspector tng-mcp
```

Or test individual tools manually using the `mcp` CLI.

## Troubleshooting

### "TNG CLI not found"

Make sure you have TNG installed:

```bash
# Check Ruby gem
gem list tng

# Check Python package
pip list | grep tng

# Check Node.js package
npm list -g | grep tng
```

### "Authentication failed"

Ensure you have run `tng init` (or the equivalent for your language) in your project to set up your API key. The MCP server uses your local TNG configuration.


## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

MIT License - see LICENSE file for details

## Support

- **Documentation:** [tng.sh/docs](https://tng.sh/docs)
- **Issues:** [GitHub Issues](https://github.com/tng-sh/mcp-server/issues)
- **Discord:** [TNG Community](https://discord.gg/B8brEmjn8q)
- **Email:** support@tng.sh

---

Made with ❤️ by [Binary Dreams LLC](https://tng.sh)
