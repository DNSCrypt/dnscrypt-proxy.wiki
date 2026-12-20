# Automatic Updates for Linux

The script below will check to see if dnscrypt-proxy needs updating by comparing the installed version with the latest git version.

If the installed version is older, then the script will update to the newest version.

Tested on: Ubuntu 18.04

## Requirements

This script requires `dnscrypt-proxy` to be installed as a service using `./dnscrypt-proxy -service install` and to be installed in `/opt/dnscrypt-proxy`.

_(optional)_ Install [Minisign](https://jedisct1.github.io/minisign/) to verify downloaded update.

With Minisign 2.0 or later, the script checks the post-quantum signature.

With older versions, it falls back to the previous key.

## Configuration

First, make sure all the preceding requirements are met.

To run this script automatically, add it as a cron job for `root` using `sudo crontab -e`, replacing the file path with the path where you saved the script.

Run `sudo crontab -e` in a terminal. If you are running it for the first time, it will ask you to choose an editor. Nano is recommended.

Enter this command in a new line:
`0 */12 * * * /path/dnscrypt-proxy-update.sh`

Replace `path` with the location where you saved the `dnscrypt-proxy-update.sh` file.

This script needs to be run as `root`.

It assumes that you are running Linux on an `x86_64` CPU. If you use a different platform, change `linux` and `x86_64` in the `PLATFORM` and `CPU_ARCH` variables, respectively (for example, on a Raspberry Pi, it should probably be `linux_arm` instead of `linux_x86_64`).

```sh
#! /bin/sh

INSTALL_DIR="/opt/dnscrypt-proxy"
LATEST_URL="https://api.github.com/repos/DNSCrypt/dnscrypt-proxy/releases/latest"
DNSCRYPT_PUBLIC_KEY="U0xEFacXPpRifXgj4wjpv5ao9T5cdkYn9jzCY+GVFEjphrXWXgBARcgo"
DNSCRYPT_LEGACY_PUBLIC_KEY="RWTk1xXqcTODeYttYMCMLo0YJHaFEHn7a3akqHlb/7QvIQXHVPxKbjB5"
PLATFORM="linux"
CPU_ARCH="x86_64"

Update() {
  workdir="$(mktemp -d)"
  download_url="$(curl -sL "$LATEST_URL" | grep dnscrypt-proxy-${PLATFORM}_${CPU_ARCH}- | grep browser_download_url | grep '\.tar\.gz"' | head -1 | cut -d \" -f 4)"
  echo "[INFO] Downloading update from '$download_url'..."
  download_file="dnscrypt-proxy-update.tar.gz"
  curl --request GET -sL --url "$download_url" --output "$workdir/$download_file"
  response=$?

  if [ $response -ne 0 ]; then
    echo "[ERROR] Could not download file from '$download_url'" >&2
    rm -Rf "$workdir"
    return 1
  fi

  if [ -x "$(command -v minisign)" ]; then
    minisign_major="$(minisign -v | sed -n 's/^minisign \([0-9]*\)\..*/\1/p')"
    if [ "${minisign_major:-0}" -ge 2 ]; then
      public_key="$DNSCRYPT_PUBLIC_KEY"
      sig_suffix="minisig2"
    else
      public_key="$DNSCRYPT_LEGACY_PUBLIC_KEY"
      sig_suffix="minisig"
    fi
    curl --request GET -sL --url "${download_url}.${sig_suffix}" --output "$workdir/${download_file}.${sig_suffix}"
    minisign -Vm "$workdir/$download_file" -P "$public_key"
    valid_file=$?

    if [ $valid_file -ne 0 ]; then
      echo "[ERROR] Downloaded file has failed signature verification. Update aborted." >&2
      rm -Rf "$workdir"
      return 1
    fi
  else
    echo '[WARN] minisign is not installed, downloaded file signature could not be verified.'
  fi

  echo '[INFO] Initiating update of DNSCrypt-proxy'

  tar xz -C "$workdir" -f "$workdir/$download_file" ${PLATFORM}-${CPU_ARCH}/dnscrypt-proxy &&
    mv -f "${INSTALL_DIR}/dnscrypt-proxy" "${INSTALL_DIR}/dnscrypt-proxy.old" &&
    mv -f "${workdir}/${PLATFORM}-${CPU_ARCH}/dnscrypt-proxy" "${INSTALL_DIR}/" &&
    chmod u+x "${INSTALL_DIR}/dnscrypt-proxy" &&
    cd "$INSTALL_DIR" &&
    ./dnscrypt-proxy -check && ./dnscrypt-proxy -service install 2>/dev/null || : &&
    ./dnscrypt-proxy -service restart || ./dnscrypt-proxy -service start

  updated_successfully=$?

  rm -Rf "$workdir"
  if [ $updated_successfully -eq 0 ]; then
    echo '[INFO] DNSCrypt-proxy has been successfully updated!'
    return 0
  else
    echo '[ERROR] Unable to complete DNSCrypt-proxy update. Update has been aborted.' >&2
    return 1
  fi
}

if [ ! -f "${INSTALL_DIR}/dnscrypt-proxy" ]; then
  echo "[ERROR] DNSCrypt-proxy is not installed in '${INSTALL_DIR}/dnscrypt-proxy'. Update aborted..." >&2
  exit 1
fi

local_version=$("${INSTALL_DIR}/dnscrypt-proxy" -version)
remote_version=$(curl -sL "$LATEST_URL" | grep "tag_name" | head -1 | cut -d \" -f 4)

if [ -z "$local_version" ] || [ -z "$remote_version" ]; then
  echo "[ERROR] Could not retrieve DNSCrypt-proxy version. Update aborted... " >&2
  exit 1
else
  echo "[INFO] local_version=$local_version, remote_version=$remote_version"
fi

if [ "$local_version" != "$remote_version" ]; then
  echo "[INFO] local_version not synced with remote_version, initiating update..."
  Update
  exit $?
else
    echo "[INFO] No update needed."
  exit 0
fi
```
