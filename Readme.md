# 🌡️ DHT11 STM32 Driver

A **lightweight STM32 driver** for the **DHT11 temperature & humidity sensor**, implemented using the **HAL library**.  

This driver reads the **DHT11 sensor** with precise timing, decodes the 40‑bit frame, verifies the checksum, and returns **temperature** and **humidity** values.  

> Example uses **GPIO PC10** as the data pin.

---

## ⚙️ Features

- ✅ **Language:** C (STM32 HAL)  
- ⏱ **Timing:** Hardware timer at **1 MHz** (1 µs tick)  
- 📡 **Protocol:** Full DHT11 sequence (start signal → sensor response → 40-bit read → checksum)  
- 🛠 **Structure:**  
  - `DHT11.h` — Public API and types  
  - `DHT11.c` — Driver implementation (pin mode switching, timing, read logic)  
  - Example files under `Core/Inc` and `Core/Src`  

---

## 🔌 Wiring

| DHT11 Pin | STM32 Connection | Notes |
|-----------|----------------|-------|
| VCC       | 3.3V           | Power supply |
| DATA      | PC10 (GPIO)    | Configure as **open-drain with pull-up** |
| GND       | GND            | Ground |

💡 Recommended: **4.7 kΩ external pull-up** on the DATA line.

---

## ⚡ Setup

### 1️⃣ Configure Timer

Set up a basic timer (e.g., `htim2`) at **1 MHz** for **1 µs ticks**.

```c
// Example in CubeMX or in code
// Timer configured to 1 MHz (1 µs period)
```

### 2️⃣ Initialize Driver

```c
DHT11_HandleTypeDef hdht;
DHT11_Init(&hdht, &htim2, GPIOC, GPIO_PIN_10);
```

### 3️⃣ Read Sensor

```c
uint8_t temperature = 0;
uint8_t humidity = 0;

if (DHT11_Read(&hdht, &temperature, &humidity) == DHT_OK) {
    // ✅ Successful read: use values
} else {
    // ❌ Handle error: timeout or checksum failure
}
```

---

## 🛑 Error Codes

| Code                    | Meaning                          |
|-------------------------|----------------------------------|
| `DHT_OK`                | Read successful                  |
| `DHT_ERROR_TIMEOUT`     | Sensor did not respond in time   |
| `DHT_ERROR_CHECKSUM`    | Data corrupted                   |

---

## 🏗️ Build & Flash

1. Open the project in **STM32CubeIDE**.  
2. Ensure **timer** and **PC10 GPIO** are configured in **CubeMX** or code.  
3. Build the project and **flash to your board** as usual.

---

## 📦 Example

```
Temperature: 25°C
Humidity: 60%
```

---

## ❤️ License

This project is **free to use** for learning and prototyping.

