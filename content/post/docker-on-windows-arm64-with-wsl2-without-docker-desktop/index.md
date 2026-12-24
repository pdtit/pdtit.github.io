---
title: "Running Docker on a Windows ARM64 Surface Laptop without Docker Desktop"
date: 2026-12-24
publishdate: 2026-12-24
tags: ["Docker", "WSL", "Containers", "ARM64"]
draft: false
---

I recently moved to a new ARM64 Surface Laptop and, at the same time, was no longer allowed to run Docker Desktop. That meant rethinking how I use Docker from Windows: I still wanted the Docker CLI and Buildx in PowerShell and VS Code, but the Docker Engine needed to run somewhere else.

My first assumption was that WSL 2 would make this straightforward. It did, eventually, but not just by installing Docker in Ubuntu. I ran into a few separate challenges: installing Docker itself, running AMD64 images on ARM64, keeping the Windows CLI and Linux engine connected, and making the connection safe and predictable. The setup below is the result.

It uses Ubuntu 24.04 running in WSL 2 for Docker Engine, with the Windows Docker CLI and Buildx connecting through loopback-only SSH. It runs Linux containers. It does not provide Windows containers.

## Why this setup

The result looks like this:

```text
Windows PowerShell / VS Code
          |
          | docker.exe and Buildx
          | SSH with a dedicated key
          v
Ubuntu in WSL 2
          |
          | Docker Engine
          | QEMU when needed
          v
Linux containers
```

This keeps the container engine inside the Linux environment while allowing Windows tools (like VS Code in my case...) to use the normal Docker CLI. The Docker connection stays on loopback through WSL and uses SSH authentication, rather than an unauthenticated Docker TCP port.

Before starting, check that your organization allows WSL, Docker Engine, OpenSSH, QEMU, Docker's package repositories, and the software-installation methods used below. Docker Desktop being prohibited does not automatically mean its alternatives are approved.

## 1. Install WSL 2 and Ubuntu

Check the current WSL installation in PowerShell:

```powershell
wsl --status
wsl --version
wsl --list --verbose
wsl --list --online
```

If WSL is not installed, use Microsoft's WSL installation guidance. In many managed environments, an elevated PowerShell session is required:

```powershell
wsl --install
```

Install Ubuntu 24.04 without launching it immediately:

```powershell
wsl --install -d Ubuntu-24.04 --no-launch
wsl -d Ubuntu-24.04
```

Complete Ubuntu's first-run account setup. From the Ubuntu terminal, verify the architecture and init system:

```bash
uname -m
ps -p 1 -o comm=
```

On Windows ARM64, `uname -m` should report `aarch64`, and process 1 should be `systemd`. If systemd is not running, enable it using Microsoft's WSL guidance.

## 2. Install Docker Engine in Ubuntu

In Ubuntu, install Docker Engine using Docker's official Ubuntu package repository:

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources >/dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: noble
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
```

Then verify Docker:

```bash
systemctl is-enabled docker
systemctl is-active docker
sudo docker version
sudo docker run --rm hello-world
```

If Docker is installed on a distribution that is not fresh, check for conflicting Docker, containerd, or Podman packages before making changes.

## 3. Add AMD64 emulation

An ARM64 machine cannot execute AMD64 programs directly. QEMU can emulate the x86-64 programs inside `linux/amd64` containers.

This step changes binary-format registration within WSL and can affect the other distributions sharing the WSL kernel, so it requires organizational approval where applicable:

```bash
sudo apt-get install -y qemu-user-static
cat /proc/sys/fs/binfmt_misc/qemu-x86_64
```

The registration should be enabled and include the `F` flag. Test it:

```bash
sudo docker run --rm --platform linux/amd64 hello-world
```

Without working emulation, an AMD64 container can fail with `exec format error`. Emulation is useful for compatibility, but it is slower than native execution. For larger builds, cross-compilation or a native AMD64 builder may be a better choice.

## 4. Install Docker CLI and Buildx on Windows

Back in PowerShell, check whether the Windows Docker CLI is available through WinGet:

```powershell
winget show --id Docker.DockerCLI --exact --source winget
```

If your organization permits it, install the CLI:

```powershell
winget install --id Docker.DockerCLI --exact --source winget --scope user `
  --accept-package-agreements --accept-source-agreements --disable-interactivity
```

