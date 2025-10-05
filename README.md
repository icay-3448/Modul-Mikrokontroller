# Modul Pembelajaran Mikrokontroller Arduino

## 1. Pengenalan Arduino

### 1.1. Apa itu Mikrokontroller
Mikrokontroller adalah sebuah chip komputer kecil yang terdapat dalam satu sirkuit terintegrasi (IC) yang mengandung prosesor, memori, dan input/output peripheral yang dapat diprogram. Berbeda dengan mikrokontroler yang merupakan komponen tunggal, Arduino adalah platform elektronik open-source yang berbasis pada perangkat keras dan perangkat lunak yang mudah digunakan. Arduino dirancang khusus untuk memudahkan para pemula dalam mempelajari elektronika dan pemrograman tanpa harus memahami kompleksitas teknis yang mendalam. 

Platform ini menggunakan mikrokontroller AVR dari keluarga ATMega seperti ATMega328P yang ditemukan pada Arduino Uno, atau ATMega2560 pada Arduino Mega. Karakteristik Arduino meliputi berbasis mikrokontroller AVR, memiliki lingkungan pengembangan terintegrasi (IDE), bersifat open-source baik hardware maupun software, dapat diprogram melalui kabel USB, memiliki pin I/O digital dan analog, serta bekerja pada tegangan operasi 5V atau 3.3V. Jenis-jenis board Arduino yang populer antara lain Arduino Uno (paling populer untuk pemula), Arduino Nano (ukuran kecil), Arduino Mega (pin I/O lebih banyak), Arduino Due (berbasis ARM), dan Arduino Leonardo (mendukung USB native).

### 1.2. Arduino IDE
Arduino IDE (Integrated Development Environment) merupakan software resmi yang digunakan untuk memprogram board Arduino. Lingkungan pengembangan ini menyediakan antarmuka yang sederhana namun powerful dengan editor kode yang dilengkapi syntax highlighting untuk memudahkan penulisan program. Fitur utamanya termasuk compiler dan uploader terintegrasi yang memungkinkan pengguna mengompilasi kode dan menguploadnya ke board dengan satu klik, serial monitor untuk komunikasi dan debugging, library manager untuk mengelola pustaka tambahan, serta koleksi contoh kode (examples) yang lengkap untuk pembelajaran. 

Arduino IDE menggunakan bahasa pemrograman yang berdasarkan pada C/C++ dengan simplifikasi tertentu sehingga lebih mudah dipahami oleh pemula. IDE ini juga mendukung berbagai board Arduino dan kompatibel dengan board klon serta varian lainnya. Fungsi-fungsi utama dalam Arduino IDE meliputi editor kode dengan syntax highlighting, compiler dan uploader terintegrasi, serial monitor untuk komunikasi, library manager, dan contoh-contoh kode yang siap pakai.

### 1.3. Instalasi Arduino IDE
Proses instalasi Arduino IDE relatif straightforward dan dapat dilakukan pada berbagai sistem operasi. Untuk pengguna Windows, langkah pertama adalah mengunduh installer dari website resmi arduino.cc, kemudian menjalankan file executable dan mengikuti petunjuk instalasi step-by-step. Sistem mungkin memerlukan instalasi driver USB tambahan ketika board Arduino pertama kali dihubungkan. Pada macOS, proses instalasi bahkan lebih sederhana dengan hanya men-drag aplikasi ke folder Applications, meskipun mungkin perlu mengatur izin keamanan pada System Preferences. 

Untuk pengguna Linux, tersedia paket dalam format AppImage atau melalui repository package manager seperti apt. Setelah instalasi selesai, konfigurasi awal diperlukan dengan memilih jenis board yang digunakan melalui menu Tools → Board dan menentukan port komunikasi melalui Tools → Port. Langkah-langkah instalasi detailnya meliputi: download Arduino IDE dari website resmi arduino.cc, pilih versi yang sesuai dengan sistem operasi (Windows, Mac, Linux), untuk Windows jalankan file installer .exe dan ikuti petunjuk instalasi, untuk macOS drag aplikasi ke folder Applications, kemudian konfigurasi awal dengan memilih board: Tools → Board → Pilih jenis Arduino, dan pilih port: Tools → Port → Pilih port COM yang sesuai. Install driver tambahan jika diperlukan.

### 1.4. Simulasi Arduino

