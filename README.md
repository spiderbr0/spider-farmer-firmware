# Spider Farmer firmware and BLE compatibility

The catalog covers 60 firmware files for seven main-device families and ten wired device families. Two of the files are identical copies of the S-Station 1.12 image. Three companion data files are listed separately.

## Main devices

BLE modes describe the **application payload** on Bluetooth Low Energy. **Mixed** releases accept raw JSON, plaintext JSON frames, and AES-128-CBC encrypted JSON frames. They send plaintext replies, including in response to an encrypted request. **AES only** releases require encrypted JSON in both directions. **Plaintext** releases accept plaintext commands with no AES decoding branch in the command handler. Smart G12 accepts a JSON string directly through its writable BLE characteristic.

| Product | Model or board family | Product code | Mixed | AES only | Plaintext |
|---|---|---:|---|---|---|
| GGS Grow Controller | SF-GGS-CB | 1004 | 2.9, 2.13, 3.2, 3.11 | 3.12, 3.14, 3.20, 3.23 | — |
| GGS Pro Controller | SF-GGS-ICB | 1008 | 2.17 | 2.21, 2.22, 3.2, 3.3 | — |
| AC5 five-outlet power strip | SF-GGS-PS5 / S-ZC5 | 1002 | 2.9, 3.2, 3.9 | 3.12, 3.14, 3.23 | — |
| AC10 ten-outlet power strip | SF-GGS-PS10 / S-ZC10 | 1003 | 2.9, 3.2, 3.9 | 3.12, 3.14, 3.23 | — |
| GGS S-Station smart energy plug | SF-GGS-PS1 / US-110, US-240, EU-240 | 1007 | 1.4, 1.5 | 1.9, 1.12, 1.13 | — |
| SE light dimmer, confirmed on SE4500 | SF-GGS-LC / S-TG-A | 1005 | — | 1.7 | 0.2–0.9, 1.0, 1.1, 1.4, 1.5 |
| Smart G12 hydroponic system and grow light | SmartG12 | 1001 | — | — | 1.0, 1.7, 1.8 |

The first confirmed AES-only CB, AC5 and AC10 release is 3.12. The directly comparable S-Station releases bracket that change between 1.5 and 1.9.

**Early dimmer releases.** LC 0.2–0.9 accept raw JSON and plaintext JSON frames, as 1.0 does. They contain no BLE payload encryption.

**The Pro Controller has two hardware branches.** ICB 2.17, 2.21 and 2.22 identify project `SF-GGS-ICB` and ESP32-P4 silicon revisions 0.1–1.99. ICB 3.2 and 3.3 identify project `SF-GGS-ICB-V32` and revisions 3.1–3.99. The revision ranges do not overlap.

## Firmware files

**Original file creation dates are unknown.** The build column gives the embedded application descriptor or accessory build date. The modified column gives the original object's last-modified date in UTC. These dates can differ substantially. Sizes are exact bytes and SHA-256 covers the complete file. Release labels follow the filename. An internal descriptor that differs is shown in parentheses.

### GGS Grow Controller

