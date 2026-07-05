# Configuration

## Environment Variables

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `PORT` | Server port | 3000 | No |
| `NODE_ENV` | Environment mode | development | No |
| `API_KEY` | API key for external service | - | Yes |
| `DATABASE_URL` | Database connection string | - | Yes |

## Configuration File

Create a `.env` file in the root directory:

```env
PORT=3000
NODE_ENV=development
API_KEY=your_api_key_here
DATABASE_URL=mongodb://localhost:27017/real-chat
```

## Advanced Settings

### Custom Paths

You can customize various paths by setting these environment variables:

- `UPLOAD_DIR`: Directory for file uploads (default: `./uploads`)
- `LOG_DIR`: Directory for log files (default: `./logs`)
- `TEMP_DIR`: Directory for temporary files (default: `./temp`)

### Security Settings

- `JWT_SECRET`: Secret key for JWT token generation
- `SESSION_SECRET`: Secret key for session management
- `RATE_LIMIT`: Rate limiting threshold (requests per minute)

## Example Production Configuration

```env
NODE_ENV=production
PORT=8080
API_KEY=${API_KEY_SECRET}
DATABASE_URL=${DATABASE_URL_SECRET}
JWT_SECRET=${JWT_SECRET_KEY}
SESSION_SECRET=${SESSION_SECRET_KEY}
RATE_LIMIT=1000
UPLOAD_DIR=/var/www/uploads
LOG_DIR=/var/log/real-chat
```