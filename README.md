[![Readme Card](https://github-readme-stats-fast.vercel.app/api/pin/?username=cyclone-github&repo=solflare_pwn&theme=gruvbox)](https://github.com/cyclone-github/solflare_pwn/)

[![GitHub issues](https://img.shields.io/github/issues/cyclone-github/solflare_pwn.svg)](https://github.com/cyclone-github/solflare_pwn/issues)
[![License](https://img.shields.io/github/license/cyclone-github/solflare_pwn.svg)](LICENSE)
[![GitHub release](https://img.shields.io/github/release/cyclone-github/solflare_pwn.svg)](https://github.com/cyclone-github/solflare_pwn/releases)
[![CI](https://github.com/cyclone-github/solflare_pwn/actions/workflows/deps-ci.yml/badge.svg?branch=main)](https://github.com/cyclone-github/solflare_pwn/actions/workflows/deps-ci.yml)

# solflare_pwn - Solflare Vault Extractor & Decryptor

Proof-of-concept tools written in Go to recover, extract and decrypt Solflare wallet vaults.

**This toolset is proudly the first to announce support for recovering Solflare wallets.**

- Do not plagiarize, remove copyright notices, claim my work as your own, or redistribute any content in violation of the GPL v2.0 License.
- Contact me at https://forum.hashpwn.net/user/cyclone if you need help recovering your Solflare wallet password or seed phrase.

solflare_pwn consists of two tools:

- `solflare_extractor` - Extracts encrypted Solflare wallet vaults.
- `solflare_decryptor` - Recovers Solflare wallet passwords and decrypts wallet vaults.

### Solflare xpass Vulnerability:

Read more about the xpass vulnerability discovered by cyclone, which affects the security of encrypted Solflare wallet vaults:

https://forum.hashpwn.net/post/416

## Installation

Both solflare_extractor and solflare_decryptor can be downloaded as ready-to-use executables or compiled from source code using Go.

### Option 1: Download the latest release (recommended for most users)

Download: https://github.com/cyclone-github/solflare_pwn/releases/latest

### Option 2: Install the latest available version using Go

If you have Go installed, the following commands will automatically download, compile and install both tools.

```bash
go install -trimpath -ldflags="-s -w" github.com/cyclone-github/solflare_pwn/solflare_extractor@latest
go install -trimpath -ldflags="-s -w" github.com/cyclone-github/solflare_pwn/solflare_decryptor@latest
```

### Option 3: Install the latest development version using Go

If you want the newest features and improvements before they are officially released, use the following commands to download, compile and install both tools directly from the repository's main branch.

```bash
go install -trimpath -ldflags="-s -w" github.com/cyclone-github/solflare_pwn/solflare_extractor@main
go install -trimpath -ldflags="-s -w" github.com/cyclone-github/solflare_pwn/solflare_decryptor@main
```

### Features:

- Solflare Chrome browser extension vault extraction
- Multithreaded CPU password recovery
- Configurable CPU thread count
- Wordlist input from file or stdin
- Output to file or stdout
- Configurable status update interval
- Password and seed phrase recovery
- xpass vulnerability research and proof of concept

### Solflare Vault Location for Chrome Extensions:

#### Linux

```
/home/$USER/.config/google-chrome/Default/Local\ Extension\ Settings/bhhhlbepdkbapadjdnnojkbgioiodbic/
```

#### Mac

```
~/Library/Application Support/Google/Chrome/Default/Local Extension Settings/bhhhlbepdkbapadjdnnojkbgioiodbic/
```

#### Windows

```
C:\Users\$USER\AppData\Local\Google\Chrome\User Data\Default\Local Extension Settings\bhhhlbepdkbapadjdnnojkbgioiodbic\
```

### Extractor Example Usage:

Example test wallet with password: `cyclone`

```bash
./solflare_extractor.bin bhhhlbepdkbapadjdnnojkbgioiodbic/
```

### Decryptor Example Usage:

```bash
./solflare_decryptor.bin -h hash.txt -w wordlist.txt
```

### Usage Examples:

| Usage | Command Line |
|---|---|
| Extract a Solflare browser extension vault | `./solflare_extractor.bin bhhhlbepdkbapadjdnnojkbgioiodbic/` |
| Recover a wallet password using a wordlist | `./solflare_decryptor.bin -h solflare.txt -w wordlist.txt` |
| Specify CPU threads, output file and status interval | `./solflare_decryptor.bin -h solflare.txt -w wordlist.txt -o cracked.txt -t 16 -s 10` |
| Pipe a wordlist into the decryptor | `cat wordlist \| ./solflare_decryptor.bin -h solflare.txt` |
| Display version information | `./solflare_decryptor.bin -version` |
| Display help menu | `./solflare_decryptor.bin -help` |

### Supported Options:

| Flag | Description |
|---|---|
| -h | Solflare wallet hash file |
| -w | Input wordlist (defaults to stdin when omitted) |
| -o | Output file (defaults to stdout when omitted) |
| -t | Number of CPU threads |
| -s | Status update interval in seconds |
| -x | xpass vulnerability proof-of-concept mode |
| -version | Displays version information |
| -help | Displays help menu |

### Benchmarks:

Original password recovery benchmark:

| CPU Threads | Hashrate | Runtime |
|---:|---:|---:|
| 16 | 718.31 h/s | 15 seconds |

### Compile from source:

If you want the latest features and improvements, you can compile both tools directly from source code.

Requirements:

- Git
- Go (see [solflare_extractor/go.mod](solflare_extractor/go.mod) and [solflare_decryptor/go.mod](solflare_decryptor/go.mod) for the minimum required Go version)

Clone the repository:

```bash
git clone https://github.com/cyclone-github/solflare_pwn.git
cd solflare_pwn
```

Compile solflare_extractor:

```bash
cd solflare_extractor
go build -trimpath -ldflags="-s -w" .
```

Compile solflare_decryptor:

```bash
cd ../solflare_decryptor
go build -trimpath -ldflags="-s -w" .
```

To compile and install both binaries to your Go binary directory:

```bash
cd ../solflare_extractor
go install -trimpath -ldflags="-s -w" .
cd ../solflare_decryptor
go install -trimpath -ldflags="-s -w" .
```

Compile from source code how-to:

- https://github.com/cyclone-github/scripts/blob/main/intro_to_go.txt

### Related Projects:

- [phantom_pwn](https://github.com/cyclone-github/phantom_pwn) - Phantom wallet vault extractor and decryptor
- [metamask_pwn](https://github.com/cyclone-github/metamask_pwn) - MetaMask wallet vault extractor and decryptor
- [trustwallet_pwn](https://github.com/cyclone-github/trustwallet_pwn) - CPU and GPU TrustWallet vault recovery tools
- [atomic_pwn](https://github.com/cyclone-github/atomic_pwn) - Atomic wallet vault extractor and decryptor
- [guarda_pwn](https://github.com/cyclone-github/guarda_pwn) - Guarda wallet recovery tools

### References:

- Solflare xpass vulnerability research: https://forum.hashpwn.net/post/416
- Solflare official website: https://solflare.com/

### License:

GNU General Public License v2.0.

Redistribution and modification must comply with the GPL v2.0 licensing requirements. Retain the original copyright and licensing notices.

See [LICENSE](LICENSE) for licensing information.

If you found solflare_pwn to be helpful, please consider giving this repository a star!
