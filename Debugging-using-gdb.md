**Based on the official article: https://docs.pi-hole.net/ftldns/gdb/**

## Setup

1. Install required packages - `opkg install screen gdb`.

2. Start a screen session by running `screen` command.

3. Configure `gdbinit`:

    ```sh
    echo "handle SIGHUP nostop SIGPIPE nostop SIGTERM nostop SIG32 nostop SIG33 nostop SIG34 nostop SIG35 nostop SIG36 nostop SIG37 nostop SIG38 nostop SIG39 nostop SIG40 nostop SIG41 nostop" > /root/.gdbinit
    ```

    _Note that, depending on the device, `/root` might be on `tmpfs` which makes `/root/.gdbinit` file disappear after a reboot._  
    _In that case you will have to repeat this step after a reboot._

4. Attach to running `pihole-FTL` process:

    ```sh
    gdb -p $(cat /opt/var/run/pihole-FTL.pid)
    ```

5. Once you see `(gdb)` prompt, type `continue` then press ENTER to let the process continue execution.

6. You can now detach the screen session by pressing `CTRL+A`, then pressing `D`.  
After that you can disconnect from the SSH.

## When `Pi-hole` crashes

1. Maximize the terminal window then re-attach the screen session using `screen -r`.

2. Copy the terminal output and save it somewhere.

3. Type `backtrace` then press ENTER and copy the new terminal output and save it somewhere.

4. Report the issue with saved outputs.
