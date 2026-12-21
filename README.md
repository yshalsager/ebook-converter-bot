# E-Book Converter Bot

[![Telegram Badge](https://img.shields.io/badge/Telegram-Use%20Now!-2CA5E0?style=flat&labelColor=2CA5E0&logo=Telegram&logoColor=white&link=https://t.me/ebook_converter_bot)](https://t.me/ebook_converter_bot)

[![Open Source Love](https://badges.frapsoft.com/os/v1/open-source.png?v=103)](https://github.com/ellerbrock/open-source-badges/)
[![made-with-python](https://img.shields.io/badge/Made%20with-Python-1f425f.svg)](https://www.python.org/)
[![pre-commit.ci status](https://results.pre-commit.ci/badge/github/yshalsager/ebook-converter-bot/master.svg)](https://results.pre-commit.ci/latest/github/yshalsager/ebook-converter-bot/master)


[![PayPal](https://img.shields.io/badge/PayPal-Donate-00457C?style=flat&labelColor=00457C&logo=PayPal&logoColor=white&link=https://www.paypal.me/yshalsager)](https://www.paypal.me/yshalsager)
[![Patreon](https://img.shields.io/badge/Patreon-Support-F96854?style=flat&labelColor=F96854&logo=Patreon&logoColor=white&link=https://www.patreon.com/XiaomiFirmwareUpdater)](https://www.patreon.com/XiaomiFirmwareUpdater)
[![Liberapay](https://img.shields.io/badge/Liberapay-Support-F6C915?style=flat&labelColor=F6C915&logo=Liberapay&logoColor=white&link=https://liberapay.com/yshalsager)](https://liberapay.com/yshalsager)

A bot that converts e-books to various formats, powered by [calibre](https://calibre-ebook.com/), [Pandoc](https://pandoc.org/), [Anydoc](https://github.com/firecrawl/anydoc), [Boko](https://github.com/zacharydenton/boko), and [kfxgen](https://github.com/jloutsch/kfxgen)!
It currently supports 62 input formats and 31 output formats.

**Used by 49k+ people, with 627k+ successful conversions.**

You can start using it or adding it to your group [here on Telegram](https://t.me/ebook_converter_bot).

## About the code:

This project is a modular bot, made using Python 3 and the following:

- [Telethon Library](https://github.com/LonamiWebs/Telethon/)
- [Calibre](https://calibre-ebook.com/)
- [Pandoc](https://pandoc.org/)
- [Anydoc](https://github.com/firecrawl/anydoc)

## Bot features:

This bot aims to provide an easy way for telegram users to convert e-books from and to different formats.

It supports converting from the following formats:

```text
['azw', 'azw3', 'azw4', 'azw8', 'adoc', 'asciidoc', 'bok', 'cb7', 'cbc', 'cbr',
 'cbz', 'chm', 'csv', 'djv', 'djvu', 'doc', 'docm', 'docx', 'epub', 'fb2', 'fbz',
 'htm', 'html', 'htmlz', 'ipynb', 'kepub', 'kfx', 'kfx-zip', 'kpf', 'lit', 'lrf',
 'md', 'mediawiki', 'mobi', 'odp', 'ods', 'odt', 'opf', 'org', 'pdb', 'pdf',
 'pml', 'ppt', 'pptx',
 'prc', 'rb', 'rst', 'rtf', 'snb', 't2t', 'tcr', 'tex', 'textile', 'tsv', 'txt',
 'txtz', 'typ', 'typst', 'xhtml', 'xls', 'xlsm', 'xlsx']
```

To the following formats:

```text
['azw3', 'adoc', 'docx', 'epub', 'fb2', 'html', 'htmlz', 'kepub', 'kfx', 'lit',
 'lrf', 'md', 'mobi', 'odt', 'oeb', 'org', 'pdb', 'pdf', 'pmlz', 'pptx', 'rb',
 'rst', 'rtf', 'snb', 'tcr', 'tex', 'txt', 'txtz', 'typ', 'typst', 'zip']
```

Some more features of the bot:

- Force book direction to be RTL
- Multilingual support, you can contribute and add your own languages if you want :).
- Flatten book's table of contents.
- Convert Shamela old `.bok` files by first generating an EPUB in Python then using the existing calibre pipeline for other outputs.
- Convert `.doc`, `.docm`, `.odp`, `.ods`, `.ppt`, `.xls`, and `.xlsm` files to Markdown with Anydoc, then use the existing Calibre or Pandoc pipeline.
- Interactive conversion options after selecting the output format.
- Per-user conversion option defaults are remembered automatically.
- Optional [Pandoc](https://pandoc.org/), [Boko](https://github.com/zacharydenton/boko), [kfxgen](https://github.com/jloutsch/kfxgen), and [ebook-rs](https://github.com/SV-stark/ebook-rs) backends, preserving existing defaults. ebook-rs supports EPUB → KFX and standalone KFX → EPUB.
- Markdown-family, HTML, reStructuredText, AsciiDoc, Org, LaTeX, Typst, and plain-text document routes through Pandoc.
- Global output options: image compression, smart punctuation, text justification, line height, and paragraph spacing cleanup.
- DOCX options: page size and generated TOC toggle for Calibre; RTL output, H1/H2 heading page breaks, heading level shifts, and Arabic reference styling for Pandoc.
- EPUB output options: version selection, inline TOC, and background removal.
- PDF options: paper size, page numbers, cover-page generation, chapter page breaks, and Arabic font selection.
- Extra PDF fonts can be mounted locally without committing privately licensed font files.
- KFX options: PDOC/EBOK and pages mode. Boko uses fixed EBOK/automatic pages; kfxgen uses fixed PDOC with optional automatic pages; ebook-rs uses fixed PDOC without page settings.
- Footnote options: standardize EPUB notes, keep only their markers, or remove notes and markers from EPUB and Pandoc routes.
- EPUB-to-EPUB volume splitting with per-volume output processing (up to 35 split files).
- Admin stats track users, recent attempts, success/failure rates, active users, and top conversion pairs.
- Admin broadcasts retry flood waits per recipient, remove permanently unreachable chats, and support `active_within` and
  `username_only` filters.

## Usage

- Forward any supported file to the bot and choose the required format to convert to, and in few seconds the bot will
  reply you with the converted file.
- The bot works in groups too. Reply with `/convert` to any file then do the same steps as in private.
- You can change the preferences of the bot such as language using `/settings` or `/preferences` commands.

Admin-only commands:

- `/stats` shows user and conversion activity statistics.
- `/broadcast` sends the replied message to all stored chats. You can add optional filters under the command:
  ```text
  /broadcast
  active_within 30
  username_only yes
  ```
- `/update` updates the bot from a GitHub source archive without requiring git in the runtime container.
- `/restart` restarts the bot.

## Telegram Stars

`PAYMENTS_ENABLED` defaults to `false` (unlimited free conversions). Set it to `true` for 30 successful
conversions per chat per rolling 30 days, then subscription allowance or non-expiring pack credits from `/buy`.
Packs: 50/100 ⭐ or 300/450 ⭐; Plus: 300/250 ⭐ per 30 days; Pro: 1500/750 ⭐ per 30 days.
`/donate` works even when plans are disabled. `/terms`, `/support` and `/paysupport` explain purchases and refunds;
admins can use `/refund <provider_charge_id>`. Failed conversions never count; admins are always free.
`FREE_USERS` lists user ids with no monthly limit. `/grant <user_id> <conversions>` gives free pack credits;
revoke them with `/refund <gift id>`.

## Before setting up the bot

- Copy `mise.local.toml.example` to `mise.local.toml` and fill in the required values. The bot reads its config from
  environment variables; [mise](https://mise.jdx.dev) loads them from this file (run `mise trust` once):
  ```toml
  [env]
  TG_BOT_TOKEN = "11111111:xxxxxxxxxxxxxxxxxx"
  API_KEY = "1121221"
  API_HASH = "xxxxxxxxxxxxxxxxxxxx"
  TG_BOT_ADMINS = "2222222"  # comma-separated user ids
  FREE_USERS = ""  # comma-separated user ids with no monthly limit
  PAYMENTS_ENABLED = "false"
  # TEST_DC = "true"  # use Telegram's test environment
  ```
- Compile the translation files using the following command:
  ```bash
  mise run i18n_compile
  ```

## Setting up the bot

Before all, clone this repository.

### Using Docker

- Simply, run the following command:

```bash
mise exec -- docker compose up --build -d
```

`mise exec` puts the values from `mise.local.toml` into the environment; the compose file passes them into the
container.

The Docker setup uses uv for Python dependencies, installs runtime dependencies into `/opt/venv`, and runs the bot from
the repository mounted at `/app`.

For KFX conversion on recent Docker versions, the compose file uses Docker's targeted seccomp workaround for Wine:

```yaml
security_opt:
  - seccomp=/etc/docker/seccomp-profile-v0.2.1.json
```

Download that profile on the host before starting the container, or remove this setting if you do not need KFX/Wine
conversion.

Extra PDF fonts can be added without modifying the image. Put each font in its own directory under `extra-pdf-fonts`
and restart the bot. Local runs read `./extra-pdf-fonts` by default:

```text
extra-pdf-fonts/
  my_font/
    regular.ttf
    bold.ttf
```

The directory name becomes the option value, the display label is inferred from it, and the internal font family is read
from `regular.ttf`. Add an optional `profile.json` only when you need overrides:

```json
{
  "label": "My Licensed Font",
  "regular": "MyFont-Regular.ttf",
  "bold": "MyFont-Bold.ttf",
  "fallback": "serif"
}
```

The compose file mounts this directory at `/data/pdf-fonts` and sets `PDF_EXTRA_FONTS_DIR=/data/pdf-fonts`. Set
`PDF_EXTRA_FONTS_DIR` yourself only when the fonts live somewhere else.

### Without Docker [NOT RECOMMENDED]

#### Python dependencies

It requires Python 3.15 and uv.

Clone the repository and run:

```bash
uv sync --frozen
```

#### Database

The bot uses SQLite through SQLAlchemy. Alembic runs database migrations automatically on startup.

#### Other requirements

You can go through the Dockerfile to see how the bot requirements are being installed.

- The conversion process is done by utilizing [Calibre](https://calibre-ebook.com/) and its ebook-convert, so make sure
  you have it installed.
- Pandoc is required for Pandoc-backed document routes such as Markdown, HTML, reStructuredText, AsciiDoc, Org, LaTeX,
  Typst, and some DOCX/EPUB/TXT conversions.
- Anydoc-backed Office inputs are converted locally to Markdown before using Calibre or Pandoc for the requested output.
- To convert from and to KFX, you need to install [KFX Input](https://www.mobileread.com/forums/showthread.php?t=291290)
  and [KFX Output](https://www.mobileread.com/forums/showthread.php?t=272407) plugins in calibre, this can be done from
  the command line by using the following commands:
  ```bash
  # KFX Input
  wget https://plugins.calibre-ebook.com/291290.zip 
  calibre-customize -a 291290.zip
  # KFX Output
  wget https://plugins.calibre-ebook.com/272407.zip
  calibre-customize -a 272407.zip
  ```
- Also, KFX Output plugin requires [Kindle Previewer 3](https://kdp.amazon.com/en_US/help/topic/G202131170), which can
  run on linux under [Wine](https://appdb.winehq.org/objectManager.php?sClass=application&iId=18012).
- Install [kfxgen with RTL fixes](https://github.com/jloutsch/kfxgen/blob/c50f414197a4a236ebe4a654a3b2b3b7067a25ee/INSTALLATION.md)
  in the same Calibre profile, then run `calibre-customize --disable-plugin "KFX Output"`.
  KFX Output 2.20.0+ remains available through its explicit CLI.
- Install the [Boko CLI](https://github.com/zacharydenton/boko) and ensure `boko` is on `PATH`.

#### Running the bot

If you finally managed to get all pieces in its place without using docker, run the bot using:

```bash
uv run -m ebook_converter_bot
```

### Internationalization (i18n)

The bot uses gettext for internationalization and mise tasks for running i18n commands easily.

- First, generate .pot template using `mise run i18n_generate_messages`.
- Update the current translation files using `mise run i18n_merge`, then edit the translation strings.
- Compile the translation files using `mise run i18n_compile`.

To add a new language to the bot, run the following command (change 'ar' to your language code) then edit the new
language file with translation and compile.

```bash
mise run i18n_init_lang -- ar
```

## `.bok` Notes

Shamela old `.bok` files are first converted to an intermediate EPUB in pure Python (using `access-parser`), then the selected backend converts that EPUB to the requested format when needed.

For local debugging, there's also a small CLI wrapper:

```bash
uv run scripts/bok_to_epub.py path/to/book.bok
```
