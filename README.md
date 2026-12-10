# Pickroute for Scoop

The [Scoop](https://scoop.sh) bucket for [Pickroute](https://github.com/Sepd0x/pickroute), a free CS2 server picker and mobile data router for Windows.

```powershell
scoop bucket add pickroute https://github.com/Sepd0x/scoop-pickroute
scoop install pickroute/pickroute
```

Scoop downloads `Pickroute.exe` from the GitHub release and checks its SHA-256. The app asks for admin rights when it starts, because routes and firewall rules are system settings. It updates itself, with a signature check.

Check your download against the SHA-256 on [Is it safe?](https://sepd0x.github.io/pickroute/is-it-safe/).