| File (internal version if different) | Build date | Modified (UTC) | Bytes | SHA-256 |
|---|---|---|---:|---|
| [SF-GGS-CB-2.9.bin](SF-GGS-CB-2.9.bin) | 2025-03-22 | 2025-03-31 | 2,069,360 | `9a647cf8137ca8638bd7e4fd70c0a5032f4d8b24d445c99d394a4e43a2f695aa` |
| [SF-GGS-CB-2.13.bin](SF-GGS-CB-2.13.bin) | 2025-06-26 | 2025-07-08 | 2,081,136 | `b79b8c8bc296898e1de6cac01adb238e9627250b6c55a4331315717261666259` |
| [SF-GGS-CB-3.2.bin](SF-GGS-CB-3.2.bin) | 2025-08-29 | 2025-09-06 | 2,128,608 | `0fee676b8f580060ad87a52b2730285a0ee671a85daf9310b15ad9696d493cf6` |
| [SF-GGS-CB-3.11-0-2-1.bin](SF-GGS-CB-3.11-0-2-1.bin) | 2025-12-22 | 2025-12-23 | 2,173,872 | `d2bf69521699eb103487808f08c41ed944d82873e4adaff0c9923b116234b7eb` |
| [SF-GGS-CB-3.12-0-2-1.bin](SF-GGS-CB-3.12-0-2-1.bin) | 2026-01-06 | 2026-01-13 | 2,175,760 | `60743c6cf66eaf0b71930e0d4b6333a32f55571fc0abb09675fd3cff673224c8` |
| [SF-GGS-CB-3.14-0-2-1.bin](SF-GGS-CB-3.14-0-2-1.bin) | 2026-01-20 | 2026-01-28 | 2,183,136 | `e56d75bc9f92e8ad28f60e00b932b716019935c897ca0b745e93381b127c1fd8` |
| [SF-GGS-CB-3.20-0-2-1.bin](SF-GGS-CB-3.20-0-2-1.bin) | 2026-06-09 | 2026-06-17 | 2,202,848 | `346f6eb6f0646a5f53f7de6080c3df91eb28835d8441e956e551193b832bb5bd` |
| [SF-GGS-CB-3.23-0-2-1.bin](SF-GGS-CB-3.23-0-2-1.bin) | 2026-12-01 | 2026-12-22 | 2,222,240 | `85debac6096bf406fb27b3b898955b5b2a38fad448f3125257f80e09246fce31` |

### GGS Pro Controller

| File (internal version if different) | Build date | Modified (UTC) | Bytes | SHA-256 |
|---|---|---|---:|---|
| [SF-GGS-ICB-2.17.bin](SF-GGS-ICB-2.17.bin) | 2025-09-12 | 2025-09-19 | 4,232,192 | `ec3c6767fed3a87b94c4a83b614b3681a0fa730a86944f0974c71b9124cd4987` |
| [SF-GGS-ICB-2.21.bin](SF-GGS-ICB-2.21.bin) | 2026-03-31 | 2026-04-21 | 5,023,536 | `c0659af13fe0f2f46a7743ed19d803528b1a011f13db0fb11530d4316187e941` |
| [SF-GGS-ICB-2.22.bin](SF-GGS-ICB-2.22.bin) | 2026-06-30 | 2026-09-01 | 5,023,616 | `c33f724d946a165ae9bf2431cf64a4cc17750361a7004c189bbd6c73370042be` |
| [SF-GGS-ICB-3.2.bin](SF-GGS-ICB-3.2.bin) | 2026-06-12 | 2026-11-18 | 5,098,304 | `b265b541f9af9e088989baddb6b4f4f300658ab0e859f4e5fdd7d12d7d2b1e7f` |
| [SF-GGS-ICB-3.3.bin](SF-GGS-ICB-3.3.bin) | 2026-06-29 | 2026-11-18 | 5,098,416 | `929772a23bdb82dae30ca7a2fb946fe74889047a99d475cb45e1c0999d36fab7` |

### AC5 power strip

