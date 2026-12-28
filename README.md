# linux-apache-port-configuration
# Linux Project: Apache HTTP Server Port Changing (80 to 8080)

## Project Overview

This project demonstrates how to change the default Apache HTTP Server port from **80 to 8080** on a Red Hat Enterprise Linux (RHEL) system.

The project includes modifying the Apache configuration file, configuring SELinux to allow HTTP traffic on port 8080, and testing website accessibility through a web browser.

## Technologies & Tools Used

- Red Hat Enterprise Linux (RHEL)
- Apache HTTP Server (httpd)
- Linux Commands
- SELinux
- semanage
- Firefox Web Browser

## Project Implementation

### 1. Apache Configuration

Modified the Apache configuration file:

```bash
vi /etc/httpd/conf/httpd.conf
```

Changed the default listening port:

```apache
#Listen 80
Listen 8080
```

### 2. SELinux Port Configuration

Checked the existing SELinux HTTP port configuration:

```bash
semanage port -l | grep http
```

Verified that TCP port 8080 is allowed under the `http_port_t` SELinux type.

### 3. Restart Apache Service

Restarted Apache to apply the configuration changes:

```bash
systemctl restart httpd
systemctl status httpd
```

### 4. Website Testing

Accessed the website using the browser:

```text
http://localhost:8080
```

Successfully accessed the website through port 8080.

Also tested the default localhost address to understand the difference between port 80 and port 8080.

## Project Screenshots

The repository includes screenshots showing:

1. Website running on `localhost:8080`.
2. Apache configuration with `Listen 8080`.
3. SELinux HTTP port configuration.
4. Browser testing of the localhost connection.

## Skills Learned

- Apache HTTP Server configuration.
- Changing default service ports in Linux.
- Understanding SELinux port management.
- Working with Linux configuration files.
- Managing and restarting Linux services.
- Troubleshooting website connectivity.

## Conclusion

Successfully configured Apache HTTP Server to listen on port 8080 instead of the default port 80. This project helped me understand Linux service management, Apache configuration, SELinux port management, and basic web server troubleshooting.

**Project Status:** Completed ✅
