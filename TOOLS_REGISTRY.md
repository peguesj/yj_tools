# @yj macOS Tools Registry

Central registry and integration guide for all macOS tools in the `@yj` namespace.

---

## 📋 Registered Tools

### Core Tools

| Tool | Status | Purpose | Location |
|------|--------|---------|----------|
| **moveappstovolume** | ✅ Production | Move apps to external storage | `./moveappstovolume/` |
| **vantage-graph** | ✅ Production | Portable interactive architecture graphs (Claude Code skill + renderer + CLI) | `./claude-helpers/vantage-graph/` |
| **LFG** | 📋 Planned | Local File Guardian (disk management) | `./lfg/` |
| **OrgD** | ✅ Working (dry-run only) | iCloud/Documents/Downloads/Drive organization: daemon, menubar app, Atlas; LFG `Organize` module consumes it | `./orgd/` (submodule of private `peguesj/orgd`, v0.1.2; dev copy `~/Developer/orgd`) |
| **recover-raw** | 📋 Planned | Data recovery utilities | `./recover-raw/` |
| **bench-ollama** | 📋 Planned | Ollama benchmarking tools | `./bench-ollama/` |
| **llama-cluster** | 📋 Planned | Llama model clustering | `./llama-cluster/` |
| **3vs-plesk** | 📋 Planned | Plesk/Azure management | `./3vs-plesk/` |

---

## 🏗️ Repository Structure

### Monorepo Layout

```
@yj/
├── .github/
│   ├── workflows/        # Shared CI/CD workflows
│   ├── ISSUE_TEMPLATE/   # Issue templates
│   └── PULL_REQUEST_TEMPLATE/
├── docs/
│   ├── ARCHITECTURE.md   # Overall system design
│   ├── INTEGRATION.md    # How to integrate tools
│   ├── DEPLOYMENT.md     # Deployment guide
│   └── MAINTENANCE.md    # Maintenance guide
├── scripts/
│   ├── setup.sh          # Initial setup
│   ├── install-all.sh    # Install all tools
│   ├── build-all.sh      # Build all tools
│   └── test-all.sh       # Test all tools
├── moveappstovolume/     # Tool directory (follows yj_mac_tools pattern)
│   ├── src/              # Source code
│   ├── releases/         # Binaries & hashes
│   ├── docs/             # Tool-specific docs
│   ├── tests/            # Tool-specific tests
│   ├── README.md
│   ├── config.sample.json
│   └── CONTRIBUTING.md
├── lfg/                  # Another tool (same structure)
├── recover-raw/
├── .gitignore
├── README.md             # Main repo README
├── CONTRIBUTING.md       # Shared contributing guide
├── LICENSE               # MIT License
└── TOOLS_REGISTRY.md    # This file

```

---

## 🚀 Adding a New Tool

### Step 1: Create Tool Directory

```bash
mkdir -p ~/tools/@yj/my-tool/{src/{bin,lib,gui},releases/{unsigned,hashes},docs,tests,.github/workflows}
```

### Step 2: Create Required Files

```bash
cd ~/tools/@yj/my-tool

# README
touch README.md

# Configuration template
touch config.sample.json

# Contributing guide (can link to parent)
ln -s ../../CONTRIBUTING.md CONTRIBUTING.md

# License (can link to parent)
ln -s ../../LICENSE LICENSE

# Source files
touch src/bin/mytool.sh
touch src/lib/core.sh
touch src/gui/installer.swift
```

### Step 3: Follow Structure

```
my-tool/
├── src/
│   ├── bin/              # Executable scripts
│   │   └── mytool.sh
│   ├── lib/              # Libraries
│   │   └── core.sh
│   └── gui/              # GUI installers
│       └── installer.swift
├── releases/
│   ├── unsigned/         # Unsigned binaries
│   └── hashes/           # SHA256 hashes
├── docs/                 # Tool-specific docs
│   ├── INSTALL.md
│   ├── USAGE.md
│   └── CONFIG.md
├── tests/                # Tool tests
│   ├── test-core.sh
│   └── run.sh
├── README.md             # Tool README
├── config.sample.json    # Sample config
└── .gitignore
```

### Step 4: Register in TOOLS_REGISTRY.md

Update this file to add your tool:

```markdown
| **my-tool** | ✅ Production | Brief description | `./my-tool/` |
```

### Step 5: Update Root CI/CD

Add your tool to `.github/workflows/ci.yml`:

```yaml
- name: Test my-tool
  run: |
    cd my-tool
    bash tests/run.sh
```

---

## 🔧 Build Process

### Building a Tool

Each tool should have a build script at `src/gui/build-installer.sh`:

```bash
#!/bin/bash
cd tools/@yj/my-tool
./src/gui/build-installer.sh
```

### Build All Tools

