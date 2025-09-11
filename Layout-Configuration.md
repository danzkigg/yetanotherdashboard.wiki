# Dashboard Layout Configuration

This explains all available layout configuration options for YAD.

## Configuration Structure

The YAD configuration consists of four main sections:

1. **Settings** - Global dashboard settings
2. **Layout** - How sections are arranged and styled  
3. **Services** - Service definitions grouped by category
4. **Bookmarks** - Quick links grouped by category

## Settings Section

```yaml
settings:
  - Dashboard:
      name: "My Dashboard"        # Dashboard title
      width: "narrow"            # Container width
      health-check: true         # Enable health monitoring
```

### Dashboard Width Options

| Width | Description | Max Width |
|-------|-------------|-----------|
| `narrow` | Compact layout | 1280px (max-w-5xl) |
| `compact` | Small layout | 1024px (max-w-4xl) |
| `medium` | Medium layout | 1536px (max-w-6xl) |
| `wide` | Full width | No limit (w-full) |

### Health Check

- `true` (default): Enable service health monitoring
- `false`: Disable health checks for all services

## Layout Section

The layout section defines how your dashboard is organized. There are two main layout types:

### 1. Single Section Layout

```yaml
layout:
  - "Section Name":
      style: "grid"              # Layout style
      columns: 2                 # Number of columns
      groups: ["GroupName"]      # Which service groups to display
```

### 2. Multi-Column Layout

```yaml
layout:
  - title: "Dashboard Section"   # Optional section title
    columns:                     # Array of columns
      - sections:                # Left column
          - "Subsection 1":
              style: "grid"
              columns: 2
              groups: ["Group1"]
          - "Subsection 2":
              style: "row"  
              columns: 1
              groups: ["Group2"]
      - sections:                # Right column
          - "Subsection 3":
              style: "grid"
              columns: 1
              groups: ["Group3"]
```

## Layout Styles

### Grid Style
- **Purpose**: Displays items in a responsive grid
- **Best for**: Services with similar importance
- **Columns**: 1-6 supported
- **Responsive**: Automatically adjusts for mobile devices

```yaml
style: "grid"
columns: 3                       # Creates a 3-column grid
```

**Grid Column Behavior:**
- `columns: 1` → Always 1 column
- `columns: 2` → 1 column on mobile, 2 on desktop
- `columns: 3` → 1 column on mobile, 2 on tablet, 3 on desktop
- `columns: 4` → 1 column on mobile, 2 on tablet, 4 on desktop
- `columns: 5` → 1 column on mobile, 2 on tablet, 3 on desktop, 5 on wide screens
- `columns: 6` → 1 column on mobile, 2 on tablet, 3 on desktop, 6 on wide screens

### Row Style
- **Purpose**: Displays items in single column with full-width cards
- **Best for**: Services with detailed information or widgets
- **Columns**: Always 1 (setting ignored)

```yaml
style: "row"
columns: 1                       # Always single column
```

## Service Configuration

Services are organized into groups that can be referenced in layouts:

```yaml
services:
  GroupName:                     # Group identifier
    - ServiceName:               # Individual service
        icon: "si:docker"        # Icon (Simple Icons format)
        url: "http://..."        # Service URL
        href: "https://..."      # Optional: Different URL for clicking
        description: "Text"      # Optional: Service description
        widgets:                 # Optional: Data widgets
          - type: "widget-type"
            url: "http://..."
            key: "api-key"
```

### Service Properties

| Property | Required | Description |
|----------|----------|-------------|
| `icon` | Yes | Icon in supported format (`si:`, `sh:`, `di:`, or `mdi:`) |
| `url` | Yes | Service URL for health checks and clicking |
| `href` | No | Alternative URL for clicking (if different from health check URL) |
| `description` | No | Text displayed under service name |
| `widgets` | No | Array of data widgets to display |

### Icons

YAD supports multiple icon sources with different prefixes:

#### Simple Icons (`si:`)
Modern, consistent SVG icons for popular brands and services.
- **Format**: `si:iconname`
- **Examples:**
  - `si:docker` - Docker icon
  - `si:plex` - Plex icon  
  - `si:github` - GitHub icon
  - `si:prometheus` - Prometheus icon
