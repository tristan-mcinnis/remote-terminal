# remote-terminal

SSH into your Mac from your phone with one command. Uses ngrok to tunnel SSH, prints a QR code with connection details, and connects via any mobile SSH client.

## Setup with Claude Code (Recommended)

If you have [Claude Code](https://claude.com/claude-code) installed, paste this prompt and it will walk you through everything:

```
Set up remote-terminal for me. I need to SSH into this Mac from my phone.

Steps:
1. Install ngrok and qrencode via Homebrew
2. Help me configure my ngrok auth token
3. Enable Remote Login (SSH) on this Mac
4. Add the remote-terminal and stop-remote-terminal shell functions to my ~/.zshrc
5. Test it works

Here are the shell functions to add:

remote-terminal() {
  for cmd in ngrok qrencode; do
    if ! command -v "$cmd" &>/dev/null; then
      echo "Missing: $cmd" && return 1
    fi
  done
  if ! launchctl print system/com.openssh.sshd &>/dev/null; then
    echo "Enable Remote Login first: System Settings > General > Sharing > Remote Login"
    return 1
  fi
  stop-remote-terminal 2>/dev/null
  ngrok tcp 22 --log=stdout &>/dev/null &
  echo $! > /tmp/ngrok.pid
  local addr=""
  for i in {1..30}; do
    addr=$(curl -s http://localhost:4040/api/tunnels 2>/dev/null | grep -o '"public_url":"tcp://[^"]*"' | head -1 | cut -d'"' -f4)
    [[ -n "$addr" ]] && break
    sleep 1
  done
  if [[ -z "$addr" ]]; then
    echo "Failed to get ngrok tunnel"
    stop-remote-terminal
    return 1
  fi
  local host port user
  host=$(echo "$addr" | sed 's|tcp://||' | cut -d: -f1)
  port=$(echo "$addr" | sed 's|tcp://||' | cut -d: -f2)
  user=$(whoami)
  local ssh_cmd="ssh ${user}@${host} -p ${port}"
  echo ""
  qrencode -t UTF8 "$ssh_cmd"
  echo ""
  echo "Host: $host"
  echo "Port: $port"
  echo "User: $user"
  echo "Auth: Mac login password"
  echo ""
  echo "In Termius: tap +, set hostname & port above."
  echo ""
}

stop-remote-terminal() {
  if [[ -f /tmp/ngrok.pid ]]; then
    kill "$(cat /tmp/ngrok.pid)" 2>/dev/null
    rm -f /tmp/ngrok.pid
  fi
  pkill -f "ngrok tcp 22" 2>/dev/null
  echo "Remote terminal stopped."
}
```

## Manual Setup (macOS)

### 1. Install dependencies

```bash
brew install ngrok qrencode
```

### 2. Get an ngrok account

Sign up at [ngrok.com](https://ngrok.com), grab your auth token from the dashboard, then:

```bash
ngrok config add-authtoken YOUR_TOKEN
```

### 3. Enable Remote Login (SSH)

**System Settings > General > Sharing > Remote Login** — toggle ON.

Or via terminal:

```bash
sudo systemsetup -setremotelogin on
```

### 4. Add the shell functions

Add this to your `~/.zshrc` (or `~/.bashrc`):

```bash
# Remote terminal via ngrok TCP + SSH
remote-terminal() {
  for cmd in ngrok qrencode; do
    if ! command -v "$cmd" &>/dev/null; then
      echo "Missing: $cmd" && return 1
    fi
  done

  # Check Remote Login is enabled
  if ! launchctl print system/com.openssh.sshd &>/dev/null; then
    echo "Enable Remote Login first: System Settings > General > Sharing > Remote Login"
    return 1
  fi

  stop-remote-terminal 2>/dev/null

  # Start ngrok TCP tunnel to SSH
  ngrok tcp 22 --log=stdout &>/dev/null &
  echo $! > /tmp/ngrok.pid

  # Poll for tunnel address
  local addr=""
  for i in {1..30}; do
    addr=$(curl -s http://localhost:4040/api/tunnels 2>/dev/null | grep -o '"public_url":"tcp://[^"]*"' | head -1 | cut -d'"' -f4)
    [[ -n "$addr" ]] && break
    sleep 1
  done

  if [[ -z "$addr" ]]; then
    echo "Failed to get ngrok tunnel"
    stop-remote-terminal
    return 1
  fi

  # Parse host and port from tcp://X.tcp.ngrok.io:NNNNN
  local host port user
  host=$(echo "$addr" | sed 's|tcp://||' | cut -d: -f1)
  port=$(echo "$addr" | sed 's|tcp://||' | cut -d: -f2)
  user=$(whoami)

  # QR contains the SSH command for quick reference
  local ssh_cmd="ssh ${user}@${host} -p ${port}"

  echo ""
  qrencode -t UTF8 "$ssh_cmd"
  echo ""
  echo "Host: $host"
  echo "Port: $port"
  echo "User: $user"
  echo "Auth: Mac login password"
  echo ""
  echo "In Termius: tap +, set hostname & port above."
  echo ""
}

stop-remote-terminal() {
  if [[ -f /tmp/ngrok.pid ]]; then
    kill "$(cat /tmp/ngrok.pid)" 2>/dev/null
    rm -f /tmp/ngrok.pid
  fi
  pkill -f "ngrok tcp 22" 2>/dev/null
  echo "Remote terminal stopped."
}
```

### 5. Reload your shell

```bash
source ~/.zshrc
```

## Usage

```bash
remote-terminal        # Start tunnel, print QR + connection info
stop-remote-terminal   # Kill the tunnel
```

## Get an SSH Client on Your Phone

### iOS
- [Termius](https://apps.apple.com/app/termius-terminal-ssh-client/id549039908) (recommended — clean UI, free tier available)
- [Prompt 3](https://apps.apple.com/app/prompt-3/id1594631621) by Panic
- [Blink Shell](https://apps.apple.com/app/blink-shell-build-code/id1594898306)

### Android
- [Termius](https://play.google.com/store/apps/details?id=com.server.auditor.ssh.client) (recommended — same app, cross-platform)
- [JuiceSSH](https://play.google.com/store/apps/details?id=com.sonelli.juicessh)
- [ConnectBot](https://play.google.com/store/apps/details?id=org.connectbot)

## Connecting from your phone

1. Run `remote-terminal` on your Mac
2. Open your SSH app and create a new host
3. Enter the **Host**, **Port**, and **Username** printed in the terminal
4. Connect with your Mac login password

The ngrok port changes each session, so you'll need to update the host entry each time.

## How it works

```
Phone (SSH app) --> ngrok cloud --> ngrok tunnel --> localhost:22 (sshd)
```

- `ngrok tcp 22` creates a public TCP tunnel to your Mac's SSH server
- The ngrok API at `localhost:4040` is polled to get the assigned public address
- `qrencode` renders the SSH command as a QR code for quick reference
- Authentication uses your Mac's login credentials

## Notes

- ngrok free tier gives you one tunnel at a time with random ports
- The tunnel stays alive as long as the ngrok process runs
- Your Mac must have Remote Login enabled for SSH to work
- Works from anywhere — your phone doesn't need to be on the same network
