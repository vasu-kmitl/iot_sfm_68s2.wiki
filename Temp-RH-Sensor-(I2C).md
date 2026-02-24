https://www.allnewstep.com/product/2321

* ต่อ sensor เข้ากับ pin I2C
* โหลด I2C Scanner แล้วรันเพื่อหา Address
* ทดลองโปรแกรมนี้
```
#include <Wire.h>

#define SHT31_ADDR 0x44  // หรือ 0x45 ถ้า AD pin = HIGH

void setup() {
  Serial.begin(115200);
  Wire.begin();
  Serial.println("SHT31 Sensor Reading");
}

void loop() {
  float temperature, humidity;

  if (readSHT31(temperature, humidity)) {
    Serial.print("Temperature: ");
    Serial.print(temperature, 2);
    Serial.print(" °C  |  Humidity: ");
    Serial.print(humidity, 2);
    Serial.println(" %");
  } else {
    Serial.println("Error reading sensor!");
  }

  delay(1000);
}

bool readSHT31(float &temperature, float &humidity) {
  // ส่งคำสั่ง Single Shot Measurement (High Repeatability, Clock Stretching Disabled)
  Wire.beginTransmission(SHT31_ADDR);
  Wire.write(0x24);  // MSB command
  Wire.write(0x00);  // LSB command
  Wire.endTransmission();

  delay(20);  // รอให้เซนเซอร์วัดเสร็จ (~15ms)

  // อ่านข้อมูล 6 bytes (Temp MSB, Temp LSB, Temp CRC, Hum MSB, Hum LSB, Hum CRC)
  Wire.requestFrom(SHT31_ADDR, 6);
  if (Wire.available() != 6) return false;

  uint8_t data[6];
  for (int i = 0; i < 6; i++) {
    data[i] = Wire.read();
  }

  // ตรวจสอบ CRC (optional แต่แนะนำ)
  if (!checkCRC(data, 2, data[2])) return false;
  if (!checkCRC(data + 3, 2, data[5])) return false;

  // แปลงค่า
  uint16_t rawTemp = (data[0] << 8) | data[1];
  uint16_t rawHum  = (data[3] << 8) | data[4];

  temperature = -45.0 + 175.0 * ((float)rawTemp / 65535.0);
  humidity    = 100.0 * ((float)rawHum / 65535.0);

  return true;
}

// ตรวจสอบ CRC-8
bool checkCRC(uint8_t *data, uint8_t len, uint8_t checksum) {
  uint8_t crc = 0xFF;
  for (uint8_t i = 0; i < len; i++) {
    crc ^= data[i];
    for (uint8_t bit = 0; bit < 8; bit++) {
      crc = (crc & 0x80) ? (crc << 1) ^ 0x31 : (crc << 1);
    }
  }
  return crc == checksum;
}
```