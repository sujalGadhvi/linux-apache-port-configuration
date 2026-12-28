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
   <img width="1698" height="846" alt="website photo" src="https://github.com/user-attachments/assets/298883ec-f7ae-44b5-a120-e5560ca4842f" />

3. Apache configuration with `Listen 8080`.
   <img width="757" height="250" alt="config-httpd" src="https://github.com/user-attachments/assets/2c0c26fc-c1fc-49a5-8ecf-4bedf0c545b3" />

5. SELinux HTTP port configuration.
   <img width="1710" height="376" alt="config-selinux" src="https://github.com/user-attachments/assets/b0e04c25-d06d-4019-8397-ae5911c20d97" />

7. Browser testing of the localhost connection.
<img width="1576" height="716" alt="localhost" src="https://github.com/user-attachments/assets/fb32c0a1-cb2a-4e72-9078-b785c56c971b" />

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