#### 1.4.1. Tinkercad
Tinkercad Circuits merupakan platform simulasi elektronik online gratis yang dikembangkan oleh Autodesk. Platform ini menawarkan lingkungan virtual dimana pengguna dapat merancang sirkuit elektronik lengkap dengan komponen-komponen standar termasuk berbagai model Arduino. Kelebihan utama Tinkercad adalah antarmuka drag-and-drop yang intuitif, membuatnya ideal untuk pemula yang belum familiar dengan komponen fisik. Pengguna dapat menyusun koneksi wiring secara visual, menulis kode program dalam editor terintegrasi, dan menjalankan simulasi real-time untuk melihat perilaku sirkuit. 

Cara menggunakan Tinkercad meliputi: buat akun di tinkercad.com, pilih "Circuits", drag and drop komponen yang diperlukan, buat koneksi wiring, tulis kode program dan simulasi. Kelebihan Tinkercad antara lain tidak perlu hardware fisik, antarmuka visual yang mudah dipahami, mendukung berbagai komponen elektronik, dan dapat berbagi project secara online.

#### 1.4.2. Wokwi
Wokwi adalah simulator Arduino online yang menawarkan pengalaman simulasi lebih advanced dengan dukungan untuk berbagai board termasuk ESP32, Arduino Mega, dan lainnya. Berbeda dengan Tinkercad yang berfokus pada visual simplicity, Wokwi menawarkan simulasi yang lebih akurat dan mendekati kondisi real hardware. Fitur unggulannya termasuk debugging terintegrasi, kemampuan simulasi multi-board, dan dukungan untuk komponen yang lebih kompleks. Wokwi juga menyediakan environment untuk simulasi project IoT dan embedded systems yang lebih advanced, membuatnya populer di kalangan developer yang membutuhkan testing sebelum implementasi fisik.

Fitur Wokwi yang utama meliputi simulasi real-time, dukungan untuk board ESP32, Arduino, dll, debugging terintegrasi, dan kolaborasi tim. Platform ini sangat berguna untuk pengembangan project yang kompleks tanpa perlu memiliki hardware fisik terlebih dahulu.

### 1.5. Program Pertama (Blink LED)
Program blink LED merupakan equivalent dari "Hello World" dalam pemrograman Arduino, designed untuk memperkenalkan struktur dasar program dan workflow pengembangan. Program ini melibatkan koneksi LED ke pin digital 13 dengan resistor pembatas arus 220 ohm untuk mencegah kerusakan komponen. Komponen yang diperlukan meliputi Arduino Board, LED, resistor 220 ohm, dan kabel jumper. Skematik koneksinya adalah LED anode (+) ke pin digital 13 melalui resistor, dan LED cathode (-) ke GND.

Pada sisi pemrograman, struktur code terdiri dari dua fungsi utama: setup() yang dijalankan sekali saat startup untuk inisialisasi pin, dan loop() yang dieksekusi berulang-ulang. Berikut kode program lengkapnya:

```cpp
// Program Blink LED - Program pertama Arduino
// LED terhubung ke pin digital 13

void setup() {
  // Inisialisasi pin 13 sebagai OUTPUT
  pinMode(13, OUTPUT);
}

void loop() {
  // Nyalakan LED
  digitalWrite(13, HIGH);
  // Tunggu 1 detik (1000 milidetik)
  delay(1000);
  // Matikan LED
  digitalWrite(13, LOW);
  // Tunggu 1 detik
  delay(1000);
}
```

Penjelasan kode: fungsi `setup()` dijalankan sekali saat Arduino mulai, fungsi `loop()` dijalankan berulang-ulang, `pinMode(pin, mode)` untuk mengatur mode pin (INPUT/OUTPUT), `digitalWrite(pin, value)` untuk menulis nilai digital (HIGH/LOW), dan `delay(ms)` untuk menunda eksekusi program dalam milidetik. Program ini tidak hanya mengajarkan dasar pemrograman tetapi juga konsep elektronika sederhana seperti current limiting dan digital output control.

## 2. Pemrograman Umum Arduino

### 2.1. void setup() & void loop()
Struktur program Arduino selalu terdiri dari dua fungsi utama: setup() dan loop(). Fungsi setup() dieksekusi tepat satu kali ketika board dinyalakan atau di-reset, dan berfungsi untuk inisialisasi variabel, konfigurasi pin, serta memulai komunikasi serial. Segala sesuatu yang hanya perlu dijalankan sekali pada awal program ditempatkan dalam fungsi ini. Sebaliknya, fungsi loop() akan dieksekusi berulang-ulang secara terus-menerus setelah setup() selesai, membentuk semacam infinite loop yang menjadi jantung dari program Arduino. 

