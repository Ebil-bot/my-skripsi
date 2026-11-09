# Skripsi Nabil

## Overview
Repository for the thesis project "Skripsi Nabil".

## Structure
- `persiapan-skripsi/` - Preparation and formatting (LaTeX, documents)
- `FORMAT_SKRIPSI/` - LaTeX formatting files
- `Obsidian Vault/` - Obsidian note vault (separate git repo)
- `my-skripsi/` - Main thesis repository

## Setup

### 1. Initialize the repository
```bash
cd /c/Users/ebil-nyell/Documents/my-skripsi
git init -b skripsi-nabil
```

### 2. Configure git (core settings)
```bash
git config core.autocrlf false
git config core.standard diffno
```

### 3. Add Obsidian Vault to .gitignore (already done)

The `.gitattributes` file already contains rules to handle LF/CRLF line ending conversion.

### 4. Add files and commit
```bash
git add .
git commit -m "Initial commit: skripsi-nabil repo setup"
```

### 5. Push to GitHub
```bash
git remote add origin https://github.com/Ebil-bot/my-skripsi.git
git push -u origin skripsi-nabil
```

## Notes
- The `Obsidian Vault/` directory is a separate git repo (it has its own `.git`). It should be kept in sync with the main repo if needed.
- The LF/CRLF warnings are now handled by `.gitattributes` with `core.autocrlf=false`.
- If you need to add the Obsidian Vault to the main repo, add it to `.gitignore` (already done) and then run `git add Obsidian Vault/` and `git commit`.

## Next Steps
1. Create your thesis documents in `persiapan-skripsi/`
2. Add LaTeX files in `FORMAT_SKRIPSI/`
3. Commit and push to GitHub
4. Set up the Obsidian Vault if needed (it appears to be a separate project already)

Let me know if you need help with any specific step!