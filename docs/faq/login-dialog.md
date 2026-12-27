---
title: Login Dialog
description: Find out why Mainsail shows a login dialog or the error 'Unauthorized', and how to connect without a login
  by adding your device to the trusted clients in Moonraker.
social:
  cards_layout_options:
    title: Login Dialog
---

# Why Do I See the Login Dialog?

Moonraker decides who can connect to your printer. If it doesn't accept your connection without a login, Mainsail shows
the login dialog. Older versions of Mainsail show the error message "Unauthorized" instead.

<figure markdown="span">
![Login dialog with a hint that the connection is not trusted](../images/faq/login-dialog.png){ width="400" }
<figcaption>Login dialog on a device that is not trusted</figcaption>
</figure>

If you have a user, log in with your username and password. If you forgot your password, see
[Forgot Your Password?](../features/authorization.md#forgot-password)

If you don't have a user, find the reason in this list:

| What you see | Reason | What you can do |
|---|---|---|
| No hint in the dialog | A login is required for everyone. | Ask the person who manages the printer for a user. |
| The hint "Moonraker does not trust this connection" | Your IP address or the address of the page is not trusted. | Follow the steps on this page. |

## Add Your Device to the Trusted Clients

This is often necessary if you use a VPN, or if your network uses an unusual IP range. You need SSH access to the device
that runs Moonraker.

!!! warning
    Trusted clients have full access to your printer. Only add devices and networks that you trust.

### 1. Find Your IP Address

Moonraker writes the IP address of a failed login to its log file:

1. Enter any username and password in the login dialog and click **Login**. The login fails.
2. Connect to the device that runs Moonraker via SSH.
3. Search for the failed login:

    ```bash
    grep "/access/login" ~/printer_data/logs/moonraker.log | tail -n 1
    ```

The line contains your IP address. In this example, it is `192.168.0.31`:

```log title="Example of a failed login in the moonraker.log file"
[application.py:log_request()] - 400 POST /access/login (192.168.0.31 via 127.0.0.1) [No User] 9.56ms
```

### 2. Add the IP Address

1. Open the Moonraker configuration:

    ```bash
    nano ~/printer_data/config/moonraker.conf
    ```

2. Add your IP address to `trusted_clients` in the `[authorization]` section. Keep the existing entries:

    ```ini title="moonraker.conf"
    [authorization]
    trusted_clients:
        127.0.0.0/8
        192.168.0.31
    ```

    To trust an entire network, enter an IP range instead. For example, `192.168.0.0/24` includes all IP addresses from
    `192.168.0.1` to `192.168.0.254`.

3. Save the file and restart Moonraker:

    ```bash
    sudo systemctl restart moonraker
    ```

4. Reload Mainsail in your browser.

## Your IP Address Is Already Trusted

Moonraker also checks the address that you enter in your browser. If you open Mainsail with your own domain name, add it
to `cors_domains` in the `[authorization]` section. Keep the existing entries, and restart Moonraker:

```ini title="moonraker.conf"
[authorization]
cors_domains:
    *://*.local
    *://printer.example.com
```

## More Information

The [Authorization](../features/authorization.md) page explains how to add users and how to require a login.
