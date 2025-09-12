The Proxmox widget displays real-time information from your Proxmox VE cluster, showing node status, virtual machines, and LXC container counts.

<div align="center">

<img width="543" height="293" alt="proxmox" src="https://github.com/user-attachments/assets/367c6977-96bc-4a75-bcb4-1e2db84b5387" />

</div>

## What it Shows

The widget displays three key metrics in a compact grid layout:

- **Nodes**: Active/total cluster nodes with warning indicator for inactive nodes
- **VMs**: Running/total virtual machines
- **LXC**: Running/total LXC containers

## Configuration

Add the Proxmox widget to your `config.yml`:

```yaml
services:
  Infrastructure:
    - Proxmox:
        icon: "di:proxmox"
        url: "https://192.168.1.10:8006"
        description: "Hypervisor Management"
        widgets:
          - type: "proxmox"
            url: "https://192.168.1.10:8006"
            token: "USER@REALM!TOKENID=uuid-string"
```

### Required Configuration

| Property | Description | Example |
|----------|-------------|---------|
| `type` | Must be `"proxmox"` | `proxmox` |
| `url` | Your Proxmox VE URL | `https://192.168.1.10:8006` |
| `token` | Proxmox API token | `USER@REALM!TOKENID=uuid-string` |

### Optional Configuration

| Property | Description | Default | Example |
|----------|-------------|---------|---------|
| `skipTLSVerify` | Skip SSL certificate verification | `false` | `true` |
| `refreshInterval` | Update frequency in milliseconds | `15000` (15 seconds) | `30000` |

## Creating a Proxmox API Token

### Step 1: Create API Token User (Recommended)

1. **Login to Proxmox Web Interface**
   - Navigate to your Proxmox VE instance

2. **Go to Datacenter → Permissions → Users**
   - Click **Add** to create a new user
   - **User name**: `monitoring` (or your preferred name)
   - **Realm**: `pve` (Proxmox VE authentication)
   - **Enabled**: Checked
   - **Comment**: "YAD Dashboard monitoring user"
   - Click **Add**

3. **Assign Permissions**
   - Go to **Datacenter → Permissions**
   - Click **Add** → **User Permission**
   - **Path**: `/` (root path for full access)
   - **User**: Select your monitoring user
   - **Role**: `PVEAuditor` (read-only access)
   - Click **Add**

### Step 2: Create API Token

1. **Go to Datacenter → Permissions → API Tokens**
   - Click **Add**

2. **Configure Token**
   - **User**: Select your monitoring user (e.g., `monitoring@pve`)
   - **Token ID**: `dashboard` (or your preferred name)
   - **Privilege Separation**: **Unchecked** (inherit user permissions)
   - **Comment**: "YAD Dashboard API access"
   - Click **Add**

3. **Copy Token Information**
   - Copy the **Token ID** and **Secret**
   - Format: `USER@REALM!TOKENID=SECRET`
   - Example: `monitoring@pve!dashboard=12345678-90ab-cdef-1234-567890abcdef`

### Alternative: Use Existing User

You can also create a token for an existing user (like `root@pam`), but creating a dedicated monitoring user is more secure.

## URL Configuration

- **Use HTTPS**: `https://your-proxmox-ip:8006`
- **Include port**: Default is `8006`
- **No trailing slash**: Don't include `/` at the end
- **Self-signed certificates**: Use `skipTLSVerify: true` for self-signed certs

## Example Configurations

### Basic Setup
```yaml
widgets:
  - type: "proxmox"
    url: "https://192.168.1.10:8006"
    token: "monitoring@pve!dashboard=12345678-90ab-cdef-1234-567890abcdef"
```

### With Self-Signed Certificate
```yaml
widgets:
  - type: "proxmox"
    url: "https://192.168.1.10:8006"
    token: "monitoring@pve!dashboard=12345678-90ab-cdef-1234-567890abcdef"
    skipTLSVerify: true
```

### Custom Refresh Rate
```yaml
widgets:
  - type: "proxmox"
    url: "https://192.168.1.10:8006"
    token: "monitoring@pve!dashboard=12345678-90ab-cdef-1234-567890abcdef"
    refreshInterval: 30000  # 30 seconds
```

### Custom Port
```yaml
widgets:
  - type: "proxmox"
    url: "https://192.168.1.10:8443"
    token: "monitoring@pve!dashboard=12345678-90ab-cdef-1234-567890abcdef"
```

### Using Root User (Less Secure)
```yaml
widgets:
  - type: "proxmox"
    url: "https://192.168.1.10:8006"
    token: "root@pam!monitoring=12345678-90ab-cdef-1234-567890abcdef"
```

## Troubleshooting

### Widget Shows Error

**"Authentication failed - check your API token"**
- Verify the token format is correct: `USER@REALM!TOKENID=SECRET`
- Ensure the token hasn't expired
- Check that privilege separation is disabled for the token

**"Access forbidden - check API token permissions"**
- Verify the user has appropriate permissions
- Ensure `PVEAuditor` role is assigned to the user
- Check that permissions are set on the root path (`/`)

**"Cannot connect to Proxmox - check if service is running"**
- Verify Proxmox VE is running and accessible
- Check the URL and port are correct
- Test access to the web interface in your browser

**"SSL certificate error"**
- Add `skipTLSVerify: true` for self-signed certificates
- Or properly configure SSL certificates in Proxmox

### Widget Shows "Loading..." Forever

1. **Check Proxmox API Access**
   - Test URL in browser: `https://your-proxmox:8006`
   - Should show Proxmox login page

2. **Check Network Connectivity**
   - Ensure YAD can reach Proxmox
   - Verify firewall settings allow port 8006

### Zero Values Displayed

- **Nodes: 0/0** - API connection issue or no cluster configured
- **VMs: 0/0** - No virtual machines created or permission issue
- **LXC: 0/0** - No LXC containers created

### Common Configuration Issues

**Token Format Issues**
```yaml
# ✅ Correct
token: "monitoring@pve!dashboard=12345678-90ab-cdef-1234-567890abcdef"

# ❌ Incorrect - missing realm
token: "monitoring!dashboard=12345678-90ab-cdef-1234-567890abcdef"

# ❌ Incorrect - wrong separator
token: "monitoring@pve:dashboard=12345678-90ab-cdef-1234-567890abcdef"
```

**SSL Issues**
- Self-signed certificates require `skipTLSVerify: true`
- Proper SSL certificates should work without this setting
- Check certificate validity and chain

## Security Considerations

### API Token Security

1. **Dedicated User**
   - Create a dedicated monitoring user instead of using root
   - Assign minimal required permissions (`PVEAuditor`)

2. **Token Management**
   - Regularly rotate API tokens
   - Disable unused tokens
   - Monitor token usage in Proxmox logs

3. **Permission Scope**
   - Use `PVEAuditor` role for read-only access
   - Avoid giving unnecessary permissions
   - Consider path-specific permissions for larger environments

## API Endpoints Used

The widget queries these Proxmox VE API endpoints:

- `/api2/json/cluster/status` - Cluster and node status
- `/api2/json/cluster/resources` - VMs, LXC containers, and resources

## Performance Considerations

- Default refresh interval is 15 seconds (longer than other widgets)
- Cluster API calls can be resource-intensive
- Consider increasing `refreshInterval` for large clusters
- Widget data is lightweight compared to full Proxmox interface

## Supported Proxmox Versions

- **Proxmox VE 7.0+**: Full support with modern API
- **Proxmox VE 6.x**: Basic support (some features may be limited)
- **Proxmox VE 5.x**: Limited support (older API version)