# SSH Configuration for GitHub

SSH (Secure Shell) allows me to authenticate with GitHub
without entering my GitHub credentials every time.

## Step 1: Generate an SSH Key

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

## Important

- Public key: id_ed25519.pub
- Private key: id_ed25519
- Never share or commit a private SSH key.
