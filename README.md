# canarygate

**A prompt or model change that fails a named canary cannot be tagged for release.**

A release tag is refused when the canary report is not green.

Python 3.11 or newer. The standard library is the whole dependency list. No API keys.

## Test

```bash
python test_canarygate.py
```

## API

`tag_release`

## License

MIT