Open a new PowerShell window and verify `docker.exe`:

```powershell
Get-Command docker.exe
docker --version
```

Installing this package does not install Docker Desktop.

The Ubuntu Docker package also provides Buildx to the Linux CLI, but `docker.exe` needs a Windows Buildx plugin. Download a suitable Windows ARM64 release, verify it against Docker's published SHA-256 checksum, and place it at `$env:USERPROFILE\.docker\cli-plugins\docker-buildx.exe`.

The following example installs Buildx 0.39.1:

```powershell
$plugins = Join-Path $env:USERPROFILE '.docker\cli-plugins'
$target = Join-Path $plugins 'docker-buildx.exe'
if (Test-Path -LiteralPath $target) {
    throw 'Buildx already exists. Inspect it before replacing it.'
}

New-Item -ItemType Directory -Path $plugins -Force | Out-Null
$temp = Join-Path $env:TEMP ("wsl-buildx-$([guid]::NewGuid().ToString('N')).exe")
try {
    $url = 'https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.windows-arm64.exe'
    Invoke-WebRequest -Uri $url -OutFile $temp
    $expected = '2EDF4093A6EEFC56C140A00B781C332E0654591E5952D7F13A8DD8353A9A57E1'
    if ((Get-FileHash -LiteralPath $temp -Algorithm SHA256).Hash -ne $expected) {
        throw 'Buildx checksum mismatch. Do not use this download.'
    }
    Move-Item -LiteralPath $temp -Destination $target
} finally {
    if (Test-Path -LiteralPath $temp) {
        Remove-Item -LiteralPath $temp
    }
}

docker buildx version
```

Docker Compose is optional. Ubuntu provides Compose to the Ubuntu CLI, while Windows applications need a separate Windows Compose plugin.

## 5. Create a dedicated SSH key

The Windows Docker context can connect to Ubuntu over SSH. I use a dedicated key for this purpose.

```powershell
$sshDir = Join-Path $env:USERPROFILE '.ssh'
New-Item -ItemType Directory -Path $sshDir -Force | Out-Null
$key = Join-Path $sshDir 'wsl_docker_key'
if ((Test-Path -LiteralPath $key) -or (Test-Path -LiteralPath "$key.pub")) {
    throw 'The key already exists. Do not overwrite it.'
}
ssh-keygen -t ed25519 -f $key
```

For a passphrase-free key to work with noninteractive tools, press Enter twice when prompted. That leaves the private key unencrypted on disk, so check your organization's key-storage policy and protect the Windows account. An SSH agent is preferable if encrypted keys are required.

Authorize the public key in Ubuntu:

```powershell
$linuxUser = (wsl -d Ubuntu-24.04 -- id -un).Trim()
$publicKey = (Get-Content -LiteralPath "$key.pub" -Raw).Trim()
wsl -d Ubuntu-24.04 -- install -d -m 700 "/home/$linuxUser/.ssh"
("restrict " + $publicKey) |
    wsl -d Ubuntu-24.04 -- tee -a "/home/$linuxUser/.ssh/authorized_keys" | Out-Null
wsl -d Ubuntu-24.04 -- chmod 600 "/home/$linuxUser/.ssh/authorized_keys"
```

The `restrict` option disables forwarding and other unnecessary SSH features for this key. It does not reduce Docker's actual permissions.

## 6. Configure a loopback-only SSH listener

The SSH service is not exposed to the network. It listens only on `127.0.0.1:2222` inside Ubuntu, and a WSL proxy forwards the Windows connection to it.

