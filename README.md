# Scoop bucket for EnvKit

[EnvKit](https://envkit.net) is a free local web-development stack for Windows and macOS: nginx/Apache, multiple PHP versions, MySQL/MariaDB, PostgreSQL, Redis, MongoDB, Node.js and trusted HTTPS on `.test` domains.

## Install

```powershell
scoop bucket add envkit https://github.com/Env-Kit/scoop-bucket
scoop install envkit/envkit
```

Update with `scoop update envkit`. The app also has its own updater; an in-app update runs the full installer and puts a second copy under Program Files, so prefer updating through Scoop if you installed with Scoop.

Your services, sites and databases live in `%ProgramData%\envkit` or `%LOCALAPPDATA%\envkit`, not in the Scoop folder.

## Other ways to install

- Installer: https://github.com/Env-Kit/envkit-releases/releases/latest
- Issues: https://github.com/Env-Kit/envkit-releases/issues
