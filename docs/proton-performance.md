# Proton performance fixes

The shader translator emits single-latch loops under Wine so the older
vkd3d-proton converter can compile six compute pipelines that previously
stalled. The host also records title placeholder reservations to avoid
repeated Wine memory queries. Build with the usual Windows target and use
the same D3D12 DLLs as the existing Proton setup.

The largest gain came from the separate wineserver patch. It replaces
linear memory-view lookups with an address-ordered tree while keeping the
existing list for cleanup. In two runs with the same checkpoint and camera
inputs, the 30-second measurement window went from 2.6 to 18.2 FPS and
median frame time fell from 312 to 50 ms.

## Build the matching wineserver

The [vendored patch](../scripts/wineserver-view-tree.patch.txt) is the tested
backport of [CachyOS wine-cachyos PR #50](https://github.com/CachyOS/wine-cachyos/pull/50),
commit `fd66dbc`. Apply it to wine-cachyos
`e3186244be1b83e0319ee6fa1b22d67e2ed76e47`
(tag `cachyos-11.0-20260428-proton-slr`), which matches the
`cachyos-11.0-20260429-slr` Lutris runner used for the test. Keep the
server protocol matched to the Wine client.

```sh
# In the matching wine-cachyos source checkout
git apply /path/to/VIctoria-Alexandrina/scripts/wineserver-view-tree.patch.txt
autoreconf -fi
mkdir -p build-server
cd build-server
../configure --enable-win64 --without-x --without-freetype --without-vulkan --disable-tests
make -j"$(nproc)" server/wineserver
```

After the old server in the game's dedicated prefix exits, prestart the
patched one and launch the game through the same Proton runner and prefix.
The bundled Wine loader prefers its own server when starting one itself.

```sh
WINEPREFIX=/path/to/game-prefix /path/to/build-server/server/wineserver -p30
```
