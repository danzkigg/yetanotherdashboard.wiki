The qBittorrent widget displays real-time information from your qBittorrent torrent client, showing download/upload speeds and torrent counts.

<div align="center">
<img width="500" height="300" alt="qbittorrent" src="https://github.com/user-attachments/assets/ad8e90e5-a512-412c-841a-51d5a4dc533a" />
</div>

## What it Shows

The widget displays three key metrics in a compact grid layout:

- **Download Speed**: Current download speed in MB/s
- **Seeding**: Number of torrents currently seeding
- **Leeching**: Number of torrents currently downloading

## Configuration

Add the qBittorrent widget to any service in your `config.yml`:

```yaml
services:
  Downloads:
    - qBittorrent:
        icon: "sh:qbittorrent"
        url: "http://192.168.1.100:8080"
        description: "Torrent Client"
        widgets:
          - type: "qbittorrent"
            url: "http://192.168.1.100:8080"
            username: "admin"
            password: "your-password"
```

### Required Configuration

| Property | Description | Example |
|----------|-------------|---------|
| `type` | Must be `"qbittorrent"` | `qbittorrent` |
| `url` | Your qBittorrent Web UI URL | `http://192.168.1.100:8080` |
| `username` | qBittorrent Web UI username | `admin` |
| `password` | qBittorrent Web UI password | `your-password` |

### Optional Configuration

| Property | Description | Default | Example |
|----------|-------------|---------|---------|
| `refreshInterval` | Update frequency in milliseconds | `5000` (5 seconds) | `10000` |

## Setting Up qBittorrent Web UI

### Enable Web UI

1. **Open qBittorrent Application**
   - Launch qBittorrent on your system

2. **Go to Preferences**
   - Click **Tools** → **Preferences** (or **Options** on Windows)

3. **Enable Web UI**
   - Select **Web UI** from the left sidebar
   - Check **Enable the Web User Interface (Remote control)**

4. **Configure Access**
   - **Port**: Default is `8080` (change if needed)
   - **Authentication**: Leave enabled for security
   - **Username**: Set a username (default is often `admin`)
   - **Password**: Set a strong password

5. **Save Settings**
   - Click **OK** to apply changes
   - Restart qBittorrent if prompted

### Test Web UI Access

1. **Open Browser**
   - Navigate to `http://your-server-ip:8080`

2. **Login**
   - Enter your username and password
   - You should see the qBittorrent web interface

## URL Configuration

- **Use the Web UI URL**: `http://your-qbittorrent-ip:8080`
- **Include the port**: Default is `8080`, use your configured port
- **HTTPS supported**: Use `https://` if you have SSL configured
- **No trailing paths**: Use base URL only, not `/api` or other paths

## Example Configurations

### Basic Setup
```yaml
widgets:
  - type: "qbittorrent"
    url: "http://192.168.1.100:8080"
    username: "admin"
    password: "mypassword123"
```

### Custom Port
```yaml
widgets:
  - type: "qbittorrent"
    url: "http://192.168.1.100:9090"
    username: "admin"
    password: "mypassword123"
```

### With Custom Refresh Rate
```yaml
widgets:
  - type: "qbittorrent"
    url: "http://192.168.1.100:8080"
    username: "admin"
    password: "mypassword123"
    refreshInterval: 3000  # 3 seconds for more frequent updates
```

### HTTPS Setup
```yaml
widgets:
  - type: "qbittorrent"
    url: "https://qbittorrent.yourdomain.com:8080"
    username: "admin"
    password: "mypassword123"
```

### Behind Reverse Proxy
```yaml
widgets:
  - type: "qbittorrent"
    url: "https://yourdomain.com/qbittorrent"
    username: "admin"
    password: "mypassword123"
```

## Troubleshooting

### Widget Shows Error

**"Authentication failed - check username and password"**
- Verify your Web UI username and password are correct
- Ensure Web UI authentication is enabled in qBittorrent settings
- Try logging in through the web interface directly

**"Cannot connect to qBittorrent - check if service is running"**
- Verify qBittorrent is running and Web UI is enabled
- Check the URL and port are correct
- Ensure no firewall is blocking the connection
- Test access to the Web UI in your browser

**"Session expired - authentication required"**
- Temporary session issue, should resolve on next refresh
- Check if qBittorrent restarted recently
- Verify Web UI settings haven't changed

### Widget Shows "Loading..." Forever

1. **Check Web UI Access**
   - Test URL in browser: `http://your-qbittorrent:8080`
   - Should show qBittorrent login page

2. **Verify Credentials**
   - Ensure username/password work in the web interface
   - Check for typos in configuration

3. **Check qBittorrent Settings**
   - Ensure Web UI is enabled
   - Verify port number is correct
   - Check if IP restrictions are configured

### Zero Values Displayed

- **Download Speed: 0.0** - No active downloads
- **Seeding: 0** - No torrents seeding
- **Leeching: 0** - No active downloads

This is normal when qBittorrent isn't actively transferring data.

## Security Considerations

### Web UI Security

1. **Strong Password**
   - Use a strong, unique password for the Web UI
   - Don't use default credentials

2. **IP Restrictions**
   - Consider restricting Web UI access by IP
   - Configure in qBittorrent Web UI settings

3. **HTTPS**
   - Use HTTPS when possible, especially over public networks
   - Configure SSL in reverse proxy setup

4. **Network Isolation**
   - Keep qBittorrent on isolated network segment when possible
   - Use VPN for torrent traffic

## API Endpoints Used

The widget uses these qBittorrent Web API v2 endpoints:

- `/api/v2/auth/login` - Authentication
- `/api/v2/transfer/info` - Download/upload speeds
- `/api/v2/torrents/info` - Torrent list and states

## Performance Considerations

- Default refresh interval is 5 seconds for responsive updates
- Speed data is accurate and updates in real-time
- Sessions are maintained between requests to avoid re-authentication
- Consider network impact when setting very short refresh intervals

## Supported qBittorrent Versions

- **qBittorrent 4.1+**: Full support with Web API v2
- **qBittorrent 4.0.x**: Partial support (some features may be limited)
- **qBittorrent 3.x**: Not supported (legacy version)