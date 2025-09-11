The Rancher widget displays real-time information from your Rancher cluster management platform, including cluster health, node status, and running workloads.

<div align="center">
<img width="500" height="300" alt="rancher" src="https://github.com/user-attachments/assets/26979c95-a1a1-40dc-b3d1-3bfd246d81ef" />
</div>

## What it Shows

The widget displays key cluster metrics in a clean layout:

- **Cluster Health**: Overall health status (Healthy, Updating, Unhealthy)
- **Active Nodes**: Number of ready/active nodes vs total nodes
- **Running Deployments**: Number of active workloads across all projects

## Configuration

Add the Rancher widget to any service in your `config.yml`:

```yaml
services:
  Infrastructure:
    - Rancher:
        icon: "di:rancher"
        url: "https://rancher.yourdomain.com"
        description: "Cluster Management"
        widgets:
          - type: "rancher"
            url: "https://rancher.yourdomain.com"
            token: "your-bearer-token"
            clusterId: "c-m-12345678"  # Optional: specific cluster
```

### Required Configuration

| Property | Description | Example |
|----------|-------------|---------|
| `type` | Must be `"rancher"` | `rancher` |
| `url` | Your Rancher instance URL | `https://rancher.yourdomain.com` |
| `token` | Rancher Bearer token | `token-abcde:123...` |

### Optional Configuration

| Property | Description | Default | Example |
|----------|-------------|---------|---------|
| `clusterId` | Specific cluster ID or name | First cluster | `c-m-12345678` |
| `refreshInterval` | Update frequency in milliseconds | `30000` (30 seconds) | `60000` |

## Getting Your Rancher Bearer Token

### Method 1: API Keys (Recommended)

1. **Login to Rancher Web Interface**
   - Navigate to your Rancher instance

2. **Go to API & Keys**
   - Click on your user avatar (top right)
   - Select **API & Keys**

3. **Create API Key**
   - Click **Add Key**
   - Enter a description (e.g., "YAD Dashboard")
   - Set scope to **No Scope** (for cluster access)
   - Click **Create**

4. **Copy Bearer Token**
   - Copy the **Bearer Token** value (starts with `token-`)
   - Store securely - it won't be shown again

### Method 2: User Token

1. **Access User Settings**
   - Click your user avatar → **Account & API Keys**

2. **Create User Token**
   - Go to **API Keys** tab
   - Click **Create API Key**
   - Copy the token value

## Finding Your Cluster ID

### From Rancher UI
1. **Go to Cluster Management**
   - Click **☰ → Cluster Management**

2. **View Clusters**
   - Your cluster ID is shown in the clusters list
   - Format: `c-m-xxxxxxxx` or custom name

### Leave Empty for Default
- If you only have one cluster, you can omit `clusterId`
- Widget will use the first available cluster

## URL Configuration

- **Use the base URL**: `https://rancher.yourdomain.com`
- **Include protocol**: Always use `https://` or `http://`
- **No trailing slash**: Don't include `/` at the end
- **Custom ports**: Include port if not standard (443/80)

## Example Configurations

### Basic Setup (Single Cluster)
```yaml
widgets:
  - type: "rancher"
    url: "https://rancher.yourdomain.com"
    token: "token-abcde:1234567890abcdef..."
```

### Specific Cluster
```yaml
widgets:
  - type: "rancher"
    url: "https://rancher.yourdomain.com"
    token: "token-abcde:1234567890abcdef..."
    clusterId: "c-m-12345678"
```

### Custom Refresh Rate
```yaml
widgets:
  - type: "rancher"
    url: "https://rancher.yourdomain.com"
    token: "token-abcde:1234567890abcdef..."
    clusterId: "production-cluster"
    refreshInterval: 60000  # 1 minute
```

### Self-Hosted with Custom Port
```yaml
widgets:
  - type: "rancher"
    url: "https://192.168.1.100:8443"
    token: "token-abcde:1234567890abcdef..."
```

## Troubleshooting

### Widget Shows Error

**"Authentication failed - check your Bearer token"**
- Verify the token is correct and complete
- Ensure token hasn't expired
- Check token has proper permissions

**"Access denied - check token permissions"**
- Token needs cluster access permissions
- Try creating a new token with broader scope
- Verify user has cluster management permissions

**"Cannot connect to Rancher - check URL and network connectivity"**
- Verify Rancher URL is correct and accessible
- Check SSL certificate if using HTTPS
- Ensure no firewall blocking the connection

**"Cluster 'xyz' not found"**
- Check the `clusterId` value is correct
- List available clusters in Rancher UI
- Try removing `clusterId` to use default cluster

### Widget Shows "Loading..." Forever

1. **Check Rancher API Access**
   - Test URL in browser: `https://rancher.yourdomain.com/v3/clusters`
   - Should prompt for authentication or show JSON

2. **Verify Token Format**
   ```yaml
   # ✅ Correct format
   token: "token-abcde:1234567890abcdef..."
   
   # ❌ Incorrect - missing prefix
   token: "1234567890abcdef..."
   ```

3. **Check Browser Console**
   - Open developer tools
   - Look for authentication or network errors

### Zero Values Displayed

- **Active Nodes: 0** - All nodes are down or not ready
- **Running Deployments: 0** - No active workloads or permission issues
- **Unknown Health** - Cluster state cannot be determined

**Token Permission Issues**
- Ensure token has cluster-level access
- Test token with Rancher API directly
- Consider using admin user token for testing

## API Endpoints Used

The widget queries these Rancher API v3 endpoints:

- `/v3/clusters` - Cluster information and health
- `/v3/nodes?clusterId=X` - Node status and counts
- `/v3/projects?clusterId=X` - Project listing
- `/v3/projects/{id}/workloads` - Workload counts per project

## Performance Considerations

- Default refresh interval is 30 seconds (longer than other widgets)
- Cluster API calls can be resource-intensive
- Consider increasing `refreshInterval` for large clusters
- Widget caches data between API calls to minimize load

## Supported Rancher Versions

- **Rancher 2.6+**: Full support with v3 API
- **Rancher 2.5**: Basic support (some features may be limited)
- **Rancher 1.x**: Not supported (legacy version)