Dalam loop() inilah logika utama aplikasi diimplementasikan, termasuk pembacaan sensor, pengolahan data, dan kontrol aktuator. Pemahaman yang baik tentang kedua fungsi ini sangat krusial karena merupakan fondasi dari semua program Arduino. Contoh implementasinya:

```cpp
int counter = 0;

void setup() {
  Serial.begin(9600);        // Inisialisasi serial communication
  pinMode(13, OUTPUT);       // Set pin 13 sebagai output
  Serial.println("Setup selesai");
}

void loop() {
  counter++;
  Serial.print("Counter: ");
  Serial.println(counter);
  delay(1000);
}
```

### 2.2. Define, Variable, Constant, dan Lainnya
Dalam pemrograman Arduino, management data dilakukan melalui variabel, konstanta, dan preprocessor directives. Variabel digunakan untuk menyimpan data yang dapat berubah selama eksekusi program, dengan deklarasi yang mencakup tipe data dan nama variabel. Konstanta didefinisikan menggunakan keyword const untuk nilai yang tetap selama program berjalan, sementara #define digunakan untuk macro substitution oleh preprocessor. Scope variabel menentukan visibility dan lifetime-nya; variabel global dideklarasikan outside semua fungsi dan dapat diakses dari mana saja, sedangkan variabel lokal hanya ada dalam fungsi tempat mereka dideklarasikan.

Contoh deklarasi variable dan constant:
```cpp
int umur = 25;              // Integer
float suhu = 26.5;          // Floating point
char inisial = 'A';         // Character
String nama = "Arduino";    // String
bool status = true;         // Boolean

const float PI = 3.14159;
const int LED_PIN = 13;
#define MAX_VALUE 100       // Preprocessor directive

int globalVar = 10;         // Dapat diakses di semua fungsi

void setup() {
  int localVar = 20;        // Hanya dapat diakses dalam setup()
}
```

Pemilihan tipe data yang appropriate sangat penting untuk optimisasi memory usage dan performance dalam program Arduino.

### 2.3. Digital Code
Digital input/output merupakan fundamental interface antara Arduino dan dunia luar. Fungsi digitalWrite() digunakan untuk mengatur output pin ke keadaan HIGH (5V) atau LOW (0V), sementara digitalRead() membaca status input pin. Konfigurasi mode pin dilakukan dengan pinMode() yang dapat di-set sebagai INPUT, OUTPUT, atau INPUT_PULLUP dimana internal pull-up resistor diaktifkan untuk menghindari floating state. 

Digital operations sangat cepat dan deterministic, membuatnya ideal untuk kontrol timing-critical seperti komunikasi serial dan PWM generation. Pemahaman digital I/O essential untuk berinteraksi dengan switches, LEDs, relays, dan komponen digital lainnya. Contoh program:

```cpp
const int buttonPin = 2;
const int ledPin = 13;
int buttonState = 0;

void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT_PULLUP); // Menggunakan internal pull-up
}

void loop() {
  buttonState = digitalRead(buttonPin);
  
  if (buttonState == LOW) {
    digitalWrite(ledPin, HIGH);
  } else {
    digitalWrite(ledPin, LOW);
  }
}
```

Fungsi digital yang utama meliputi: `pinMode(pin, mode)` untuk mengatur mode pin (INPUT, OUTPUT, INPUT_PULLUP), `digitalRead(pin)` untuk membaca nilai digital (HIGH atau LOW), dan `digitalWrite(pin, value)` untuk menulis nilai digital (HIGH atau LOW).

### 2.4. Analog Code
Analog interface Arduino memungkinkan interaksi dengan dunia analog melalui ADC (Analog-to-Digital Converter) dan PWM (Pulse Width Modulation). Fungsi analogRead() mengkonversi tegangan analog (0-5V) pada pin analog menjadi nilai digital 10-bit (0-1023), memungkinkan pembacaan sensor analog seperti potentiometer dan light sensors. Sebaliknya, analogWrite() menghasilkan sinyal PWM pada pin digital tertentu untuk mensimulasikan output analog dengan mengatur duty cycle. 

PWM sangat useful untuk kontrol kecepatan motor, dimming LED, dan generating analog-like signals. Hanya pin yang memiliki simbol ~ yang mendukung PWM pada Arduino Uno, yaitu pin 3, 5, 6, 9, 10, 11. Contoh program:

