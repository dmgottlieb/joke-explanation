# Joke Explanation Skill for Claude

A comprehensive joke analysis skill that uncovers all layers of humor. This skill helps Claude explain jokes thoroughly and completely, avoiding the common pitfall of stopping at a partial or less-funny interpretation.

## What is this?

This is a Claude skill that enhances Claude's ability to explain jokes by providing a systematic framework for analyzing humor. It works with Claude on web, desktop, and mobile apps. It ensures complete explanations by checking if interpretations are funny enough and accounting for all elements including wordplay, dark humor, and multi-level meanings.

## Installation

To install this skill in Claude:

1. Clone this repository into your Claude skills directory:
   ```bash
   cd ~/.claude/skills  # or your custom skills directory
   git clone https://github.com/dmgottlieb/joke-explanation.git
   ```

2. The skill will be automatically available in Claude (web, desktop, and mobile) as `joke-explanation`

## Usage

Claude will automatically use this skill when appropriate based on the skill's description. The skill activates when you ask Claude to explain a joke or analyze humor.

### Example Queries
- "Can you explain this joke: [insert joke]"
- "I don't understand why this is funny: [insert joke]"
- "Analyze the humor in this meme"

## Key Features

- **The Funniness Test**: Ensures interpretations are actually funny enough to justify the joke's existence
- **Complete Element Analysis**: Every part of a joke is accounted for
- **Multi-Layer Detection**: Identifies jokes that work on multiple levels simultaneously
- **No Softening**: Preserves the intended impact of dark or edgy humor
- **Systematic Approach**: Five-step process from initial analysis to complete explanation

## How It Works

The skill guides Claude through a systematic approach:

1. **Initial Analysis**: Read the joke and identify setup, context, and punchline
2. **First Interpretation**: Formulate initial understanding
3. **Critical Evaluation**: Test if the interpretation is funny enough and complete
4. **Deeper Analysis**: Look for wordplay, alternative meanings, and darker interpretations
5. **Complete Explanation**: Provide the full explanation with all layers

## Contributing

Contributions are welcome! If you have suggestions for improving the joke explanation framework, please open an issue or submit a pull request.

## License

MIT License - see LICENSE file for details

## About Claude Skills

Skills are modular enhancements to Claude that provide specialized capabilities and domain knowledge. Learn more about creating skills in the [Claude documentation](https://support.anthropic.com/en/articles/9930480-what-are-skills-in-claude-ai).
