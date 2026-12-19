<div align="center">

<img src="docs/assets/banners/security.svg" alt="Security banner" width="100%">

</div>

# 🔐 Security policy

## Supported version

Fixes are made on the `main` branch (application version 2.0.0).

## 📮 Reporting a vulnerability

Please **do not open a public issue** for a security or safety problem. Email [shimulkumarshoishob@gmail.com](mailto:shimulkumarshoishob@gmail.com) with:

- what you found and where (file, function or message type),
- the steps to reproduce it,
- what could happen, especially if the **arm can move unexpectedly**.

This is a student research project, so we reply on a best-effort basis.

## 🛡️ What is protected

- Armband control messages are authenticated with **HMAC-SHA256** over a single-use challenge; the access key is not sent over the network.
- The armband stops streaming after 15 s without an authorised command.
- Joint limits, a speed cap, a vote filter and a stale-data guard sit between the model and the arm.

## ⚠️ Known limits

- The **EMG data stream is not encrypted**. Use a network you trust.
- **Model files (`.joblib`) can run code when loaded.** Load only models you trained or received from someone you trust.
- The safety layers reduce risk but are **not a certified safety system**, and MyoReach is **not a medical device**.

## 🔑 Handling secrets

- Copy `secrets.example.h` to `secrets.h`, use your own access key of at least 16 characters, and never commit that file.
- Do not post access keys, Wi-Fi passwords or personal EMG recordings in issues.

See also the [hardware safety checklist](README.md#-hardware-safety-checklist).

---

<div align="center">

[🏠 MyoReach home](README.md) · [📚 Documentation](docs/README.md) · [👥 Team](README.md#-team)

<sub>🦾 <b>MyoReach</b> · Capstone project, Department of CSE, <a href="https://www.ewubd.edu">East West University</a> · Supervised by Dr. Raihan Ul Islam</sub>

</div>