- **Find available icons at**: [simpleicons.org](https://simpleicons.org/)

#### Self-Hosted Icons (`sh:`)
Icons specifically designed for self-hosted applications.
- **Format**: `sh:iconname`
- **Examples:**
  - `sh:jellyfin` - Jellyfin media server
  - `sh:homeassistant` - Home Assistant
  - `sh:nextcloud` - Nextcloud
  - `sh:sonarr` - Sonarr TV management
- **Find available icons at**: [selfh.st/icons](https://selfh.st/icons)

#### Dashboard Icons (`di:`)
Comprehensive icon collection from Homarr dashboard project.
- **Format**: `di:iconname`
- **Examples:**
  - `di:proxmox` - Proxmox VE
  - `di:truenas` - TrueNAS
  - `di:portainer` - Portainer
  - `di:pihole` - Pi-hole
- **Find available icons at**: [Homarr Dashboard Icons](https://github.com/homarr-labs/dashboard-icons)

#### Material Design Icons (`mdi:`)
Large collection of Material Design icons for generic use cases.
- **Format**: `mdi:iconname`
- **Examples:**
  - `mdi:server` - Generic server icon
  - `mdi:database` - Database icon
  - `mdi:monitor` - Monitor icon
  - `mdi:cloud` - Cloud icon
- **Find available icons at**: [materialdesignicons.com](https://materialdesignicons.com/)

#### Fallback
If no icon is specified or the icon cannot be found, a default package icon (📦) will be displayed.

## Bookmark Configuration

Bookmarks are quick links without health monitoring:

```yaml
bookmarks:
  GroupName:
    - BookmarkName:
        icon: "si:github"
        url: "https://github.com"
```

## Layout Examples

### Basic Two-Column Grid

```yaml
layout:
  - "Services":
      style: "grid"
      columns: 2
      groups: ["Media", "Infrastructure"]
```

### Mixed Layout Styles

```yaml
layout:
  - "Primary Services":
      style: "grid"
      columns: 3
      groups: ["Media"]
  
  - "Infrastructure":
      style: "row"
      columns: 1
      groups: ["Infrastructure"]
```

### Complex Multi-Column Layout

```yaml
layout:
  - title: "Monitoring Dashboard"
    columns:
      - sections:
          - "System Metrics":
              style: "grid"
              columns: 2
              groups: ["Monitoring"]
          - "Alerts":
              style: "row"
              columns: 1
              groups: ["Alerts"]
      - sections:
          - "Infrastructure":
              style: "grid"
              columns: 1
              groups: ["Infrastructure"]
```

## Widget Integration

Widgets display live data from your services:

```yaml
widgets:
  - type: "sonarr"               # Widget type
    url: "http://..."            # API endpoint
    key: "api-key"               # API key
  - type: "tautulli"
    url: "http://..."
    key: "api-key"
```

## Best Practices

### Layout Organization

1. **Group related services** together (e.g., all media services in one group)
2. **Use grid layout** for services of equal importance
3. **Use row layout** for services with widgets or detailed information
4. **Start with 2-3 columns** for grid layouts to avoid overcrowding

### Service Organization

1. **Choose descriptive group names** that reflect service purpose
2. **Add descriptions** for services that aren't self-explanatory
3. **Use consistent icon themes** (all service-specific icons when available)
4. **Group services logically** (Media, Infrastructure, Monitoring, etc.)

### Multi-Column Layouts

1. **Use sparingly** - can become complex on mobile devices
2. **Keep sections balanced** - avoid one very tall column next to short ones
3. **Consider mobile experience** - columns stack vertically on small screens

## Responsive Behavior

YAD automatically adjusts layouts for different screen sizes:

- **Mobile** (< 640px): All grids become single column
- **Tablet** (640px - 1024px): Grid columns reduced appropriately  
- **Desktop** (> 1024px): Full grid columns displayed
- **Wide screens** (> 1280px): Maximum columns for larger grids