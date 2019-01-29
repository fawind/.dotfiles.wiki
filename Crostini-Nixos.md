## Build Image:

`lxc image import metadata.tar image.tar.gz`
`lxc image edit` -> set to public 

## Copy image:

`lxc image list archpad:`
`lxc image copy archpad:nixos local: --alias nixos`

## Fixes:

`lxc config set nixos raw.lxc lxc.apparmor.profile=unconfined`
[source](https://github.com/lxc/lxc/issues/1895#issuecomment-351014947)

`lxc init local:nixos nixos -p nixos`

`lxc profile device add nixos-fresh root disk path=/ pool=default`

`echo -e "lxc.init.cmd = /init\nlxc.apparmor.allow_incomplete = 1" | lxc config profile set nixos-fresh raw.lxc -` [other version](https://github.com/NixOS/nixpkgs/issues/9735#issuecomment-451321019)