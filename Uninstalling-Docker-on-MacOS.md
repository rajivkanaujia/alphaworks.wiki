# Uninstall Docker Desktop on macOS

**Back up local data first.** Uninstalling Docker Desktop removes local containers, images and volumes. Save any data you need outside Docker and verify the backup before continuing.

1. Open Docker Desktop and select **Troubleshoot**.
2. Select **Uninstall** and confirm when ready.
3. Move the Docker app to the Trash. If the app will not open, follow the Mac command-line instructions in [Docker’s uninstall guide](https://docs.docker.com/desktop/uninstall/).

## Optional cleanup

Inspect any remaining directories before deciding what to remove. The following command only lists them. The quotes keep the space in `Group Containers` inside the path.

```bash
ls -ld "$HOME/Library/Group Containers/group.com.docker" "$HOME/.docker"
```

A missing directory needs no cleanup. Keep `~/.docker` if other Docker clients still use its settings or contexts. Avoid wildcard deletion in `/usr/local/bin`, where other tools may also be installed.

## Historical installations on Intel Macs

Docker Toolbox, Boot2Docker and Kitematic were separate tools. Use the instructions for the version you actually installed. Keep VirtualBox if you use it for other virtual machines.

* [Docker Toolbox Uninstall Shell Script](https://github.com/docker/toolbox/blob/master/osx/uninstall.sh)
* [boot2docker uninstall](https://github.com/boot2docker/osx-installer/blob/master/uninstall.sh)
