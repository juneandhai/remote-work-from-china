Here's how to add an SSH key to your GitHub account:

## 1. Generate an SSH Key (if you don't have one)

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```
- Press **Enter** to accept the default file location
- Optionally set a passphrase

## 2. Copy Your Public Key

**Mac/Linux:**
```bash
cat ~/.ssh/id_ed25519.pub
```

**Or copy directly to clipboard:**
```bash
# Mac
pbcopy < ~/.ssh/id_ed25519.pub

# Linux
xclip -selection clipboard < ~/.ssh/id_ed25519.pub
```

**Windows (Git Bash):**
```bash
clip < ~/.ssh/id_ed25519.pub
```

## 3. Add the Key to GitHub

1. Go to **GitHub → Settings** (click your avatar → Settings)
2. In the left sidebar, click **"SSH and GPG keys"**
3. Click **"New SSH key"**
4. Give it a descriptive **Title** (e.g., "MacBook Pro" or "Work Laptop")
5. Paste your public key into the **Key** field
6. Click **"Add SSH key"**

## 4. Test the Connection

```bash
ssh -T git@github.com
```

You should see:
```
Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

---

**Tip:** If you have an older system that doesn't support `ed25519`, use RSA instead:
```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```