```bash
bash scripts/build-all.sh
```

This script:
1. Iterates through each tool directory
2. Runs build-installer.sh
3. Generates SHA256 hashes
4. Creates release artifacts

---

## 📦 Installation

### Install Single Tool

```bash
cd ~/tools/@yj/my-tool
./releases/unsigned/mytool-installer-v1.0.0.app/Contents/MacOS/mytool-installer
```

### Install All Tools

```bash
bash ~/tools/@yj/scripts/install-all.sh
```

This script:
1. Validates all tools
2. Creates config directories
3. Installs each tool sequentially
4. Sets up aliases and integrations

---

## 🧪 Testing

### Test Single Tool

```bash
cd ~/tools/@yj/my-tool
bash tests/run.sh
```

### Test All Tools

```bash
bash ~/tools/@yj/scripts/test-all.sh
```

---

## 🔐 Security & Hashing

### Generate SHA256

```bash
shasum -a 256 releases/unsigned/mytool-installer-v1.0.0.app \
  > releases/hashes/SHA256.txt
```

### Verify Before Running

```bash
shasum -a 256 -c releases/hashes/SHA256.txt
xattr -d com.apple.quarantine releases/unsigned/mytool-installer-v1.0.0.app
```

---

## 📝 Documentation Template

Each tool should have:

### README.md
- Overview
- Quick start
- Features
- Configuration
- Usage examples
- Troubleshooting
- Contributing

### INSTALL.md
- Prerequisites
- Installation steps
- Verification
- Troubleshooting

### config.sample.json
- All configuration options
- Defaults and explanations
- Examples

### CONTRIBUTING.md
- Link to parent or custom version
- Tool-specific setup
- Development workflow

---

## 🔗 Integration Points

### Shared Services

All tools can utilize:

```
~/.config/                           # User config directory
~/.config/yj-tools/                  # Shared yj-tools directory
~/.config/yj-tools/logs/             # Shared logging
~/.config/yj-tools/cache/            # Shared cache
~/.config/yj-tools/manifests/        # Shared manifests
```

### Shared Library

Reusable components in:

```
src/lib/
├── logging.sh            # Logging utilities
├── validation.sh         # Validation functions
├── queue.sh              # Queue management
└── notifications.sh      # macOS notifications
```

### CLI Ecosystem

All tools expose via:

```bash
# Individual tool
moveapps [command]
lfg [command]
recover [command]

# All tools (master CLI)
yj [tool] [command]
```

---

## 🚢 Release Process

### For Each Tool

1. **Update version** in:
   - `src/bin/*.sh`
   - `config.sample.json`
   - `README.md`

2. **Build release**:
   ```bash
   ./src/gui/build-installer.sh
   ```

3. **Generate hash**:
   ```bash
   shasum -a 256 ./releases/unsigned/* \
     > ./releases/hashes/SHA256.txt
   ```

4. **Test thoroughly**:
   ```bash
   bash tests/run.sh
   ```

5. **Create tag**:
   ```bash
   git tag -a tool-v1.0.0 -m "Release tool v1.0.0"
   ```

6. **Upload to GitHub**:
   - Create GitHub Release
   - Upload unsigned binary
   - Upload SHA256 hashes
   - Add release notes

---

## 📊 Tool Status Indicators

| Symbol | Meaning |
|--------|---------|
| ✅ | Production ready |
| 🔄 | In development |
| 📋 | Planned |
| ⚠️ | Experimental |
| ❌ | Deprecated |

---

## 🔄 Continuous Integration

### Shared Workflows

```
.github/workflows/
├── ci.yml              # Test all tools
├── build.yml           # Build all installers
├── release.yml         # Create releases
└── security.yml        # Security scanning
```

Each tool can override workflows by creating:

```
my-tool/.github/workflows/ci.yml
```

---

## 📚 Related Documentation

- [yj_mac_tools](https://github.com/peguesj/yj_mac_tools) — Parent repo
- [moveappstovolume](./moveappstovolume/README.md) — Example tool
- [ARCHITECTURE.md](./docs/ARCHITECTURE.md) — System design
- [INTEGRATION.md](./docs/INTEGRATION.md) — Integration guide

---

## 🤝 Contributing

To contribute a tool:

1. Follow this structure
2. Create comprehensive docs
3. Add tests
4. Submit PR with TOOLS_REGISTRY.md update

See [CONTRIBUTING.md](./CONTRIBUTING.md) for details.

---

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/peguesj/yj_mac_tools/issues)
- **Discussions**: [GitHub Discussions](https://github.com/peguesj/yj_mac_tools/discussions)
- **Registry Questions**: See [INTEGRATION.md](./docs/INTEGRATION.md)

---

**Last Updated**: September 1, 2026  
**Maintained By**: Jeremiah Pegues
