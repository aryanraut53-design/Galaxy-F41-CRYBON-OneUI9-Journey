<p align="center">
  <img src="assets/banner.svg" alt="Galaxy F41 running CRYBON 4.1" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Device-Galaxy%20F41%20(SM--F415F)-1f6feb?style=for-the-badge" alt="Galaxy F41">
  <img src="https://img.shields.io/badge/ROM-Vought%20CRYBON%204.1-38bdf8?style=for-the-badge" alt="CRYBON 4.1">
  <img src="https://img.shields.io/badge/One%20UI-9.0-7dd3fc?style=for-the-badge" alt="One UI 9.0">
  <img src="https://img.shields.io/badge/Android-17-3ddc84?style=for-the-badge" alt="Android 17">
</p>

# 🧊 Galaxy F41 × CRYBON 4.1 — My Little Porting Journey

Hi, I'm **Aryan** from Nepal. I'm not a professional developer — just a curious
"vibe coder" who loves tinkering with phones. This repo is my humble log of
how I got **Vought Project CRYBON Edition 4.1** (One UI 9.0 / Android 17)
running on my **Samsung Galaxy F41**, a phone Samsung left behind on
Android 12 / One UI 4.1.

I'm sharing this because maybe it helps another F41 / Exynos 9611 owner who
feels stuck. Please read the warnings before trying anything. 🙏

---

## 📱 My device

| | |
|---|---|
| Device | Samsung Galaxy F41 (SM-F415F) |
| Chipset | Exynos 9611 |
| ROM | Vought Project — CRYBON Edition V4.1 |
| One UI | 9.0 |
| Android | 17 |
| Kernel | LongPlus (f41) |
| Device identity shown | Galaxy A57 5G (spoofed by the ROM) |

## 🌧️ The honest story

CRYBON 4.1 was **not made for the F41**. When I first flashed it, it simply
would not boot. For **5 days** I kept modifying **super** and **vendor**
files, flashing, failing, restoring, and trying again.

The hardest parts for me were:

1. **Getting it to boot at all** — most attempts ended in bootloops.
2. **Fixing vendor for adaptive clock** — this took a lot of trial and error.

I almost gave up many times. But slowly, one small fix at a time, it booted.
Then dual SIM worked. Then it became my daily driver. That moment honestly
felt amazing. 🥹

> I'm still learning. If you know a cleaner or safer way to do any of this,
> please teach me — issues and pull requests are very welcome.

## 🧭 What I learned

- Same chipset ≠ same phone. The F41 and A51 share the Exynos 9611, but
  partitions, vendor blobs, camera and battery details still differ.
- **super** and **vendor** are where most porting pain lives.
- Always keep stock firmware ready. Odin saved me more than once.
- Patience is a real flashing tool. Five days of it, in my case.

## ⚠️ Please read before flashing anything

- This is **my personal journey log**, not an official guide and not
  affiliated with Samsung or the Vought Project team.
- Unlocking the bootloader **wipes your phone** and **trips Knox
  permanently**. Samsung Wallet / Samsung Pass will not work again.
- Banking apps and Play Integrity are **not guaranteed**.
- Flashing wrong files can **brick your device**. Back up everything and
  keep your stock firmware + Odin ready before you start.
- Everything you do is at your own risk. I can't take responsibility for
  damaged devices or lost data.

## 🙏 Credits & thanks

- **Vought Project team** — for CRYBON Edition and the Exynos 9611 work.
  Please support the original project: https://voughtproject.github.io/
- The Exynos 9611 community (A51 / M21 / M31 / F41 owners) whose posts and
  files helped me understand what I was doing.
- Everyone who answered beginner questions patiently. Thank you.

## 💀 The plot twist

Two days after I finally got CRYBON 4.1 booting on my F41, the Vought
Project team released **SATURN Edition V1.0 Stable with official F41
support** (S24 FE base, One UI 9.0, Full Galaxy AI, Secure Folder,
AppLock, Battery Health…).

Their flash guide? Format data → flash ROM.zip → reboot. Three steps. 😭

Meanwhile I had spent 5 days modifying super and vendor files and fighting
bootloops. Timing is cruel. But honestly, I don't regret it — anyone can
flash a zip, but I learned how this stuff actually works by doing it the
hard way. This repo exists because of those 5 days.

**My first decision: staying on CRYBON.** 🧊

SATURN is V1.0, its daily-driver stability on F41 was still unconfirmed,
and switching means a full wipe. My hand-made CRYBON 4.1 already worked as
my daily driver — and honestly, after 5 days of fighting for it, I wasn't
leaving it that easily.

## 🪐 Update (31 Dec 2026): I switched to SATURN

Plot twist again. After a few days as my daily driver, CRYBON started
**overheating** and the **battery would suddenly drain**. A phone you
can't trust to last the day is not a daily driver, no matter how much
love went into porting it.

So on **31 December 2026** I backed everything up, kept my CRYBON files
safe for rollback, and flashed **SATURN Edition V1.0** on the F41.

Current setup now:

| | |
|---|---|
| ROM | Vought Project — SATURN Edition V1.0 |
| One UI | 9.0 |
| Android | 17 |
| Kernel | Long+ (4.14.358) |
| Baseband | F415F (correct F41 baseband) |

I'm now testing heat and battery honestly against CRYBON — idle drain,
screen-on drain, charging heat, camera heat. Results and a fair
CRYBON vs SATURN comparison will be added here. If SATURN is worse,
CRYBON is one flash away. Either way, the F41 lives on. 💙

## 🌱 What's next

- [ ] Document my exact super/vendor changes step by step
- [ ] List what works / what doesn't (camera, VoLTE, fingerprint, battery…)
- [ ] Add screenshots (with personal info hidden 😅)
- [x] Try SATURN edition (flashed 31 Dec 2026)
- [ ] Compare CRYBON vs SATURN honestly (heat, battery, camera, daily use)

---

<p align="center">
  <i>Made with patience, bootloops, and hope — by a non-tech vibe coder who refused to give up.</i> 💙
</p>