```cpp
const int potPin = A0;
const int ledPin = 9;
int potValue = 0;
int brightness = 0;

void setup() {
  pinMode(ledPin, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  potValue = analogRead(potPin);           // Baca nilai 0-1023
  brightness = map(potValue, 0, 1023, 0, 255); // Konversi ke 0-255
  analogWrite(ledPin, brightness);         // Kontrol kecerahan LED
  
  Serial.print("Potensiometer: ");
  Serial.print(potValue);
  Serial.print(" -> Brightness: ");
  Serial.println(brightness);
  
  delay(100);
}
```

### 2.5. Tipe Data

#### 2.5.1. int
Tipe data int merupakan workhorse untuk penyimpanan bilangan bulat dalam Arduino, menggunakan 16-bit memory yang mencakup range -32,768 hingga 32,767. Untuk nilai non-negatif, unsigned int dapat digunakan untuk memperluas range menjadi 0 hingga 65,535. int cocok untuk counters, measurements, dan general-purpose integer arithmetic. Variasi lainnya termasuk `byte` yang menyimpan nilai 0 to 255 (8-bit).

#### 2.5.2. float
Float digunakan untuk bilangan pecahan presisi tunggal 32-bit sesuai standar IEEE 754, dengan range approximately ±3.4×10^38 dan precision sekitar 6-7 digit desimal. Meskipun useful untuk scientific calculations dan measurements, operations dengan float lebih slow dan memory-intensive dibanding integer arithmetic. Contoh: `float suhu = 23.45;`

#### 2.5.3. bool
Boolean merepresentasikan nilai truth value dengan hanya dua states: true (1) atau false (0). Meskipun secara teknis hanya membutuhkan 1 bit, bool typically menggunakan 1 byte memory dalam implementasi Arduino. Sangat efficient untuk flags dan conditional states.

#### 2.5.4. String
String objects menyediakan convenient way untuk handling text data dengan built-in functions untuk manipulation seperti concatenation, substring extraction, dan conversion. Namun, String objects dapat menyebabkan memory fragmentation pada long-running programs, sehingga untuk critical applications sering digunakan character arrays sebagai alternatif.

#### 2.5.5. char
Char menyimpan single character dalam format ASCII menggunakan 1 byte memory. Char arrays (null-terminated) merupakan traditional way untuk handling strings dalam C/C++, lebih memory-efficient tetapi membutuhkan manual management dibanding String objects. Menggunakan tanda petik tunggal: `'A'`

Contoh penggunaan berbagai tipe data:
```cpp
int bilanganBulat = 100;
float bilanganPecahan = 3.14;
bool statusLED = true;
String teks = "Hello Arduino";
char karakter = 'X';
byte dataByte = 255;

void setup() {
  Serial.begin(9600);
  
  Serial.println(bilanganBulat);
  Serial.println(bilanganPecahan, 2); // 2 digit desimal
  Serial.println(statusLED);
  Serial.println(teks);
  Serial.println(karakter);
  Serial.println(dataByte);
}
```

### 2.6. Communication Code

#### 2.6.1. Serial Communication
Serial communication merupakan metode paling dasar untuk komunikasi antara Arduino dan komputer atau device lainnya melalui UART. Menggunakan functions Serial.begin() untuk initialize communication dengan specific baud rate, Serial.print()/Serial.println() untuk mengirim data, dan Serial.read() untuk menerima data. Serial monitor di IDE memungkinkan monitoring dan debugging communication.

Contoh program serial communication:
```cpp
void setup() {
  Serial.begin(9600); // Baud rate 9600
}

void loop() {
  // Mengirim data
  Serial.print("Nilai sensor: ");
  Serial.println(analogRead(A0));
  
  // Menerima data
  if (Serial.available() > 0) {
    char data = Serial.read();
    Serial.print("Data diterima: ");
    Serial.println(data);
  }
  
  delay(500);
}
```

#### 2.6.2. SPI (Serial Peripheral Interface)
SPI (Serial Peripheral Interface) adalah protocol komunikasi serial synchronous high-speed yang menggunakan four-wire interface: MOSI (Master Out Slave In), MISO (Master In Slave Out), SCK (Serial Clock), dan SS (Slave Select). SPI mendukung multiple slave devices dan mencapai speeds hingga MHz range, suitable untuk communication dengan SD cards, displays, dan high-speed sensors.

Pin SPI Arduino: MOSI, MISO, SCK, SS. Contoh program:
```cpp
#include <SPI.h>

void setup() {
  SPI.begin(); // Inisialisasi SPI
  pinMode(SS, OUTPUT);
  digitalWrite(SS, HIGH); // Non-aktifkan slave
}

void spiSend(byte data) {
  digitalWrite(SS, LOW); // Pilih slave
  SPI.transfer(data);    // Kirim data
  digitalWrite(SS, HIGH); // Bebaskan slave
}
```

