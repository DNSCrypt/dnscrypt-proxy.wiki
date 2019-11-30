## How to build dnscrypt-proxy

### Limitations:

 - Minimum requirement is go 1.10+
 
 - Building on a non-Android OS: You cannot build the android version without following this [guide](https://github.com/jedisct1/dnscrypt-proxy/wiki/Building-the-Android-version-on-non-Android-OS) first.

 - Building on Android: You cannot build for an android/arch different to your device's, nor can you build for Linux/any arch. Windows with any arch seems to work however.

 - Building for Geode: Golang tooling compiled with specific parameters for the non SSE i386 instruction set is required. Use it to compile dnscrypt-proxy with the same compilation flags (as per below). All other steps are standard as per linux specific build instructions. Compiling Geode specific golang tooling instructions/binary are [here](https://github.com/rhy-ama/Geode-linux-go). 

### 1. Build tools and starting up

**Windows**: Install [git](https://gitforwindows.org/) and [go](https://golang.org/dl/). Or use [chocolatey](https://chocolatey.org):
```
choco install git golang
```
Now open a Powershell window (Win+X > Windows Powershell).

**Linux**: Open a terminal window, install git and go:
```
<pkg-install-command> git golang
```

**Android**: Install [Termux](https://termux.com/) and start it. Then install git and go:
```
pkg install git golang
```

### 2. Create your working directory

```
mkdir dnscrypt-proxy-src
cd dnscrypt-proxy-src
```

###  3. Clone this repo

Must be cloned into a folder called src.
```
git clone https://github.com/jedisct1/dnscrypt-proxy src
```

### 4. Set environment variables
`GOOS` and `GOARCH` don't need to be set if you're only building for your current OS install, they're already set to the right values (see `go env  GOOS GOARCH`). Otherwise, possible values can be found [here](https://github.com/golang/go/blob/master/src/go/build/syslist.go). You may also want to set `GOARM` when using `GOARCH=arm`, see [GoArm wiki](https://github.com/golang/go/wiki/GoArm).   
```
# Windows
$env:GOPATH=$PWD
$env:GOOS='windows' 
$env:GOARCH='amd64'

# Linux
export GOPATH=$PWD
export GOOS=linux 
export GOARCH=amd64

# Android
export GOPATH=$PWD
export GOOS=android 
export GOARCH=arm64 (or: export GOARCH=arm; export GOARM=7)

# Geode (for linux, but can be changed as per GOOS parameter)
export GOPATH=$PWD
export GOOS=linux
export GOARCH=386
export GO386=387
export CGO_ENABLED=0 
```
More information on Geode specific build steps are [here](https://github.com/rhy-ama/Geode-linux-go)

### 5. Build dnscrypt-proxy

Change the output path as appropriate for your OS/arch.
```
cd src/dnscrypt-proxy
go clean

# Windows
go build -ldflags="-s -w" -o $env:GOPATH/win64/dnscrypt-proxy.exe

# Linux
go build -ldflags="-s -w" -o $GOPATH/linux-amd64/dnscrypt-proxy

# Android
go build -ldflags="-s -w" -o $GOPATH/android-arm64/dnscrypt-proxy
or
go build -ldflags="-s -w" -o $GOPATH/android-arm/dnscrypt-proxy
```

### 6. Copy the example config and installation files

Change the destination paths as appropriate.
```
# Windows
gci $env:GOPATH/src/dnscrypt-proxy/example-* | cp -dest $env:GOPATH/win64
gci $env:GOPATH/src/windows/* | cp -dest $env:GOPATH/win64

# Linux
cp $GOPATH/src/dnscrypt-proxy/example-* $GOPATH/linux-amd64

# Android
cp $GOPATH/src/dnscrypt-proxy/example-* $GOPATH/android-arm64
```

### 7. Binary location

**Windows**: 

The binary should be inside `C:/Users/<USERNAME>/dnscrypt-proxy-src/win64`, which you can open with `Invoke-Item`:
```
ii $env:GOPATH/win64
```

**Linux**:

The binary should be inside `/home/<USERNAME>/dnscrypt-proxy-src/linux-amd64`

**Android**:

The binary should be inside `/data/data/com.termux/files/home/dnscrypt-proxy-src/android-arm64`

You will need root to access it directly (or even use dnscrypt-proxy). Otherwise, you can try copying it to [internal storage](https://termux.com/storage.html). 