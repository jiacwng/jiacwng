## Jiacheng Wang

Hello there! I'm Jiacheng, a final-year Digital Security engineering student at
[EURECOM](https://www.eurecom.fr/). I've been experimenting with security in a broad sense:
systems and networks, software, machine learning and AI. Some of what I've been working on is
below and at [jiacwng.dev](https://jiacwng.dev). Open to collaborations, always happy to
connect.

### Projects

**[deskclerk](https://github.com/jiacwng/deskclerk)**

An internal AI agent that works on a company's MCP servers with each employee's own
accounts. Company sign-in with OpenID Connect, per-employee OAuth tokens, MCP tool pinning,
spending limits, an audit log, and a prompt injection screen on every tool result. Tested on
Linear's hosted MCP server and benchmarked on WorkBench and AgentDojo.

`Python` `FastAPI` `LangChain` `MCP` `OpenID Connect` `Docker`

**[eous](https://github.com/jiacwng/eous)**

A fuzzy hashing tool for PE and ELF binaries, on PyPI. It hashes disassembled machine
instructions instead of raw bytes, so it still recognises a program rebuilt with different
compiler settings: AUC 0.726 against 0.570 for tlsh on Debug and Release builds. Packed and
.NET files are refused with a reason instead of a false match.

`Python` `Rust` `LIEF` `iced-x86` `MinHash` `PE` `ELF`

**[meerkat](https://github.com/jiacwng/meerkat)**

Incident ranking for security teams. It orders open incidents, from a Microsoft Defender XDR
export or a CSV file, by how earlier ones were classified, so that analysts read the likely
true positives first. On Microsoft's GUIDE dataset, over 718 organisations, its mean average
precision is 0.72, against 0.65 for rule and organisation history alone.

`Python` `pandas` `NumPy` `scikit-learn`

**[mnemocrypt-enhanced](https://github.com/jiacwng/mnemocrypt-enhanced)**

Cryptographic function detection in x86 and x86-64 binaries, as an IDA Pro plugin. A
semester project extending published research: false positives on held-out goodware went
from 48 to 9, precision from 0.60 to 0.86.

`Python` `IDA Pro` `scikit-learn` `x86-64`

**[ctf-writeups](https://github.com/jiacwng/ctf-writeups)**

26 picoCTF writeups across binary exploitation, forensics, reverse engineering, web and
cryptography.

`Assembly` `Python`

---

jiacheng.wang@eurecom.fr · Paris, France · Mandarin, French, English

[Website](https://jiacwng.dev) ·
[Resume](https://github.com/jiacwng/jiacwng/blob/main/jiacheng-wang-resume.pdf) ·
[LinkedIn](https://www.linkedin.com/in/jiacheng-wang-a9b55a252/)