| File (internal version if different) | Build date | Modified (UTC) | Bytes | SHA-256 |
|---|---|---|---:|---|
| [SF-GGS-PS5-2.9.bin](SF-GGS-PS5-2.9.bin) (`2.7-2-g86ab87d`) | 2025-03-22 | 2025-03-31 | 1,626,832 | `af7be8db104c9c9f5e076f8bdc0fcb1a30bbb31efb2d7a306c052e6c62bce5da` |
| [SF-GGS-PS5-3.2.bin](SF-GGS-PS5-3.2.bin) | 2025-08-29 | 2025-09-06 | 1,639,408 | `1cf562277bd870f3cd7e404556aa93c4e2a20087751ce1422cc6e61e6f88dbee` |
| [SF-GGS-PS5-3.9-0-1-2.bin](SF-GGS-PS5-3.9-0-1-2.bin) | 2025-12-15 | 2025-12-22 | 1,645,376 | `cdbfff9a6e7397ee223393c6a7ad0793f758ccd697caaa9a31d474065ae11fe0` |
| [SF-GGS-PS5-3.12-0-1-2.bin](SF-GGS-PS5-3.12-0-1-2.bin) | 2026-01-06 | 2026-01-13 | 1,645,680 | `8d7e2a29c922da1538436cff89a751b97e0be4f04d03e4011d1c78b2da2d6627` |
| [SF-GGS-PS5-3.14-0-1-2.bin](SF-GGS-PS5-3.14-0-1-2.bin) | 2026-01-20 | 2026-01-28 | 1,649,872 | `34ac5277f1f92bbd25237513d67a9540a6386af023a874e1c6eb333127afeecd` |
| [SF-GGS-PS5-3.23-0-1-2.bin](SF-GGS-PS5-3.23-0-1-2.bin) | 2026-11-30 | 2026-12-22 | 1,662,464 | `4bad5b08d2ffcda9992863d488f0e4a79350997c421ba56eeeba6e7b92df1f30` |

### AC10 power strip

| File (internal version if different) | Build date | Modified (UTC) | Bytes | SHA-256 |
|---|---|---|---:|---|
| [SF-GGS-PS10-2.9.bin](SF-GGS-PS10-2.9.bin) (`2.5`) | 2025-03-10 | 2025-03-31 | 1,626,960 | `8e498accb30e5d3259d55d858b332d870eacf7e8e990892c6bec9e26b2f46123` |
| [SF-GGS-PS10-3.2.bin](SF-GGS-PS10-3.2.bin) (`3.0`) | 2025-08-29 | 2025-09-06 | 1,639,584 | `cb8a7b21d66ec40d5d35654f6a3d3e3f88c6a3b7fb0e45571513382d46b5fc52` |
| [SF-GGS-PS10-3.9-0-1-2.bin](SF-GGS-PS10-3.9-0-1-2.bin) | 2025-12-15 | 2025-12-22 | 1,645,632 | `5e813a57a811c6093b79da0a8a00a150adca49e56f0321144059a220f6ed734c` |
| [SF-GGS-PS10-3.12-0-1-2.bin](SF-GGS-PS10-3.12-0-1-2.bin) | 2026-01-06 | 2026-01-13 | 1,645,920 | `405635bd844ec7a1f5a308b12d91fc7bb6929689609d130e5999c923e7f7a30e` |
| [SF-GGS-PS10-3.14-0-1-2.bin](SF-GGS-PS10-3.14-0-1-2.bin) | 2026-01-20 | 2026-01-28 | 1,650,128 | `5bd379133aa3855e09cc343ac7b16d1ff0c7c65c41a25fcb4a88b5cd79a29dbf` |
| [SF-GGS-PS10-3.23-0-1-2.bin](SF-GGS-PS10-3.23-0-1-2.bin) | 2026-11-30 | 2026-12-22 | 1,662,720 | `99a3c197c720544b0169b80b8a78dd811113d900c0614fc8d6d36ab4fdda3ad5` |

### S-Station plug

