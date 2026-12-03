# drm

Linux kernel mode setting for Foundation, spoken directly through the DRM
ioctls with no libdrm and no C.

It covers what a program needs to put pixels on a screen without a
compositor: list the connectors and CRTCs of a card, read a connector's
modes and encoders, find the CRTCs an encoder can drive, make a mapped dumb
buffer with a framebuffer over it, show that framebuffer through a CRTC,
flip between framebuffers at the vertical blank, and hand the card to the
next DRM master.

```
dependency drm ^0.1.0 registry foundation
```

| Call | Kernel request |
| --- | --- |
| `ReadResources(card)` | `DRM_IOCTL_MODE_GETRESOURCES` |
| `ReadConnector(card, id)` | `DRM_IOCTL_MODE_GETCONNECTOR` |
| `EncoderCrtc(card, encoder)` | `DRM_IOCTL_MODE_GETENCODER` |
| `CreateDumb(card, width, height)` | `CREATE_DUMB`, `ADDFB`, `MAP_DUMB`, `mmap` |
| `SetCrtc(card, crtc, connector, framebuffer, mode)` | `DRM_IOCTL_MODE_SETCRTC` |
| `ReadEncoder(card, encoder)` | `DRM_IOCTL_MODE_GETENCODER` |
| `PageFlip(card, crtc, framebuffer)`, `WaitFlip(card, milliseconds)` | `DRM_IOCTL_MODE_PAGE_FLIP`, `read` |
| `MarkDirty(card, framebuffer, width, height)` | `DRM_IOCTL_MODE_DIRTYFB` |
| `SetMaster(card)`, `DropMaster(card)` | `DRM_IOCTL_SET_MASTER`, `DRM_IOCTL_DROP_MASTER` |
| `DriverName(card)` | `DRM_IOCTL_VERSION` |

Lists are read twice, first for their counts and then for their contents,
and read again while a hotplug changes a count between the two requests.
Errors are errno values. A `DumbBuffer` unmaps its pixels and frees its
framebuffer and buffer when dropped; `SetCrtc` and `PageFlip` need the
card's DRM master. `FirmwareDriver` tells apart drivers such as `simpledrm`
that only show what the firmware left and give way to the real driver.

```fn
const resources = drm.ReadResources(card) else { return }
var index u32 = 0
while index < resources.ConnectorCount() {
    const connector = drm.ReadConnector(card, resources.Connector(index)) else {
        index += 1
        continue
    }
    match connector.Mode(0) {
        Some(mode): {
            const width = u32.From(mode.Width)
            const height = u32.From(mode.Height)
            const buffer = drm.CreateDumb(card, width, height) else { break }
            const crtc = resources.Crtc(0)
            discard drm.SetCrtc(card, crtc, connector.Id(), buffer.Framebuffer(), mode)
        }
        None: {}
    }
    index += 1
}
```

The structures follow the 64-bit layout of `drm_mode.h`; on a 32-bit target
every call returns errno 95.

Licensed under either of Apache-2.0 or MIT.
