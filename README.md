# movbe-emu

Linux x86-64 kernel module that emulates `MOVBE` on older CPUs (Ivy Bridge, etc.). Built to run Droidloom without rebuilding AOSP.

## Install

On CachyOS or Arch (DKMS):

```bash
sudo pacman -S dkms clang lld linux-cachyos-headers
curl -fsSL https://raw.githubusercontent.com/bachnxuan/movbe-emu/main/install.sh | sudo bash
```

From a local checkout:

```bash
sudo dkms add .
sudo dkms install -m movbe-emu -v 0.2.0
sudo modprobe movbe_emu
grep -w movbe /proc/cpuinfo
```

## Implementation

Hooks 64-bit userspace `#UD` traps via `register_die_notifier()`, decodes `MOVBE` with the [bundled Linux x86 decoder](https://www.google.com/search?q=vendor/UPSTREAM.md), and emulates the byte-swapped access. Sets `X86_FEATURE_MOVBE` on online CPUs.

### Lazy patching

Enabled by default. On the first trap, eligible `MOVBE` loads in private mappings are patched in place:

* 16-bit loads (`AX`, `CX`, `DX`, `BX`): `MOV r16, [mem]` and `XCHG r8l, r8h`
* 32-bit loads (`EAX` through `EDI`): `MOV r32, [mem]` and `BSWAP r32`
* Single-threaded processes also fuse 16-bit `MOVBE + MOVZX` and 64-bit comparisons when flags are dead.

Everything else falls back to emulation. Kernel-mode `MOVBE`, single-stepping, and 32-bit processes are not supported.

Runtime controls:

```bash
cat /sys/module/movbe_emu/parameters/stats
echo 0 | sudo tee /sys/module/movbe_emu/parameters/patch
```

## Benchmark

i7-3770, 8 threads, 5.59M mixed 16- and 32-bit `MOVBE` loads over 16 MiB (30 runs per mode):

| Mode | Median | p95 | Throughput | Speedup |
| --- | --- | --- | --- | --- |
| Emulated (`patch=0`) | 1038.1 ms | 1421.0 ms | 5.4 M ops/s | 1x |
| Patched, cold (`patch=1`) | 2.14 ms | 2.71 ms | 2616.6 M ops/s | 486x |
| Patched, warm (`patch=1`) | 2.09 ms | 8.10 ms | 2678.6 M ops/s | 497x |
| Native `mov` + swap | 1.96 ms | 3.86 ms | 2846.9 M ops/s | — |

## Remove

```bash
sudo modprobe -r movbe_emu
sudo rm -f /etc/modules-load.d/movbe-emu.conf
sudo dkms remove -m movbe-emu -v 0.2.0 --all
```
