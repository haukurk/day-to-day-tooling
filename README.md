# Tooling

A collection of random tools and utilities.

## Tools

### show-k8s-secrets

Interactive Kubernetes secrets viewer with fuzzy search and multiple output options.

**Features:**
- Fuzzy search for secrets and keys (requires `fzf`)
- Multiple output formats: reveal, copy to clipboard, QR code, save to file
- Syntax highlighting for JSON content
- Security-focused design with masked previews
- Works with any Kubernetes cluster you have access to

**Requirements:**
- `kubectl` (required)
- `jq` (required)
- `fzf` (optional, for fuzzy search)
- `pbcopy`/`xclip`/`wl-copy` (optional, for clipboard)
- `qrencode` (optional, for QR codes)
- `bat`/`pygmentize` (optional, for syntax highlighting)

**Usage:**
```bash
./show-k8s-secrets
```

The script will:
1. Check dependencies and show available features
2. Prompt for namespace (defaults to current context)
3. Let you select a secret (with fuzzy search if `fzf` is available)
4. Let you select a key from the secret
5. Provide interactive options to view, copy, or export the decoded value

**Actions:**
- `r` - Reveal the secret value
- `c` - Copy to clipboard
- `q` - Show as QR code
- `s` - Save to file
- `p` - Pretty print with masked preview
- `x` - Exit