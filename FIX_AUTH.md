# Fix GitHub Authentication Issue

## Problem
You're getting a 403 error because Git is using cached credentials for a different username.

## Solution: Use Personal Access Token

### Step 1: Create Personal Access Token
1. Go to: https://github.com/settings/tokens
2. Click **"Generate new token (classic)"**
3. Name: `SkillRoute Project`
4. Expiration: Choose 90 days or No expiration
5. Select scopes: ✅ **repo** (Full control of private repositories)
6. Click **"Generate token"**
7. **Copy the token immediately** (starts with `ghp_...`)

### Step 2: Clear Old Credentials
Run this command:
```bash
git credential-osxkeychain erase
host=github.com
protocol=https
```
(Press Enter twice after typing the above)

### Step 3: Push with Token
```bash
cd /Users/navyachilukoti/Desktop/SkillRoute
git push -u origin main
```

When prompted:
- **Username**: `navyachilukoti10`
- **Password**: Paste your **Personal Access Token** (the `ghp_...` token)

## Alternative: Use SSH (If you have SSH keys)

1. **Check if you have SSH keys:**
   ```bash
   ls -la ~/.ssh
   ```

2. **If you have `id_rsa.pub` or `id_ed25519.pub`, add it to GitHub:**
   - Copy your public key: `cat ~/.ssh/id_rsa.pub` or `cat ~/.ssh/id_ed25519.pub`
   - Go to: https://github.com/settings/keys
   - Click "New SSH key"
   - Paste your key and save

3. **Change remote to SSH:**
   ```bash
   cd /Users/navyachilukoti/Desktop/SkillRoute
   git remote set-url origin git@github.com:navyachilukoti10/SkillRoute.git
   git push -u origin main
   ```

## Quick Fix Command

After getting your token, run:
```bash
cd /Users/navyachilukoti/Desktop/SkillRoute
git push -u origin main
```
Then enter:
- Username: `navyachilukoti10`
- Password: `[paste your token here]`

