# Canvas MCP Server

An MCP (Model Context Protocol) server that provides Canvas LMS integration for Claude Desktop.

## Features

- Get your active Canvas courses
- Fetch upcoming assignments and deadlines
- View course-specific assignments
- Access your Canvas To-Do list
- Get detailed assignment information

## Setup

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Set up environment variables:**
   - Copy your Canvas API token to the `.env` file
   - The token is already configured for CMU Canvas

3. **Test the server:**
   ```bash
   python src/canvas_server.py
   ```

## Configuration for Claude Desktop

Add this to your Claude Desktop MCP settings:

```json
{
  "mcpServers": {
    "canvas": {
      "command": "python",
      "args": ["/path/to/your/canvas-mcp-server/src/canvas_server.py"],
      "env": {
        "CANVAS_API_TOKEN": "your-token-here"
      }
    }
  }
}
```

## Available Tools

- `get_courses` - Get all active Canvas courses
- `get_upcoming_assignments` - Get upcoming assignments and deadlines
- `get_course_assignments` - Get assignments for a specific course
- `get_todo_items` - Get Canvas To-Do list items
- `get_assignment_details` - Get detailed assignment information

## Usage with Claude

Once configured, you can ask Claude things like:
- "What assignments do I have due this week?"
- "Show me all my active courses"
- "What's on my Canvas To-Do list?"
- "Get details about assignment X in course Y"