# Identitas
Nama: Nursyafika  
NIM: H1H024023  
Mata Kuliah: Sistem Mikrokontroler  
Modul: 4 - ADC dan PWM  

# Deskripsi Singkat
Pada praktikum Modul 4 ini dilakukan percobaan mengenai Analog to Digital Converter (ADC) dan Pulse Width Modulation (PWM) pada Arduino Uno. Praktikum terdiri dari dua percobaan, yaitu Percobaan 1 untuk mengatur kecerahan LED menggunakan potensiometer melalui sinyal PWM, serta Percobaan 2 untuk mengatur sudut motor servo berdasarkan nilai ADC dari potensiometer.

# Alat dan Bahan
- Arduino Uno
- Breadboard
- Potensiometer
- LED
- Resistor
- Motor servo
- Kabel jumper
- Laptop/PC dengan Arduino IDE

# Konfigurasi Pin

## Percobaan 1 - PWM LED

- Potensiometer → A0
- LED → 9

## Percobaan 2 - ADC Servo

- Potensiometer → A0
- Servo motor → 9

# Percobaan 1 - Pulse Width Modulation (PWM)
## Tujuan
Memahami konsep dasar PWM sebagai metode untuk menghasilkan sinyal analog semu dari keluaran digital Arduino. Selain itu, percobaan ini bertujuan untuk mengetahui cara kerja fungsi analogWrite() pada Arduino Uno dalam menghasilkan variasi duty cycle untuk mengatur kecerahan LED.

## Source Code
```cpp
#include <Arduino.h>

// ===================== PIN SETUP =====================
const int potPin = A0;   // pin analog potensiometer
const int ledPin = 9;    // pin PWM untuk LED

// ===================== VARIABEL =====================
int nilaiADC = 0;  // nilai pembacaan ADC (0–1023)
int pwm = 0;       // nilai PWM (0–255)

void setup() {

  // ===================== OUTPUT SETUP =====================
  pinMode(ledPin, OUTPUT);

  // ===================== SERIAL MONITOR =====================
  Serial.begin(9600);
}

void loop() {

  // ===================== PEMBACAAN SENSOR =====================
  nilaiADC = analogRead(potPin);

  // ===================== PEMROSESAN DATA =====================
  pwm = map(nilaiADC,
            0,
            1023,
            0,
            255);

  // ===================== OUTPUT PWM =====================
  analogWrite(ledPin, pwm);

  // ===================== MONITORING =====================
  Serial.print("ADC: ");
  Serial.print(nilaiADC);

  Serial.print(" | PWM: ");
  Serial.println(pwm);

  delay(50);
}

Penjelasan Kode
Program ini menggunakan potensiometer sebagai input analog dan LED sebagai output PWM. Pin A0 digunakan untuk membaca nilai potensiometer, sedangkan pin 9 digunakan sebagai pin PWM untuk mengatur kecerahan LED.

Variabel nilaiADC digunakan untuk menyimpan hasil pembacaan analog dari potensiometer dengan rentang nilai 0 sampai 1023. Variabel pwm digunakan untuk menyimpan hasil konversi nilai ADC menjadi nilai PWM dengan rentang 0 sampai 255.

Pada fungsi setup(), pin LED diatur sebagai output menggunakan pinMode(ledPin, OUTPUT). Komunikasi serial juga diaktifkan menggunakan Serial.begin(9600) agar nilai ADC dan PWM dapat ditampilkan pada Serial Monitor.

Pada fungsi loop(), Arduino membaca nilai potensiometer menggunakan analogRead(potPin). Nilai ADC tersebut kemudian dikonversi menggunakan fungsi map() dari rentang 0–1023 menjadi 0–255. Hasil konversi dikirimkan ke LED menggunakan analogWrite(ledPin, pwm), sehingga kecerahan LED berubah sesuai putaran potensiometer.

Hasil Percobaan
Pada percobaan ini, LED berhasil merespons perubahan nilai potensiometer. Ketika nilai potensiometer kecil, LED terlihat redup. Ketika nilai potensiometer semakin besar, LED menjadi semakin terang. Nilai ADC dan nilai PWM juga berhasil ditampilkan secara real-time pada Serial Monitor.

Jawaban Pertanyaan Praktikum Percobaan 1
1. Jelaskan mengapa LED dapat diatur kecerahannya menggunakan fungsi analogWrite()!
LED dapat diatur kecerahannya menggunakan fungsi analogWrite() karena fungsi ini menghasilkan sinyal PWM. PWM bekerja dengan cara mengatur perbandingan waktu hidup dan mati sinyal digital secara cepat. Semakin besar nilai PWM, maka semakin lama LED berada dalam kondisi menyala, sehingga LED terlihat semakin terang. Sebaliknya, semakin kecil nilai PWM, maka LED terlihat semakin redup.

2. Apa hubungan antara nilai ADC 0–1023 dan nilai PWM 0–255?
Nilai ADC memiliki rentang 0 sampai 1023 karena Arduino Uno menggunakan ADC 10-bit. Sementara itu, nilai PWM pada Arduino memiliki rentang 0 sampai 255 karena menggunakan resolusi 8-bit. Oleh karena itu, nilai ADC perlu dikonversi menggunakan fungsi map() agar dapat digunakan sebagai nilai PWM untuk mengatur kecerahan LED.

3. Modifikasi program agar LED hanya menyala pada rentang kecerahan sedang, yaitu ketika nilai PWM berada pada rentang 50 sampai 200

Contoh modifikasi program:

if (pwm >= 50 && pwm <= 200) {
  analogWrite(ledPin, pwm);
} else {
  analogWrite(ledPin, 0);
}

Penjelasan:
Program tersebut menggunakan kondisi if untuk mengecek apakah nilai PWM berada pada rentang 50 sampai 200. Jika nilai PWM berada dalam rentang tersebut, maka LED akan menyala sesuai nilai PWM. Jika nilai PWM kurang dari 50 atau lebih dari 200, maka LED akan mati karena diberi nilai PWM 0.

#Percobaan 2 - Analog to Digital Converter (ADC)
##Tujuan
Mengetahui fungsi analogRead() dan mengaplikasikan ADC pada Arduino Uno. Percobaan ini juga bertujuan untuk mengubah nilai ADC dari potensiometer menjadi sudut servo motor.

## Source Code
```cpp
#include <Servo.h> // library untuk servo motor

