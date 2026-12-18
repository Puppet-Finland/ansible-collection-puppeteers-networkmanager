# Ansible Collection - puppeteers.networkmanager

This collection includes roles for managing NetworkManager.

# Roles

## absent\_connections

Removes undesired NetworkManager system connection files. Takes only one list parameter:

* **puppeteers_networkmanager_absent_connections**: a list of connection names without the .nmconnection suffix to purge from /etc/NetworkManager/system-connections. For example ['wg0'].

## unmanaged\_devices

Makes NetworkManager *not* manage devices. Takes only one string parameter:

* **puppeteers_networkmanager_unmanaged_devices**: a string to pass to the `unmanaged-devices` setting in `[keyfile]` section. For example "wg0" or "wg0;wg1". See NetworkManager.conf man page for details, in particular the "Deivce List Format" section.
