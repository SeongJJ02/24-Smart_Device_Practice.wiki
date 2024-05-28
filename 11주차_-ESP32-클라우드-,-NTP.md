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

 AWS의 장점

 NTP


***

### NTP란?

 동작원리
 계층 구조
 장점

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

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/80a1b86e-24a8-4277-962c-7fbb08271341)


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