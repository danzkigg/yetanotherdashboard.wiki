The Radarr widget displays real-time information from your Radarr, including movie count, wanted movies, and download queue status.

<div align="center">
<img width="500" height="300" alt="radarr" src="https://github.com/user-attachments/assets/00e39c21-2f5d-442f-87d7-24170e14779a" />
</div>

## What it Shows

The widget displays three key metrics in a compact grid layout:

- **Wanted**: Number of missing/wanted movies
- **Queue**: Number of movies currently downloading
- **Movies**: Total number of movies in your library

## Configuration

Add the Radarr widget to any service in your `config.yml`:

```yaml
services:
  Media:
    - Radarr:
        icon: "sh:radarr"
        url: "http://192.168.1.100:7878"
        description: "Movie Management"
        widgets:
          - type: "radarr"
            url: "http://192.168.1.100:7878"
            key: "your-radarr-api-key"
```

### Required Configuration

| Property | Description | Example |
|----------|-------------|---------|
| `type` | Must be `"radarr"` | `radarr` |
| `url` | Your Radarr instance URL | `http://192.168.1.100:7878` |
| `key` | Radarr API key | `a1b2c3d4e5f6...` |

### Optional Configuration

| Property | Description | Default | Example |
|----------|-------------|---------|---------|
| `refreshInterval` | Update frequency in milliseconds | `10000` (10 seconds) | `30000` |

## Getting Your Radarr API Key

1. **Open Radarr Web Interface**
   - Navigate to your Radarr instance (e.g., `http://192.168.1.100:7878`)

2. **Go to Settings**
   - Click on **Settings** in the top menu
   - Select **General** from the left sidebar

3. **Find API Key**
   - Scroll down to the **Security** section
   - Copy the **API Key** value

4. **Add to Configuration**
   - Paste the API key into your `config.yml` file

## URL Configuration

- **Use the base URL**: `http://your-radarr-ip:7878`
- **Don't include `/api`**: The widget automatically appends API endpoints
- **HTTPS supported**: Use `https://` if you have SSL configured
- **Custom ports**: Include your custom port if different from 7878

## Example Configurations

### Basic Setup
```yaml
widgets:
  - type: "radarr"
    url: "http://192.168.1.100:7878"
    key: "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6"
```

### With Custom Refresh Rate
```yaml
widgets:
  - type: "radarr"
    url: "http://192.168.1.100:7878"
    key: "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6"
    refreshInterval: 30000  # 30 seconds
```

### HTTPS with Custom Port
```yaml
widgets:
  - type: "radarr"
    url: "https://radarr.yourdomain.com:8443"
    key: "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6"
```

### Behind Reverse Proxy
```yaml
widgets:
  - type: "radarr"
    url: "https://yourdomain.com/radarr"
    key: "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6"
```

## Troubleshooting

### Widget Shows Error

**"Authentication failed - check your API key"**
- Verify your API key is correct
- Ensure the API key is copied completely without extra spaces

**"Cannot connect to Radarr - check if service is running"**
- Verify Radarr is running and accessible
- Check the URL is correct and reachable from YAD
- Ensure no firewall is blocking the connection

**"API endpoint not found - check your URL"**
- Remove `/api` from the URL if present
- Use the base Radarr URL only
- Verify the port number is correct

### Widget Shows "Loading..." Forever

1. **Check Radarr API version compatibility**
   - Widget requires Radarr v3 API
   - Older Radarr versions may not be supported

2. **Verify network connectivity**
   - Test the URL in your browser
   - Ensure YAD can reach Radarr (same network/Docker network)

3. **Check browser console**
   - Open browser developer tools
   - Look for error messages in the console

### Zero Values Displayed

- **Wanted: 0** - All movies are downloaded or no monitored movies
- **Queue: 0** - No active downloads
- **Movies: 0** - No movies added to Radarr or API connection issue

## API Endpoints Used

The widget queries these Radarr API v3 endpoints:

- `/api/v3/movie` - Movie library information
- `/api/v3/wanted/missing` - Missing/wanted movies
- `/api/v3/queue/status` - Download queue status
- `/api/v3/calendar` - Upcoming releases (for future features)

## Performance Considerations

- Default refresh interval is 10 seconds
- Increase `refreshInterval` for slower systems or to reduce API calls
- Radarr API calls are lightweight but consider your system load
- Widget caches data between refreshes to minimize API impact