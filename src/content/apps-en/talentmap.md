---
title: "Talent Map"
shortDescription: "Real-time classroom availability, campus map, and QR-based group room transfers for the FIME Coquimatlán academic community."
category: "Education & Academic Operations"
lastUpdated: "November 12, 2026"
platforms: ["Android", "Web"]
developer: "ICI Laboratories (Educational club)"
contactEmail: "icilaboratories@gmail.com"
order: 6
icon: "talentmap"
summary:
  whatIs: "Talent Map is a mobile application and web service for checking classroom and laboratory availability and recording group room transfers via QR codes on the FIME Coquimatlán campus."
  dataUsed: "Linked academic group identifier, operational role (group representative or deputy), device session token, and classroom transfer or release events."
  purposes: "Display real-time classroom availability and allow authorized group representatives to register room transfers and checkouts."
  contact: "icilaboratories@gmail.com"
accountDeletion:
  supported: true
  email: "icilaboratories@gmail.com"
  subject: "Unlink or Data Deletion Request — Talent Map"
offlineOnly: false
---

**Talent Map** is developed by **ICI Laboratories**, an independent student-led educational club.

Talent Map enables students and faculty to check classroom and laboratory availability and coordinate academic group room transfers using physical QR codes posted at campus spaces.

---

## 01. Usage modes and data processed

Talent Map operates under two distinct modes:

### Public campus map and classroom catalog
- **No login or registration required:** Any student or instructor can open the application and view the campus map, classroom operational status (*Released*, *Scheduled*, *In Use*, or *Closed*), and reference schedules without creating an account or providing personal data.
- **Local fallback cache:** The app caches the latest classroom catalog snapshot locally on the device so the map remains available during intermittent connectivity.

### Optional linking for group representatives
- **Temporary coordination code:** Authorized group leaders or deputies can link their device by entering a single-use temporary code generated from the academic coordination console.
- **Data stored when linking a device:**
  - Academic group identifier (for example, `4D`) and assigned role (`jefe` or `suplente`).
  - A cryptographic session token stored locally on the device and its hash stored on the Talent Map server to authenticate group actions.
  - Timestamps for device linking and latest operational activity.
- **Classroom activity logs:** When a linked representative registers a move to an available room or releases their current room, the server records an operational log entry containing the group identifier, role, origin room, destination room, and timestamp.

---

## 02. Device permissions

To enable its operational features, the mobile application requests only the following permissions:

### Camera (`android.permission.CAMERA`)
- **Exclusive purpose:** Scan physical QR codes posted at classroom and laboratory entrances (formatted as `talentmap://space/fime/<id>`).
- **Ephemeral on-device processing:** Camera frames are analyzed locally in memory strictly to detect QR codes. Talent Map **does not take photographs, record video, store images on the device, or transmit visual content to any server**.
- **Manual alternative:** Every lookup and room transfer action can also be performed by selecting the classroom directly from the campus map or room list without granting camera access.

### Internet access (`android.permission.INTERNET`)
- **Purpose:** Fetch updated classroom availability and submit device linking, transfer, or room release requests to the Talent Map server (`https://talentmap.ici-labs.com`).

---

## 03. Purposes of processing and ad-free operation

Information processed in Talent Map is used exclusively to:

1. Show the student and faculty community up-to-date classroom and laboratory occupancy and availability.
2. Verify that classroom transfer and checkout requests originate from an authorized group representative with an active session.
3. Allow academic coordinators to manage active groups, review operational room logs, and revoke sessions in the event of representative changes or lost devices.

Talent Map **contains no commercial advertising, ad-tracking SDKs, third-party data sales, or behavioral profiling**. It does not request or collect background GPS location, contacts, microphone audio, or personal files from your phone.

---

## 04. Unlinking and data deletion {#eliminacion-de-cuenta}

You can unlink your device or request removal of coordination records at any time:

- **From the mobile app:** Open the **Mi grupo** tab and tap **Desvincular en este teléfono** to immediately delete the local session token from your device.
- **From the coordination console:** Academic coordinators can immediately revoke any active session or issue a replacement code, which automatically invalidates the previous session.
- **By email:** You can request session revocation or deletion of associated records by writing to [icilaboratories@gmail.com](mailto:icilaboratories@gmail.com) or following the [privacy request procedure](/en/requests/).

---

## 05. Security and retention

Communications between the mobile application and the Talent Map server are encrypted via `HTTPS / TLS`. Activation codes expire after 15 minutes and are invalidated upon first redemption. Session tokens are stored on the server as cryptographic hashes (*SHA-256*) and can be revoked at any time.

---

## 06. Contact information

**Data controller:** Pedro Antonio Ibarra Facio, operating the independent educational club ICI Laboratories. See the [privacy request procedure](/en/requests/) for the common contact and exercise of rights.

For technical, operational, or privacy inquiries regarding Talent Map:

- **Privacy & Support Contact:** [icilaboratories@gmail.com](mailto:icilaboratories@gmail.com)
- **Web Service:** [https://talentmap.ici-labs.com](https://talentmap.ici-labs.com)
- **Privacy Center:** [https://privacy.ici-labs.com/en/](https://privacy.ici-labs.com/en/)
