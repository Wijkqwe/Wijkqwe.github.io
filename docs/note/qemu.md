# QEMU

## security_model（9p / virtfs 文件共享）

`security_model` 用于 `-virtfs` / `-fsdev` 的 9p 共享，决定 guest 文件的
所有者/权限信息如何映射到宿主机。

| 值 | 说明 |
| --- | --- |
| `passthrough` | 直接使用宿主机文件权限；guest 的 chown/chmod 会作用到宿主机，安全性最低 |
| `mapped-xattr` | 把所有者/权限存入宿主机文件的扩展属性（xattr），宿主机上显示为 QEMU 运行用户 |
| `mapped-file` | 同 `mapped-xattr`，但元数据写入隐藏文件，适合不支持 xattr 的文件系统 |
| `none` | guest 将所有文件视为同一用户，不保存元数据，最安全但丢失权限信息 |

示例：

```bash
qemu-system-x86_64 \
  -virtfs local,path=/home/user/share,mount_tag=hostshare,security_model=mapped-xattr \
  ...
```

guest 内挂载：

```bash
mount -t 9p -o trans=virtio,version=9p2000.L hostshare /mnt/share
```