| File (internal version if different) | Build date | Modified (UTC) | Bytes | SHA-256 |
|---|---|---|---:|---|
| [SF-GGS-PS1-1.4.bin](SF-GGS-PS1-1.4.bin) (`V1.4-1-g0e640aa`) | 2025-06-18 | 2025-09-19 | 1,801,568 | `5e673984f77c4c7e6f9ac528262e28f9754881bea97392778a661ff81128fe1e` |
| [SF-GGS-PS1-1.5.bin](SF-GGS-PS1-1.5.bin) (`V1.5`) | 2025-08-25 | 2025-10-24 | 1,801,600 | `2375c224d774aa87c715157a2ab21999e225ed02caed549ed96d4c1a41a11f86` |
| [SF-GGS-PS1-1.9-0-1-2.bin](SF-GGS-PS1-1.9-0-1-2.bin) | 2026-02-12 | 2026-03-02 | 1,831,952 | `ba9f68d5bf4a339d73f91dd8779ca75a27dfc931085e0f6589635672c511cc40` |
| [SF-GGS-PS1-1.12-0-1-2.bin](SF-GGS-PS1-1.12-0-1-2.bin) | 2026-10-16 | 2026-11-23 | 1,838,576 | `fe0445297599e599652fb26e69cb690fbd379e57acf23105c647f64f11e49e34` |
| [SF-GGS-PS1-1.13-0-1-2.bin](SF-GGS-PS1-1.13-0-1-2.bin) | 2026-11-20 | 2026-12-22 | 1,844,320 | `fd8599fefdb9e517a2145a976042a5345ce1ac1326413da53df290aa13157b48` |
| [GGS-PS1-1.12.bin](GGS-PS1-1.12.bin) | 2026-10-16 | 2026-11-19 | 1,838,576 | `fe0445297599e599652fb26e69cb690fbd379e57acf23105c647f64f11e49e34` |

`GGS-PS1-1.12.bin` is the same image under the name pattern of the wired accessories. The S-Station can operate as a wired device.

### S-TG-A light dimmer

| File (internal version if different) | Build date | Modified (UTC) | Bytes | SHA-256 |
|---|---|---|---:|---|
| [SF-GGS-LC-0.2.bin](SF-GGS-LC-0.2.bin) (`0.1-1-gf922534-dirty`) | 2024-05-08 | 2024-05-15 | 1,433,040 | `63b6561adb6200513ea9d788e6da0071e92d6873247b34f2f73b09fb84b5a857` |
| [SF-GGS-LC-0.3.bin](SF-GGS-LC-0.3.bin) (`0.2-2-g050360b`) | 2024-05-09 | 2024-05-15 | 1,433,152 | `4ff4cde95e63a3b37a623fb3ba6e488668f8a34386d5c9b600231a664fcbc2d8` |
| [SF-GGS-LC-0.4.bin](SF-GGS-LC-0.4.bin) (`0.3-4-gd425f7c`) | 2024-05-09 | 2024-05-15 | 1,433,856 | `4a9bc7bcb39334590b0574c966e59fc713350f7c3f5b38e9b66128d96d77cde2` |
| [SF-GGS-LC-0.5.bin](SF-GGS-LC-0.5.bin) (`0.4-3-g06c2abc`) | 2024-05-10 | 2024-05-15 | 1,433,920 | `e898b420bf7cf1d35d6c670b4073fb74eb2cc0d5ab41ebc57486db6b8b492087` |
| [SF-GGS-LC-0.6.bin](SF-GGS-LC-0.6.bin) (`0.4-6-g51114f1`) | 2024-05-11 | 2024-05-15 | 1,434,272 | `18dc3c91a3f66132d0f11b7a30a82a1ee236854393b1c1219be28ee8f180319a` |
| [SF-GGS-LC-0.7.bin](SF-GGS-LC-0.7.bin) | 2024-05-11 | 2024-05-15 | 1,434,176 | `d61467a3999cf277873d5d2974a910646c8256c8d33c69822a71362906d34797` |
| [SF-GGS-LC-0.8.bin](SF-GGS-LC-0.8.bin) (`0.7`) | 2024-05-11 | 2024-05-15 | 1,434,560 | `f0e825170191c2d2efb6ca17ad84f2d885bce63ad8286a8b2078818e8c661ac9` |
| [SF-GGS-LC-0.9.bin](SF-GGS-LC-0.9.bin) (`SF-GGS-LC-0.8-2-g9081590-dirty`) | 2024-05-12 | 2024-05-15 | 1,391,936 | `b73cdfe06b526bd4059ad67f45fdb8fd41449155d18e796449b13cf4230c4dc1` |
| [SF-GGS-LC-1.0.bin](SF-GGS-LC-1.0.bin) (`0.9-3-g304091c-dirty`) | 2024-05-13 | 2024-05-15 | 1,392,480 | `fa85b48cf7dcbc36a7d392a4eaaf2be63d442fd103cb2f948fc1a19126fdd564` |
| [SF-GGS-LC-1.1.bin](SF-GGS-LC-1.1.bin) (`v1.0`) | 2024-05-14 | 2024-05-15 | 1,392,880 | `fa7d3f59d2403bafa5a6a60a5168ab119cd8565682fb6b8801bb1baf766cae0e` |
| [SF-GGS-LC-1.4.bin](SF-GGS-LC-1.4.bin) (`1.3-2-gec65b51-dirty`) | 2024-05-20 | 2024-05-22 | 1,393,552 | `b600f1fbd5a33d59fe148986fdb04e053b8f9a1c4d23a90b4b16122a9507fb47` |
| [SF-GGS-LC-1.5.bin](SF-GGS-LC-1.5.bin) (`1.4-14-ga9f33be-dirty`) | 2024-07-11 | 2024-12-10 | 1,512,320 | `6dc2f8ba6461d865e4252123e81bfc7dd578eeb6a4f645ac9bb0c3dd6e6701e5` |
| [SF-GGS-LC-1.7-0-1-2.bin](SF-GGS-LC-1.7-0-1-2.bin) | 2026-01-09 | 2026-01-12 | 1,609,296 | `51b5b10068cb845fe96c708b3c811a83ed3b4ff9b2369769733061b1885d85fa` |