For a new Ubuntu distribution, mask the default SSH start paths before installing the server, then install the server and `socat`:

```bash
sudo systemctl mask ssh.service ssh.socket
sudo apt-get install -y openssh-server socat
```

Create `/etc/ssh/sshd_config.d/00-wsl-docker.conf` only after verifying that it does not already exist:

```bash
test ! -e /etc/ssh/sshd_config.d/00-wsl-docker.conf && echo "Safe to create"
```

Then create the configuration:

```bash
sudo tee /etc/ssh/sshd_config.d/00-wsl-docker.conf >/dev/null <<EOF
Port 2222
ListenAddress 127.0.0.1
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
PubkeyAuthentication yes
AllowUsers $(id -un)
AllowTcpForwarding no
AllowAgentForwarding no
X11Forwarding no
EOF
```

Validate it before starting SSH:

```bash
sudo install -d -m 755 /run/sshd
sudo /usr/sbin/sshd -t
sudo /usr/sbin/sshd -T | grep -E \
  '^(port |listenaddress |passwordauthentication |kbdinteractiveauthentication |permitrootlogin |allowusers )'
```

Docker socket access is powerful. Membership in the Ubuntu `docker` group grants root-equivalent control inside that Linux environment. If that is not acceptable, use `sudo docker` instead. For the transparent Windows connection, I added the Ubuntu account to the Docker group:

```bash
sudo usermod -aG docker "$USER"
sudo systemctl unmask ssh.service ssh.socket
sudo systemctl disable --now ssh.socket
sudo systemctl enable --now ssh.service
systemctl is-active ssh.service
systemctl is-enabled ssh.service docker.service
ss -ltn
```

Reopen Ubuntu shells after changing group membership.

## 7. Pin the Windows SSH host

In Windows, find the Ubuntu account and add an SSH alias:

```powershell
wsl -d Ubuntu-24.04 -- id -un
notepad "$env:USERPROFILE\.ssh\config"
```

Replace `<linux-username>` with the account printed by the first command:

```sshconfig
Host wsl-docker
    HostName 127.0.0.1
    Port 2222
    User <linux-username>
    ProxyCommand wsl.exe -d Ubuntu-24.04 -- socat - TCP:127.0.0.1:2222,retry=20,interval=1
    IdentityFile ~/.ssh/wsl_docker_key
    IdentitiesOnly yes
    BatchMode yes
    StrictHostKeyChecking yes
    UserKnownHostsFile ~/.ssh/wsl_docker_known_hosts
```

Create a dedicated known-hosts file containing Ubuntu's ED25519 host key:

```powershell
$known = Join-Path $env:USERPROFILE '.ssh\wsl_docker_known_hosts'
if (Test-Path -LiteralPath $known) {
    throw 'Known-hosts file already exists. Inspect it before changing it.'
}
$hostKey = ((wsl -d Ubuntu-24.04 -u root -- cat /etc/ssh/ssh_host_ed25519_key.pub) |
    Out-String).Trim()
[System.IO.File]::WriteAllText(
    $known, "[127.0.0.1]:2222 $hostKey`n", [System.Text.UTF8Encoding]::new($false)
)

ssh -o ConnectTimeout=30 wsl-docker docker version --format '{{.Server.Version}}'
```

A host-key mismatch should stop the process, not be ignored. Verify that Ubuntu was not reinstalled or that the key did not legitimately change before updating the pinned key.

## 8. Create and select the Docker context

In PowerShell, inspect existing contexts and environment overrides:

```powershell
docker context ls
$env:DOCKER_HOST
$env:DOCKER_CONTEXT
```

Then create and select the WSL context:

```powershell
docker context create wsl-docker --description 'Ubuntu WSL Docker Engine' `
  --docker 'host=ssh://wsl-docker'
docker context use wsl-docker
docker context show
docker version
docker info --format 'OS: {{.OSType}}, architecture: {{.Architecture}}'
docker buildx version
```