#### 2.6.3. I2C (Inter-Integrated Circuit)
I2C (Inter-Integrated Circuit) adalah two-wire serial communication protocol yang menggunakan SDA (Serial Data) dan SCL (Serial Clock). I2C mendukung multiple devices pada same bus dengan addressing system, making it ideal untuk connecting multiple sensors dan peripherals dengan minimal wiring. Kecepatannya lebih rendah dari SPI tetapi lebih efisien dalam hal jumlah kabel.

Pin I2C Arduino: SDA (Serial Data), SCL (Serial Clock). Contoh program:
```cpp
#include <Wire.h>

void setup() {
  Wire.begin(); // Bergabung sebagai master
}

void i2cScan() {
  Serial.println("Scanning I2C devices...");
  for (byte address = 1; address < 127; address++) {
    Wire.beginTransmission(address);
    if (Wire.endTransmission() == 0) {
      Serial.print("Device found at 0x");
      Serial.println(address, HEX);
    }
  }
}
```

### 2.7. Control dan Algoritma Dasar

#### 2.7.1. If, else if, else
Struktur kontrol kondisional if-else memungkinkan eksekusi code berdasarkan evaluation of conditions. if statement mengevaluasi condition pertama, else if memberikan alternative conditions, dan else menangani semua cases lainnya. Essential untuk decision-making dalam program.

Contoh:
```cpp
int suhu = 25;

if (suhu > 30) {
  Serial.println("Panas");
} else if (suhu > 20) {
  Serial.println("Normal");
} else {
  Serial.println("Dingin");
}
```

#### 2.7.2. While Loop
While loop mengeksekusi block of code repeatedly selama condition tertentu tetap true. Condition dievaluasi sebelum setiap iteration, sehingga mungkin tidak dieksekusi sama sekali jika condition initially false. Berguna untuk repetitive tasks dengan termination condition yang tidak fixed.

Contoh:
```cpp
int counter = 0;

while (counter < 10) {
  Serial.println(counter);
  counter++;
  delay(1000);
}
```

#### 2.7.3. For Loop
For loop memberikan controlled repetition dengan initialization, condition checking, dan increment/decrement dalam single statement. Ideal untuk scenarios dimana number of iterations known beforehand, seperti processing arrays atau generating sequences.

Contoh:
```cpp
for (int i = 0; i < 10; i++) {
  Serial.print("Iterasi ke-");
  Serial.println(i);
  analogWrite(9, i * 25); // PWM meningkat
  delay(500);
}
```

#### 2.7.4. Switch Case
Switch statement menyediakan efficient way untuk memilih among multiple cases berdasarkan value of expression. Lebih readable daripada multiple if-else statements ketika dealing dengan multiple possible values.

Contoh:
```cpp
int pilihan = 2;

switch (pilihan) {
  case 1:
    Serial.println("Pilihan 1");
    break;
  case 2:
    Serial.println("Pilihan 2");
    break;
  default:
    Serial.println("Pilihan tidak valid");
    break;
}
```

### 2.8. Library
Libraries merupakan collections of pre-written code yang menyediakan additional functionality untuk Arduino programs. Standard libraries termasuk dengan IDE, sementara additional libraries dapat diinstall melalui Library Manager. Libraries menyederhanakan complex tasks seperti controlling specific hardware components, implementing communication protocols, atau mathematical computations. 

Cara menggunakan library:
```cpp
#include <LibraryName.h>  // Include library

LibraryName object;       // Buat objek

void setup() {
  object.begin();         // Inisialisasi library
}

void loop() {
  object.function();      // Gunakan fungsi library
}
```

Contoh Library Populer: Servo.h (kontrol servo motor), LiquidCrystal.h (kontrol LCD), DHT.h (sensor suhu DHT), Wire.h (komunikasi I2C). Penggunaan libraries mempercepat development dan meningkatkan code reliability.

## 3. Sensor dan Aktuator

### 3.1. Apa itu Sensor
Sensor adalah transduser yang mengubah physical quantities seperti light, temperature, pressure, atau motion menjadi electrical signals yang dapat diukur oleh mikrokontroller. Sensor berfungsi sebagai interface antara physical world dan digital system, memungkinkan Arduino untuk perceive dan respond terhadap environmental changes. Setiap sensor memiliki characteristics tertentu termasuk sensitivity, range, accuracy, dan response time yang menentukan applicability-nya untuk specific applications.

### 3.2. Macam Sensor, Cara Kerja, dan Contoh Kode Programnya

