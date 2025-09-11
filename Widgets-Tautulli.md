The Tautulli widget displays real-time information from your Plex server, showing currently active streaming sessions with detailed playback information.

<div align="center">
<img width="500" height="700" alt="plex" src="https://github.com/user-attachments/assets/a6772fae-f0c5-4c3a-9e6d-55502c3dee9e" />
</div>

## What it Shows

The widget displays active Plex streaming sessions with:

- **Currently Streaming Content**: Movie or TV show titles with season/episode info
- **User Information**: Username or friendly name
- **Playback Progress**: Current position and total duration with progress bar
- **Media Posters**: Artwork for currently playing content
- **Session Navigation**: Swipe or click through multiple active streams

## Configuration

Add the Tautulli widget to any service in your `config.yml`:

```yaml
services:
  Media:
    - Plex:
        icon: "sh:plex"
        url: "http://192.168.1.100:32400"
        description: "Plex Analytics"
        widgets:
          - type: "tautulli"
            url: "http://192.168.1.100:8181"
            key: "your-tautulli-api-key"
```

### Required Configuration

| Property | Description | Example |
|----------|-------------|---------|
| `type` | Must be `"tautulli"` | `tautulli` |
| `url` | Your Tautulli instance URL | `http://192.168.1.100:8181` |
| `key` | Tautulli API key | `abc123def456...` |

### Optional Configuration

| Property | Description | Default | Example |
|----------|-------------|---------|---------|
| `refreshInterval` | Update frequency in milliseconds | `5000` (5 seconds) | `10000` |

## Getting Your Tautulli API Key

1. **Open Tautulli Web Interface**
   - Navigate to your Tautulli instance (e.g., `http://192.168.1.100:8181`)

2. **Go to Settings**
   - Click on **Settings** (gear icon) in the top menu
   - Select **Web Interface** from the left sidebar

3. **Find API Key**
   - Scroll down to the **API** section
   - Copy the **API Key** value

4. **Enable API (if needed)**
   - Ensure **Enable API** is checked
   - Save settings if you made changes

5. **Add to Configuration**
   - Paste the API key into your `config.yml` file

## URL Configuration

- **Use the base URL**: `http://your-tautulli-ip:8181`
- **Don't include `/api`**: The widget automatically constructs API endpoints
- **HTTPS supported**: Use `https://` if you have SSL configured
- **Custom ports**: Include your custom port if different from 8181

## Example Configurations

### Basic Setup
```yaml
widgets:
  - type: "tautulli"
    url: "http://192.168.1.100:8181"
    key: "abc123def456ghi789jkl012mno345pqr"
```

### With Custom Refresh Rate
```yaml
widgets:
  - type: "tautulli"
    url: "http://192.168.1.100:8181"
    key: "abc123def456ghi789jkl012mno345pqr"
    refreshInterval: 3000  # 3 seconds for more real-time updates
```

### HTTPS with Custom Port
```yaml
widgets:
  - type: "tautulli"
    url: "https://tautulli.yourdomain.com:8443"
    key: "abc123def456ghi789jkl012mno345pqr"
```

### Behind Reverse Proxy
```yaml
widgets:
  - type: "tautulli"
    url: "https://yourdomain.com/tautulli"
    key: "abc123def456ghi789jkl012mno345pqr"
```

## Widget Features

### Session Display
- **Movie Sessions**: Shows movie title and poster
- **TV Show Sessions**: Displays show name with season/episode (e.g., "The Office S02E05")
- **Progress Tracking**: Visual progress bar and time remaining
- **User Details**: Username / Friendly name

### Navigation
- **Multiple Sessions**: Navigate between active streams
- **Touch Support**: Swipe left/right on mobile devices
- **Session Indicators**: Dots showing current session and total count

### Real-time Updates
- **Live Progress**: Progress bars update in real-time
- **Session Changes**: New sessions appear automatically
- **State Monitoring**: Shows play/pause/buffer states

## Troubleshooting

### Widget Shows Error

**"Authentication failed - check your API key"**
- Verify your API key is correct and complete
- Ensure API is enabled in Tautulli Web Interface settings
- Check for extra spaces when copying the key

**"Cannot connect to Tautulli"**
- Verify Tautulli is running and accessible
- Check the URL is correct and reachable from YAD
- Test the URL in your browser
- Ensure no firewall is blocking the connection

**"API endpoint not found"**
- Remove `/api` from the URL if present
- Use only the base Tautulli URL
- Verify the port number is correct

### Widget Shows "Loading..." Forever

1. **Check Tautulli API Access**
   - Test API directly: `http://your-tautulli:8181/api/v2?apikey=YOUR_KEY&cmd=get_activity`
   - Should return JSON with session data

2. **Verify API Settings**
   - Ensure API is enabled in Tautulli settings
   - Check if API access is restricted by IP

3. **Network Connectivity**
   - Ensure YAD can reach Tautulli (same network/Docker network)
   - Check browser console for error messages

### No Sessions Displayed

- **No Active Streams**: Widget is working correctly - no one is currently watching
- **Plex Connection**: Ensure Tautulli is properly connected to your Plex server
- **API Permissions**: Verify API key has access to activity data

## API Endpoints Used

The widget queries this Tautulli API v2 endpoint:

- `/api/v2?cmd=get_activity` - Current Plex streaming activity
- `/api/v2?cmd=pms_image_proxy` - Poster images / Media artwork

## Display Information

### Session Data Shown
- **Title**: Movie name or TV show with episode info
- **User**: Plex username
- **Progress**: Current position / total duration
- **State**: Playing, paused, or buffering
- **Poster**: Movie/show artwork

### Progress Bar
- Visual representation of playback progress
- Updates in real-time during playback

## Performance Considerations

- Default refresh interval is 5 seconds for near real-time updates
- Shorter intervals provide more responsive progress tracking
- Poster images are cached by Tautulli to reduce bandwidth
- Consider network impact when setting very short refresh intervals

## Privacy Considerations

- Widget displays what users are currently watching
- Shows usernames and device information
- Consider dashboard placement in shared/public areas
- Data is only displayed, not stored by YAD