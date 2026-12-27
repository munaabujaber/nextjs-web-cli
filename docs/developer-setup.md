# Developer setup

## Git automation

Install [GitHub CLI](https://cli.github.com/) and run these commands in Bash.

### Once per machine

```bash
gh auth login
curl -fsSL https://raw.githubusercontent.com/munaabujaber/nextjs-web-template/main/.github/scripts/git.sh -o ~/.git-wrapper.sh
echo 'source ~/.git-wrapper.sh' >> ~/.bashrc
source ~/.git-wrapper.sh
```

### Once per clone

```bash
git config --local push.autoSetupRemote true
git config --local fetch.prune true
git config --local repo.autoPR true
git config --local repo.autoCleanup true
```
