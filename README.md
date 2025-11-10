# Mermaid Renderer Agent for Claude Code

A specialized Claude Code agent that takes Mermaid diagram code, cleans it up, and renders it as high-quality images (PNG and SVG).

## Features

- **Automatic Syntax Cleanup**: Fixes common Mermaid syntax issues
  - Converts `\n` newlines to `<br/>` HTML tags
  - Handles special characters (unicode bullets, etc.)
  - Properly quotes node labels with special characters
  - Validates bracket matching for different node types

- **Dependency Management**: Automatically checks for and installs Mermaid CLI if needed

- **High-Quality Output**:
  - PNG: 3000x2000px resolution for crisp text when zoomed
  - SVG: Vector format for infinite scalability
  - Transparent backgrounds by default

- **Smart Error Handling**: Parses rendering errors and suggests fixes

## Installation

### Prerequisites
- Claude Code CLI installed
- Node.js and npm (for Mermaid CLI installation)

### Install the Agent

1. Copy `mermaid-renderer.md` to your Claude Code agents directory:
```bash
cp mermaid-renderer.md ~/.claude/agents/
```

2. The agent will automatically handle installing the Mermaid CLI when first used

## Usage

### In Claude Code

Simply ask Claude to render your Mermaid diagram:

```
Can you render this Mermaid diagram as an image?

flowchart TD
    A[Start] --> B{Decision}
    B -->|Yes| C[Action 1]
    B -->|No| D[Action 2]
```

Claude will automatically invoke the mermaid-renderer agent, or you can explicitly request it:

```
Use the mermaid-renderer agent to render this diagram...
```

### Output

The agent will generate two files:
- `diagram-name.png` - High-resolution raster image (3000x2000px)
- `diagram-name.svg` - Scalable vector image

## How It Works

1. **Checks Prerequisites**: Verifies Mermaid CLI (`mmdc`) is installed
2. **Cleans Mermaid Code**: Fixes syntax issues and special characters
3. **Saves Cleaned Code**: Creates a `.mmd` file
4. **Renders Images**: Generates both PNG and SVG formats
5. **Reports Results**: Provides file paths and format recommendations

## Common Issues Fixed

The agent automatically handles:

### Special Characters
```mermaid
// Before (causes parse error)
A[• Item 1\n• Item 2]

// After (clean)
A["- Item 1<br/>- Item 2"]
```

### Multi-line Text
```mermaid
// Before
A[Line 1\nLine 2\nLine 3]

// After
A["Line 1<br/>Line 2<br/>Line 3"]
```

### Complex Labels
```mermaid
// Before
A -->|Label with spaces| B

// After
A -->|"Label with spaces"| B
```

## Supported Diagram Types

The agent works with all Mermaid diagram types:
- Flowcharts
- Sequence Diagrams
- Class Diagrams
- State Diagrams
- Entity Relationship Diagrams
- Gantt Charts
- Pie Charts
- Git Graphs
- And more...

## Configuration

The agent uses these default rendering settings:
- Width: 3000px (PNG)
- Height: 2000px (PNG)
- Background: Transparent
- Format: Both PNG and SVG

These can be customized by modifying the rendering commands in the agent file.

## Example Workflow

```bash
# User provides Mermaid code to Claude
flowchart TD
    Start[Initialize] --> Process[Process Data]
    Process --> Decision{Valid?}
    Decision -->|Yes| Success[Success]
    Decision -->|No| Error[Error]

# Agent automatically:
# 1. Checks for mmdc CLI (installs if needed)
# 2. Cleans the code
# 3. Renders to:
#    - workflow-diagram.png (3000x2000px)
#    - workflow-diagram.svg (scalable)
```

## When to Use PNG vs SVG

**PNG (Raster)**:
- Embedding in PowerPoint/Google Slides
- Word documents or PDFs
- Fixed-size displays
- When exact pixel control is needed

**SVG (Vector)**:
- Web pages and documentation sites
- When users need to zoom in/out
- Responsive designs
- When file size is a concern
- When crisp text at all sizes is critical

## Contributing

Issues and pull requests welcome! If you encounter Mermaid syntax that the agent doesn't handle well, please open an issue with an example.

## License

MIT License

## Credits

Built for Claude Code by learning from real-world Mermaid rendering challenges, including handling special characters, multi-line text, and high-resolution output requirements.
