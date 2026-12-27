---
title: Authorization
description: Decide who can use Mainsail without a login, how to require a login with Moonraker users, and how to
  get access again if you forgot your password.
social:
  cards_layout_options:
    title: Authorization
---

# Authorization

Mainsail can ask you for a username and password before it connects to your printer. Moonraker manages the users and
decides who needs to log in. You configure this in the `[authorization]` section of your `moonraker.conf`.

If you see the login dialog and don't know why, see [Why Do I See the Login Dialog?](../faq/login-dialog.md)

## Trusted Clients

Devices in the `trusted_clients` list can use Mainsail without a login, unless `force_logins` is enabled and a user
exists. You can add single IP addresses or IP ranges:

```ini title="moonraker.conf"
[authorization]
trusted_clients:
    192.168.1.30
    192.168.0.0/24
```

!!! warning
    Trusted clients have full access to your printer. Only add devices and networks that you trust.

## Require a Login

1. Open the **Interface Settings** by clicking the **cogs icon** in the top-right corner, then navigate to **Users**.
2. Click **Add User**, and enter a username and a password.
3. Enable `force_logins` in your `moonraker.conf`:

    ```ini title="moonraker.conf"
    [authorization]
    force_logins: True
    ```

4. Restart Moonraker.

Mainsail now asks everyone to log in, including trusted clients. As long as no user exists, `force_logins` has no
effect.

## Forgot Your Password? { #forgot-password }

Moonraker can't send you a new password, and you can only change your password if you know the current one. To get
access again, your user has to be deleted and created again.

!!! note "LDAP users"
    If you log in with LDAP, your password is not stored in Moonraker. Reset it on your LDAP server, or ask the person
    who manages the server.

### Another User Can Still Log In

Ask this user to do the following:

1. Open the **Interface Settings** by clicking the **cogs icon** in the top-right corner, then navigate to **Users**.
2. Delete your user.
3. Click **Add User**, and create your user again with a new password.

### Nobody Can Log In

You need SSH access to the device that runs Moonraker, and a device in the `trusted_clients` list.

1. Connect to the device that runs Moonraker via SSH.
2. Open the Moonraker configuration:

    ```bash
    nano ~/printer_data/config/moonraker.conf
    ```

3. Set `force_logins` to `False` in the `[authorization]` section and save the file:

    ```ini title="moonraker.conf"
    [authorization]
    force_logins: False
    ```

4. Restart Moonraker:

    ```bash
    sudo systemctl restart moonraker
    ```

5. Open Mainsail on a trusted device. It connects without a login. If you still see the login dialog, the device is not
   trusted. See [Add Your Device to the Trusted Clients](../faq/login-dialog.md#add-your-device-to-the-trusted-clients).
6. Open the **Interface Settings** by clicking the **cogs icon** in the top-right corner, then navigate to **Users**.
7. Delete your user, then click **Add User** and create it again with a new password.
8. If you want to require a login again, set `force_logins` back to `True` and restart Moonraker.

!!! warning
    While `force_logins` is disabled, all trusted clients can use your printer without a login.

## More Information

The [Moonraker documentation](https://moonraker.readthedocs.io/en/latest/configuration/#authorization){:target="_blank"}
describes all options of the `[authorization]` section.
