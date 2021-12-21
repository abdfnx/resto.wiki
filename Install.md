# Install resto

### Using script

* Shell

```
curl -fsSL https://git.io/resto | bash
```

* PowerShell

```
iwr -useb https://git.io/resto-win | iex
```

**then restart your powershell**

### Go package manager

  ```bash
  go install github.com/abdfnx/resto@latest
  ```

### GitHub CLI
  
  ```bash
  gh extension install abdfnx/gh-resto
  ```

### Via Docker

  ```bash
  docker run -it restohq/resto <CMD>
  ```

  > full container:

  ```bash
  docker run -it restohq/resto-full
  ```

### Build from source

1. Clone
```bash
# git
git clone https://github.com/abdfnx/resto

# github cli
gh repo clone abdfnx/resto

cd resto
```

2. Install packages
```bash
go mod tidy
```

3. Build

> unix

```bash
make

sudo make install
```

> powershell

```powershell
& ./scripts/bfs.ps1
```
