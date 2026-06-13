# Installation

## Standard

```bash
pip install CaptchaGenerator
```

## Audio Support

```bash
pip install "CaptchaGenerator[audio]"
```

`AudioCaptcha` uses gTTS and requires an internet connection.

## Development

```bash
git clone https://github.com/Sepehr0Day/CaptchaGenerator.git
cd CaptchaGenerator
pip install -e ".[dev,audio]"
python -m pytest -q
```
