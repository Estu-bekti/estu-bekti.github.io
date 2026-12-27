
---
title: "Modifikasi Boost Converter (Variasi Induktansi & Frekuensi Switching)"
date: 2026-12-27
summary: "Studi kasus modifikasi modul boost converter untuk menguji trade-off induktansi (L) dan frekuensi switching (f_sw) terhadap ripple, mode CCM/DCM, dan efisiensi."
vin_vout: "Vin [..] V -> Vout [..] V"
inductance_range: "[..] - [..] uH"
fsw_range: "[..] - [..] kHz"
controller: "[MOSFET / Gate Driver / MCU]"
---

## Modifikasi Hardware & Kontrol
- **Variasi Induktansi (L):** Jelaskan tap lilitan, bank induktor, atau modul terpisah beserta catatan resistansi kontak.
- **Variasi Frekuensi Switching (f_sw):** Jelaskan pengaturan timer/PWM, dead-time, dan kompensasi duty cycle.

## Metodologi & Setup Pengujian
- **Instrumen:** Osiloskop, probe tegangan/arus, DC power supply, beban resistif/elektronik, multimeter.
- **Prosedur:** Ubah satu variabel ($L$ atau $f_{sw}$) sambil mempertahankan $V_{in}$, $V_{out}$ target, dan arus beban.

## Hasil Eksperimen & Analisis Trade-Off

| Skenario | L (uH) | f_sw (kHz) | Ripple Vout / Arus | Mode / Efisiensi |
| :--- | :--- | :--- | :--- | :--- |
| Uji 1 | [..] | [..] | [..] | [..] |
| Uji 2 | [..] | [..] | [..] | [..] |

- **Trade-off L:** Induktansi lebih besar menekan ripple arus dan memperluas rentang CCM, tetapi menambah ukuran/rugi lilitan.
- **Trade-off f_sw:** Frekuensi lebih tinggi memperkecil komponen pasif, namun menaikkan rugi switching dan risiko ringing.
- **Kendala & Solusi:** Catat penanganan noise probe, panas MOSFET, atau overshoot saat transien.
