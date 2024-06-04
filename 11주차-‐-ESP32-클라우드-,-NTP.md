# 목차

* 강의내용 정리
  * AWS란?
  * AWS의 장점
  * NTP


* NTP란?

  * 동작원리
  * 계층 구조
  * 장점
 

* 실습
  * 아두이노 클라우드 활용
  * OLED 디스플레이에 문자를 출력
  * NTP 정보를 활용하여 디지털 시계 구현

## 강의내용 정리

### AWS란?

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/f5b971fb-12ac-4b87-aac8-1f0fe169ac9a)

AWS는 미국의 아마존 기업에서 제공하는 클라우드 서비스로 컴퓨팅, 스토리지, 데이터베이스와 같은 인프라 기술부터 기계 학습 및 인공 지능, 데이터 레이크 및 분석, 사물 인터넷 등의 새로운 기술까지 다른 클라우드 공급자보다 훨씬 더 많은 서비스와 서비스 내 기능을 제공한다. 이를 통해 더 빠르고, 쉽고, 경제적으로 기존 애플리케이션을 클라우드로 이동하고 상상할 수 있는 거의 모든 것을 구축할 수 있다.

### AWS의 장점

1. 저렴한 비용 : 'Pay as you go' 방식
2. 속도 및 민첩성 개선 : 데이터 센터 운영 및 유지관리에 비용 투자 불필요
3. 민첩성, 즉각적 융통성 : 설치가 빠르고 관리가 편함

### NTP




***

### NTP란?

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/94814d07-41af-49dc-8837-767e0a99ec43)

 * 정의: NTP (Network Time Protocol)는 네트워크를 통해 컴퓨터 시스템 간의 시간을 동기화하는 프로토콜이다.

### 동작원리

1. NTP는서버와 클라이언트 간의 시간 정보를 주고 받아 시간을 동기화
2. NTP 서버는 정밀한 원자 시계 또는 GPS를 통해 정확한 시간을 유지
3. 클라이언트는 주기적으로 NTP 서버에 접속하여 시간 정보를 갱신

### 계층 구조

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/ef2a634d-769b-48d6-92a1-325d4a32685f)

1. Stratum 0: 원자 시계, GPS 등 절대시간을 제공하는 장치
2. Stratum 1: Stratum 0 장치와 직접 연결 된 NTP 서버
3. Stratum 2: Stratum 1 서버와 동기화 된 서버들

이러한 방식으로 Stratum 15 까지 존재한다.

### 장점

1. 데이터의 손실방지

2. 로그의 대한 분석효율 상승

3. 예약된 작업의 실행불가 상황 방지

## 실습

### 아두이노 클라우드 활용

> 이번 실습의 준비물 

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/ea70aa9b-d9a8-40d6-8a99-6a99719cbcbd)

> 보드 연결법

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/b23daaab-752e-4bc5-9f79-bbcb2eb680a0)






***






### 아두이노 클라우드 설정 방법

1. [클라우드 아두이노 주소](https://cloud.arduino.cc/) 이곳에 접속 후 로그인 후 본인 홈에 접속한다.


2. 좌측 탭 중에서 Things를 선택 해준 뒤 “CREATE THING” 버튼을 클릭한다.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/9abb1ca2-1432-402b-8cf0-bc7819291ee3)

3. 프로젝트의 이름을 입력 그리고 “ADD VARIABLE” 버튼을 클릭한다.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/4965d968-755b-4643-ba9d-1c6572ad8bc7)

4. LED 상태를 제어하기 위한 led_state 변수 추가한다.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/8054c6f7-8c8a-468b-9d55-089515a4b71a)

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/4cf2cd73-8d73-44a1-a362-f25affb47040)


5. 온습도 센서를 모니터링하기 위한 temperature 변수를 추가해준다.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/c68975a7-25c0-4feb-bc57-0d0e1b4c5806)


![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/8eb09fa9-dcaa-4955-b269-4423786247a6)

6. 우측 상단 “Select Device” 버튼을 클릭 , “SET UP NEW DEVICE”를 선택한 뒤, “Set up a 3rd Party device”를 클릭해준다.


![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/e56539d8-29b3-4e96-9faa-24caf4ebc98b)

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/da02d8d9-ca17-459b-9fc5-9290cd296cce)

7. ESP32를 선택, 드롭다운 메뉴에서 “DOIT ESP32 DEVKIT V1”을 선택, 디바이스 이름을 설정하자.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/2a505b9e-c3c8-4132-8d66-aae1be39242b)