LC 0.7 and 0.8 are different images with the same application descriptor. LC 0.8 additionally contains the build time May 12, 2024 15:07:32 and is the first
release that names the board `S-TG-A-PCB-V3.0`.

### Smart G12

| File (internal version if different) | Build date | Modified (UTC) | Bytes | SHA-256 |
|---|---|---|---:|---|
| [SmartG12-1.0.bin](SmartG12-1.0.bin) | 2023-04-20 (SDK) | 2024-08-30 | 5,273,760 | `a40b626f8351a63c6ae1ce286a108d95a3be7b64504b8cd2e5a24e709771659b` |
| [SmartG12-1.7.bin](SmartG12-1.7.bin) | 2024-03-05 (SDK) | 2025-10-17 | 5,329,344 | `97f5bbd9eb9deaeccf48f4f44369843f2787bbd3b8a69e35e8b1d98c3d57e31f` |
| [SmartG12-1.8.bin](SmartG12-1.8.bin) | 2024-03-05 (SDK) | 2026-01-15 | 5,310,528 | `f832d90c614f1c71b9c82db3683b13aff3374c5c811a8159f3c1af0a56a799f8` |

The Smart G12 descriptors identify the ESP-IDF SDK build. The application build dates are unknown. For AC10, the 2.9 and 3.2 images contain the filename version as a separate literal alongside their older descriptor versions. AC10 2.9 reports a March 22, 2025 build-time string in its status serializer.

## Wired sensors and accessories

These products communicate over RS-485. During an accessory update the phone uses BLE to reach the parent controller, which relays the transfer over the wired bus. The parent’s BLE mode applies to that wireless leg.

