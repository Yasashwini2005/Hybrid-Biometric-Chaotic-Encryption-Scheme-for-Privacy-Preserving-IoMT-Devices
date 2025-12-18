
# Biometric-Based Medical Image Encryption using Henon–Tent Chaotic Maps

This project implements a **secure medical image encryption system** based on **chaotic cryptography** and **biometric key generation**. It is designed to protect sensitive medical images (such as MRI/DICOM scans) by combining biometric information with chaos-based confusion and diffusion mechanisms, followed by rigorous cryptographic validation.

The system has been **implemented and tested on a Raspberry Pi**, demonstrating its feasibility for deployment on **resource-constrained edge devices** in healthcare and IoMT environments.

---

## 📌 Motivation

Medical images contain highly sensitive patient information and must be protected during storage and transmission. Traditional encryption algorithms are not always optimized for image data or edge devices.

This project explores an alternative approach using:

* **Chaotic maps** for strong randomness and sensitivity
* **Biometric features** to generate user-specific encryption keys
* **Multi-layer confusion–diffusion architecture** tailored for image encryption

---

## 🧠 System Overview

The encryption pipeline consists of the following stages:

1. **Biometric Feature Extraction**
   Statistical features (mean, variance, standard deviation, min, max) are extracted from a fingerprint image.

2. **Secret Key Generation**
   Biometric features are combined with medical image statistics and hashed using SHA-256 to produce a **128-bit secret key**.

3. **Chaotic Sequence Generation**
   A combined **Henon–Tent chaotic map** generates pseudo-random sequences that drive all encryption stages.

4. **Confusion Layers**

   * Pixel position scrambling
   * Cyclic row shifting
   * Dynamic S-box–based pixel substitution

5. **Diffusion Layers**

   * Cascaded XOR diffusion
   * Final bit-level chaotic XOR masking

6. **Decryption**

   * All encryption steps are reversed in exact order
   * Perfect reconstruction is achieved (verified using MSE)

---

## 🔐 Encryption Architecture

**Inputs**

* Medical image (DICOM or grayscale)
* Fingerprint image (biometric key source)

**Outputs**

* Encrypted medical image
* Secure key-dependent decryption

The encryption is:

* **Key-sensitive** (small changes cause large output differences)
* **Lossless** (original image recovered exactly)
* **Statistically secure** (validated using standard metrics)

---

## 📊 Security Validation

The project performs **comprehensive cryptographic analysis**, including:

* **Shannon Entropy** – measures randomness (near-ideal ≈ 8 bits)
* **NPCR** – sensitivity to single-pixel changes
* **UACI** – average intensity variation
* **Correlation Coefficient** – adjacent pixel dependency
* **Chi-square Test** – histogram uniformity
* **NIST Statistical Tests** – randomness validation

An overall **security score** is computed based on weighted contributions from these metrics.

---

## 🧪 Experimental Results

* Encrypted images show **no visible structure**
* Histograms are close to uniform
* Entropy values approach the theoretical maximum
* Correlation between adjacent pixels is nearly zero
* Decryption achieves **near-zero MSE**, confirming lossless recovery

Multiple medical images were tested to ensure consistency.

---

## 🖥️ Raspberry Pi Deployment

The complete system was:

* Executed on a **Raspberry Pi**
* Tested with real medical image inputs
* Demonstrated through a recorded deployment video

This confirms the system’s suitability for **edge-based medical data security** applications.

---

## ⚙️ Requirements

* Python 3.8+
* NumPy
* OpenCV
* Matplotlib
* SciPy
* Pillow
* pydicom


---


3. The program will:

   * Encrypt the image
   * Decrypt it
   * Perform full security validation
   * Generate visual analysis plots

---

## 📌 Key Highlights

* Biometric-driven encryption (not hardcoded keys)
* Chaos-based cryptographic design
* Multi-layer confusion and diffusion
* Full statistical security evaluation
* Raspberry Pi deployment
* Suitable for medical and IoMT applications

---

## 📄 Use Cases

* Secure medical image storage
* Telemedicine image transmission
* Edge-based healthcare security
* Academic research in image cryptography

---

## 👤 Author

**Yasashwini P**
GitHub: [https://github.com/Yasashwini2005](https://github.com/Yasashwini2005)

**Shrie Varshini**
GitHub: [https://github.com/ShrieVarshini2004](https://github.com/ShrieVarshini2004)

---

