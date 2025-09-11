The Sonarr widget displays real-time information from your Sonarr, including series count, wanted episodes, and download queue status.

<div align="center">
<img width="500" height="300" alt="sonarr" src="https://github.com/user-attachments/assets/b00fbe96-ff37-4a4a-8c95-3151b0a093bb" />
</div>

## What it Shows

The widget displays three key metrics in a compact grid layout:

- **Wanted**: Number of missing/wanted episodes across all monitored series
- **Queue**: Number of episodes currently downloading
- **Series**: Total number of TV series in your library

## Configuration

Add the Sonarr widget to any service in your `config.yml`:

```yaml
services:
  Media:
    - Sonarr:
        icon: "sh:sonarr"
        url: "http://192.168.1.100:8989"
        description: "TV Series Management"
        widgets:
          - type: "sonarr"
            url: "http://192.168.1.100:8989"
            key: "your-sonarr-api-key"
```

### Required Configuration

| Property | Description | Example |
|----------|-------------|---------|
| `type` | Must be `"sonarr"` | `sonarr` |
| `url` | Your Sonarr instance URL | `http://192.168.1.100:8989` |
| `key` | Sonarr API key | `a1b2c3d4e5f6...` |

### Optional Configuration

| Property | Description | Default | Example |
|----------|-------------|---------|---------|
| `refreshInterval` | Update frequency in milliseconds | `10000` (10 seconds) | `30000` |

## Getting Your Sonarr API Key

1. **Open Sonarr Web Interface**
   - Navigate to your Sonarr instance (e.g., `http://192.168.1.100:8989`)

2. **Go to Settings**
   - Click on **Settings** in the top menu
   - Select **General** from the left sidebar

3. **Find API Key**
   - Scroll down to the **Security** section
   - Copy the **API Key** value

4. **Add to Configuration**
   - Paste the API key into your `config.yml` file

## URL Configuration

- **Use the base URL**: `http://your-sonarr-ip:8989`
- **Don't include `/api`**: The widget automatically appends API endpoints
- **HTTPS supported**: Use `https://` if you have SSL configured
- **Custom ports**: Include your custom port if different from 8989

## Example Configurations

### Basic Setup
```yaml
widgets:
  - type: "sonarr"
    url: "http://192.168.1.100:8989"
    key: "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6"
```

### With Custom Refresh Rate
```yaml
widgets:
  - type: "sonarr"
    url: "http://192.168.1.100:8989"
    key: "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6"
    refreshInterval: 30000  # 30 seconds
```

### HTTPS with Custom Port
```yaml
widgets:
  - type: "sonarr"
    url: "https://sonarr.yourdomain.com:8443"
    key: "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6"
```

## Troubleshooting

### Widget Shows Error

**"Authentication failed - check your API key"**
- Verify your API key is correct
- Ensure the API key is copied completely without extra spaces

**"Cannot connect to Sonarr - check if service is running"**
- Verify Sonarr is running and accessible
- Check the URL is correct and reachable from YAD
- Ensure no firewall is blocking the connection

**"API endpoint not found - check your URL"**
- Remove `/api` from the URL if present
- Use the base Sonarr URL only
- Verify the port number is correct

### Widget Shows "Loading..." Forever

1. **Check Sonarr API version compatibility**
   - Widget requires Sonarr v3 API
   - Older Sonarr versions may not be supported

2. **Verify network connectivity**
   - Test the URL in your browser
   - Ensure YAD can reach Sonarr (same network/Docker network)

3. **Check browser console**
   - Open browser developer tools
   - Look for error messages in the console

### Zero Values Displayed

- **Wanted: 0** - All episodes are downloaded or no monitored series
- **Queue: 0** - No active downloads
- **Series: 0** - No series added to Sonarr or API connection issue

## API Endpoints Used

The widget queries these Sonarr API v3 endpoints:

- `/api/v3/series` - Series library information
- `/api/v3/queue/status` - Download queue status
- `/api/v3/calendar` - Upcoming episodes (for future features)