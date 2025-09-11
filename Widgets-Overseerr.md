The Overseerr widget displays real-time information from your Overseerr, showing request counts and status for your Plex media server.

<div align="center">
<img width="500" height="300" alt="overseerr" src="https://github.com/user-attachments/assets/755063ac-d98f-449c-aaf3-1acafb647afe" />
</div>

## What it Shows

The widget displays three key metrics in a compact grid layout:

- **Pending**: Number of requests awaiting approval
- **Processing**: Number of approved requests being processed
- **Available**: Number of requests that have been fulfilled and are available in Plex

## Configuration

Add the Overseerr widget to any service in your `config.yml`:

```yaml
services:
  Media:
    - Overseerr:
        icon: "di:overseerr"
        url: "http://192.168.1.100:5055"
        description: "Request Management"
        widgets:
          - type: "overseerr"
            url: "http://192.168.1.100:5055"
            key: "your-overseerr-api-key"
```

### Required Configuration

| Property | Description | Example |
|----------|-------------|---------|
| `type` | Must be `"overseerr"` | `overseerr` |
| `url` | Your Overseerr instance URL | `http://192.168.1.100:5055` |
| `key` | Overseerr API key | `abcd1234-5678-90ef-ghij-klmnopqrstuv` |

### Optional Configuration

| Property | Description | Default | Example |
|----------|-------------|---------|---------|
| `refreshInterval` | Update frequency in milliseconds | `15000` (15 seconds) | `30000` |

## Getting Your Overseerr API Key

1. **Open Overseerr Web Interface**
   - Navigate to your Overseerr instance (e.g., `http://192.168.1.100:5055`)

2. **Login as Admin**
   - Use your administrator account credentials

3. **Go to Settings**
   - Click **Settings** in the left sidebar
   - Select **General** from the settings menu

4. **Find API Key**
   - Scroll down to the **API Key** section
   - Copy the **API Key** value

5. **Add to Configuration**
   - Paste the API key into your `config.yml` file

## URL Configuration

- **Use the base URL**: `http://your-overseerr-ip:5055`
- **Don't include `/api`**: The widget automatically appends API endpoints
- **HTTPS supported**: Use `https://` if you have SSL configured
- **Custom ports**: Include your custom port if different from 5055

## Example Configurations

### Basic Setup
```yaml
widgets:
  - type: "overseerr"
    url: "http://192.168.1.100:5055"
    key: "abcd1234-5678-90ef-ghij-klmnopqrstuv"
```

### With Custom Refresh Rate
```yaml
widgets:
  - type: "overseerr"
    url: "http://192.168.1.100:5055"
    key: "abcd1234-5678-90ef-ghij-klmnopqrstuv"
    refreshInterval: 30000  # 30 seconds
```

### HTTPS with Custom Port
```yaml
widgets:
  - type: "overseerr"
    url: "https://overseerr.yourdomain.com:8443"
    key: "abcd1234-5678-90ef-ghij-klmnopqrstuv"
```

### Behind Reverse Proxy
```yaml
widgets:
  - type: "overseerr"
    url: "https://yourdomain.com/overseerr"
    key: "abcd1234-5678-90ef-ghij-klmnopqrstuv"
```

## Troubleshooting

### Widget Shows Error

**"Authentication failed - check your API key"**
- Verify your API key is correct and complete
- Ensure the API key is copied without extra spaces
- Check that the key hasn't expired or been regenerated

**"Cannot connect to Overseerr - check if service is running"**
- Verify Overseerr is running and accessible
- Check the URL is correct and reachable from YAD
- Ensure no firewall is blocking the connection

**"API endpoint not found - check your URL"**
- Remove `/api` from the URL if present
- Use the base Overseerr URL only
- Verify the port number is correct

### Widget Shows "Loading..." Forever

1. **Check Overseerr API Access**
   - Test API directly: `http://your-overseerr:5055/api/v1/status`
   - Should return JSON with version information

2. **Verify API Key Format**
   ```yaml
   # ✅ Correct format (UUID-style)
   key: "abcd1234-5678-90ef-ghij-klmnopqrstuv"
   
   # ❌ Incorrect - truncated or wrong format
   key: "abcd1234"
   ```

3. **Check Network Connectivity**
   - Ensure YAD can reach Overseerr (same network/Docker network)
   - Test the URL in your browser

### Zero Values Displayed

- **Pending: 0** - No requests awaiting approval
- **Processing: 0** - No requests currently being processed
- **Available: 0** - No fulfilled requests or API connection issue

This may be normal if no requests have been made or all requests are completed.

## Request Status Meanings

### Request States Explained

- **Pending**: New requests waiting for admin approval
- **Processing**: Currently being downloaded/imported
- **Available**: Successfully added to Plex and ready to watch

## API Endpoints Used

The widget queries these Overseerr API v1 endpoints:

- `/api/v1/request/count` - Request counts by status
- `/api/v1/request` - Recent request details
- `/api/v1/status` - Overseerr version and status

## Performance Considerations

- Default refresh interval is 15 seconds (longer than media managers)
- Request data doesn't change as frequently as download speeds
- Increase `refreshInterval` for lower system load
- API calls are lightweight but consider your system resources

## Supported Overseerr Versions

- **Overseerr 1.30+**: Full support with API v1
- **Overseerr 1.25-1.29**: Basic support (some features may be limited)
- **Older versions**: May have limited compatibility