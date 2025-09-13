The Tailscale widget displays real-time information from your Tailscale network, showing device status and connectivity across your tailnet.

<div align="center">
<img width="596" height="358" alt="tailscale" src="https://github.com/user-attachments/assets/44e7e393-faaf-4f87-8deb-0814de3aa246" />
</div>


## What it Shows

The widget displays three key metrics in a compact grid layout:

- **Online**: Number of devices currently connected to the tailnet
- **Offline**: Number of devices that are offline
- **Total**: Total number of devices in your tailnet

## Configuration

Add the Tailscale widget to any service in your `config.yml`:

```yaml
services:
  Network:
    - Tailscale:
        icon: "si:tailscale"
        url: "https://tailscale.com"
        description: "VPN Network"
        widgets:
          - type: "tailscale"
            apiKey: "your-tailscale-api-key"
            tailnet: "your-tailnet-name"
```

### Required Configuration

| Property | Description | Example |
|----------|-------------|---------|
| `type` | Must be `"tailscale"` | `tailscale` |
| `apiKey` | Tailscale API key | `tskey-api-xyz123...` |
| `tailnet` | Your tailnet name | `example.com` or `user@domain.com` |

### Optional Configuration

| Property | Description | Default | Example |
|----------|-------------|---------|---------|
| `refreshInterval` | Update frequency in milliseconds | `30000` (30 seconds) | `60000` |

## Getting Your Tailscale API Key

### Step 1: Access Tailscale Admin Console

1. **Login to Tailscale**
   - Go to [https://login.tailscale.com/admin](https://login.tailscale.com/admin)
   - Sign in with your Tailscale account

2. **Navigate to Settings**
   - Click **Settings** in the left sidebar
   - Select **Keys** from the settings menu

### Step 2: Create API Key

1. **Generate API Key**
   - Click **Generate API key**
   - Enter a description (e.g., "YAD Dashboard")

2. **Set Expiration (Optional)**
   - Choose expiration time (90 days default, or custom)
   - For dashboard monitoring, longer expiration is preferred

3. **Copy API Key**
   - Copy the generated API key (starts with `tskey-api-`)
   - Store securely - it won't be shown again

### Step 3: Find Your Tailnet Name

How to find your Tailnet name:

1. **From Admin Console URL**
   - In the admin console, go to the DNS page
   - The Tailnet name will be displayed at the top of the page

## URL Configuration

**Note**: The Tailscale widget doesn't use a URL field for API access since it connects directly to Tailscale's cloud API. However, you can set a URL for the service card (e.g., link to admin console).

```yaml
# Optional: Link to Tailscale admin console
url: "https://login.tailscale.com/admin"
```

## Example Configurations

### Basic Setup (Personal Account)
```yaml
widgets:
  - type: "tailscale"
    apiKey: "tskey-api-xyz123abc456def..."
    tailnet: "user@gmail.com"
```

### Organization Account
```yaml
widgets:
  - type: "tailscale"
    apiKey: "tskey-api-xyz123abc456def..."
    tailnet: "company.com"
```

### With Custom Refresh Rate
```yaml
widgets:
  - type: "tailscale"
    apiKey: "tskey-api-xyz123abc456def..."
    tailnet: "user@gmail.com"
    refreshInterval: 60000  # 1 minute
```

### Complete Service Configuration
```yaml
services:
  Network:
    - Tailscale:
        icon: "si:tailscale"
        url: "https://login.tailscale.com/admin"
        description: "VPN Network"
        widgets:
          - type: "tailscale"
            apiKey: "tskey-api-xyz123abc456def..."
            tailnet: "company.com"
```

## Troubleshooting

### Widget Shows Error

**"Authentication failed - check your API key"**
- Verify the API key is correct and complete
- Ensure the API key hasn't expired
- Check that the key starts with `tskey-api-`

**"Access forbidden - check API key permissions"**
- Verify the API key has read access to devices
- Try regenerating the API key with appropriate permissions
- Check if your account has access to the tailnet

**"API endpoint not found - check your tailnet name"**
- Verify the tailnet name is correct
- Check for typos in the tailnet name
- Ensure you're using the correct format (email or domain)

**"Cannot connect to Tailscale API - check internet connection"**
- Verify internet connectivity from YAD server
- Check if firewall is blocking outbound HTTPS connections
- Ensure DNS resolution is working

### Widget Shows "Loading..." Forever

1. **Test API Access**
   - Try accessing the Tailscale admin console manually
   - Verify your account has access to the specified tailnet

### Zero Values Displayed

- **Online: 0** - All devices are offline (check device connections)
- **Offline: 0** - All devices are online (normal if everyone's connected)
- **Total: 0** - No devices in tailnet or API permission issue

## Security Considerations

### Network Security

- Tailscale API uses HTTPS by default
- API keys are transmitted securely

## API Endpoints Used

The widget queries these Tailscale API endpoints:

- `https://api.tailscale.com/api/v2/tailnet/{tailnet}/devices` - Device information and status

## Performance Considerations

- Default refresh interval is 30 seconds
- Tailscale API has rate limits (check current limits in documentation)
- Device status doesn't change frequently, so longer intervals are acceptable
- Consider increasing `refreshInterval` to reduce API calls

## Device Status Detection

### Online/Offline Logic
- **Online**: Device has connected within the last 5 minutes
- **Offline**: Device hasn't been seen for more than 5 minutes
- **Status Updates**: Based on last seen timestamp from API

### Device Information
The widget processes these device properties:
- **Name**: Device hostname
- **User**: Device owner
- **Last Seen**: Timestamp of last connection
- **Addresses**: Tailscale IP addresses
- **OS**: Operating system type

## Supported Tailscale Plans

- **Personal**: Full support for personal tailnets
- **Team**: Full support for team tailnets
- **Business**: Full support for business tailnets
- **Enterprise**: Full support with potential for extended features

## Multiple Tailnets

For users with access to multiple tailnets:

```yaml
services:
  Network:
    - Personal Tailscale:
        icon: "si:tailscale"
        url: "https://login.tailscale.com/admin"
        description: "Personal VPN"
        widgets:
          - type: "tailscale"
            apiKey: "tskey-api-personal123..."
            tailnet: "user@gmail.com"
    
    - Work Tailscale:
        icon: "si:tailscale"
        url: "https://login.tailscale.com/admin"
        description: "Work VPN"
        widgets:
          - type: "tailscale"
            apiKey: "tskey-api-work456..."
            tailnet: "company.com"
```

This allows monitoring multiple tailnets from a single dashboard.

## Privacy Considerations

- Widget displays device counts, not specific device information
- No personal data or device details are shown in the widget
- Device names and user information are processed but not displayed
- Consider dashboard placement if device counts might be sensitive