#### 3.2.1. LDR (Light Dependent Resistor)
Light Dependent Resistor (LDR) merupakan komponen yang resistansinya berubah sesuai dengan intensitas cahaya yang diterima. Dalam kondisi gelap, resistansi LDR sangat tinggi (hingga beberapa MΩ), sedangkan dalam kondisi terang resistansi turun drastis (beberapa kΩ). Prinsip kerjanya berdasarkan photoconductivity, dimana photons yang mengenai material semikonduktor dalam LDR menyebabkan liberation of charge carriers sehingga conductivity meningkat. LDR typically digunakan dalam voltage divider configuration dengan fixed resistor untuk menghasilkan variable voltage yang dapat dibaca oleh analog pin Arduino.

Kode Program:
```cpp
const int ldrPin = A0;
int ldrValue = 0;

void setup() {
  Serial.begin(9600);
}

void loop() {
  ldrValue = analogRead(ldrPin);
  Serial.print("Nilai LDR: ");
  Serial.println(ldrValue);
  
  if (ldrValue < 500) {
    Serial.println("Gelap");
  } else {
    Serial.println("Terang");
  }
  
  delay(1000);
}
```

#### 3.2.2. IR Sensor
Infrared sensor terdiri dari IR transmitter (LED infrared) dan IR receiver (photodiode atau phototransistor). Cara kerjanya berdasarkan reflection principle dimana IR LED memancarkan sinar infrared yang akan dipantulkan oleh objek dan diterima oleh IR receiver. Sensor ini sering digunakan untuk obstacle detection, line following robots, dan proximity sensing. Digital output versions memberikan logic HIGH/LOW berdasarkan presence of obstacles, sementara analog versions memberikan variable output sesuai dengan distance.

Kode Program:
```cpp
const int irSensorPin = 2;
int sensorState = 0;

void setup() {
  pinMode(irSensorPin, INPUT);
  Serial.begin(9600);
}

void loop() {
  sensorState = digitalRead(irSensorPin);
  
  if (sensorState == LOW) {
    Serial.println("Objek terdeteksi");
  } else {
    Serial.println("Tidak ada objek");
  }
  
  delay(500);
}
```

#### 3.2.3. Ultrasonic Sensor (HC-SR04)
Sensor ultrasonik seperti HC-SR04 bekerja berdasarkan principle of sound wave reflection. Sensor memancarkan burst of ultrasonic waves (biasanya 40kHz) dan mengukur time delay until echo return. Distance dihitung menggunakan formula: distance = (time × speed of sound)/2. Sensor ini accurate untuk distance measurement dalam range 2cm hingga 4m dengan resolution hingga 3mm. Cocok untuk applications seperti parking sensors, level measurement, dan obstacle avoidance.

Kode Program:
```cpp
const int trigPin = 9;
const int echoPin = 10;
long duration;
int distance;

void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  Serial.begin(9600);
}

void loop() {
  // Trigger pulse
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  
  // Baca echo pulse
  duration = pulseIn(echoPin, HIGH);
  distance = duration * 0.034 / 2; // Hitung jarak dalam cm
  
  Serial.print("Jarak: ");
  Serial.print(distance);
  Serial.println(" cm");
  
  delay(500);
}
```

#### 3.2.4. DHT11/DHT22
Sensor DHT series merupakan integrated temperature dan humidity sensors yang menggunakan capacitive humidity sensor dan thermistor untuk measurements. DHT11 lebih economical dengan accuracy ±5% untuk humidity dan ±2°C untuk temperature, sementara DHT22 lebih accurate dengan ±2-5% humidity accuracy dan ±0.5°C temperature accuracy. Keduanya menggunakan single-wire communication protocol yang memerlukan precise timing untuk data reading.

Library Required: DHT sensor library. Kode Program:
```cpp
#include <DHT.h>

#define DHT_PIN 2
#define DHT_TYPE DHT11   // atau DHT22

DHT dht(DHT_PIN, DHT_TYPE);

void setup() {
  Serial.begin(9600);
  dht.begin();
}

void loop() {
  float humidity = dht.readHumidity();
  float temperature = dht.readTemperature();
  
  if (isnan(humidity) || isnan(temperature)) {
    Serial.println("Gagal membaca sensor DHT!");
    return;
  }
  
  Serial.print("Kelembaban: ");
  Serial.print(humidity);
  Serial.print(" %\t");
  Serial.print("Suhu: ");
  Serial.print(temperature);
  Serial.println(" °C");
  
  delay(2000);
}
```