| Product | Firmware model | Wired type | Hardware | Firmware releases |
|---|---|---|---|---|
| Three-in-one soil temperature, moisture and conductivity probe | GGS-STHE | `0xAA01` | 2.0 | 2.2 |
| Air temperature and humidity sensor | GGS-SH | `0xAA02` | 4.0 | 2.1 |
| CO₂ sensor | GGS-CO2 | `0xAA03` | 2.8 | 2.0, 2.2 |
| CO₂ sensor, newer hardware | GGS-CO2 | `0xAA03` | 3.8 | 2.2 (no file known) |
| Inline exhaust fan | GGS-AE | `0xAA06` | 4.0 | 2.4, 2.6 |
| Four-in-one sensor | GGS-SENSOR4, named GGS-PPFD in CB 2.9 | `0xAA0A` | 4.0 | 2.2 |
| Grow-room heater | GGS-HEATER | `0xAA0B` | 3.0 | 3.9 |
| Dehumidifier | GGS-CDH | `0xAA0D` | 1.0 | 1.4 |
| Humidifier | GGS-HUMIDIFIER | `0xAA0E` | 5.0 | 2.1 |
| Two-in-one light/control adapter, second generation | GGS-APLC2 | `0xAA0F` | 1.0 | 2.1 (no file known) |
| Five-in-one environmental sensor | GGS-SENSOR5 | `0xAA10` | 2.0 | 2.4, 2.5 |
| GGS IR Remote / AC Companion | GGS-IR / SF-IRAC | `0xAA13` | 1.0 | 1.3 |

Each image targets one hardware version. The sensor and accessory images embed their wired type, target hardware and firmware version, and these values match the filenames. Both CO₂ images target hardware 2.8 and are not for hardware 3.8.

### Sensor images

| File (internal version if different) | Build date | Modified (UTC) | Bytes | SHA-256 |
|---|---|---|---:|---|
| [GGS-STHE-2.2.bin](GGS-STHE-2.2.bin) | 2025-02-24 | 2025-06-23 | 13,744 | `62ece32722cdf1c043a7af0bf6b206c9ea12a22faf85c6350ee74f62f5a40cac` |
| [GGS-SH-2.1.bin](GGS-SH-2.1.bin) | 2025-04-14 | 2025-06-23 | 19,696 | `ad5443b63bb16d41b70f321ba30fe6e4d74338f0afa14bac3ee8cb26454ea5e2` |
| [GGS-CO2-2.0.bin](GGS-CO2-2.0.bin) | 2025-04-07 | 2025-06-23 | 16,876 | `3c73a1cafb65310fad27fd6d95ea1788a01652b67e940f54d6010848266e739f` |
| [GGS-CO2-2.2.bin](GGS-CO2-2.2.bin) | 2025-09-08 | 2025-11-18 | 16,912 | `fe043a31a9c96ec0830d5d0cd57c18859efb171a513a457da0ae72b211edaea2` |
| [GGS-SENSOR4-2.2.bin](GGS-SENSOR4-2.2.bin) | 2025-04-30 | 2025-06-23 | 19,264 | `471764d972e702ae214641e3809ae8ad2eae00b51336e15d3fe3dfd70267d821` |
| [GGS-SENSOR5-2.4.bin](GGS-SENSOR5-2.4.bin) | 2026-02-04 | 2026-11-19 | 21,508 | `565932fddfb18d4f6e860f7990c71583f81b6a521075aa197dad0423a773c5af` |
| [GGS-SENSOR5-2.5.bin](GGS-SENSOR5-2.5.bin) | 2026-06-01 | 2026-11-19 | 21,624 | `10cee6e8bf4d437ed121f19b9b93eb515bc6f4bf604f159a89cef73e67fa7d9a` |

### Accessory images

