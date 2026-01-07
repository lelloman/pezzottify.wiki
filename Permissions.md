# Permissions

Pezzottify implements a role-based access control (RBAC) system with granular permissions.

## Roles

| Role | Description |
|------|-------------|
| **Admin** | Full system access including catalog editing and user management |
| **Regular** | Standard user with catalog access, playlists, and likes |

## Permissions

| Permission | Admin | Regular | Description |
|------------|:-----:|:-------:|-------------|
| AccessCatalog | ✓ | ✓ | Browse and stream music |
| LikeContent | | ✓ | Like artists, albums, and tracks |
| OwnPlaylists | | ✓ | Create and manage playlists |
| ReportBug | | ✓ | Submit bug reports |
| EditCatalog | ✓ | | Add, update, delete catalog entries |
| ManagePermissions | ✓ | | Manage user roles and permissions |
| ServerAdmin | ✓ | | Server administration (reboot, etc.) |
| ViewAnalytics | ✓ | | View listening and bandwidth analytics |
| RequestContent | ✓ | | Request content downloads |
| DownloadManagerAdmin | ✓ | | Manage download queue and retry failures |

## Permission Assignment

### Role-Based (Default)
Users receive permissions based on their assigned role:
- **Admin**: All permissions
- **Regular**: AccessCatalog, LikeContent, OwnPlaylists, ReportBug

### Granular Control
Admins can assign additional permissions to individual users:
- Temporary permissions with expiration
- Counted permissions (limited uses)
- Extra permissions beyond role

## Device Limits

Users can log in from multiple devices:

- **Maximum**: 50 devices per user
- **Tracked per device**:
  - Unique device identifier
  - Device type (web, android)
  - Device name and OS information
  - Last used timestamp

## API Access Control

Each API endpoint requires specific permissions:

| Endpoint Group | Required Permission |
|----------------|---------------------|
| `/v1/content/*` | AccessCatalog |
| `/v1/user/liked/*` | LikeContent |
| `/v1/user/playlist/*` | OwnPlaylists |
| `/v1/admin/*` | ManagePermissions / ServerAdmin / ViewAnalytics / EditCatalog |
| `/v1/download/*` | RequestContent |

## Checking Permissions

### Client-Side
Clients can check available permissions from the session endpoint.

### Server-Side
Permissions are enforced via middleware:

```rust
fn require_access_catalog(session: &Session) -> Result<&Session, HttpError> {
    if session.has_permission(Permission::AccessCatalog) {
        Ok(session)
    } else {
        Err(HttpError::Forbidden)
    }
}
```
