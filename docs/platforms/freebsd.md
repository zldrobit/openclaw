---
summary: "FreeBSD installation and configuration"
read_when:
  - Setting up OpenClaw on FreeBSD
  - Configuring the Gateway service on FreeBSD
title: "FreeBSD"
---

# FreeBSD

OpenClaw supports FreeBSD as a first-class platform. The Gateway runs as a system rc.d service using FreeBSD's native `daemon(8)` utility.

## Requirements

- FreeBSD 13.0 or later
- Node.js 22 or later
- The `daemon` utility (included in base system)

## Installation

### Install Node.js

```sh
pkg install node
```

Or using ports:

```sh
cd /usr/ports/www/node && make install clean
```

### Install OpenClaw

```sh
npm install -g openclaw
```

## Gateway Service

### Install the Service

Use the built-in wizard:

```sh
openclaw onboard --install-daemon
```

Or install directly:

```sh
openclaw gateway install
```

The service script is installed to `/usr/local/etc/rc.d/openclaw_gateway`.

### Service Management

Control the service using the rc.d script directly:

```sh
# Start the service
service openclaw_gateway start

# Stop the service
service openclaw_gateway stop

# Restart the service
service openclaw_gateway restart

# Check service status
service openclaw_gateway status
```

Or use the OpenClaw CLI:

```sh
openclaw gateway stop
openclaw gateway restart
```

### Service Files

The Gateway service creates the following files:

| Path | Description |
|------|-------------|
| `/usr/local/etc/rc.d/openclaw_gateway` | rc.d service script |
| `/usr/local/etc/openclaw_gateway.env` | Environment variables |
| `/var/run/openclaw_gateway.pid` | PID file |
| `/var/log/openclaw_gateway.log` | Service log |

### View Logs

```sh
tail -f /var/log/openclaw_gateway.log
```

## Native Dependencies

OpenClaw uses some native Node.js modules that need to compile on FreeBSD:

### Sharp (Image Processing)

Sharp requires libvips. Install it first:

```sh
pkg install libvips
```

If prebuilt binaries aren't available, rebuild sharp:

```sh
npm rebuild sharp --build-from-source
```

### sqlite-vec

May require compilation. Install build dependencies:

```sh
pkg install gmake llvm
```

## Troubleshooting

### daemon(8) Not Found

The `daemon` utility should be in `/usr/sbin/daemon` on FreeBSD. If missing, ensure you're running a complete FreeBSD installation.

### Service Fails to Start

1. Check the log file: `tail /var/log/openclaw_gateway.log`
2. Verify Node.js is in PATH: `which node`
3. Ensure the working directory exists

### Permission Denied

Ensure the rc.d script is executable:

```sh
chmod +x /usr/local/etc/rc.d/openclaw_gateway
```

### Multiple Profiles

To run multiple gateway instances with different profiles:

```sh
# Create a profile
openclaw config set --profile work discord.token "your-token"

# Install the profile service
OPENCLAW_PROFILE=work openclaw gateway install

# Service will be at: /usr/local/etc/rc.d/openclaw_gateway_work
```

## Autostart on Boot

Add the service to `/etc/rc.conf` to enable on boot. The rc.d script's `load_rc_config $name` command automatically reads these variables:

```sh
# Enable OpenClaw Gateway
sysrc openclaw_gateway_enable=YES

# For multiple profiles, use the profile name
sysrc openclaw_gateway_work_enable=YES
```
