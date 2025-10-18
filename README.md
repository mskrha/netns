## netns

### Description
Systemd unit used to create/remove network namespace.

### Warning
Because of the internal function, the network namespace name is limited to **10** chars!

### Usage

#### How to create a new network namespace
 - Prepare network configuration in file /etc/netns/**NNN**, where **NNN** is desired network namespace name.
 - Enable the systemd unit **systemctl enable netns@NNN.service**.
 - Start the systemd unit **systemctl start netns@NNN.service**.

#### How to remove a network namespace
 - Stop the systemd unit **systemctl stop netns@NNN.service**.
 - Disable the systemd unit **systemctl disable netns@NNN.service**.
 - Remove configuration file **rm -fv /etc/netns/NNN**.

#### How to bind systemd service to specific network namespace
 - Run **systemctl edit SERVICE**.
 - Import content of file **/usr/share/doc/netns/README**.

#### How to list processes using specific network namespace
 - Run **ip netns pids NNN**, where **NNN** is desired network namespace name.
