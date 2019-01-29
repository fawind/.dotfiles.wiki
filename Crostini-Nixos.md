`lxc config set nixos raw.lxc lxc.apparmor.profile=unconfined`
[source](https://github.com/lxc/lxc/issues/1895#issuecomment-351014947)

`lxc init local:nixos nixos -p nixos`

`lxc profile device add nixos-fresh root disk path=/ pool=default`

`echo -e "lxc.init_cmd = /init\nlxc.aa_allow_incomplete = 1" | lxc config profile set nixos-fresh raw.lxc -`