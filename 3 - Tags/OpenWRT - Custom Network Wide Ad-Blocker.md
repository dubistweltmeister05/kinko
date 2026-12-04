[[Linux]]
[[Networking]]
[[Operating systems]]

![[OpenWRT_Tomfoolery.excalidraw]]


## Router Selection 

The TP Link Archer C6 looks to be a nice choice for this. Costs around 3k, which is a bit expensive, but nice pricepoint for us to be at. Let's see if I find anything else that I can use for my setup.

### OpenWrt Router Buying Guide - Under ₹5,000 (Pune, India)

Finding a reliable OpenWrt-compatible router requires careful attention to specific hardware revisions. Budget consumer models frequently change internal chipsets while keeping the same model name. Buying in person allows you to verify these versions before purchasing.

#### Local IT Hubs in Pune

Head to these primary computer retail and networking markets where shops will let you inspect the box before buying:

*   **Tilak Road & Sadashiv Peth:** The main wholesale market for IT and networking gear in Pune (e.g., Leecomp, Pearltech, Nikhil Computers). 
*   **Deccan / FC Road:** Multiple specialized IT component dealers around Goodluck Chowk.
*   **Pimpri / Chinchwad (PCMC):** Check computer hardware vendors around Kalbhor Nagar and Chinchwad Station Road.

---

#### Top Locally Available Retail Models (Requires Version Checking)

When shopping in-store, always check the barcode sticker printed on the outer cardboard packaging (labeled **`Ver:`**, **`H/W Ver:`**, or **`Rev:`**) before paying.

| Model | Target Revision (Compatible) | Reject Revision (Do Not Buy) | Why It Matters |
| :--- | :--- | :--- | :--- |
| **Cudy WR3000** <br>*(~₹4,500 – ₹4,999)* | **Ver: 1.0** | Ver: 2.0 or 3.0 | **v1.0** uses the MediaTek MT7981B (Filogic 820) chip with native OpenWrt support. Later versions use incompatible Triductor SoCs. Best modern retail pick. |
| **TP-Link Archer AX23** <br>*(~₹3,200)* | **Ver: 1.0** or **1.20** | Ver: 2.0 or higher | **v1.x** uses the MediaTek MT7621DAT chipset (fully supported via web-flash). **v2.0** switched to Qualcomm IPQ50xx, which is unstable/unsupported. |
| **TP-Link Archer AX53** <br>*(~₹4,500 – ₹5,000)* | **Ver: 1.0** | Ver: 2.0 | **v1.0** has community OpenWrt builds (Qualcomm IPQ5018). **v2.0** is unsupported. *(Archer AX55 is also v1-only, but may cost slightly above ₹5k).* |
| **TP-Link Archer C6 / A6** <br>*(~₹2,200 – ₹2,600)* | **Ver: 2.0**, **3.0**, or **3.20** | Ver: 4.0 | Older stock (v2.x/v3.x) runs on Qualcomm/MediaTek. **Ver: 4.0** uses TP1900BN with tiny flash memory (never supported). |
| **TP-Link ER605 (Wired)** <br>*(~₹4,000 – ₹4,500)* | **Ver: 2.0** or **2.20** | Ver: 1.0 | Good if you only need a wired load-balancing OpenWrt router and plan to use separate access points for Wi-Fi. |

---

#### The Community Value Pick: Jio AirFiber IDU
If you are open to pre-tested homelab gear instead of brand-new retail boxes, look into discarded or surplus **Jio AirFiber Indoor Routers (JIDU6101 / 6111 / 6401)**.
*   **Why it's great:** They provide AX6000/AX3000 Wi-Fi 6, 512MB RAM, and 128MB+ flash for around ₹1,000–₹1,500. It is significantly more powerful than any brand-new ₹5,000 shelf unit.
*   **Where to find:** You can usually find these in local Pune tech circles, forums like TechEnclave, or Reddit communities like `r/homelabindia` / `r/homelabindiasales`. The community has automated scripts to flash them.

---

#### Retail Inspection Checklist

1.  **Locate the White Barcode Sticker:** Look at the white label on the outer box shrinkwrap or bottom panel. Find the product string (e.g., `Archer AX23(IN) Ver:1.20` or `WR3000 V1.0`). 
2.  **No Sticker Inspection = No Buy:** If retail staff refuse to let you check the exact hardware revision on the box label, do not proceed.
3.  **Beware of Older D-Link Stock (DIR-825):** Local dealers frequently push the *D-Link DIR-825 AC1200* (~₹1,800). Units sold in Indian stores today are usually revision **G1/Gx** or **Jx**, which use Realtek chipsets completely incompatible with OpenWrt.
4.  **Keep the Bill:** If a manufacturer has introduced new firmware downgrade protections (sometimes seen in recent AX23/AX53 v1.x batches), keep your bill intact so you can claim a return or warranty if flashing fails.