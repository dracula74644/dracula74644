<h1 align="center">Zeeshan Mirza</h1>

<p align="center">
  <code>offensive security</code> · <code>bug bounty</code> · <code>CTF</code> · <code>low-level Linux tooling</code>
</p>

<p align="center">
  <a href="https://twitter.com/Zeeshan87018094">
    <img src="https://img.shields.io/badge/%40Zeeshan87018094-282a36?style=for-the-badge&logo=x&logoColor=8be9fd" alt="X" />
  </a>
  <a href="https://dracula74644.github.io">
    <img src="https://img.shields.io/badge/dracula74644.github.io-282a36?style=for-the-badge&logo=githubpages&logoColor=bd93f9" alt="Site" />
  </a>
  <img src="https://img.shields.io/badge/Arch_Linux-282a36?style=for-the-badge&logo=archlinux&logoColor=8be9fd" alt="Arch Linux" />
</p>

---

### whoami

I break web applications and build the tooling I wish existed while doing it.

Most of my time goes to **web application testing** — SSRF, IDOR, authentication bypass, access control, server-side injection — plus **CTFs** when I want a problem with a known answer. The other half is writing the tooling: recon automation, lab infrastructure, and the occasional deep dive into a protocol stack nobody asked me to touch.

I work in Python and Bash, containerise things that deserve it, and run everything on Arch with Wayland.

### Focus

| Area | What that looks like |
| --- | --- |
| **Web application testing** | SSRF chains, IDOR, auth and access-control bypass, injection, business logic |
| **Recon and automation** | Subdomain and asset discovery, surface ranking, scripted triage |
| **CTF** | Web and misc categories, plus writing my own blueprints and catalogues |
| **Systems and protocols** | Bluetooth HID, Linux input internals, BlueZ, D-Bus, systemd |
| **Lab infrastructure** | Dockerised targets, payload hosting, callback endpoints |

### Featured

**[phonepad](https://github.com/dracula74644/phonepad)** — lend your Linux laptop's keyboard to your phone over Bluetooth, with nothing installed on the phone.

It registers a HID service record with BlueZ, claims the two privileged L2CAP ports a HID device has to listen on, grabs the keyboard off `evdev` with `EVIOCGRAB`, and translates every keystroke into a HID report. The phone pairs with it as an ordinary wireless keyboard, because from the phone's side that is all it is. No app, no network, no adb — it works when the two devices share no network at all.

`Python` · `BlueZ` · `D-Bus` · `evdev` · `systemd` · `GNOME Shell`

### Toolbelt

<p>
  <img src="https://img.shields.io/badge/Python-282a36?style=flat-square&logo=python&logoColor=f1fa8c" alt="Python" />
  <img src="https://img.shields.io/badge/Bash-282a36?style=flat-square&logo=gnubash&logoColor=50fa7b" alt="Bash" />
  <img src="https://img.shields.io/badge/Docker-282a36?style=flat-square&logo=docker&logoColor=8be9fd" alt="Docker" />
  <img src="https://img.shields.io/badge/JavaScript-282a36?style=flat-square&logo=javascript&logoColor=f1fa8c" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Linux-282a36?style=flat-square&logo=linux&logoColor=ff79c6" alt="Linux" />
  <img src="https://img.shields.io/badge/Git-282a36?style=flat-square&logo=git&logoColor=ff5555" alt="Git" />
</p>

### Stats

<p>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=dracula74644&layout=compact&theme=dracula&hide_border=true&bg_color=282a36&langs_count=8" alt="Top languages" />
</p>

---

<p align="center">
  <em>Most of what I build stays in private repos. What is public here is the overflow.</em>
</p>