#### 3.2.5. PIR Sensor
Passive Infrared (PIR) sensors mendeteksi changes in infrared radiation patterns yang disebabkan oleh movement of warm-bodied objects seperti humans atau animals. Sensor ini mengandung pyroelectric material yang generate electrical charge ketika exposed to infrared radiation. PIR sensors typically memiliki detection range hingga 6 meter dengan field of view sekitar 110°.广泛应用于security systems, automatic lighting, dan energy saving applications.

Kode Program:
```cpp
const int pirPin = 2;
int pirState = LOW;
int val = 0;

void setup() {
  pinMode(pirPin, INPUT);
  Serial.begin(9600);
}

void loop() {
  val = digitalRead(pirPin);
  
  if (val == HIGH) {
    if (pirState == LOW) {
      Serial.println("Pergerakan terdeteksi!");
      pirState = HIGH;
    }
  } else {
    if (pirState == HIGH) {
      Serial.println("Tidak ada pergerakan");
      pirState = LOW;
    }
  }
  
  delay(100);
}
```

### 3.3. Apa itu Aktuator
Aktuator adalah devices yang mengubah electrical signals dari mikrokontroller menjadi physical action seperti movement, light, atau sound. Berbeda dengan sensors yang menerima input dari environment, actuators memberikan output ke dunia nyata. Aktuator memungkinkan Arduino untuk interact physically dengan lingkungan, membuatnya essential untuk robotics, automation, dan control systems.

### 3.4. Macam Aktuator, Cara Kerja, dan Contoh Kode Programnya

#### 3.4.1. LED
Light Emitting Diodes (LEDs) merupakan semiconductor devices yang memancarkan light ketika dialiri arus listrik dalam forward bias. Warna LED ditentukan oleh band gap energy dari semiconductor material yang digunakan. LEDs require current limiting resistors untuk mencegah kerusakan akibat overcurrent. Dalam Arduino, LEDs dapat dikontrol secara digital (on/off) atau menggunakan PWM untuk brightness control. RGB LEDs mengandung tiga semiconductor materials yang berbeda dalam single package, memungkinkan generation of various colors melalui color mixing.

Kode Program LED RGB:
```cpp
const int redPin = 9;
const int greenPin = 10;
const int bluePin = 11;

void setup() {
  pinMode(redPin, OUTPUT);
  pinMode(greenPin, OUTPUT);
  pinMode(bluePin, OUTPUT);
}

void setColor(int red, int green, int blue) {
  analogWrite(redPin, red);
  analogWrite(greenPin, green);
  analogWrite(bluePin, blue);
}

void loop() {
  setColor(255, 0, 0);    // Merah
  delay(1000);
  setColor(0, 255, 0);    // Hijau
  delay(1000);
  setColor(0, 0, 255);    // Biru
  delay(1000);
  setColor(255, 255, 0);  // Kuning
  delay(1000);
}
```

#### 3.4.2. LCD (Liquid Crystal Display)
Liquid Crystal Displays (LCDs) menggunakan properties of liquid crystals yang mengubah polarization of light under electric field, dikombinasikan dengan polarizers untuk menciptakan visible images. Character LCDs seperti 16x2 display mengandung controller HD44780 yang mengelola display operations. Communication dengan Arduino typically menggunakan parallel interface 4-bit atau 8-bit, atau melalui I2C adapter untuk mengurangi jumlah kabel yang diperlukan.

Library Required: LiquidCrystal.h. Kode Program:
```cpp
#include <LiquidCrystal.h>

// Inisialisasi pin LCD (RS, EN, D4, D5, D6, D7)
LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

void setup() {
  lcd.begin(16, 2); // 16 kolom, 2 baris
  lcd.print("Hello, Arduino!");
}

void loop() {
  lcd.setCursor(0, 1); // Baris kedua
  lcd.print("Time: ");
  lcd.print(millis() / 1000);
  lcd.print("s");
  delay(1000);
}
```

#### 3.4.3. DC Motor & Driver Motor (L298N)
DC motors mengubah electrical energy menjadi mechanical rotation melalui electromagnetic induction principle. Kecepatan motor proportional kepada applied voltage, sedangkan arah rotasi ditentukan oleh polarity. Motor drivers seperti L298N diperlukan karena Arduino tidak dapat memberikan current yang cukup untuk drive motor directly. Drivers menggunakan H-bridge configuration yang memungkinkan control of both speed (melalui PWM) dan direction. Motor drivers juga menyediakan protection circuits dan sometimes current sensing capabilities.

