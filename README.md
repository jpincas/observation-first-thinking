# Observation Repository

A framework for tracking original thinking with AI as collaborator.

## What This Is

This is not a PKM system. It's a repository for **observations** - things you've noticed, questions you can't resolve, contradictions you've encountered, positions you hold.

The distinction matters: PKM systems tend toward hoarding information. This system tracks only what comes from your direct contact with reality.

## The Core Idea

You are the instrument. The AI is the library.

You bring observations from doing, building, experimenting, failing. The AI contextualises them against existing knowledge, generates hypotheses, identifies relevant frameworks, and helps develop the thinking.

This inverts the typical AI workflow. Instead of asking the AI to synthesise information for you, you bring raw observations and work together to develop them.

## How It Works

1. You notice something - friction, surprise, a contradiction between experience and expectation
2. You bring it to the AI as a conversation
3. Together you probe it, push on the edges, connect it to existing knowledge
4. Once developed, it gets captured in a structured file

The conversation comes first. The file is a record of developed thinking, not a place to dump half-formed notes.

## File Structure

Every observation follows this structure:

```markdown
# [Clear statement of the idea/observation/question]

## Abstract

[2-4 sentences capturing the core insight. Assertive, first person where appropriate.]

## Development

- [Bullet points developing the argument]
- [Track how thinking evolves over time]
- [Note contradictions and tensions]

## Resources

- [Frameworks, thinkers, research the AI connected to this observation]
- [Only what's genuinely useful for further exploration]
```

## What Belongs Here

- Contradictions between your experience and conventional wisdom
- Questions that persist after obvious research
- Friction points where reality resists expectations
- Explicit positions you hold and your reasoning
- Observations from doing, not just reading

## What Doesn't Belong

- Highlights or summaries of things you've read
- Ideas that are purely synthetic recombinations of others' work
- Anything better retrieved by just asking an AI

## Setup

1. Copy `CLAUDE.md` to your repository
2. Point Claude Code (or similar) at the directory
3. Start bringing observations

The `CLAUDE.md` file contains instructions that shape how the AI engages - probing observations, pushing back where useful, contextualising against existing knowledge, and maintaining the file structure.

## Adapting It

The framework assumes you're working with an AI that can read and write files in a local directory. Adjust the `CLAUDE.md` instructions to match your workflow and the specific AI tool you're using.

The file structure is a suggestion. What matters is the underlying principle: capture only original observations, develop them through conversation, maintain a record of how thinking evolves.

## License

MIT. Do what you want with it.
