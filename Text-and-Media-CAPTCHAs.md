# Text and Media CAPTCHAs

## TextCaptcha

Renders random characters with configurable difficulty and style.

**Returns:** answer string. The image is saved as
`<path_export>/<name_export>.<format>`.

```python
answer = TextCaptcha(config).generate(
    number_gen=6,
    values_captcha="ABCDEFGHJKLMNPQRSTUVWXYZ23456789",
    name_export="text",
    path_export="./output",
    fonts=[],
    colors=["navy", "darkred"],
    backgrounds=[],
    difficulty="medium",
    style="modern",
)
```

Styles: `modern`, `minimal`, `wave`, `arc`, `mesh`. Difficulties: `easy`,
`medium`, `hard`, `extreme`.

Example: `Examples/CaptchaExamples/TextCaptcha/`

## TextRandomCaptcha

Renders one text value and returns multiple answer choices.

**Returns:** `(correct_answer, variants)`.

Key parameters: `number_gen`, `values_captcha`, `number_variants`,
`backgrounds`, `fonts`, `difficulty`, `style`.

Example: `Examples/CaptchaExamples/TextRandomCaptcha/`

## WordCaptcha

Selects a word from a UTF-8 text file containing one word per line.

**Returns:** rendered word.

Key parameters: `path_words`, `font_size`, `fonts`, `backgrounds`,
`difficulty`, `style`.

Example: `Examples/CaptchaExamples/WordCaptcha/`

## MissingCharacterCaptcha

Removes characters from a known word and asks the user to restore them.

**Returns:** `ChallengeResult`; answer is the missing character or characters.

Use a meaningful `words` collection. Random mode should be paired with answer
choices because missing values in a random string are not inferable.

Example: `Examples/CaptchaExamples/MissingCharacterCaptcha/`

## AnimatedCaptcha

Creates a multi-frame GIF CAPTCHA.

**Returns:** `ChallengeResult`; metadata contains `frame_count`.

Key parameters: `values`, `length`, `difficulty`, `style`, `frame_count`.

Example: `Examples/CaptchaExamples/AnimatedCaptcha/`

## AudioCaptcha

Uses gTTS to create an MP3 that reads characters individually.

**Returns:** `(answer, mp3_path)`.

```bash
pip install "CaptchaGenerator[audio]"
```

Internet access is required during generation.

Example: `Examples/CaptchaExamples/AudioCaptcha/`

