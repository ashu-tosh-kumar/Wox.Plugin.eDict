# Easy Dictionary

[![License: MIT](https://img.shields.io/github/license/ashu-tosh-kumar/Wox.Plugin.eDict?style=flat-square&color=blue)](LICENSE)
[![CI](https://img.shields.io/github/actions/workflow/status/ashu-tosh-kumar/Wox.Plugin.eDict/python-app.yml?style=flat-square&label=CI)](https://github.com/ashu-tosh-kumar/Wox.Plugin.eDict/actions/workflows/python-app.yml)
[![OpenSSF Scorecard](https://img.shields.io/ossf-scorecard/github.com/ashu-tosh-kumar/Wox.Plugin.eDict?style=flat-square&label=openssf%20scorecard)](https://scorecard.dev/viewer/?uri=github.com/ashu-tosh-kumar/Wox.Plugin.eDict)
<!-- OpenSSF Best Practices: register at https://www.bestpractices.dev/en/projects/new then add: [![OpenSSF Best Practices](https://www.bestpractices.dev/projects/PROJECT_ID/badge)](https://www.bestpractices.dev/projects/PROJECT_ID) -->

> **Archived project:** This repository is no longer maintained. It remains available
> for reference and as-is use, but issues and pull requests are not being accepted,
> and no further updates or security fixes are planned.

- [Easy Dictionary](#easy-dictionary)
  - [Contributions](#contributions)
  - [Installation Instructions](#installation-instructions)
    - [Method 1](#method-1)
    - [Method 2](#method-2)
  - [Usage](#usage)
  - [Changelog](#changelog)

This repository provides an offline English Dictionary plugin based on Webster's
Unabridged English Dictionary for [Wox](http://www.wox.one/).

Easy Dictionary Plugin is also available on [Wox's
website](http://www.wox.one/plugin/351).

[Medium](https://at-k.medium.com/how-to-develop-a-wox-plugin-using-python-8f2372281d7)
article detailing about how to develop a Wox plugin with an example of Easy Dictionary.
Read the article on
[Dev.to](https://dev.to/atkumar/how-to-develop-a-wox-plugin-using-python-1omc) if you
prefer that.

## Contributions

1. **Dictionary Data**:
The `dictionary_compact_with_words.json` file provides the dictionary content used by
the plugin. This `dictionary_compact_with_words.json` file is a modified form of
`dictionary_compact.json` file sourced from GitHub project
[*WebstersEnglishDictionary*](https://github.com/matthewreagan/WebstersEnglishDictionary)
that in turn sources the dictionary content from [*Project
Gutenberg's*](https://www.gutenberg.org/) [*Webster's Unabridged English
Dictionary*](https://www.gutenberg.org/ebooks/29765).

2. **Auto Correction**:
With v2.0.0 onwards Easy Dictionary will auto-correct mis-typed words. `Spell.py` is
used to find most the probable auto-corrected word. `Spell.py` is sourced from [Peter
Norvig's website Norvig.com](https://norvig.com/spell-correct.html). The file is
modified a bit for the current use case.

## Installation Instructions

Before installing this plugin, make sure that you have `Python3` installed and `Python
Directory` is set in `Wox Settings -> General -> Python Directory` to the installed
Python's path.

### Method 1

- Install using Wox: `wpm install Easy Dictionary`.
![Usage Screenshot1](.sample_images/ed-screenshot3.png)

### Method 2

- Drag and Drop the `Wox.Plugin.eDict.wox` onto the Wox Launcher.
- To rebuild the above file, run command `sh build.sh`.

## Usage

- Launch Wox, type `ed`, give space and start typing the word!
- `auto-corrected` shows that the query is auto-corrected.

![Usage Screenshot1](.sample_images/ed-screenshot1.png)

![Usage Screenshot2](.sample_images/ed-screenshot2.png)

- You can hit `Enter` on word meaning to copy it. The extension use
  [pyperclip](https://github.com/asweigart/pyperclip) to provide platform independent
  functionality to copy. So, if copy doesn't work, please checkout its documentation if
  you would need to install any tool on your system.

## Changelog

Unfortunately didn't maintain history before `v2.3.0`.

`2.3.0`

- Add support for copying the meaning on hitting Enter key. Note that we use
  [pyperclip](https://github.com/asweigart/pyperclip) to provide cross platform copy
  functionality. So, if copy doesn't work on your platform, have a look at `pyperclip`
  GitHub `README` to see if you would need to install any tool on your system.

`2.3.1`

- Package upgrades and synk, sonarqube fixes.
