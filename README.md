# Docker Mailpit

A Docker configuration for running Mailpit, a mail testing server for development environments.

## Overview

[Mailpit](https://github.com/axllent/mailpit) is a tool for testing email functionality in development environments. It captures emails sent from your application without actually sending them, and provides a web UI to view them.

## Features

- SMTP server with web-based email viewer
- View sent emails in your browser
- Emails are not actually sent (perfect for development)
- Search, view, and delete emails

## Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd docker_mailpit
```

2. Create environment file (optional):
```bash
cp .env.example .env
```

Edit the `.env` file as needed.

3. Start with Docker Compose:
```bash
docker-compose up -d
```

## Usage

### Web UI

Access the web interface at:
```
http://localhost:19980
```

### SMTP Server

Configure your application's SMTP settings:
- Host: `localhost`
- Port: `19925`
- Authentication: Any (accepts all authentication)

## Configuration

### Ports

- `19925`: SMTP port (for sending emails)
- `19980`: Web UI port

### Environment Variables

| Variable | Description | Default Value |
|----------|-------------|---------------|
| `TZ` | Timezone | `Asia/Tokyo` |
| `MP_MAX_MESSAGES` | Maximum number of messages to store | `5000` |
| `MP_DATABASE` | Database file path | `/data/mailpit.db` |
| `MP_SMTP_AUTH_ACCEPT_ANY` | Accept any authentication | `1` |
| `MP_SMTP_AUTH_ALLOW_INSECURE` | Allow insecure authentication | `1` |
| `VIRTUAL_HOST` | Virtual host name | `mailpit.localhost` |
| `VIRTUAL_PORT` | Virtual port | `8025` |

## Data Persistence

Email data is stored in the `./mailpit` directory.

## License

MIT License - see [LICENSE](LICENSE) for details.