8. “Device ID”와 “Security Key” 확인. “Security Key”는 이 화면에서만 조회가 가능하다.

> 후에도 확인하기를  원한다면 PDF를 다운로드 해주자.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/076b66a8-db86-4d95-935d-1cc5431fdb77)


9. 우측 하단 네트워크 클릭 후 네트워크 설정 및 security key를 입력해준다.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/2ce76d6f-a301-4bd1-96e1-8299b4aaa625)

10. 스케치 베너에서 코드를 업로드한다.


코드

``` C 

#include "thingProperties.h"
#include "DHT.h"

int led_pin = 23;
int dh11_pin = 13;

DHT dht(dh11_pin, DHT11);

void setup() {
  pinMode(led_pin, OUTPUT);
  dht.begin();
  // Initialize serial and wait for port to open:
  Serial.begin(9600);
  // This delay gives the chance to wait for a Serial Monitor without blocking if none is found
  delay(1500);

  // Defined in thingProperties.h
  initProperties();

  // Connect to Arduino IoT Cloud
  ArduinoCloud.begin(ArduinoIoTPreferredConnection);

  /*
     The following function allows you to obtain more information
     related to the state of network and IoT Cloud connection and errors
     the higher number the more granular information you’ll get.
     The default is 0 (only errors).
     Maximum is 4
  */
  setDebugMessageLevel(2);
  ArduinoCloud.printDebugInfo();
}

void loop() {
  ArduinoCloud.update();
  // Your code here
  // Read temperature as Celsius (the default)
  temperature = dht.readTemperature();

  // Check if any reads failed and exit early (to try again).
  if (isnan(temperature)) {
    Serial.println(F("Failed to read from DHT sensor!"));
    return;
  }
  
  Serial.print(F("Temperature: "));
  Serial.println(temperature);
  
  delay(1000);
}

/*
  Since LedState is READ_WRITE variable, onLedStateChange() is
  executed every time a new value is received from IoT Cloud.
*/
void onLedStateChange()  {
  // Add your code here to act upon LedState change
  Serial.print("LED state is changed : ");
  Serial.println(led_state);
  if (led_state) {
    digitalWrite(led_pin, HIGH);
  }
  else {
    digitalWrite(led_pin, LOW);
  }
}

```

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/c6c825b7-3060-44ef-9c78-02e813ee30a3)


컴파일이 안되는 경우 Create Agent가 설치되어 있지 않은 것이기 때문에 하단 Learn more 클릭 후 설치를 한다.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/1e8575f3-1de6-449e-82c6-3a029836ec3b)


11. 좌측 Dashbord 배너 클릭 후 설정

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/43231a59-026b-40da-a888-b2ff2c1a8419)

ESP32의 led_state 변수와 switch를 Link 해주면 끝이다.

위에서 했던 방식대로, ADD 버튼을 눌러 temperature 변수를 제어할 chart 위젯을 선택해준다.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/80a1b86e-24a8-4277-962c-7fbb08271341)

이렇게 하면 준비는 끝나게 된다 이제 실습을 해보자

### 실습 결과

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/17263e88-d37a-4bcf-b17d-1f99e11e769b)

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/ffdee605-7dbd-4305-98d6-8d504859676f)


해당 코드를 클라우드에서 컴파일 시키면 설정해둔 위젯에 측정값이 출력되는 것을 확인할 수 있었다.





***

### OLED 디스플레이에 문자를 출력

> 이번 실습의 준비물

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/9f56d8e8-d6d8-4027-939b-8fa6904f5b5a)


> 보드 연결법

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/1f6b67c3-f177-4227-8057-c68ec6e5cd2b)



실험에 앞서 Adafruit_SSD1306 라이브러리와 Adafruit_GFX 라이브러리 두 가지 라이브러리를 검색 후 설치해주자 

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/a1d34cbf-4da6-4b23-874e-18b4bba345f3)

코드

``` C

#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 32

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

void setup() {
  Serial.begin(9600);

  // OLED 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("SSD1306 오류");
    while (true);
  }

  // OLED 디스플레이 클리어
  display.clearDisplay();
}

void loop() {
  // "Hello, World!"를 크기가 다른 세 개의 텍스트로 표시
  display.clearDisplay();
  
  // 크기 6의 폰트로 텍스트 표시
  display.setTextSize(1);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);
  display.println("Hello, World!");

  // 크기 8의 폰트로 텍스트 표시
  display.setTextSize(2);
  display.setTextColor(WHITE);
  display.setCursor(0, 15);
  display.println("Hello, World");

  display.display();
  delay(2000);
}

```

