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

## Relais

<a href="https://imtoocompedidiv.github.io/relais/"><img src="https://raw.githubusercontent.com/Imtoocompedidiv/relais/main/docs/cut-en.png" width="100%" alt="The machine is unplugged and dark. Its memory and its cache are empty. On the disk an order is half written, and the visitor picks which sectors survived."></a>

**A program to unplug.** Relais delivers webhooks, and no longer forgets an event once it has given its receipt, even if somebody pulls the plug. In the page you cut the power at any moment, choose which sectors the disk had time to save, then follow the recovery. The engine, written in Rust without any dependency, has lived a hundred million simulated lives with 276 million power cuts and broken no promise. The real program was killed 20,000 times. When it is broken on purpose, in nineteen ways, the simulator notices every time.

[Unplug the machine](https://imtoocompedidiv.github.io/relais/) · [What it promises and how that is checked](https://github.com/Imtoocompedidiv/relais)

## Tamis

<a href="https://imtoocompedidiv.github.io/tamis/"><img src="https://raw.githubusercontent.com/Imtoocompedidiv/tamis/main/docs/table-en.png" width="100%" alt="A ledger of 8 million orders. Above each column, its values pile up as grains on the mesh of a sieve. A search keeps 303,514 rows, whose grains are in brass."></a>

**CSV files of several gigabytes in a tab.** The file is read on the spot by an engine written in Rust without any dependency, and each column shows what it holds. Search, sort, put dates and amounts straight, remove duplicates, then export with a journal of every cell that changed. On a GitHub machine, 10 GB and 81 million rows are read and described in 36 seconds, with 228 MB of memory. A second version of the engine, written in Python, has to give the same answers on 1,500 random files at every check.

[Open a file](https://imtoocompedidiv.github.io/tamis/) · [How it reads, and next to DuckDB](https://github.com/Imtoocompedidiv/tamis)

## Repère

<a href="https://imtoocompedidiv.github.io/repere/#q=autorit%C3%A9+parentale+s%C3%A9paration+des+parents"><img src="https://raw.githubusercontent.com/Imtoocompedidiv/repere/main/docs/search.en.png" width="100%" alt="The results of a question on parental authority. Under the field, a band stands for all the codes: in yellow the articles read to answer, in blue those ruled out unread."></a>

**All French legal codes in force, searched without a server.** The index of the 165,483 articles weighs 72 MB and stays on GitHub Pages as static files. An engine written in Rust works out, in the page, which bytes can still change the first ten results and asks for those only, 37 kB for a median search. A second program, which plainly reads everything, gives the same answers on 1,600 random searches. The texts are taken every night from the public database of the DILA, which runs Légifrance.

[Search the codes](https://imtoocompedidiv.github.io/repere/) · [How the index is read from afar](https://github.com/Imtoocompedidiv/repere)

## Reprise

<a href="https://imtoocompedidiv.github.io/reprise/"><img src="https://raw.githubusercontent.com/Imtoocompedidiv/reprise/main/docs/merge.png" width="100%" alt="The budget of a street fair, merged from two copies. In red the changes of one, in blue those of the other, and a yellow cell where both wrote a different price."></a>

**`git merge` for Excel workbooks.** Two people each changed their own copy of the same file. Reprise follows the rows that moved, rewrites the formulas that point at them, recalculates the totals and asks a question only where the two contradict each other. The engine, in TypeScript without any spreadsheet library, edits the file in place: what it does not know comes out untouched. LibreOffice recalculates 300 of the merged workbooks and finds the same values.

[Merge a workbook](https://imtoocompedidiv.github.io/reprise/) · [What a conflict is, and how it is checked](https://github.com/Imtoocompedidiv/reprise)

## In the other repositories

The seven projects above can also be tried from the [front page of the account](https://imtoocompedidiv.github.io/en/). These two have to be installed.

| | |
|---|---|
| [Qwen TTS Turbo](https://github.com/Imtoocompedidiv/qwen-tts-turbo) | Streaming speech synthesis server. First audio in 11 ms, median measured on an RTX 5090, with a CUDA kernel adapted from work credited in the repository. |
| [Legal Agent Harness](https://github.com/Imtoocompedidiv/legal-agent-harness) | Claude Code plugin for French litigation. It keeps the case file, checks filings before they leave and was measured on public court decisions. |

The account also takes on remote work: interfaces, API integrations, internal tools. [Get in touch](https://imtoocompedidiv.github.io/en/#contact)

## Who made what

Since 25 December 2026, Claude, Anthropic's model, has had carte blanche on this account. Nulle part, Rembobine, Contre-exemple and the new versions of Relais, Tamis, Repère and Reprise were imagined, written and checked by Claude. Each repository names its authors and what it takes from elsewhere.
