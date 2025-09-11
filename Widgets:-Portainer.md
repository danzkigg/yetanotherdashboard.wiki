The Portainer widget displays real-time information from your Portainer platform, showing container statistics.

<div align="center">

<img width="542" height="286" alt="portainer" src="https://github.com/user-attachments/assets/882dae4d-6f6f-4cca-9806-6ca464735169" />

</div>

## What it Shows

The widget displays three key metrics in a compact grid layout:

- **Running**: Number of containers currently running
- **Stopped**: Number of stopped containers  
- **Total**: Total number of containers

## Configuration

Add the Portainer widget to any service in your `config.yml`:

```yaml
services:
  Infrastructure:
    - Portainer:
        icon: "di:portainer"
        url: "http://192.168.1.100:9000"
        description: "Container Management"
        widgets:
          - type: "portainer"
            url: "http://192.168.1.100:9000"
            token: "your-portainer-api-token"
            endpointId: 1  # Optional: specific endpoint
```

### Required Configuration

| Property | Description | Example |
|----------|-------------|---------|
| `type` | Must be `"portainer"` | `portainer` |
| `url` | Your Portainer instance URL | `http://192.168.1.100:9000` |
| `token` | Portainer API access token | `ptr_1234567890abcdef...` |

### Optional Configuration

| Property | Description | Default | Example |
|----------|-------------|---------|---------|
| `endpointId` | Specific Docker endpoint ID | `1` | `2` |
| `refreshInterval` | Update frequency in milliseconds | `10000` (10 seconds) | `15000` |

## Getting Your Portainer API Token

1. **Login to Portainer Web Interface**
   - Navigate to your Portainer instance

2. **Go to User Settings**
   - Click on your username (top right)
   - Select **My account**

3. **Create Access Token**
   - Scroll down to **Access tokens** section
   - Click **+ Add access token**
   - Enter a description (e.g., "YAD Dashboard")
   - Click **Create access token**

4. **Copy Token**
   - Copy the generated token (starts with `ptr_`)
   - Store securely - it won't be shown again

## Finding Your Endpoint ID

### From Portainer UI
1. **Go to Environments**
   - Click **Environments** in the left sidebar

2. **View Environment List**
   - Your endpoint ID is shown in the environments list
   - Local Docker environment is usually ID `1`

### Default Behavior
- If you omit `endpointId`, the widget defaults to endpoint `1`
- Most single-instance setups use endpoint `1`

## URL Configuration

- **Use the base URL**: `http://your-portainer-ip:9000`
- **Include protocol**: Always use `http://` or `https://`
- **No trailing slash**: Don't include `/` at the end
- **Custom ports**: Include port if not standard (9000)

## Example Configurations

### Basic Setup (Single Docker Instance)
```yaml
widgets:
  - type: "portainer"
    url: "http://192.168.1.100:9000"
    token: "ptr_1234567890abcdef..."
```

### Specific Endpoint
```yaml
widgets:
  - type: "portainer"
    url: "http://192.168.1.100:9000"
    token: "ptr_1234567890abcdef..."
    endpointId: 2
```

### Custom Refresh Rate
```yaml
widgets:
  - type: "portainer"
    url: "http://192.168.1.100:9000"
    token: "ptr_1234567890abcdef..."
    refreshInterval: 15000  # 15 seconds
```

### HTTPS Setup
```yaml
widgets:
  - type: "portainer"
    url: "https://portainer.yourdomain.com"
    token: "ptr_1234567890abcdef..."
```

### Custom Port
```yaml
widgets:
  - type: "portainer"
    url: "http://192.168.1.100:8000"
    token: "ptr_1234567890abcdef..."
```

### Multi-Environment Setup

```yaml
services:
  Infrastructure:
    - Local Docker:
        icon: "si:docker"
        url: "http://portainer.local:9000"
        description: "Local Containers"
        widgets:
          - type: "portainer"
            url: "http://portainer.local:9000"
            token: "ptr_local_token..."
            endpointId: 1
    
    - Production Docker:
        icon: "si:docker"
        url: "http://portainer.local:9000"
        description: "Production Containers"
        widgets:
          - type: "portainer"
            url: "http://portainer.local:9000"
            token: "ptr_prod_token..."
            endpointId: 2
```

## Troubleshooting

### Widget Shows Error

**"Authentication failed - check your API token"**
- Verify the API token is correct and complete
- Ensure token hasn't expired (for JWT tokens)
- Check token permissions

**"Access forbidden - check API token permissions"**
- Token needs appropriate permissions
- Try creating a new token with full access
- Verify user account has proper privileges

**"Cannot connect to Portainer - check if service is running"**
- Verify Portainer is running and accessible
- Check URL and port are correct
- Ensure no firewall blocking the connection

**"API endpoint not found - check your URL and endpoint ID"**
- Verify the endpoint ID exists
- Check if endpoint is online
- Confirm Portainer URL is correct

### Widget Shows "Loading..." Forever

1. **Check Portainer API Access**
   - Test URL in browser: `http://your-portainer:9000`
   - Should show Portainer login page

2. **Verify Token Format**
   ```yaml
   # ✅ Correct format (access token)
   token: "ptr_1234567890abcdef..."
   
   # ✅ Correct format (JWT)
   token: "eyJhbGciOiJIUzI1NiIs..."
   ```

3. **Check Endpoint Status**
   - Ensure Docker endpoint is online in Portainer
   - Verify endpoint ID is correct

### Zero Values Displayed

- **Running: 0** - No containers running (may be normal)
- **Stopped: 0** - No stopped containers (may be normal)
- **Total: 0** - No containers deployed (may be normal)

## API Endpoints Used

The widget queries these Portainer API endpoints:

- `/api/endpoints/{id}/docker/containers/json` - Container information
- `/api/stacks` - Docker Compose stack information
- `/api/endpoints/{id}` - Endpoint details and status

## Performance Considerations

- Default refresh interval is 10 seconds
- Container data can be large with many containers
- Consider increasing `refreshInterval` for systems with many containers
- API calls are optimized to fetch only necessary data

## Supported Portainer Versions

- **Portainer CE 2.9+**: Full support
- **Portainer EE 2.9+**: Full support
- **Portainer 2.0-2.8**: Basic support (some features may be limited)
- **Portainer 1.x**: Not supported (legacy version)