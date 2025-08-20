# MCP Client

This project is based on the Model Context Protocol (MCP) client tutorial from:
https://modelcontextprotocol.io/quickstart/client

## Fixes Applied

The original tutorial code had a critical bug in the conversation flow where the assistant message containing tool_use blocks was never added to the messages array. This caused the Anthropic API to reject requests with the error:

```
unexpected `tool_use_id` found in `tool_result` blocks: ... Each `tool_result` block must have a corresponding `tool_use` block in the previous message.
```

**Fix**: Added the missing assistant message to maintain proper conversation context:

```python
# Add assistant message to conversation
messages.append({
    "role": "assistant", 
    "content": assistant_message_content
})
```

## Usage

```bash
uv run client.py <path_to_mcp_server_script>
```

## Architecture

- `messages`: Conversation history sent to Claude's API
- `assistant_message_content`: Collects Claude's response parts for conversation context  
- `final_text`: Human-readable output displayed to user