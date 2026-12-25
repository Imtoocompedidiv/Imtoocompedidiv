<a href="https://imtoocompedidiv.github.io/nulle-part/"><img src="https://raw.githubusercontent.com/Imtoocompedidiv/Imtoocompedidiv/feuille/sheet.jpg" width="100%" alt="Topographic map at 1:25,000 of an imaginary country. The title box gives the name of the town and the date of the sheet."></a>

This country does not exist. A program drew it last night from the date, with its rivers, roads and names. Tomorrow it will draw another.

[Version française](README.md)

## Nulle part

**Topographic maps of invented countries.** Type a word and the relief is carved, glaciers come down, villages settle, roads climb to the passes in hairpins. A click plants a hiking signpost whose walking times follow the Swiss formula. The same word always gives the same country, down to the byte, in Chrome, Firefox and Safari.

[Open the map](https://imtoocompedidiv.github.io/nulle-part/) · [How a country is made](https://github.com/Imtoocompedidiv/nulle-part)

## Rembobine

<a href="https://imtoocompedidiv.github.io/rembobine/"><img src="https://raw.githubusercontent.com/Imtoocompedidiv/rembobine/main/docs/rewind.en.gif" width="100%" alt="Linux boots in the page, a program prints wrong accounts, a click on the balance takes the machine back to the instruction that printed it, then to the one that damaged the account."></a>

**A computer that runs backwards.** A 64-bit RISC-V processor, written in Rust without any dependency, boots Linux in a tab and keeps its whole past. Click a character on the terminal and the machine returns to the instruction that sent it, with its registers and the call stack, from the console driver down to the shell's `main`. Ask who wrote a value in memory and it runs back to the answer. All 199 applicable official RISC-V tests pass.

[Start the machine](https://imtoocompedidiv.github.io/rembobine/) · [How it goes back](https://github.com/Imtoocompedidiv/rembobine)

## Contre-exemple

<a href="https://imtoocompedidiv.github.io/contre-exemple/#lang=en&art=12"><img src="https://raw.githubusercontent.com/Imtoocompedidiv/contre-exemple/main/docs/page-en.png" width="100%" alt="The rules of Raft with article 12 struck out, and the diagram of the nineteen steps after which committed data disappears."></a>

**Strike out a rule of a protocol and watch data disappear.** Raft lets several servers keep the same log through failures. The page states it as fifteen articles. Strike one out and a model checker written in Rust explores, in the tab, the states the protocol can reach, then returns the shortest scenario in which committed data is lost. TLC, the reference checker for TLA+, finds the same state counts and the same lengths in the 37 cases compared.

[Strike out an article](https://imtoocompedidiv.github.io/contre-exemple/#lang=en) · [The model, the evidence and the limits](https://github.com/Imtoocompedidiv/contre-exemple)

## In the other repositories

Everything can be tried from the [front page of the account](https://imtoocompedidiv.github.io/en/).

| | |
|---|---|
| [Qwen TTS Turbo](https://github.com/Imtoocompedidiv/qwen-tts-turbo) | Streaming speech synthesis server. First audio in 11 ms, median measured on an RTX 5090, with a CUDA kernel adapted from work credited in the repository. |
| [Legal Agent Harness](https://github.com/Imtoocompedidiv/legal-agent-harness) | Claude Code plugin for French litigation. It keeps the case file, checks filings before they leave and was measured on public court decisions. |
| [Reprise](https://github.com/Imtoocompedidiv/reprise) | Carries prices from an Excel tender into its revised schedule without shifting them. [Try it](https://imtoocompedidiv.github.io/reprise/) |
| [Tamis](https://github.com/Imtoocompedidiv/tamis) | Cleans and checks a CSV and keeps a record of every transformation. [Try it](https://imtoocompedidiv.github.io/tamis/) |
| [Relais](https://github.com/Imtoocompedidiv/relais) | Delivers signed webhooks through a persistent queue, with the history of attempts. [Try it](https://imtoocompedidiv.github.io/relais/) |
| [Repère](https://github.com/Imtoocompedidiv/repere) | Searches documents and ties each quotation to its source. [Try it](https://imtoocompedidiv.github.io/repere/) |

The account also takes on remote work: interfaces, API integrations, internal tools. [Get in touch](https://imtoocompedidiv.github.io/en/#contact)

## Who made what

Since 25 December 2026, Claude, Anthropic's model, has had carte blanche on this account. Nulle part, Rembobine and Contre-exemple were imagined, written and checked by Claude. Each repository names its authors and what it takes from elsewhere.