| File (internal version if different) | Build date | Modified (UTC) | Bytes | SHA-256 |
|---|---|---|---:|---|
| [GGS-AE-2.4.bin](GGS-AE-2.4.bin) | 2025-09-25 | 2026-03-18 | 15,704 | `4e515fc6344b14e51f13ce248f54405a9ddf151d5eb7c44c42e8be3ad5334851` |
| [GGS-AE-2.6.bin](GGS-AE-2.6.bin) | 2026-02-26 | 2026-03-18 | 15,860 | `e37757e6d4f93471c81ac34dfbbc8194788cb96db26d2b1895a295f4f1e229aa` |
| [GGS-CDH-1.4.bin](GGS-CDH-1.4.bin) | 2025-02-22 | 2025-06-23 | 16,584 | `24151929517024214d489058a93a341ec1b1fc28de68a97c614ee9eb606afe36` |
| [GGS-HEATER-3.9.bin](GGS-HEATER-3.9.bin) | 2025-12-16 | 2026-11-20 | 24,228 | `bf7ddf1b819ba442507f67636d8515a440ad9e65e12a56e120dcf973fdd14580` |
| [GGS-HUMIDIFIER-2.1.bin](GGS-HUMIDIFIER-2.1.bin) | 2025-05-14 | 2025-06-23 | 17,956 | `637a3e57c4690a094fa397f0fcdd0f3c15229c86fc360b617d694d9566865b69` |
| [GGS-IR-1.3.bin](GGS-IR-1.3.bin) | 2025-10-27 | 2026-11-19 | 59,716 | `3a935826780de84c032f16ae12e4c36b99294136b225cf15332e50e23ec74a5c` |

### Other wired device identities

No firmware file or version is known for the following accessory models. AC5, AC10 and S-Station can also operate as wired devices under type codes `0xAA05`, `0xAA07` and `0xAA0C`, respectively. Their main firmware is listed above.

| Wired type | Model | Product or function |
|---|---|---|
| `0xAA04` | GGS-AP2 | Two-in-one light and fan adapter |
| `0xAA08` | GGS-BF | Clip fan, including ClipFan6 |
| `0xAA12` | GGS-APDRY | Accessory listed by CB 2.13 and 3.2. Retail identity unknown. |
| `0xAA14` | GGS-WATER | Water leak and level detector with refill monitoring |

### Retail models with unresolved firmware assignments

- **SF lights** — SF1000, SF2000, SF2000 Pro, SF4000 and SF7000 support same-model daisy chaining. Their firmware families are unconfirmed. The GGS controller manual excludes SF300, SF600 and SF1000D from its dimmer connection.
- **G lights** — The dimmer firmware family is unconfirmed for G1000W, G1200W, G1500, G3000, G4500, G5000, G7000 and G8600, including the Wi-Fi/Bluetooth edition of the G3000.
- **SE lights** — SE4500 has a confirmed S-TG-A dimmer running 1.7. The same firmware assignment remains unconfirmed for SE1500, SE3000, SE5000, SE7000 and SE1000W.
- **150 mm ventilation system** — SF-FanFilter and SF-FanFilter-Pro use a wired blower connection. Assignment to GGS-AE requires matching wired type `0xAA06` and hardware 4.0.
- **GrowCam Pro** — Firmware family, version and BLE payload mode are unknown.

## Companion data files

`SmartG12-1.1.bin` contains the same 461-entry timezone dictionary as `timeZone-1.bin`. The two files have identical hashes. `timeZoneNoDst-1.bin` contains the corresponding rules without daylight saving time. Firmware version and BLE mode do not apply to these dictionaries.

### Timezone data

| File (internal version if different) | Build date | Modified (UTC) | Bytes | SHA-256 |
|---|---|---|---:|---|
| [SmartG12-1.1.bin](SmartG12-1.1.bin) | — | 2025-09-19 | 15,581 | `b95662f059d0bf1408962272cb98da4820fa0e20c7582e0aca1d0613e33986ef` |
| [timeZone-1.bin](timeZone-1.bin) | — | 2025-09-19 | 15,581 | `b95662f059d0bf1408962272cb98da4820fa0e20c7582e0aca1d0613e33986ef` |
| [timeZoneNoDst-1.bin](timeZoneNoDst-1.bin) | — | 2025-09-19 | 12,790 | `160ea35cf1e19667f915bf4282be04ac279222756de0de2afc27d6d63b1674e8` |
