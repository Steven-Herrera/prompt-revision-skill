# Chat History Retrieval Skill

A skill that helps users find and retrieve specific information from earlier parts of their conversation with Claude.

## Purpose

When users have long conversations, they may want to reference something discussed earlier. This skill makes it easy to:
- Find previous requests or questions
- Retrieve code snippets shared earlier
- Locate summaries or explanations
- Review related exchanges

## Trigger Phrases

The skill activates when users say things like:
- "Can you look back at the chat history to find...?"
- "Can you look back at the chat history and remind me...?"
- "What did I ask you about earlier regarding...?"

## Output

The skill produces a well-formatted markdown file containing:
- The original request or question
- The response provided
- Relevant context
- Proper formatting (code blocks, headers, etc.)

## Testing

The skill includes 4 evaluation cases:
1. **Finding a summarization request** - Tests basic retrieval
2. **Finding a code snippet** - Tests code formatting and preservation
3. **Handling missing information** - Tests graceful failure when info isn't found
4. **Multiple related exchanges** - Tests retrieval of multi-part conversations

## Usage Example

```
User: "Can you look back at the chat history and find where we discussed the Python API code?"

Claude: [Creates markdown file with the API discussion, including code snippets and explanations]
```

## Files

- `SKILL.md` - Main skill instructions
- `evals/evals.json` - Test cases with expectations
- `README.md` - This file

## Next Steps

To test and improve this skill:
1. Run the evaluation cases to see how well it performs
2. Review the outputs against expectations
3. Iterate on the skill instructions based on results
4. Add more evaluation cases as needed
