<div align="center">
  <img src="128x128@2x.png" width="160" alt="WebDynamite Logo" />

  <h1>WebDynamite</h1>
</div>

<p align="center">
  <a href="https://Webd.zogmc.dpdns.org">
    <img src="https://raw.githubusercontent.com/BrailStudio/WebDynamite/main/32x32.png" height="32" alt="Brail Studio Logo">
    <img src="https://img.shields.io/badge/Website-Visit%20The%20Website%20Now-111111?style=for-the-badge&labelColor=555555" alt="Visit The Website Now">
  </a>
</p>

<div align="center">  
  <h2>Self-hosted website and server management for Windows.</h2>
</div>

This repository holds **downloads only**. The application source is private and
lives in a separate repository; no source code is published here.

## Download

Pick the latest release on the right, or open
<https://github.com/BrailStudio/WebDynamite/releases>.

| File | What it is |
| --- | --- |
| `WebDynamite_<version>_x64-setup.exe` | NSIS installer â€” install this |
| `WebDynamite_<version>_x64_en-US.msi` | MSI installer â€” same product |
| `WebDynamiteCore.exe` | Core service only, for Windows-service installs |

The installer is self-contained: it ships the core service and the console starts
it automatically. One download runs the whole product.

## Requirements

- Windows 10 or 11, x64
- No runtime to install for the console itself; websites you host need their own
  runtime (Node.js, PHP, Python) already on the machine

## First run

1. Install and launch **WebDynamite**.
2. Wait a few seconds on first start while the core creates its database.
3. Register a website, point it at a project folder, start it.

Binaries are unsigned, so Windows SmartScreen warns on first run
("More info" â†’ "Run anyway").

## Notes

- Caddy is optional and not bundled. Static hosting and custom domains need it;
  process-based sites (Node.js, PHP, Python) work without it.
- The management API binds to `127.0.0.1` only.
- Issues and pull requests in this repository are not the development channel.

---

Â© 2026 BrailStudio. The application source is not published in this repository.
