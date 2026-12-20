# RealtekRTL8111 3.0.0 (build 3.0.4) hp4: HP ProBook 4 G1i branch

Branch `hp-probook-4-g1i` of a fork of [Mieze/RTL8111_driver_for_OS_X](https://github.com/Mieze/RTL8111_driver_for_OS_X).
Used on an HP ProBook 4 G1i (Arrow Lake-H, RTL8168H, mcfg 30) running macOS Tahoe with OpenCore and
[S0ixStandby](https://github.com/bangmaple/S0ixStandby/tree/hp-probook-4-g1i) (Deep Idle / S0ix sleep).
Full machine setup: https://github.com/bangmaple/HP-PROBOOK-4-G1i-HACKINTOSH

Base: upstream 3.0.0 build 3.0.4, commit `a3dad34` (the official release binary on this machine was built from it).
Upstream credit, license and the upstream README are unchanged.

## What changed and why

Everything is opt-in with the boot-arg `-rtlsleepl12`; without it the driver behaves like upstream.

| Patch | Change | Why |
|---|---|---|
| hp2 | At the system-sleep action, arm ASPM L1.2 / CLKREQ as Linux r8169 `rtl_hw_aspm_clkreq_enable(true)` does; restore on wake | The link stayed out of L1.2 during Deep Idle, so the PCH south port never gated and the package never reached PC10. |
| hp3 | The arm also enables LTR (Linux `rtl_enable_ltr`, RTL_GIGA_MAC_VER_46..48 block); all LTR registers restored on wake | First sleep of each boot stayed at PC2: in D3hot/L1.2 the PMC saw a south-port LTR of 0 us. hp2 had left out the `rtl_enable_ltr()` call Linux makes. With hp3 the first sleep after boot reaches PC10. |
| hp4 | Link-poll watchdog for the 8168H: the timer starts in `enable()`; while the link is down it reads PHYstatus once per second and calls `checkLinkStatus()` if LinkStatus is set (logs `link-up found by poll`). While down, the ioreg property `HP link poll` shows polls, hits, PHYstatus, BMSR (read twice, latched), ANLPAR, GBSR, IntrStatus | Ethernet showed `media inactive` with a cable plugged in. Upstream detects the 8168H link only from the LinkChg interrupt (the poll timer is not started for this chip), so a missed interrupt would leave the link `inactive`. Cause not proven (cable, port or lost interrupt); hp4 publishes the PHY registers so the next boot shows which. Not gated by the boot-arg |

## Boot-args used on the HP

`-rtlsleepl12`

## Build

No Xcode is needed. `hp-build/Makefile` mirrors the Xcode target with plain clang and uses the official 3.0.4
release Info.plist (the source Info.plist has unexpanded Xcode variables):

```sh
git clone https://github.com/acidanthera/MacKernelSDK && git -C MacKernelSDK checkout 3f75008
cd hp-build && make SDK=$PWD/../MacKernelSDK OUT=out
shasum -a 256 out/RealtekRTL8111.kext/Contents/MacOS/RealtekRTL8111
```

The results are byte-identical to the binaries used on the machine:

| Build | sha256 (Contents/MacOS/RealtekRTL8111) |
|---|---|
| hp4 (staged, not installed; `Info.plist` marks `hp4`) | `e23d7ccb93c07e599e1dc9a690f3e15fee78fc8f215cd74f9ed53443d256a53a` |
| hp3 (installed) | `a4188850bc89b98f885366c23035d30b62df6e1ae2bfa77404eae0a2afd8f953` |
| hp2 (commit `5c06cd2`) | `72a26db21fafb30419ce4ae7f46978ca6a0566712614bed359b3cbe57001bbc5` |

This clang build is not byte-identical to Mieze's Xcode release; the unpatched source built this way has the same
imports as the official binary.
