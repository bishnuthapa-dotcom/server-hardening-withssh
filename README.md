# server-hardening-withssh
This repo used for practice to manage server security.

# Linux User Management and Command Logging System

## Overview
This system provides comprehensive user management with role-based access control, command logging, and security monitoring for Linux systems. It creates two user groups with different privilege levels and maintains detailed audit trails.

## Architecture Components

### 1. User Groups
- **admin-group**: Full system access with sudo privileges
- **developer-group**: Restricted access with read-only capabilities

### 2. Access Control
- **Admin Users**: Full bash shell access, complete sudo privileges
- **Developer Users**: Restricted shell, limited commands, read-only Docker access

### 3. Logging and Monitoring
- **auditd**: System-level audit logging
- **Command logging**: Real-time command execution logging
- **History protection**: Immutable command history
- **Security violation tracking**: Failed command attempts

## File Structure

```
/usr/local/bin/
├── restricted_shell          # Restricted shell for developers
├── user_manager             # User management script  
└── log_analyzer            # Log analysis and monitoring

/etc/
├── sudoers.d/user_groups    # Sudoers configuration
├── profile.d/security.sh    # System-wide security profile
├── audit/rules.d/custom.rules # Audit rules
└── logrotate.d/user_logs    # Log rotation configuration

/var/log/
├── user_commands.log        # All user commands
├── security_violations.log  # Failed/denied commands
├── user_history/           # Individual user history files
└── audit/audit.log         # System audit log
```

## Key Features

### 1. Developer Group Restrictions
- **Allowed Commands**:
  - Basic navigation: `ls`, `cat`, `less`, `head`, `tail`, `grep`, `find`, `pwd`
  - Docker read-only: `docker ps`, `docker logs`, `docker inspect`, `docker stats`
  - Docker Compose: `docker-compose ps`, `docker-compose logs`
  - System monitoring: `systemctl status`, `journalctl`, `df`, `free`, `ps`, `top`

- **Prevented Actions**:
  - Shell access (`bash`, `sh`)
  - Privilege escalation (`sudo`, `su`)
  - Password changes
  - File modifications
  - System configuration changes

### 2. Comprehensive Logging
- **Command Execution**: Every command with timestamp, user, and working directory
- **File Access**: Monitoring of sensitive files and directories
- **Security Events**: Failed login attempts, privilege escalation attempts
- **Docker Activity**: All Docker-related operations
- **Network Activity**: Socket connections and network access

### 3. History Protection
- **Immutable History**: Commands stored in protected log files
- **Daily Rotation**: Separate history files per user per day
- **Tamper Prevention**: History manipulation commands disabled
- **Long-term Retention**: 12-month retention with compression

## Usage Commands

### User Management

```bash
# Create admin user
user_manager create-admin username

# Create developer user  
user_manager create-dev username

# List all users in groups
user_manager list-users

# Remove user
user_manager remove-user username
```

### Log Analysis

```bash
# View user activity (last 7 days)
log_analyzer user-activity username [days]

# Show security violations
log_analyzer security-violations [days]

# View command history for user
log_analyzer command-history username

# Monitor Docker access
log_analyzer docker-access [days]

# Real-time monitoring
log_analyzer real-time

# System summary
log_analyzer summary
```

### Manual Log Inspection

```bash
# View all user commands
sudo tail -f /var/log/user_commands.log

# Check security violations
sudo tail -f /var/log/security_violations.log

# Audit log analysis
sudo ausearch -k commands -ts today

# User history files
sudo ls -la /var/log/user_history/
```

## Security Features

### 1. Command Restrictions
- Whitelist-based command execution for developers
- Real-time command validation
- Automatic security violation logging

### 2. Privilege Escalation Prevention
- Explicit sudo command denials
- Shell access restrictions  
- Root access prevention

### 3. Docker Security
- Read-only Docker operations for developers
- Container log access without modification rights
- Docker daemon access monitoring

### 4. Audit Trail
- Comprehensive system activity logging
- Failed access attempt tracking
- File integrity monitoring
- Network activity surveillance

## Maintenance

### Log Rotation
- Daily rotation for command logs (365 days retention)
- Monthly rotation for history files (12 months retention)
- Automatic compression and cleanup

### Monitoring
- Real-time command monitoring available
- Security violation alerts
- User activity reports
- System access summaries

## Configuration Files

### Sudoers Configuration
Located: `/etc/sudoers.d/user_groups`
- Admin group: Full access
- Developer group: Limited read-only access
- Explicit command denials

### Audit Rules
Located: `/etc/audit/rules.d/custom.rules`  
- Command execution monitoring
- File access tracking
- Privilege escalation detection
- Docker activity monitoring

### Security Profile
Located: `/etc/profile.d/security.sh`
- History protection settings
- Command logging setup  
- Environment hardening

## Troubleshooting

### Common Issues
1. **Developer can't execute allowed commands**
   - Check if user is in developer-group: `groups username`
   - Verify restricted shell: `grep username /etc/passwd`

2. **Logs not being written**
   - Check auditd status: `systemctl status auditd`
   - Verify log file permissions: `ls -la /var/log/user_*.log`

3. **Command history not protected**
   - Source security profile: `source /etc/profile.d/security.sh`
   - Check HISTFILE variable: `echo $HISTFILE`

### Log File Permissions
```bash
# Set correct permissions
sudo chmod 644 /var/log/user_commands.log
sudo chmod 644 /var/log/security_violations.log  
sudo chmod 755 /var/log/user_history/
```

### Service Management
```bash
# Restart audit service
sudo systemctl restart auditd

# Check audit rules
sudo auditctl -l

# Reload audit configuration  
sudo systemctl reload auditd
```

## Security Best Practices

1. **Regular Monitoring**
   - Review security violation logs daily
   - Monitor user activity reports weekly
   - Analyze audit logs for anomalies

2. **Access Review**
   - Audit user group memberships monthly
   - Review sudo permissions quarterly  
   - Update command restrictions as needed

3. **Log Management**
   - Monitor disk space for log directories
   - Ensure log rotation is working
   - Archive old logs securely

4. **User Training**
   - Educate developers on available commands
   - Provide clear documentation on restrictions
   - Establish escalation procedures for access requests

## Integration Options

### SIEM Integration
- Export audit logs to SIEM systems
- Set up real-time alerts for security violations
- Create dashboards for user activity monitoring

### External Authentication
- Can be integrated with LDAP/AD
- Supports multi-factor authentication
- Compatible with centralized user management

### Backup and Recovery
- Regular backup of configuration files
- Log archive procedures
- User account recovery processes

This system provides a robust foundation for user access control and activity monitoring while maintaining security and compliance requirements.
midas@midas-Inspiron-3501:/usr/local/share$ 
