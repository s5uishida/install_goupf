# Install go-upf on Host
This briefly describes the steps and configuration to directly build and install free5GC UPF ([go-upf](https://github.com/free5gc/go-upf)).
Although [free5GC site](https://free5gc.org/guide/3-install-free5gc/) also has installation instructions, I would like to write down the steps to install go-upf alone.

The specification of the VM that have been confirmed to work is as follows.
| OS | CPU (Min) | Mem (Min) | HDD (Min) |
| --- | --- | --- | --- |
| Ubuntu 26.04 | 1 | 1GB | 10GB |

---

### [Sample Configurations and Miscellaneous for Mobile Network](https://github.com/s5uishida/sample_config_misc_for_mobile_network)

---

<a id="toc"></a>

## Table of Contents

- [Install required packages](#install_packages)
- [Build 5G GTP-U kernel module (gtp5g) and install](#build_gtp5g)
- [Install Golang and Setting](#install_golang)
- [Clone go-upf and build](#build)
- [Enable IPv4/IPv6 Forwarding](#enable_ip_forwarding)
- [Get configuration file](#get_config)
- [Run go-upf](#run)
- [Changelog (summary)](#changelog)

---

<a id="install_packages"></a>

## Install required packages

```
# apt -y install git gcc g++ cmake autoconf libtool pkg-config libmnl-dev libyaml-dev
```

<a id="build_gtp5g"></a>

## Build 5G GTP-U kernel module (gtp5g) and install

**Note. If you want to use the branch with the unique version, don't forget to specify it with `-b` option of `git` command.**
```
# git clone https://github.com/free5gc/gtp5g.git
# cd gtp5g
# make
# make install
```
If you want to uninstall it, do the following:
```
# cd gtp5g
# make uninstall
```

<a id="install_golang"></a>

## Install Golang and Setting

```
# wget https://go.dev/dl/go1.26.12.linux-amd64.tar.gz
# tar -C /usr/local -zxvf go1.26.12.linux-amd64.tar.gz
# mkdir -p ~/go/{bin,pkg,src}
# echo 'export GOPATH=$HOME/go' >> ~/.bashrc
# echo 'export GOROOT=/usr/local/go' >> ~/.bashrc
# echo 'export PATH=$PATH:$GOPATH/bin:$GOROOT/bin' >> ~/.bashrc
# echo 'export GO111MODULE=auto' >> ~/.bashrc
# source ~/.bashrc
```

<a id="build"></a>

## Clone go-upf and build

Get go-upf and build it.
**Note. If you want to use the branch with the unique version, don't forget to specify it with `-b` option of `git` command.**
```
# git clone https://github.com/free5gc/go-upf.git
# cd go-upf
# CGO_ENABLED=0 go build -o upf cmd/main.go
```
If necessary, change the following constraints regarding the gtp5g kernel module version and build go-upf.

`go-upf/internal/forwarder/gtp5g.go:`
```go
const (
        expectedMinGtp5gVersion string = "0.9.3"
        expectedMaxGtp5gVersion string = "0.10.3"
)
```
Now the `upf` binary was built.
```
# ls upf
upf
```

<a id="enable_ip_forwarding"></a>

## Enable IPv4/IPv6 Forwarding

Create `99-ip-forward.conf` file in `/etc/sysctl.d` directory as follows.
```
# cat << 'EOF' > /etc/sysctl.d/99-ip-forward.conf
net.ipv4.ip_forward=1
net.ipv6.conf.all.forwarding=1
EOF
```
Next, apply the changes.
```
# sysctl -p /etc/sysctl.d/99-ip-forward.conf
```

<a id="get_config"></a>

## Get configuration file

```
# cd go-upf
# wget https://raw.githubusercontent.com/free5gc/free5gc/main/config/upfcfg.yaml
```

<a id="run"></a>

## Run go-upf

Edit `upfcfg.yaml` and run go-upf. Don't forget to configure the network settings according to your environment.
```
# cd go-upf
# ./upf -c upfcfg.yaml
```

<a id="changelog"></a>

## Changelog (summary)

- [2026.12.20] Added IPv4/IPv6 forwarding configuration for Ubuntu 26.04.
- [2025.01.18] Initial release.
