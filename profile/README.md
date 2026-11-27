![Rosetta · Android Subsystem for Linux](https://raw.githubusercontent.com/Android-Subsystem-for-Linux/.github/main/profile/assets/rosetta.jpg)

## Linux containers on Android

We develop **Rosetta**, a runtime for running Linux containers on ARM64 Android devices. It runs inside an ordinary Android app, without root access or hardware virtualization. A gVisor userspace kernel handles Linux system calls, and Rosetta’s binary translator runs ARM64 and x86-64 programs.

我们开发 **Rosetta**，让 ARM64 Android 设备直接运行 Linux 容器。gVisor 提供 Linux 系统调用，Moby 和 BuildKit 提供容器管理与镜像构建，Rosetta 的指令翻译器负责执行容器里的程序。

### Android integration branches

The links below open the `rosetta` branch of each upstream fork.

| Area | Repositories |
| --- | --- |
| Linux system calls | [gVisor](https://github.com/Android-Subsystem-for-Linux/gvisor/tree/rosetta) |
| Container engine and image builds | [Moby](https://github.com/Android-Subsystem-for-Linux/moby/tree/rosetta) · [BuildKit](https://github.com/Android-Subsystem-for-Linux/buildkit/tree/rosetta) |
| Platform matching and mount support | [platforms](https://github.com/Android-Subsystem-for-Linux/platforms/tree/rosetta) · [sys](https://github.com/Android-Subsystem-for-Linux/sys/tree/rosetta) |
| Container management UI | [Arcane](https://github.com/Android-Subsystem-for-Linux/arcane/tree/rosetta) |
