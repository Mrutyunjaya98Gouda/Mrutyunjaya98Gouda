# Mrutyunjaya Gouda

I build security tools and test them by attacking them.

| Project | What it does | Proof |
|---|---|---|
| **[SwarmSec](https://github.com/Mrutyunjaya98Gouda/SwarmSec)**<br>TypeScript, Python, beta | Shares signed threat reports between organizations, and ranks them by how many independent members agree | Ten members who copy one source [count as one](https://github.com/Mrutyunjaya98Gouda/SwarmSec/blob/main/tests/test_member_attacks.py) |
| **[Tamper-Evident log](https://github.com/Mrutyunjaya98Gouda/Tamper-Evident-Logging-System)**<br>Python | Keeps an audit log that shows when entries were changed, removed or reordered | [Eleven attackers](https://github.com/Mrutyunjaya98Gouda/Tamper-Evident-Logging-System/blob/main/docs/THREAT_MODEL.md#attackers), also with stolen keys, and tests for all but one |
| **[Sandbox](https://github.com/Mrutyunjaya98Gouda/Controlled-Execution-Sandbox)**<br>Python, beta | Runs untrusted Python snippets on Linux without network access or new processes | [35 attacks](https://github.com/Mrutyunjaya98Gouda/Controlled-Execution-Sandbox/blob/master/docs/ESCAPE_MATRIX.md) on the isolation alone, all stopped |
| **[Aegis](https://github.com/Mrutyunjaya98Gouda/Project-Aegis)**<br>Rust, beta, not released yet | Keeps new USB devices off on Linux until a person approves them | [Hostile devices](https://github.com/Mrutyunjaya98Gouda/Project-Aegis/blob/master/tests/vm/test_attacks.py), emulated in a virtual machine. No real USB hardware tested yet |
| **[CyberEye](https://github.com/Mrutyunjaya98Gouda/CyberEye)**<br>TypeScript, beta, not released yet | Finds subdomains of a domain that you have proved to control, and their takeover risks | No false alarm on 14 safe names in [its own benchmark](https://github.com/Mrutyunjaya98Gouda/CyberEye/blob/master/docs/COMPARISON.md), which also lists what it misses |

## How I work

- **Name the attacker first.** Every project has a threat model that also says what is not protected, [like this one](https://github.com/Mrutyunjaya98Gouda/SwarmSec/blob/main/docs/THREAT_MODEL.md).
- **Write the attack as a test**, such as [members of a network who cheat](https://github.com/Mrutyunjaya98Gouda/SwarmSec/blob/main/tests/test_member_attacks.py).
- **Publish what failed.** I tested two defences against members who lie together, and [neither was good enough](https://github.com/Mrutyunjaya98Gouda/SwarmSec/blob/main/docs/collusion-study/README.md).
- **Say what is missing.** I use AI tools for code and reviews. No independent person has reviewed the security of these projects yet.

## Contact

[gmrityunjaya98@outlook.com](mailto:gmrityunjaya98@outlook.com) · [LinkedIn](https://www.linkedin.com/in/mrutyunjaya-gouda-769846264) · [Credly](https://www.credly.com/users/mrutyunjaya-gouda)

Away from the computer: riding bikes and photography.
