## Source Code
```shell
git clone https://github.com/Asutorufa/yuhaiin.git
cd yuhaiin
```
## Gui
linux amd64
```shell script
export GO111MODULE=on
go install -v -tags=no_env github.com/therecipe/qt/cmd/...
go mod vendor
git clone https://github.com/therecipe/env_linux_amd64_513.git vendor/github.com/therecipe/env_linux_amd64_513
$(go env GOPATH)/bin/qtdeploy
```
windows amd64
```cmd
set GO111MODULE=on
go install -v -tags=no_env github.com/therecipe/qt/cmd/... 
go mod vendor
git clone https://github.com/therecipe/env_windows_amd64_513.git vendor/github.com/therecipe/env_windows_amd64_513
for /f %v in ('go env GOPATH') do %v\bin\qtdeploy
```
## kernel
linux 
```shell
go build -tags api -o deploy/linux/yuhaiin_kernel
```
windows
```shell
go build -ldflags="-H windowsgui -w -s" -tags api -o deploy/windows/yuhaiin_kernel.exe
```

## Windows Sysproxy
- Open `yuhaiin/gui/sysproxy/dll_windows` With Visual Studio 2019 And Build.  
Or  
- Download [dll_windows/Release](https://github.com/Asutorufa/yuhaiin/tree/master/gui/sysproxy/dll_windows/Release)  
Then Move x86/x64 Folder to deploy/windows/static/dll/

## Windows syso
Download [mingw-w64-release](https://sourceforge.net/projects/mingw-w64/files/mingw-w64/mingw-w64-release/) and Set Environment Variables
```cmd
windres.exe -o yuhaiin_windows_amd64.syso yuhaiin.rc
windres.exe -F pe-i386 -o yuhaiin_windows_386.syso yuhaiin.rc
```

## generate gRPC and protobuf
```shell
protoc --go_out=plugins=grpc:. --go_opt=paths=source_relative api/api.proto
protoc --go_out=plugins=grpc:. --go_opt=paths=source_relative config/config.proto
```