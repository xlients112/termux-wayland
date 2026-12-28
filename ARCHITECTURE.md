# Termux-Wayland — Arsitektur Sistem (Rust + Zero-Copy AHardwareBuffer + Universal GPU)

> **Inspirasi & Kredit:** Arsitektur proyek ini terinspirasi oleh konsep *consumer-allocated AHardwareBuffer* dari [SuperTurtleDev/anland](https://github.com/SuperTurtleDev/anland) dan [lfdevs/anland-termux](https://github.com/lfdevs/anland-termux), serta menggabungkan jalur akselerasi GPU universal dari [xlients112/hyprland-termux](https://github.com/xlients112/hyprland-termux).

## 1. Filosofi & Pembagian 4 Komponen Utama

`termux-wayland` menjalankan kompositor Wayland modern (**Hyprland, Sway, KWin, Weston, Labwc**) secara **100% native di Android/Termux (Bionic libc, non-root)** tanpa *patch* kompositor dan tanpa ketergantungan satu vendor GPU:

1. **`android/` (APK Android — Consumer & Input UI):** Bertindak sebagai monitor (`SurfaceView`) dan input (Sentuh/Keyboard). Mengalokasikan memori GPU (`AHardwareBuffer`) dan meminjamkannya ke Termux.
2. **`daemon/` (`tw-daemon` — Otak Tengah & Universal Wayland Host):** Membuka soket Wayland standar (`wayland-0`) via `smithay` (*frontend-only*), mengelola server GPU, merender frame ke `AHardwareBuffer`, dan meneruskan input.
3. **`cli/` (`tw` — Remote Control Pengguna):** Biner CLI (`clap`) untuk menyalakan sesi (`run`), mengecek kesehatan sistem (`doctor`), dan membersihkan proses (`stop`).
4. **`core/` (`libtw_core.so` & `.rlib` — Protokol & NDK Bridge):** Pustaka bersama berisi paket biner (`#[repr(C)]`), transfer *File Descriptor* (`SCM_RIGHTS`), keymap Android → `evdev`, dan JNI Android.

## 2. Diagram Alur Data End-to-End

```text
+-------------------------------------------------------------------+

|                 WAYLAND COMPOSITORS & CLIENTS                     |
|      (Hyprland, Sway, KWin, foot, Firefox Wayland, GTK/Qt)        |
+---------------------------------+---------------------------------+
                                  │ Wayland Protocol (\$XDG_RUNTIME_DIR/wayland-0)
                                  ▼
+-------------------------------------------------------------------+

|                    DAEMON (`tw-daemon` - Rust)                    |
|  [Smithay Frontend]              [GPU Engine (`gpu.rs`)]          |
|   - Compositor / XDG / Seat       - Default: VirPipe + ANGLE      |
|   - Input -> wl_keyboard/pointer  - Opt-in: Turnip / PanVK        |
|                 │                                 │               |
|                 ▼                                 ▼               |
|  [Offscreen Display Bridge (`display.rs`)]                        |
|   - Recv AHardwareBuffer FD -> eglGetNativeClientBufferANDROID()  |
|   - Render tekstur akhir ke EGLImage / FBO (Y-Flip)               |
|   - Kirim FrameCommit + Release Sync Fence FD ke APK              |
+-----------------+---------------------------------+---------------+
                  ▲                                 │
                  │ UNIX Socket (SCM_RIGHTS)        ▼
+-----------------+---------------------------------+---------------+

|                 APLIKASI ANDROID (`android/` APK)                 |
|  [Rust JNI (`libtw_core.so`)]     [UI Kotlin/Java]                |
|   - AHardwareBuffer_allocate()     - SurfaceView (SurfaceFlinger) |
|   - Kirim Buffer FD ke Daemon      - Toolbar (Ctrl/Alt/Esc/Tab)   |
|   - Serialisasi Input -> Packet    - Soft & Hardware Keyboard     |
+-------------------------------------------------------------------+
```

## 3. Spesifikasi Protokol IPC & Metode Inti (`core/`)

Komunikasi antara APK (`Consumer`) dan `tw-daemon` (`Producer`) memakai **UNIX Domain Socket** dengan panjang path aman di bawah batas `sun_path` 107 byte (`$PREFIX/tmp/tw/tw.sock`).

* **`core/src/protocol.rs` (Struktur Paket `#[repr(C)]` + `bytemuck`):**
  * `PacketHeader`: `{ magic: u32 (0x54574C44), msg_type: u32, payload_len: u32, buffer_id: u32 }`.
  * `MsgType`: `BufferAlloc (1)`, `SurfaceResize (2)`, `FrameCommit (3)`, `InputEvent (4)`, `Heartbeat (5)`.
  * `InputPayload`: `{ kind: u32, code: u32, value: i32, x: f32, y: f32 }`.
* **`core/src/ipc.rs` & `jni.rs` (Metode Transfer Memori):**
  * `ipc::send_fd()` / `ipc::recv_fd()`: Menggunakan `nix::sys::socket::sendmsg` (`ControlMessage::ScmRights`) untuk mengirim FD `AHardwareBuffer` dan `sync_file` tanpa menyalin RAM.
  * `jni::nativeAllocateBuffers()`: Memanggil `AHardwareBuffer_allocate` (`R8G8B8A8_UNORM`, `GPU_SAMPLED_IMAGE | GPU_COLOR_OUTPUT`) sebanyak 3 slot (*triple-buffering*).
  * `jni::nativeDispatchKey()`: Mengonversi `AKEYCODE_*` lewat `keymap::ANDROID_TO_EVDEV` dan mengirim `InputPayload`.

## 4. Subsistem Daemon (`daemon/`) & CLI (`cli/`)

* **`daemon/src/gpu.rs` (Universal GPU Engine — Anti-Swapchain Error):**
  * **`auto` / `angle` (Default):** Menjalankan `libvirglserver.so --angle-vulkan` di latar belakang; menyetel `GALLIUM_DRIVER=virpipe` & `VK_ICD_FILENAMES=wrapper_icd.aarch64.json` (jalan mulus di Mali, Adreno, Exynos, Tensor).
  * **`turnip` (Opt-in):** `GALLIUM_DRIVER=freedreno` & `TURNIP_KMD=kgsl` untuk Snapdragon Adreno.
  * **`panvk` (Eksperimental):** `MESA_LOADER_DRIVER_OVERRIDE=zink` + `panvk_icd.json` dalam mode *offscreen EGLImage* (menghindari WSI swapchain PanVK).
* **`daemon/src/display.rs` (Offscreen Display Bridge):**
  * `DisplayBridge::import_ahb_fd()`: Mengimpor FD via `AHardwareBuffer_recvHandleFromUnixSocket`, mengikatnya ke `EGLClientBuffer` (`eglGetNativeClientBufferANDROID`) → `EGLImageKHR` → OpenGL ES FBO.
  * `DisplayBridge::render_and_commit()`: Merender hasil komposisi `smithay` ke FBO aktif (dengan koreksi *Y-flip*), mengekspor *sync fence* (`eglDupNativeFenceFDANDROID`), dan mengirim `FrameCommit`.
* **`daemon/src/wayland.rs` (Wayland Frontend):**
  * Menggunakan `smithay` (`default-features = false`, fitur `wayland_frontend` saja agar bebas dari `<libinput.h>` & `<gbm.h>`). Membuka `wayland-0` (`wl_compositor`, `wl_shm`, `xdg_wm_base`, `wl_seat`).
* **`cli/src/main.rs` (Biner `tw`):**
  * `tw run [--gpu <auto|angle|turnip|panvk>] <cmd>`: Menyalakan daemon, menyiapkan `$XDG_RUNTIME_DIR` pendek, dan mengeksekusi kompositor.
  * `tw doctor`: Mengecek Vulkan ICD, konektivitas soket, dan server VirGL.
  * `tw stop [--clean]`: Menghentikan daemon dan membersihkan soket sementara.

---
---

# Termux-Wayland — System Architecture (English)

> **Inspiration & Credits:** The architecture of this project is inspired by the *consumer-allocated AHardwareBuffer* concept from [SuperTurtleDev/anland](https://github.com/SuperTurtleDev/anland) and [lfdevs/anland-termux](https://github.com/lfdevs/anland-termux), incorporating the universal GPU acceleration pipeline from [xlients112/hyprland-termux](https://github.com/xlients112/hyprland-termux).

## 1. Architectural Philosophy & 4 Core Components

`termux-wayland` runs modern Wayland compositors (**Hyprland, Sway, KWin, Weston, Labwc**) **100% natively on Android/Termux (Bionic libc, non-root)** without patching compositor source trees or locking into a single GPU vendor:

1. **`android/` (Android APK — Consumer & Input UI):** Acts as the physical display (`SurfaceView`) and input source (Touch/Keyboard). Allocates GPU memory (`AHardwareBuffer`) and lends file descriptors to Termux.
2. **`daemon/` (`tw-daemon` — Central Brain & Universal Wayland Host):** Exposes a standard Wayland socket (`wayland-0`) via `smithay` (*frontend-only*), manages the GPU translation server, composites frames into `AHardwareBuffer`, and routes input events.
3. **`cli/` (`tw` — User Remote Control):** A `clap`-based CLI binary to start sessions (`run`), inspect GPU/socket health (`doctor`), and terminate background processes (`stop`).
4. **`core/` (`libtw_core.so` & `.rlib` — Protocol & NDK Bridge):** Shared Rust library unifying `#[repr(C)]` wire packets, `SCM_RIGHTS` FD passing, Android-to-Linux `evdev` keymaps, and Android JNI entry points.

## 2. End-to-End Data Flow

```text
+-------------------------------------------------------------------+

|                 WAYLAND COMPOSITORS & CLIENTS                     |
|      (Hyprland, Sway, KWin, foot, Firefox Wayland, GTK/Qt)        |
+---------------------------------+---------------------------------+
                                  │ Wayland Protocol (\$XDG_RUNTIME_DIR/wayland-0)
                                  ▼
+-------------------------------------------------------------------+

|                    DAEMON (`tw-daemon` - Rust)                    |
|  [Smithay Frontend]              [GPU Engine (`gpu.rs`)]          |
|   - Compositor / XDG / Seat       - Default: VirPipe + ANGLE      |
|   - Input -> wl_keyboard/pointer  - Opt-in: Turnip / PanVK        |
|                 │                                 │               |
|                 ▼                                 ▼               |
|  [Offscreen Display Bridge (`display.rs`)]                        |
|   - Recv AHardwareBuffer FD -> eglGetNativeClientBufferANDROID()  |
|   - Render final texture to EGLImage / FBO (Y-Flip)               |
|   - Send FrameCommit + Release Sync Fence FD to APK               |
+-----------------+---------------------------------+---------------+
                  ▲                                 │
                  │ UNIX Socket (SCM_RIGHTS)        ▼
+-----------------+---------------------------------+---------------+

|                 ANDROID APPLICATION (`android/` APK)              |
|  [Rust JNI (`libtw_core.so`)]     [Kotlin/Java UI]                |
|   - AHardwareBuffer_allocate()     - SurfaceView (SurfaceFlinger) |
|   - Send Buffer FD to Daemon       - Toolbar (Ctrl/Alt/Esc/Tab)   |
|   - Serialize Input -> Packet      - Soft & Hardware Keyboard     |
+-------------------------------------------------------------------+
```

## 3. IPC Protocol & Core Methods (`core/`)

Communication between the APK (`Consumer`) and `tw-daemon` (`Producer`) uses a **UNIX Domain Socket** kept strictly under the Linux kernel's 107-byte `sun_path` limit (`$PREFIX/tmp/tw/tw.sock`).

* **`core/src/protocol.rs` (`#[repr(C)]` Wire Structures + `bytemuck`):**
  * `PacketHeader`: `{ magic: u32 (0x54574C44), msg_type: u32, payload_len: u32, buffer_id: u32 }`.
  * `MsgType`: `BufferAlloc (1)`, `SurfaceResize (2)`, `FrameCommit (3)`, `InputEvent (4)`, `Heartbeat (5)`.
  * `InputPayload`: `{ kind: u32, code: u32, value: i32, x: f32, y: f32 }`.
* **`core/src/ipc.rs` & `jni.rs` (Memory Transfer Methods):**
  * `ipc::send_fd()` / `ipc::recv_fd()`: Wraps `nix::sys::socket::sendmsg` (`ControlMessage::ScmRights`) to pass `AHardwareBuffer` and `sync_file` FDs across processes without CPU memory copies.
  * `jni::nativeAllocateBuffers()`: Calls `AHardwareBuffer_allocate` (`R8G8B8A8_UNORM`, `GPU_SAMPLED_IMAGE | GPU_COLOR_OUTPUT`) for 3 triple-buffered slots.
  * `jni::nativeDispatchKey()`: Maps `AKEYCODE_*` via `keymap::ANDROID_TO_EVDEV` and dispatches an `InputPayload`.

## 4. Daemon Subsystems (`daemon/`) & CLI (`cli/`)

* **`daemon/src/gpu.rs` (Universal GPU Engine — WSI Swapchain-Free):**
  * **`auto` / `angle` (Default):** Spawns `libvirglserver.so --angle-vulkan` in the background; sets `GALLIUM_DRIVER=virpipe` & `VK_ICD_FILENAMES=wrapper_icd.aarch64.json` (works across Mali, Adreno, Exynos, and Tensor).
  * **`turnip` (Opt-in):** Configures `GALLIUM_DRIVER=freedreno` & `TURNIP_KMD=kgsl` on Qualcomm Adreno devices.
  * **`panvk` (Experimental):** Configures `MESA_LOADER_DRIVER_OVERRIDE=zink` + `panvk_icd.json` in *offscreen EGLImage* mode (bypassing PanVK's WSI swapchain layer).
* **`daemon/src/display.rs` (Offscreen Display Bridge):**
  * `DisplayBridge::import_ahb_fd()`: Imports the FD via `AHardwareBuffer_recvHandleFromUnixSocket`, binds it to an `EGLClientBuffer` (`eglGetNativeClientBufferANDROID`) → `EGLImageKHR` → OpenGL ES FBO.
  * `DisplayBridge::render_and_commit()`: Composites the active `smithay` scene into the target FBO (applying Y-flip correction), exports a sync fence (`eglDupNativeFenceFDANDROID`), and emits `FrameCommit`.
* **`daemon/src/wayland.rs` (Wayland Frontend):**
  * Builds `smithay` with `default-features = false` (`wayland_frontend` only, avoiding `<libinput.h>` & `<gbm.h>` on Bionic). Exposes `wayland-0` (`wl_compositor`, `wl_shm`, `xdg_wm_base`, `wl_seat`).
* **`cli/src/main.rs` (`tw` Binary):**
  * `tw run [--gpu <auto|angle|turnip|panvk>] <cmd>`: Starts `tw-daemon`, prepares a short `$XDG_RUNTIME_DIR`, and executes the target compositor.
  * `tw doctor`: Validates Android Vulkan ICD availability, socket health, and VirGL server status.
  * `tw stop [--clean]`: Gracefully stops `tw-daemon` and cleans up temporary sockets.

---

## 5. Detail Zero-Copy Pipeline, Frame Pacing & Bionic Compatibility (ID & EN)

### A. Alur Zero-Copy GPU Penuh (Tanpa CPU Readback)
1. **Client → Daemon (`zwp_linux_dmabuf_v1`):** `smithay` mengekspos ekstensi `linux-dmabuf` agar kompositor/klien Wayland (yang merender via `GALLIUM_DRIVER=virpipe` atau `turnip`/`panvk`) mengirim *handle* buffer GPU langsung ke `tw-daemon` tanpa melewati `wl_shm` (CPU).
2. **Daemon → APK (`EGLImage` + `AHardwareBuffer`):** `DisplayBridge` mengikat tekstur komposisi akhir langsung ke FBO milik `AHardwareBuffer` (`eglGetNativeClientBufferANDROID` → `eglCreateImageKHR`), lalu mengirim sinyal `FrameCommit` + *release sync fence FD* (`eglDupNativeFenceFDANDROID`) ke `SurfaceFlinger` Android.
3. **Frame Pacing `timerfd` (60/120Hz) & Anti-Stuck Key:**
   * Menggunakan `timerfd` pada loop `calloop` untuk mengatur ritme frame (*frame pacing*) yang stabil tanpa *busy-loop* CPU.
   * Melacak array status tombol aktif (`pressed_keys[256]`) di `Seat` dan otomatis melepas seluruh tombol (*force key-up*) ketika APK mengirim event `SurfaceFocusOut`.

### B. Tabel Kompatibilitas Android Bionic (`$PREFIX`)

| Masalah Lingkungan Bionic | Solusi Arsitektur di `termux-wayland` |
| :--- | :--- |
| **`<libinput.h>` & `<gbm.h>` absen di NDK/Termux** | `smithay` dikompilasi dengan `default-features = false` (hanya `wayland_frontend` & `renderer_glow`), membuang ketergantungan DRM/KMS & libinput. |
| **`shm_open` & `shm_unlink` absen di Bionic `libc.so`** | Emulasi berbasis file sementara di `$PREFIX/tmp/tw` melalui wrapper `nix` / `memfd` fallback untuk klien `wl_shm` lawas. |
| **Batas `sockaddr_un.sun_path` 107 byte** | Seluruh soket (`tw.sock`, `wayland-0`, `.virgl_test`) dipusatkan di direktori pendek `$PREFIX/tmp/tw/` (< 45 byte). |
| **Kebijakan W^X Android 10+ pada biner GPU** | Biner `virgl_test_server_android` dikemas sebagai `libvirglserver.so` di `jniLibs/arm64-v8a/` agar diekstrak ke `nativeLibraryDir` dengan izin eksekusi (`+x`). |
