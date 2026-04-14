# Private Dotfiles

Dotfiles manager with local network sync. The repo itself (scripts + README) is safe to push to GitHub. Secret config files live in `dotfiles/`, which is gitignored and synced between machines via Bonjour discovery and a temporary HTTP server.

## Structure

```
private-dotfiles/
├── bin/
│   ├── serve           # Start a temporary server to share dotfiles
│   └── pull            # Discover and download from a server on the network
├── .gitignore          # Ignores dotfiles/
├── README.md
└── dotfiles/           # Your secret configs (not tracked by git)
    ├── ssh/            # SSH config, known_hosts, etc.
    ├── git/            # .gitconfig, .gitignore_global
    ├── zsh/            # .zshrc, .zprofile, aliases
    ├── servers/        # Server connection configs, bookmarks
    └── ...             # Add more folders as needed
```

## Setup

### First time

```bash
git clone <your-repo> ~/private-dotfiles
cd ~/private-dotfiles
mkdir -p dotfiles/{ssh,git,zsh,servers}
```

Then add your config files:

```bash
cp ~/.ssh/config dotfiles/ssh/config
cp ~/.gitconfig dotfiles/git/.gitconfig
cp ~/.zshrc dotfiles/zsh/.zshrc
# etc.
```

## Syncing to another computer

### On the source machine (the one with your dotfiles)

```bash
./bin/serve
```

This tars up `dotfiles/`, starts a temporary HTTP server on port 7890, and registers a Bonjour service so the other machine can discover it. Keep it running until the transfer is done.

### On the target machine

```bash
# Clone the repo first (if not already cloned):
git clone <your-repo> ~/private-dotfiles

# Then pull the secret dotfiles from the source machine:
cd ~/private-dotfiles
./bin/pull
```

The pull script will:

1. Scan the local network for active dotfile servers (via Bonjour)
2. Auto-select if there's only one, or show a menu
3. Download and extract into `dotfiles/`

### After syncing

Copy files to their expected locations:

```bash
cp ~/private-dotfiles/dotfiles/ssh/config ~/.ssh/config
cp ~/private-dotfiles/dotfiles/git/.gitconfig ~/.gitconfig
cp ~/private-dotfiles/dotfiles/zsh/.zshrc ~/.zshrc
# etc.
```

## Updating dotfiles

When you change a config, copy it back into `dotfiles/` and re-run `serve`/`pull` to sync:

```bash
cp ~/.ssh/config dotfiles/ssh/config
# Then serve + pull to sync to other machines
```

## Security notes

- The repo (bin/, README) can be pushed to GitHub — it contains no secrets
- `dotfiles/` is gitignored and only transferred over your local network
- The server is temporary and dies on Ctrl+C
- Avoid storing private keys or passwords directly — use a password manager for those