### 실습결과

![KakaoTalk_20240529_002330528](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/c2c4308e-c2e9-4180-bf63-a658d9a489b0)


코드를 컴파일 하게 되면 위 코드에서 설정한 것과 같이 OLED 화면에 "Hello world"가 뜨는 것을 확인할 수 있다.

***

### NTP 정보를 활용하여 디지털 시계 구현


코드

``` C

#include <WiFi.h>  // WiFi 통신을 위한 라이브러리
#include <time.h>  // 시간과 관련된 함수를 위한 라이브러리

#include <Adafruit_GFX.h>      // 디스플레이를 위한 그래픽 라이브러리
#include <Adafruit_SSD1306.h>  // SSD1306 OLED 디스플레이를 위한 라이브러리
// SSD1306 디스플레이 객체 초기화
Adafruit_SSD1306 display = Adafruit_SSD1306(128, 32, &Wire, -1);

const char* ssid = "Your_SSID";          // 여기에 사용하는 WiFi 네트워크 이름 (SSID)을 입력하세요
const char* password = "Your_Password";  // 여기에 사용하는 WiFi 네트워크 비밀번호를 입력하세요

int GMTOffset = 60 * 60 * 9;  // 시간 오프셋 설정, 한국은 UTC/GMT +9입니다.
int daylightOffset = 0;       // 국가에서 서머타임을 사용하는 경우 오프셋 값을 설정하세요.

const String weekDays[7] = { "Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat" };  // 요일 이름 배열

void setup() {
  Serial.begin(115200);  // 디버깅을 위한 시리얼 통신 시작

  // SSD1306 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println(F("SSD1306 초기화 실패"));
    while (1)
      ;  // 디스플레이 초기화에 실패하면 프로그램 실행 중지
  }

  delay(2000);                  // 2초 동안 대기
  display.clearDisplay();       // 디스플레이 지우기
  display.setTextSize(1);       // 텍스트 크기를 1로 설정
  display.setCursor(0, 0);      // 커서 위치를 디스플레이 왼쪽 위 모서리로 설정
  display.setTextColor(WHITE);  // 텍스트 색상을 흰색으로 설정

  WiFi.begin(ssid, password);  // 제공된 SSID와 비밀번호를 사용하여 WiFi 네트워크에 연결
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting...");
  }

  Serial.println("Connected to Wi-Fi!");
  // 시간 설정을 위한 NTP 서버 설정
  configTime(GMTOffset, daylightOffset, "pool.ntp.org", "time.nist.gov");
}


void loop() {

  // 현재 시간 가져오기
  time_t rawtime = time(nullptr);
  struct tm* timeinfo = localtime(&rawtime);

  // 시리얼 모니터에 날짜 출력
  Serial.print(timeinfo->tm_mday);
  Serial.print("/");
  Serial.print(timeinfo->tm_mon + 1);
  Serial.print("/");
  Serial.print(timeinfo->tm_year + 1900);

  Serial.print(" ");

  // 시리얼 모니터에 시간 출력
  Serial.print("Time: ");
  Serial.print(timeinfo->tm_hour);
  Serial.print(":");
  Serial.print(timeinfo->tm_min);
  Serial.print(":");
  Serial.println(timeinfo->tm_sec);

  // OLED 디스플레이 초기화
  display.clearDisplay();
  display.setTextSize(3);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);

  // 시간 출력
  if (timeinfo->tm_hour < 10)
    display.print("0");
  display.print(timeinfo->tm_hour);

  display.print(":");

  if (timeinfo->tm_min < 10)
    display.print("0");
  display.print(timeinfo->tm_min);

  display.print(":");

  // 초 출력
  display.setTextSize(2);
  display.setCursor(102, 5);

  if (timeinfo->tm_sec < 10)
    display.print("0");
  display.print(timeinfo->tm_sec);

  // 날짜 출력
  display.setTextSize(1);
  display.setCursor(0, 25);
  display.print(timeinfo->tm_mday);
  display.print("/");
  display.print(timeinfo->tm_mon + 1);
  display.print("/");
  display.print(timeinfo->tm_year + 1900);

  display.print(" ");
  display.print(weekDays[timeinfo->tm_wday]);

  // 디스플레이에 표시
  display.display();
  delay(1000);
}

```


### 실습결과

코드를 컴파일 하면 OLED화면에 실시간 시간이 출력되는 것을 확인할 수 있다.

![KakaoTalk_20240604_231804081](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/b4db0bf8-6eb6-445c-8dd5-d1aa35889b05)
