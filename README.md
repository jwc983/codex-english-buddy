# Codex English Buddy

An English-language coach for non-native speakers who use Codex. It corrects learning-worthy mistakes without interrupting clean prompts, refines rough requests, translates into English when asked, and reviews longer writing while preserving the user's voice and technical terms.

## Install

```bash
codex plugin marketplace add https://github.com/jwc983/codex-english-buddy.git
codex plugin add codex-english-buddy@jwc983
```

Start a new Codex session after installation.

## Use

Correct English and continue with the task:

```text
$english-buddy Correct my English, then handle my request: help me understand why this function have too many responsibility
```

Refine and execute a rough request:

```text
$english-buddy :: make the login system safer
```

Request language work only:

```text
$english-buddy Correct my English only: I have went through the document yesterday.
```

The skill also supports translation into English, gentle or strict correction, and longer-form writing review.

## Attribution

This Codex-native adaptation is based on [xiaolai/claude-english-buddy-for-claude](https://github.com/xiaolai/claude-english-buddy-for-claude), originally created by Xiaolai Li and distributed under the ISC License. The Codex port replaces Claude-specific hooks and commands with a Codex skill and does not require Claude authentication or the Anthropic API.

## License

ISC. See [LICENSE](LICENSE).
