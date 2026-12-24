# Lesson 1: Install n8n v3 locally on Windows 11 (free)

Video: https://youtu.be/LhbXYPzFWrQ

```powershell
docker volume create n8n_data
docker run -d --name n8n -p 5678:5678 `
  -v n8n_data:/home/node/.n8n `
  -v "$env:USERPROFILE\n8n-files:/home/node/.n8n-files" `
  -e GENERIC_TIMEZONE=Europe/London `
  n8nio/n8n
```

Open http://localhost:5678. Swap `Europe/London` for your own time zone.

Common errors:
- `Command "n8n" not found`: end the command at the image name (no `n8n start`).
- Docker engine won't start: `wsl --update` in an admin PowerShell, then "Update and restart".
- "Access to the file is not allowed": keep files in `C:\Users\<you>\n8n-files`.
