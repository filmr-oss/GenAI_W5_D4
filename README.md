# Week 5 Day 4: Run Your First Hermes Agent Session

Hermes Agent (from Nous Research) is an agent that lives in the terminal and acts on the machine it is installed on. There is no code to write. The work is getting it running and seeing what it says.

**My setup:** Hermes v0.23.6 on my Hostinger VPS (Ubuntu), using the free Nous tier, so no API key was needed.

## Steps I followed

### 1. Install
```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
source ~/.bashrc          # on a Mac use: source ~/.zshrc
hermes --help             # proves the command works
```
Git and curl must already be installed.

### 2. Set it up
```bash
hermes setup --portal
```
- It showed a **sign-in (challenge) link**. I opened it in my browser and approved it.
- I picked the **free Nous tier**, so no API key was needed. The model shown in the banner was `claude-opus-4.6 · Nous Research`.

### 3. Start a session and ask
```bash
hermes
```
At the prompt I typed:
```
Introduce yourself in exactly 3 lines.
```
Hermes answered in 3 lines. The start screen also showed `19 tools · 40 skills`.

### 4. Look inside `~/.hermes/`
```bash
ls -la ~/.hermes/
```
What I found:
- `SOUL.md`: sets the voice and personality it answers in
- `config.yaml`: its settings
- `auth.json` and `.env`: my sign-in and secret settings. **Private. I did not open them or show them in any screenshot.**
- `memories/`: facts it remembers about me (used in the next assignment)
- `sessions/`: saved chats
- `skills/`: the skills it can use
- `tools/`: its tools
- `logs/`: its log files

## What to submit
- Screenshot of Hermes introducing itself in 3 lines, terminal visible, no keys showing
- The list of files in `~/.hermes/`
- A screen recording of the session, posted in the community

## What I learned
Hermes builds its reply from files in `~/.hermes/`, not out of thin air. `SOUL.md` sets how it talks, and `memories/` holds what it knows about me.