Servo myservo; // membuat objek servo

// ===================== PIN SETUP =====================
const int potensioPin = A0;   // pin analog input
const int servoPin = 9;       // pin digital PWM untuk servo

// ===================== VARIABEL =====================
int pos = 0; // sudut servo (0–180)
int val = 0; // nilai ADC (0–1023)

void setup() {

  // Hubungkan servo ke pin
  myservo.attach(servoPin);

  // Aktifkan serial monitor
  Serial.begin(9600);
}

void loop() {

  // ===================== PEMBACAAN ADC =====================
  val = analogRead(potensioPin);

  // ===================== KONVERSI DATA =====================
  pos = map(val,
            0,
            1023,
            0,
            180);

  // ===================== OUTPUT SERVO =====================
  myservo.write(pos);

  // ===================== MONITORING =====================
  Serial.print("ADC Potensio: ");
  Serial.print(val);

  Serial.print(" | Sudut Servo: ");
  Serial.println(pos);

  delay(15);
}

Penjelasan Kode
Program ini menggunakan potensiometer sebagai input analog dan motor servo sebagai output. Potensiometer dihubungkan ke pin A0, sedangkan servo motor dihubungkan ke pin 9.

Library Servo.h digunakan agar Arduino dapat mengendalikan motor servo dengan lebih mudah. Objek myservo dibuat sebagai representasi dari servo yang digunakan dalam program.

Variabel val digunakan untuk menyimpan nilai ADC hasil pembacaan potensiometer, sedangkan variabel pos digunakan untuk menyimpan nilai sudut servo. Nilai ADC dari potensiometer memiliki rentang 0 sampai 1023, kemudian dikonversi menjadi sudut servo dengan rentang 0 sampai 180 derajat menggunakan fungsi map().

Pada fungsi setup(), servo dihubungkan ke pin 9 menggunakan myservo.attach(servoPin). Komunikasi serial diaktifkan dengan Serial.begin(9600) agar nilai ADC dan sudut servo dapat ditampilkan pada Serial Monitor.

Pada fungsi loop(), nilai potensiometer dibaca menggunakan analogRead(potensioPin). Nilai tersebut kemudian dikonversi menjadi sudut servo menggunakan fungsi map(). Setelah itu, servo digerakkan sesuai sudut yang dihasilkan menggunakan myservo.write(pos).

Hasil Percobaan
Pada percobaan ini, nilai ADC dari potensiometer berhasil dikonversi menjadi sudut servo. Ketika potensiometer diputar, motor servo bergerak mengikuti perubahan nilai potensiometer. Serial Monitor juga berhasil menampilkan nilai ADC potensiometer dan derajat servo motor dengan benar. Servo dapat bergerak sesuai perubahan input, meskipun perlu diberi delay agar pergerakannya lebih stabil dan tidak bergetar berlebihan.

Jawaban Pertanyaan Praktikum Percobaan 2
1. Apa fungsi perintah analogRead() pada rangkaian praktikum ini?
Fungsi analogRead() digunakan untuk membaca nilai tegangan analog dari potensiometer yang terhubung ke pin analog Arduino. Nilai tegangan tersebut kemudian dikonversi menjadi nilai digital ADC dengan rentang 0 sampai 1023.

2. Mengapa diperlukan fungsi map() dalam program tersebut?
Fungsi map() diperlukan karena nilai ADC dari potensiometer memiliki rentang 0 sampai 1023, sedangkan sudut servo memiliki rentang 0 sampai 180 derajat. Dengan menggunakan map(), nilai ADC dapat dikonversi menjadi nilai sudut yang sesuai untuk menggerakkan servo.

3. Modifikasi program agar servo hanya bergerak dalam rentang 30° hingga 150°

Contoh modifikasi program:

pos = map(val,
          0,
          1023,
          30,
          150);

Penjelasan:
Program tersebut mengubah hasil konversi nilai ADC menjadi sudut servo dengan rentang 30° sampai 150°. Meskipun potensiometer tetap memiliki rentang pembacaan ADC 0 sampai 1023, servo hanya akan bergerak mulai dari sudut 30° hingga 150°.

Kesimpulan
1. ADC pada Arduino Uno berfungsi untuk membaca sinyal analog dari komponen seperti potensiometer dan mengubahnya menjadi nilai digital dengan rentang 0 sampai 1023.
2. Fungsi analogRead() digunakan untuk membaca nilai analog dari pin input Arduino.
3. Fungsi map() digunakan untuk mengubah rentang nilai ADC agar sesuai dengan kebutuhan output, seperti nilai PWM atau sudut servo.
4. Pada percobaan PWM, LED berhasil diatur kecerahannya berdasarkan perubahan nilai potensiometer.
5. Pada percobaan ADC servo, motor servo berhasil bergerak sesuai perubahan nilai potensiometer dengan sudut yang ditentukan.
6. Hasil praktikum menunjukkan bahwa ADC dan PWM dapat digunakan untuk menghubungkan input analog dengan output yang dapat dikendalikan secara digital pada Arduino Uno.