This changes the default context for the Windows user. To return to Docker's original local default:

```powershell
docker context use default
```

## 9. Verify an AMD64 build and run

The final test should build and execute a real AMD64 program, not only pull an image:

```powershell
$testDir = Join-Path $env:TEMP ("wsl-docker-test-$([guid]::NewGuid().ToString('N'))")
$tag = "wsl-docker-test:$([guid]::NewGuid().ToString('N'))"
New-Item -ItemType Directory -Path $testDir | Out-Null

@'
FROM alpine:3.22
RUN uname -m | grep x86_64
'@ | Set-Content -LiteralPath (Join-Path $testDir 'Dockerfile') -Encoding ascii

docker build --platform linux/amd64 --tag $tag $testDir
if ($LASTEXITCODE -ne 0) { throw "Build failed. Test files remain in $testDir." }
docker run --rm --platform linux/amd64 $tag uname -m
docker image inspect $tag --format '{{.Os}}/{{.Architecture}}'
docker image rm $tag
Remove-Item -LiteralPath (Join-Path $testDir 'Dockerfile')
Remove-Item -LiteralPath $testDir
```

The build and run should report `x86_64`, and image inspection should report `linux/amd64`. After that, build a real application with:

```powershell
docker build --platform linux/amd64 -t my-app:local C:\path\to\app
docker run --rm --platform linux/amd64 my-app:local
```

On this setup, omitting `--platform` generally builds or runs the engine's native ARM64 architecture.

## 10. Update VS Code and check the result

Restart VS Code completely after installing the CLI or changing the Windows `PATH`. Restart any other long-running Windows application that needs Docker; these applications retain the environment inherited when they started.

In a new Windows terminal inside VS Code:

```powershell
docker context show
docker version
docker info
docker buildx version
```

The context should be `wsl-docker`, and Docker should report a Linux server. Tools running in Windows use `docker.exe`; tools running inside Ubuntu use Ubuntu's Docker CLI and local socket.

## Common problems

- **`docker` is not recognized:** check `winget list --id Docker.DockerCLI --exact --source winget`, verify the user `PATH`, open a new terminal, and restart VS Code.
- **The CLI is present but cannot connect:** run `docker context show`, `ssh -v -o ConnectTimeout=30 wsl-docker docker version`, and `wsl --list --verbose`.
- **`Permission denied (publickey)`:** verify the SSH alias uses the expected key, Ubuntu contains the matching public key in `authorized_keys`, and the key directories have mode `700`/`600`.
- **Docker socket permission denied:** open a new Ubuntu login and confirm `docker` appears in `id -nG`. Do not make the Docker socket world-writable.
- **`exec format error`:** verify QEMU's registration includes the `F` flag and test `docker run --rm --platform linux/amd64 hello-world`.
- **Build succeeds but bind mounts fail:** the Linux engine interprets bind-mount paths inside WSL. A successful build does not prove that every Windows volume-mount workflow is valid.

This was more setup than using Docker Desktop, and it is not quite as convenient for every Docker workflow. It does, however, provide a practical alternative: Docker Engine stays in WSL, Windows applications use the Docker CLI, and AMD64 workloads remain available through explicit platform selection and emulation.

## References

- [Microsoft: Install WSL](https://learn.microsoft.com/windows/wsl/install)
- [Microsoft: Use systemd with WSL](https://learn.microsoft.com/windows/wsl/systemd)
- [Docker: Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Docker: Protect Docker daemon access](https://docs.docker.com/engine/security/protect-access/)
- [Docker: Build multi-platform images](https://docs.docker.com/build/building/multi-platform/)
- [Docker Buildx releases](https://github.com/docker/buildx/releases)

[![BuyMeACoffee](../images/buy_me_a_coffee.png)](https://www.buymeacoffee.com/pdtit)

Cheers!!

/Peter
