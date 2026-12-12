# 🛠️ Corne PCB Ultralight Build Log

A custom build log documenting the assembly, switch compatibility, and lighting options for the **Corne PCB Ultralight**.

---

## 📋 Overview & Specs

| Feature | Details |
| :--- | :--- |
| **PCB** | Corne PCB Ultralight |
| **Supported Switches** | Kailh Choc V1, Cherry MX (via Mill-Max), Gateron KS-33 (exclusive) |
| **Hot-Swap Support** | Yes (achieved by soldering Mill-Max compatible sockets) |
| **Lighting** | No native per-key backlight; external underglow supported via dedicated pins |

---

## 🔌 Switch Compatibility & Soldering

I ordered the **Corne PCB Ultralight** and soldered **Mill-Max compatible sockets** onto the board so that a single PCB can support both **Kailh Choc V1** and **Cherry MX** switches.

* **Dual Compatibility (Choc V1 + MX):** Installing Mill-Max sockets enables hot-swapping between Choc V1 and standard MX-style switches on the same PCB.
* **Gateron Low-Profile (KS-33) Limitation:** While this PCB technically supports **Gateron KS-33** switches, all three switch types cannot be supported simultaneously. If you set up the board for KS-33 switches, you cannot use Choc V1 or MX switches on the same PCB.

---

## 📸 Build Photos

<img width="3072" height="4096" alt="IMG_20261208_212206183" src="https://github.com/user-attachments/assets/18d17ce3-1bae-4219-959a-3382d309ebf3" />
<img width="4096" height="3072" alt="IMG_20261212_210022005" src="https://github.com/user-attachments/assets/0b709efa-076f-4469-928c-7564fcb35288" />

---

## 💡 Backlight & Underglow Notes

* **No Native Lighting:** The PCB does not feature built-in per-key backlighting or pre-installed underglow LEDs.
* **DIY Underglow Potential:** Dedicated pins are routed on the PCB to allow external underglow strips or LEDs. Using ZMK-compatible addressable RGB LEDs—such as **WS2812** or **SK6812E MINI**—should make underglow possible.
* **Status:** *Not yet tested.*