Kode Program:
```cpp
const int enA = 9;   // Enable pin
const int in1 = 8;   // Input 1
const int in2 = 7;   // Input 2

void setup() {
  pinMode(enA, OUTPUT);
  pinMode(in1, OUTPUT);
  pinMode(in2, OUTPUT);
}

void loop() {
  // Putar maju
  digitalWrite(in1, HIGH);
  digitalWrite(in2, LOW);
  analogWrite(enA, 200); // Kecepatan 200/255
  delay(3000);
  
  // Berhenti
  analogWrite(enA, 0);
  delay(2000);
  
  // Putar mundur
  digitalWrite(in1, LOW);
  digitalWrite(in2, HIGH);
  analogWrite(enA, 150); // Kecepatan 150/255
  delay(3000);
}
```

#### 3.4.4. Stepper Motor & Driver
Stepper motors memberikan precise positional control dengan memutar dalam discrete steps. Setiap step corresponds to specific angle rotation (biasanya 1.8° atau 0.9° untuk 200-step atau 400-step motors). Stepper motors operate pada principle of electromagnetic attraction antara rotor (permanent magnet) dan stator (electromagnets). Driver boards seperti A4988 atau DRV8825 mengelola complex sequencing of currents melalui motor coils dan sering menyediakan microstepping untuk smoother motion dan higher resolution.

Library Required: Stepper.h. Kode Program:
```cpp
#include <Stepper.h>

const int stepsPerRevolution = 200; // Sesuaikan dengan motor
Stepper myStepper(stepsPerRevolution, 8, 9, 10, 11);

void setup() {
  myStepper.setSpeed(60); // RPM
  Serial.begin(9600);
}

void loop() {
  Serial.println("Putar searah jarum jam");
  myStepper.step(stepsPerRevolution);
  delay(1000);
  
  Serial.println("Putar berlawanan jarum jam");
  myStepper.step(-stepsPerRevolution);
  delay(1000);
}
```

#### 3.4.5. Servo Motor
Servo motors adalah closed-loop systems yang terdiri dari DC motor, gear reduction system, position sensor (biasanya potentiometer), dan control circuitry. Mereka mempertahankan specific angular position berdasarkan pulse width of control signal. Standard servos menerima pulses dengan width 1-2ms setiap 20ms, dengan 1.5ms corresponding to center position. Servos memberikan high torque pada low speeds dan accurate positioning, membuatnya ideal untuk applications seperti robotic arms dan rudder control.

Library Required: Servo.h. Kode Program:
```cpp
#include <Servo.h>

Servo myservo;
int pos = 0;

void setup() {
  myservo.attach(9); // Servo di pin 9
}

void loop() {
  for (pos = 0; pos <= 180; pos += 1) {
    myservo.write(pos);
    delay(15);
  }
  for (pos = 180; pos >= 0; pos -= 1) {
    myservo.write(pos);
    delay(15);
  }
}
```

#### 3.4.6. Buzzer
Buzzers menghasilkan sound melalui piezoelectric effect atau electromagnetic principles. Piezo buzzers menggunakan piezoelectric crystal yang berubah shape ketika voltage applied, menghasilkan sound waves. Electromagnetic buzzers menggunakan coil dan magnet untuk vibrate diaphragm. Buzzers dapat menghasilkan simple tones menggunakan tone() function atau complex sounds melalui frequency modulation. Mereka常用于alarm systems, user interfaces, dan audio feedback applications.

Kode Program:
```cpp
const int buzzerPin = 8;

void setup() {
  pinMode(buzzerPin, OUTPUT);
}

void loop() {
  // Bunyi alarm
  tone(buzzerPin, 1000); // Frekuensi 1000 Hz
  delay(1000);
  noTone(buzzerPin);     // Matikan bunyi
  delay(1000);
  
  // Melodi sederhana
  tone(buzzerPin, 262); // Do
  delay(500);
  tone(buzzerPin, 294); // Re
  delay(500);
  tone(buzzerPin, 330); // Mi
  delay(500);
  noTone(buzzerPin);
  delay(2000);
}
```

## Penutup
Modul ini mencakup dasar-dasar pemrograman Arduino yang komprehensif, mulai dari pengenalan hardware, pemrograman dasar, hingga implementasi dengan berbagai sensor dan aktuator. Untuk pengembangan lebih lanjut, disarankan untuk: berlatih dengan project nyata, eksplorasi library tambahan, bergabung dengan komunitas Arduino, membaca dokumentasi resmi Arduino, dan mengikuti tutorial dan project online. Selamat belajar dan berkreasi dengan Arduino!
