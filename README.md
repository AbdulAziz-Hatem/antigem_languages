# AntiGem Languages

Translations of the [AntiGem](https://github.com/Santoshkurmi/antigem) Android app, made by the people who use it.

The app itself ships only English. Every other language lives here, so the app stays small, any language can be
added or fixed at any time without a new app release, and no language gets a special place.

## Use a language

In the app: **Settings → Language → Get more languages**. The list comes from this repository. Tap **Download**, then
tap the language to show the app in it.

- When a translation you downloaded gets better here, the app shows **Update** the next time you open the Language page.
- Downloaded languages can't be edited, so an update never overwrites your changes. To change one, tap **⋮ → Duplicate**
  and edit the copy. Your copy is yours: updates don't touch it.
- A language with some texts missing still works: English shows for those texts.
- An AI agent can do all of this too, through the app's Language MCP server (`language_catalog`, `language_download`).

## Languages

<!-- languages:start -->
| Language | | Translated | By | File |
|---|---|---|---|---|
| Arabic | العربية | 98% | [AbdulAziz-Hatem](https://github.com/AbdulAziz-Hatem) | [ar](languages/ar/ar.json) |
| Bengali | বাংলা | 100% | [MD Tamim Hasan Akando](https://github.com/mthtamim) | [bn](languages/bn/bn.json) |
| Chinese (Simplified) | 简体中文 | 99% | [Zmin](https://github.com/Zmin2003) | [zh-hans](languages/zh-Hans/zh-hans.json) |
| German | Deutsch | 100% | [Viktor Olenberg](https://github.com/Vitjao777), [GitHub Copilot](https://github.com/copilot) | [de](languages/de/de.json) |
| Hindi | हिन्दी | 81% | AntiGem AI | [hi](languages/hi/hi.json) |
| Indonesian | Bahasa Indonesia | 99% | [Neryou](https://github.com/Noirero) | [id](languages/id/id.json) |
| Nepali | नेपाली | 81% | AntiGem AI | [ne](languages/ne/ne.json) |
| Pirate English (TEST) · Test only, not for use | Pirate Speak | 42% | [AntiGem](https://github.com/Santoshkurmi) | [en-pirate-test](languages/en/en-pirate-test.json) |
| Polish | Polski | 97% | AntiGem AI, BM, [ShadowUSM](https://github.com/ShadowUSM) | [pl](languages/pl/pl.json) |
| Russian | Русский | 63% | [kuprizzz](https://github.com/Selyrith) | [ru](languages/ru/ru.json) |
| Spanish | Español | 99% | [Haggy Tlahuisca](https://github.com/HaggiTlahuisca) | [es](languages/es/es.json) |
| Turkish | Türkçe | 97% | [muazzezwq](https://github.com/muazzezwq) | [turkish](languages/tr/turkish.json) |
| Vietnamese | Tiếng Việt | 98% | AntiGem AI, [anhthao121](https://github.com/anhthao121), [huyzxr](https://github.com/huyzxr), [thtuan612](https://github.com/thtuan612) | [vi](languages/vi/vi.json) |
<!-- languages:end -->

The table and [`index.json`](index.json) are rebuilt automatically after every change.

> **Pirate English (TEST)** is a test pack, not a real translation. It's here to try downloading, updating and
> removing a language, and its texts are silly pirate speak made by swapping words. Please don't use it for real.

## Add a new language: step by step

The example adds **Chinese (Simplified)**. Replace the names and codes with your language's.

### 1. Pick the code and the file name

| | Example | Rule |
|---|---|---|
| Language code | `zh-Hans` | A [BCP 47](https://www.w3.org/International/articles/language-tags/) code: `ne`, `hi`, `pt-BR`, `zh-Hans`, `sr-Latn`. Add a region or script only when it matters. |
| Folder | `languages/zh-Hans/` | Exactly the language code, same upper and lower case. |
| File name (the pack's **id**) | `zh-hans.json` | Lowercase letters, digits and hyphens, unique in this repository. Use the code for the main pack. |
| Another pack of the same language | `zh-hans-formal.json` | The code plus a word, and set `"variant": "Formal"` inside. |

Check the [list above](#languages) first. If your language is there, improving that pack is usually better than
adding a second one (see [Update a language](#update-a-language-that-is-already-here)).

### 2. Translate

Choose one:

- **In the app (easiest).** Settings → Language → **New language**. Fill in the name in English (`Chinese (Simplified)`),
  the name in the language (`简体中文`), the code (`zh-Hans`) and the direction. Tap the language to show the app in
  it, then **⋮ → Edit texts**: the **To translate** filter shows what's left, and edits save as you type.
- **With an AI agent.** Turn on the **Language** MCP server for your agent (the agent's MCP settings → Language). In
  Settings → Language → **Translate with AI**, tap **Copy a prompt** and paste it into a chat. The agent saves its
  translations with `language_update`, and the app changes on screen while it works. Don't let the agent write the
  JSON file itself or bring it in with `language_import`: that skips `sources` (see below). A person who speaks the
  language must read the result.
- **By hand.** Copy [`en.json`](en.json) (or, in the app, English **⋮ → Save as a template**) and translate the texts
  in any editor. Delete the `notes` block. You can leave out keys you don't translate: English shows for them.
  When you're done, run `python3 tools/build_index.py --add-sources <your file>` (it needs
  [Python 3.8+](#check-a-file-yourself)): it writes the `sources` block for you and checks the file.

Keep every `{placeholder}` exactly as it is, and keep button labels short. All the rules are in
[CONTRIBUTING.md](CONTRIBUTING.md#rules-for-the-texts).

> **Every pack needs `sources`.** It records which English each text was translated from, so the app can show a
> text as *outdated* when its English changes. The app writes it when you translate in **Edit texts** or an agent
> uses `language_update`, and `--add-sources` writes it for a file made by hand. A file without it fails the check
> and the form refuses it. Details: [`sources`](#sources).

### 3. Add your name and details

In the app: **⋮ → Name & details**. Add a description, a variant if needed, and everyone who worked on it (name,
GitHub username, what they did). By hand, fill in the top of the file. Every field is explained in
[The file format](#the-file-format):

```json
{
  "format": "antigem-language",
  "format_version": 2,
  "code": "zh-Hans",
  "name": "Chinese (Simplified)",
  "native_name": "简体中文",
  "variant": "",
  "rtl": false,
  "description": "Everyday Simplified Chinese for the whole app.",
  "authors": [
    { "name": "Li Wei", "github": "liwei", "role": "Translation" }
  ],
  "based_on": "",
  "app_version": "2.0.6",
  "strings": { "common.cancel": "取消", "…": "…" },
  "sources": { "common.cancel": "77df1a9a", "…": "…" }
}
```

Chinese, Japanese and some other languages have only one plural form: a plural text is just
`{ "other": "{count} 个文件" }`. The app's editor shows the forms your language needs.

### 4. Send it

Choose one.

**A. With the form (no git needed).**

1. In the app: **⋮ → Send to the community → Save the file**.
2. Open **[Share a translation](../../issues/new?template=share-translation.yml)**. Fill it in, attach the file (zip it
   first if GitHub refuses a `.json` file), tick the license box and submit.
3. A maintainer adds it to the repository and credits everyone you listed.

**B. With a pull request, using git.**

1. On GitHub, **Fork** this repository.
2. Then:

   ```sh
   git clone https://github.com/YOUR-NAME/antigem_languages
   cd antigem_languages
   git checkout -b add-zh-hans
   mkdir -p languages/zh-Hans
   cp ~/Downloads/antigem-language-chinese-simplified.json languages/zh-Hans/zh-hans.json
   python3 tools/build_index.py --check languages/zh-Hans/zh-hans.json
   git add languages/zh-Hans/zh-hans.json
   git commit -m "Add Chinese (Simplified)"
   git push -u origin add-zh-hans
   ```

3. On GitHub, click **Compare & pull request**, tick the checklist (including the license) and create the pull request.

**C. With a pull request, in the browser.**

1. On GitHub, **Fork** this repository.
2. In your fork: **Add file → Create new file**. Type `languages/zh-Hans/zh-hans.json` as the name (the `/` makes the
   folders) and paste the whole file.
3. **Commit changes → Create a new branch → Propose changes**, then create the pull request.

You don't change `index.json` or the table in this README: they're rebuilt after the merge.

### 5. What happens next

1. The pull request runs the check. If something is wrong, GitHub marks the exact problems on your file
   (see [Fix check errors](#fix-check-errors)). Push a fix to the same branch and it runs again.
2. A maintainer reviews it, ideally with someone who reads the language, and merges it.
3. A workflow rebuilds `index.json`. Within a few minutes, every app lists the language under
   **Get more languages**, with your names on it.

## Update a language that is already here

1. **Get it into the app.** Download it (Get more languages → **Download**), then **⋮ → Duplicate**. Downloaded
   languages are read-only. The copy is yours to edit, and it remembers which pack it came from.
2. **Improve it.** **⋮ → Edit texts.** The **Outdated** filter shows texts whose English changed since they were
   translated, and **To translate** shows new ones.
3. **Add yourself.** **⋮ → Name & details.** Add yourself to the people and keep everyone already there.
4. **Send it.**
   - **With the form:** as in [step 4A](#4-send-it). Keep the language code and variant as they are: that's how
     your file finds the pack it updates.
   - **With a pull request:** replace the pack's existing file. Keep the same path and file name, because the app
     knows a downloaded language by its id. A new name would be a new language for everyone.

     ```sh
     git checkout -b update-zh-hans
     cp ~/Downloads/antigem-language-chinese-simplified-copy.json languages/zh-Hans/zh-hans.json
     python3 tools/build_index.py --check languages/zh-Hans/zh-hans.json
     git commit -am "Chinese (Simplified): translate the new texts"
     git push -u origin update-zh-hans
     ```

     In the file, set `"name"` back to the pack's name (a copy is named "… (copy)"). The `based_on` field can stay.

After the merge, everyone who downloaded the language sees **Update** the next time they open Settings → Language.

## The file format

A pack is one JSON file. The app writes it exactly like this when you save or send a language; by hand, follow these
rules. **Error** means the check refuses the pack; **warning** means it's only advice.

```json
{
  "format": "antigem-language",
  "format_version": 2,
  "id": "ne",
  "code": "ne",
  "name": "Nepali",
  "native_name": "नेपाली",
  "variant": "",
  "rtl": false,
  "description": "Everyday Nepali for the whole app, checked by native speakers.",
  "authors": [
    { "name": "Sita Sharma", "github": "sita-sharma", "role": "Translation" },
    { "name": "Ram Thapa", "github": "ramthapa", "role": "Review", "url": "https://ramthapa.example" }
  ],
  "based_on": "",
  "app_version": "2.0.6",
  "strings": {
    "common.cancel": "रद्द गर्नुहोस्",
    "agent.claudeChatBackend.countQueuedMessagesNotSent": { "one": "{count} लाइनमा रहेको सन्देश पठाइएन", "other": "{count} लाइनमा रहेका सन्देशहरू पठाइएनन्" }
  },
  "sources": {
    "common.cancel": "77df1a9a",
    "agent.claudeChatBackend.countQueuedMessagesNotSent": "58b4f297"
  }
}
```

### The file itself

| Rule | If not |
|---|---|
| Path `languages/<code>/<id>.json`: the folder is exactly the `code`, the file name is the pack's id | error |
| The id (file name): lowercase letters, digits and hyphens (`ne`, `pt-br`, `hi-latn`), unique in the repository | error |
| One pack per language and variant: a second pack of a language needs its own `variant` | error |
| UTF-8, **without** a byte order mark (BOM) | error |
| Valid JSON, one object | error |
| Line endings LF (git stores them so anyway) | warning |
| No fields other than the ones below | warning (ignored) |

### Fields

| Field | Required | Rules |
|---|---|---|
| `format` | yes | Always `"antigem-language"`. |
| `format_version` | yes | `2`. (`1` is the old format with `author` and `about`; it still loads, with a warning. A file without `format_version` is read as `1`.) |
| `id` | no | If it's there, exactly the file name. The app writes it for packs from this repository. |
| `code` | yes | A [BCP 47](https://www.w3.org/International/articles/language-tags/) language code: `ne`, `hi`, `pt-BR`, `zh-Hans`, `sr-Latn`. Same as the folder, same upper and lower case. The app picks the plural rules from it. |
| `name` | yes | The language's name in English: `Nepali`. Not empty. |
| `native_name` | no | Its name in the language itself: `नेपाली`. Empty gives a warning. |
| `variant` | no | Up to 40 characters: `Formal`, `Latin letters`, `Casual`. Only to tell packs of one language apart; `""` for the main pack. An English pack (`code` `en`) should have one. |
| `rtl` | no | `true` for languages written right to left (Arabic, Hebrew, Persian, Urdu…), else `false`. |
| `description` | no | One or two lines about the translation (style, how complete, how it was made, e.g. *"Translated with AI, reviewed by Sita"*). Up to 600 characters. Empty gives a warning. |
| `authors` | yes | A list of 1 to 50 people. Each is an object with `name` (required) and optionally `github` (just the username: `liwei`, no `@`, no link), `role` (short: `Translation`, `Review`, `AI`…) and `url` (must start with `https://`). |
| `based_on` | no | The id of the pack this one started from, or `""`. The app fills it in when you duplicate a downloaded language. |
| `app_version` | no | The app version the texts were translated for. The app fills it in. |
| `strings` | yes | `key → text`. At least one text. See [`strings`](#strings). |
| `sources` | yes | `key → hash`, one for every text in `strings`. See [`sources`](#sources). |

### `strings`

- **Keys** are the ones in [`en.json`](en.json). A key that isn't there (a text from another app version) is kept and
  ignored, with a warning. Keys you leave out show in English.
- **A plain text** where English has a plain text: `"common.cancel": "रद्द गर्नुहोस्"`. Not empty: to show English, leave
  the key out.
- **Plural forms** where English has them: an object with the forms your language uses, from `zero`, `one`, `two`,
  `few`, `many`, `other`. `other` is required. Chinese and Japanese use only `{ "other": "{count} 个文件" }`. The
  app's editor shows the forms your language needs ([CLDR plural rules](https://www.unicode.org/cldr/charts/latest/supplemental/language_plural_rules.html)).
- **Placeholders** like `{name}` or `{count}`: only ones the English text has (error otherwise), spelled exactly the
  same. You can move them anywhere in the sentence. Leaving one out is allowed but gives a warning (in plurals,
  `{count}` may be left out).
- No control characters (line breaks are fine: `\n`).

### `sources`

`sources` records, for each text in `strings`, **which English it was translated from**. When an English text
changes in a newer app version, its hash no longer matches, so the app's **Outdated** filter and the `outdated`
count in [`index.json`](index.json) show that text needs a look.

- **Required**, with a hash for **every** key in `strings`. A missing `sources`, an empty one, or a text without a
  hash fails the check, and the *Share a translation* form refuses the file.
- Each hash is 1 to 8 lowercase hex digits (`77df1a9a`): Java's `String.hashCode()` of the English text, written
  in hex. For plural texts it's the hash of the six forms `zero`, `one`, `two`, `few`, `many`, `other` of the
  English joined with the character `\u0000` (a missing form is empty).
- **Never type or change hashes yourself.** Let a tool write them:

| How the texts were made | Who writes `sources` |
|---|---|
| In the app: **⋮ → Edit texts** | The app, for each text you save. |
| An AI agent with the Language MCP server (`language_update`) | The app, the same way. |
| **⋮ → Duplicate** of a downloaded language | The copy keeps the pack's hashes; the texts you change get new ones. |
| By hand from `en.json` or **Save as a template** | Run `python3 tools/build_index.py --add-sources <file>`. |
| A file brought in with **Import** or `language_import` | Only the hashes the file already had. Missing ones: run `--add-sources`. |

`--add-sources` gives each text without a hash the hash of **today's** `en.json` in this repository, and never
changes hashes that are already there. Run it only for texts you translated from this `en.json`: on a text
translated from an older English it would hide that the text is outdated.

## Check a file yourself

You need Python 3.8 or newer, nothing else. On Windows, type `python` instead of `python3`.

```sh
python3 tools/build_index.py --check languages/zh-Hans/zh-hans.json         # one file
python3 tools/build_index.py --check                                        # every pack
python3 tools/build_index.py --add-sources languages/zh-Hans/zh-hans.json   # a file made by hand: add "sources", then check it
```

Each file gets a line like this:

```
languages/zh-Hans/zh-hans.json           ok  6950/7262 texts, 12 outdated, 2 warnings
```

**Errors** stop a pack from being published and fail the pull request. **Warnings** are only advice.
Your editor can also check the file as you type: point it to
[`schema/antigem-language.schema.json`](schema/antigem-language.schema.json) (in VS Code, add
`"$schema": "../../schema/antigem-language.schema.json"` at the top of the file).

### Fix check errors

| The check says | Fix |
|---|---|
| `"code" is "zh" but the folder is languages/zh-Hans` | Make the folder and `"code"` the same, including upper and lower case. |
| `the file name "Zh_Hans" is the pack id: use lowercase letters, digits and hyphens` | Rename the file, e.g. `zh-hans.json`. |
| `the id "zh-hans" is taken by …` | Another pack has that file name. Pick another, e.g. `zh-hans-formal.json`. |
| `{nam} is not in the English text (English has {name})` | A placeholder was changed or translated. Copy it exactly from English. |
| `English has plural forms here, give {"one": …, "other": …}` | Write that text as an object of plural forms. `other` is always needed. |
| `English is a plain text here, not plural forms` | Write that text as a plain string. |
| `plural forms need "other"` | Add the `other` form. |
| `unknown plural form …` | Use only `zero`, `one`, `two`, `few`, `many`, `other`. |
| `"sources" … is required` | The file has no `sources`. Made by hand: run `--add-sources` on it. Made in the app: save it again from the app. |
| `… texts have no hash in "sources"` | Some texts have no hash (often an empty `"sources": {}`). Run `--add-sources` on the file. |
| `… "sources" hashes are not a hash the app writes` | A hash was typed or changed by hand. Delete those entries from `sources`, then run `--add-sources`. |
| `"authors" is required` / `authors[0] needs a "name"` | Add at least one person with a name. |
| `authors[0].github "…" is not a GitHub username` | Use just the username, like `liwei`, without `@` or a link. |
| `not valid JSON` | A comma or quote is missing near the line it names. A JSON validator or VS Code shows where. |
| `the file starts with a byte order mark (BOM)` | Save the file as "UTF-8", not "UTF-8 with BOM". |
| `the file is not UTF-8` | Save it as UTF-8. |
| `"variant" must be a short text` / `"description" must be a text of 600 characters at most` | Shorten it. |
| `unknown field "…"` (warning) | A field the format doesn't have, often the `notes` block copied from `en.json`. Delete it. |
| `keys are not in today's English` (warning) | Texts the current app no longer has, or texts from a newer app version. They're harmless and kept. |
| `leaves out {name}` (warning) | The translation drops a value the app fills in. Usually it's better to keep it. |

## Problems

- A wrong, odd or too long text? [Report it](../../issues/new?template=translation-problem.yml).
- The file format and every field: [The file format](#the-file-format).

## How it works

```
languages/<code>/<id>.json     one translation ("pack"): ne/ne.json, pt-BR/pt-br.json, hi/hi-latn.json …
en.json                        the app's English texts: every key a translation can have (synced from the app every day)
index.json                     the list the app reads, rebuilt by a workflow: never edit it by hand
schema/                        JSON Schema of a pack (editors use it to check your file as you type)
tools/build_index.py           checks every pack and writes index.json and the table above
```

- **Who is who:** a pack's **id** is its file name and is unique in this repository. Several packs can exist for one
  language (`hi.json`, `hi-latn.json` for Hindi in Latin letters). The **variant** field tells them apart in the app.
- **Credits:** every pack lists its `authors` (name, GitHub username, role). The app shows them on the language's
  details, with links to their GitHub profiles.
- **Checks:** every pull request runs `tools/build_index.py --check`. A text with a `{placeholder}` that isn't in the
  English text, or plain text where English has plural forms, fails the check, so a broken pack never reaches the app.
- **Updates:** when a pack changes, its SHA-256 in `index.json` changes and the app offers the update. Each download
  is checked against that SHA-256 before it's saved.
- **Outdated texts:** a pack's `sources` map records which English each text was translated from. When the English
  text changes in a newer app version, the app and the index mark that text as outdated. It's required: a text
  without its hash in `sources` fails the check.

## For maintainers

```sh
python3 tools/build_index.py --check   # check every pack (what pull requests run)
python3 tools/build_index.py           # check, then write index.json and the table above
```

**Adding a translation sent with the form:** add the `create-pr` label to the issue. A workflow
(`.github/workflows/share-translation.yml`) downloads the attached file and works out from it where it goes: its
`code` is the folder, and the pack here with the same code and variant is updated (its texts replace the old ones,
every author stays); otherwise it's a new `languages/<code>/<id>.json`. It checks it, opens a pull request that closes the issue and
comments the link. If the file has problems, it explains them on the issue and removes the label: add it again once
the issue has a fixed file. On the pull request, click **Approve workflows to run** (GitHub holds the check on pull
requests opened by the bot), then review it, approve it and merge it.

**Owners update their own packs:** a pack's owners (in `.github/pack-owners.json`: its creators, recorded when it's
first published, plus anyone you add there) can publish updates to it without you, unless an update changes the
code, removes authors, or drops many texts. Others who help are credited in `authors` but reviewed by you. See
[CONTRIBUTING.md](CONTRIBUTING.md#updating-your-own-pack).

**Updates made on an old copy** can't undo newer texts: `tools/pack_history.py` finds, in the pack's history, the
version an update was made from and takes only the texts its sender changed since then. Texts changed both by the
sender and in the pack since then are listed for you; an owner's update with such texts, or a pull request that
brings back older texts, waits for your review instead of being published automatically.

- `.github/workflows/check.yml` checks every pull request with `main`'s own tools. Pull requests from anyone but
  the owner may only change `languages/`.
- `.github/workflows/publish.yml` runs on every push to `main`, every day and by hand. It fetches the app's
  current `en.json`, rebuilds `index.json` and this table, and commits them when they changed.

## License

The translations are © their authors (listed in each pack's `authors`) and are licensed under the
[GNU General Public License v3.0](LICENSE) or any later version, the same license as the AntiGem app.
They translate the app's own texts, so they share its license. By sending a translation (a pull request or the
"Share a translation" form), you agree to share it under this license.
