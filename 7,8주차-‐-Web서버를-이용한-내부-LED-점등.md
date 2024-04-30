 # 목차

* 강의내용 정리
  * IP 주소에 대하여
  * 도메인이란?
  * DNS란?
  * 포트란?
  * 공유기란?
  * 포트 포워딩에 대하여

* 실습 예제
  * web server를 활용한 활용한 내부 LED 점등
  * web server를 활용한 활용한 내부 LED 점등2
  * 아두이노 IDE만을 사용한 온습도 표시
  * web server를 활용한 DH11 온습도 표시
  * 외부 접속 web서버 'Ngrok'을 활용한 DH11 온습도 표시
* 후기





## 강의내용 정리



### IP 주소에 대하여

> IP 주소는 인터넷 프로토콜 주소 (Internet Protocol address)의 약자로 네트워크가 연결된 네트워크 하드웨어의 식별 번호를 말한다.

인터넷을 하기 위해서는 IP규약에 따른 주소를 가져야만 하는데, 그것을 바로 IP주소라고 부른다.

***

> IPv4와 IPv6

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/b90ee449-c35b-4162-bfd7-fd62e28763cd)

***

> IPv4

IPv4: 32비트로 구성된 IP 주소로, 대략 43억 개의 고유한 주소를 생성할 수 있다.

IPv4 주소는 4개의 0~255 사이의 숫자로 이루어져 있으며, 각 숫자는 점(.)으로 구분된다. 예) 192.168.0.254

위 이미지를 보면 알겠지만 거의 고갈된 상태입니다. 그래서 차선책으로 나온 게 ipv6이다.

***

> IPv6

IPv6: 128비트로 구성된 IP 주소로,  IPv6 주소는 8개의 4자리 16진수로 이루어져 있으며

각 구분 단위당 65,536개의 수를 표현이 가능하여 거의 무한한 수의 고유한 주소를 생성할 수 있다. 16진수는 콜론(:)으로 구분된다 

예) 2023:0bd8:75a3:0000:0000:8a2e:0000:3734


위 이미지를 보면 알겠지만 ipv4에 비하면 할당된 수량이 굉장히 적다.

***

> IPv4와 IPv6 비교표

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/b192b607-3e27-4b6d-b7ce-6e574c46c507)

***

> 개인 IP 주소와 공용 IP 주소의 차이를 알려주는 표

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/7a85c0d8-1b79-42e5-9add-41b4b97c2e08)

***

### 도메인이란?

> 도메인이란 숫자로 이루어진 인터넷상의 컴퓨터 주소를 알기 쉬운 영문으로 표현한 것을 말한다. 시스템, 조직, 조직의 종류, 국가 이름 순으로 구분된다.

인터넷 상의 컴퓨터 주소를 알기 쉬운 영문으로 표현한 것으로 도메인은 네트워크를 관리하기 위한 영역이다.

예전에는 숫자로 된 IP주소가 사용되었지만 지금은 시스템, 조직, 조직의 종류, 국가의 이름 순으로 구분되어 있다.

도메인 이름은 최상위 도메인과 서브도메인, 호스트 이름 등으로 계층적으로 구성된다.

최상위 도메인은 ‘국가’를 의미하여 미국 이라면 기관의 성격을 나타낸다. DNS(Domain Name system)란 인터넷의 도메인 체계이다.

도메인 이름을 IP주소로 변환하는 역할을 하며, DNS는 인터넷에 연결된 컴퓨터를 구별해 준다.

***


### DNS란?
> DNS란 (domain name system)의 약자로 네트워크에서 도메인이나 호스트 이름을 숫자로 된 IP 주소로 해석해주는 TCP/IP 네트워크 서비스를 말한다.

[TCP/IP] 네트워크에서 사용되는 네임 서비스의 구조이다.

TCP/IP 네트워크에서는 도메인이라고 하는 논리적 그룹을 계층적으로 설정할 수 있고, 그 논리적 그룹 명칭인 도메인명을 컴퓨터의 명칭(호스트명)의 일부에 포함시켜 이용하는 방법을 찾고 있다. 

도메인 혹은 호스트 이름을 숫자로 된 IP 주소로 해석해 주는 TCP/IP 네트워크 서비스로서, 계층적 이름 구조를 갖는 분산형 데이터 베이스로 구성되고 클라이언트·서버 모델을 사용한다.

각 컴퓨터의 이름은 마침표에 의해 구분되고 알파벳과 숫자로 구성된 세그먼트의 문자열로 구성되어 있다.

예를 들어 기관별로는 com이면 기업체, edu인 경우는 교육기관, go 또는 gov인 경우는 정부기관 등으로 나누어져 있다.

국가 도메인은 au는 호주, ca는 캐나다, jp는 일본, kr는 한국, tw는 대만, uk는 영국 등이다.


***

### 포트란?
> 포트란 모뎀과 컴퓨터 사이에 데이터를 주고받을 수 있는 통로를 말한다.

컴퓨터에서 포트는 크게 두 가지 의미를 지닌다.

프로그래밍에서 논리적인 접속장소를 뜻한다. 

특히 TCP/IP를 사용할 때에는 클라이언트 프로그램이 네트워크 상의 특정 서버ㅠ 프로그램을 지정하는 방법으로 사용된다.

TCP/IP의 상위 프로토콜을 사용하는 응용프로그램 에서는 인터넷 번호 할당 허가 위원회(IANA)에 의해 미리 지정된 포트 번호들을 가지고 있다.

이런 포트 번호들은 '잘 알려진 포트들'이라고 불린다. 다른 응용프로그램 프로세스들은 접속할 때마다 포트 번호가 새로 부여된다.

포트 번호는 0부터 65535까지이며, 0부터 1023까지는 어떤 특권을 가진 서비스에 의해 사용될 수 있도록 예약되어 있다.

HTTP 서비스를 위해서는 대개 80번 포트가 지정된다.


***

### 공유기란?
하나의 호스트 컴퓨터에 여러 개의 컴퓨터를 연결할 수 있도록 만든 장치를 말한다.

주로 인터넷과 연결된 호스트 컴퓨터에 연결하여 여러 개의 컴퓨터로 인터넷을 사용할 수 있게 하거나 하나의 프린터를 여러 개의 컴퓨터가 사용할 수 있게 하기 위해 사용한다.

공유기의 종류로는 유선 공유기와 무선 공유기가 있다.

***

### 포트 포워딩이란?

컴퓨터에서 특정 통신 포트를 개방하여 통신이 되도록 하는 것을 말한다.

예를 들어, 내부 포트를 외부 원격 서버에 전달되도록 지정하거나, 방화벽을 그대로 유지하면서 방화벽의 특정 포트를 내부망의 특정 호스트와 연결시킨다.

마이크로소프트 윈도우 XP 서비스 팩 2에 들어간 윈도우 방화벽을 비롯한 대부분의 방화벽 소프트웨어, 인터넷 공유기는 포트 포워딩 메뉴가 있고, 여기에 개방할 포트 번호를 등록하여 사용할 수 있다.



***

## 실습 예제

### web server를 활용한 활용한 내부 LED 점등
이번 예제는 ESP32의 내장 LED를 제어하는 웹페이지를 구현하는 실습이다.

코드를 작성하고 실행하기 이전에, ESPAsyncWebSrv 라이브러리를 설치해준다.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/3540bf5e-d4cb-4a3a-883d-7723c61265aa)


예제를 실행시키기 위한 코드는 다음과 같다.

``` C
// Import required libraries
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebSrv.h>

const char* ssid = "전성재의 iPhone";          // WiFi 네트워크 이름
const char* password = "banted132564!";  // WiFi 비밀번호

// 현재 출력 상태를 저장하는 보조 변수
String output2State = "off";

// GPIO 핀에 출력 변수 할당
const int output2 = 2;

// Create AsyncWebServer object on port 80
AsyncWebServer server(80);

const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" href="data:,">
  <style>
    html { font-family: Helvetica; display: inline-block; 
            margin: 0px auto; text-align: center; }
    .button { background-color: #4CAF50; border: none; 
              color: white; padding: 16px 40px; text-decoration: none; 
              font-size: 30px; margin: 2px; cursor: pointer; }
    .button2 { background-color: #555555; }
  </style>
</head>
<body>
  <h1>ESP32 웹 서버</h1>
  <p>GPIO 2 - 상태 %STATE%</p>
  %BUTTON%
</body>
</html>
)rawliteral";

// Replaces placeholder with button section in your web page
String processor(const String& var){
  //Serial.println(var);
  if(var == "STATE")
  {
    return output2State;
  }
  if(var == "BUTTON"){
    String buttons = "";
    
    if (output2State == "off")
    {
      buttons += "<p><a href=\"/2/on\"> \
                  <button class=\"button\">ON</button></a></p>";
    }
    else
    {
      buttons += "<p><a href=\"/2/off\"> \
                  <button class=\"button button2\">OFF</button></a></p>";
    }
    return buttons;
  }
  return String();
}

void setup(){
  // Serial port for debugging purposes
  Serial.begin(115200);
  delay(3000);

  // 출력 변수를 출력으로 초기화
  pinMode(output2, OUTPUT);
  // 출력을 LOW로 설정
  digitalWrite(output2, LOW);
  
  // SSID와 비밀번호로 Wi-Fi 네트워크에 연결
  Serial.print("연결 중: ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  // 로컬 IP 주소 출력 및 웹 서버 시작
  Serial.println("");
  Serial.println("Wi-Fi 연결됨.");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
  
  // Route for root / web page
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/on 
  server.on("/2/on", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 ON");
    output2State = "on";
    digitalWrite(output2, HIGH);
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/off
  server.on("/2/off", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 OFF");
    output2State = "off";
    digitalWrite(output2, LOW);
    request->send_P(200, "text/html", index_html, processor);
  });
  
  // Start server
  server.begin();
}

void loop() {
}
```

디버깅에 성공하면 시리얼 모니터에 뜨는 IP를 브라우저 주소 입력창에 작성하면 된다.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/d1b4370f-c041-4986-89db-6169823541c8)

> On일때

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/8602d025-02e7-4007-a3a9-7c65ac11bdcb)
![KakaoTalk_20240423_213647331](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/54de1374-910d-499e-a1f8-df8e52011b59)

> Off 일때

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/b93ff00b-866b-4c96-bbb7-024e30f5f59a)
![KakaoTalk_20240423_213647331_01](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/3fcf892a-8691-46bc-80af-9a3e88e70985)


***

### web server를 활용한 활용한 내부 LED 점등2

코드를 작성하고 실행하기 이전에, ESPAsyncWebServer 라이브러리를 설치해준다.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/4ea31e99-754c-4382-9a8d-79f29cce741f)

``` C
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebServer.h>

const char* ssid = "전성재의 iPhone";          // WiFi 네트워크 이름
const char* password = "banted132564!";  // WiFi 비밀번호

String output2State = "off";  // GPIO 핀의 초기 상태
const int output2 = 2;        // GPIO 핀 번호

AsyncWebServer server(80);    // 서버 포트 설정

void setup() {
  Serial.begin(115200);
  pinMode(output2, OUTPUT);   // GPIO 핀을 출력으로 설정
  digitalWrite(output2, LOW); // 초기 상태를 LOW로 설정

  // WiFi에 연결
  WiFi.begin(ssid, password);
  Serial.print("WiFi 연결 중");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");
  Serial.print("연결된 WiFi 네트워크: ");
  Serial.println(WiFi.SSID());
  Serial.print("IP 주소: ");
  Serial.println(WiFi.localIP());

  // 루트 경로 설정
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request) {
    String message = "GPIO 2 현재 상태: " + output2State;
    request->send(200, "text/plain; charset=utf-8", message);  // Content-Type에 charset=utf-8 추가
  });

  // GPIO 핀 ON 설정 경로
  server.on("/2/on", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 ON");
    output2State = "on";
    digitalWrite(output2, HIGH);
    String message = "GPIO 2 변경됨: ON";
    request->send(200, "text/plain; charset=utf-8", message);  // Content-Type에 charset=utf-8 추가
  });

  // GPIO 핀 OFF 설정 경로
  server.on("/2/off", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 OFF");
    output2State = "off";
    digitalWrite(output2, LOW);
    String message = "GPIO 2 변경됨: OFF";
    request->send(200, "text/plain; charset=utf-8", message);  // Content-Type에 charset=utf-8 추가
  });

  server.begin();  // 웹 서버 시작
}

void loop() {
}
```

아래 코드는 람다 함수를 이용한 코드이다.

``` C
#include <WiFi.h>
#include <ESPAsyncWebServer.h>
#include <AsyncTCP.h>

const char* ssid = "전성재의 iPhone";          // WiFi 네트워크 이름
const char* password = "banted132564!";  // WiFi 비밀번호

String output2State = "off";  // GPIO 핀의 초기 상태
const int output2 = 2;        // GPIO 핀 번호

AsyncWebServer server(80);    // 서버 포트 설정

void setup() {
  Serial.begin(115200);
  pinMode(output2, OUTPUT);   // GPIO 핀을 출력으로 설정
  digitalWrite(output2, LOW); // 초기 상태를 LOW로 설정

  // WiFi에 연결
  WiFi.begin(ssid, password);
  Serial.print("WiFi 연결 중");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");
  Serial.print("연결된 WiFi 네트워크: ");
  Serial.println(WiFi.SSID());
  Serial.print("IP 주소: ");
  Serial.println(WiFi.localIP());

  // 루트 경로 설정
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request) {
    String message = "GPIO 2 현재 상태: " + output2State;
    request->send(200, "text/plain; charset=utf-8", message);  // Content-Type에 charset=utf-8 추가
  });

  // GPIO 핀 ON 설정 경로
  server.on("/2/on", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 ON");
    output2State = "on";
    digitalWrite(output2, HIGH);
    String message = "GPIO 2 변경됨: ON";
    request->send(200, "text/plain; charset=utf-8", message);  // Content-Type에 charset=utf-8 추가
  });

  // GPIO 핀 OFF 설정 경로
  server.on("/2/off", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 OFF");
    output2State = "off";
    digitalWrite(output2, LOW);
    String message = "GPIO 2 변경됨: OFF";
    request->send(200, "text/plain; charset=utf-8", message);  // Content-Type에 charset=utf-8 추가
  });

  server.begin();  // 웹 서버 시작
}

void loop() {
  // 메인 코드에 특별한 실행 로직이 없는 경우 loop()는 비워둘 수 있습니다.
} 코드에 특별한 실행 로직이 없는 경우 loop()는 비워둘 수 있습니다.
}
```
디버깅에 성공하면 시리얼 모니터에 뜨는 IP를 브라우저 주소 입력창에 작성하면 된다.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/20c77178-481b-4502-89b0-58b8e77b1b0f)

> 연결화면

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/143f6900-cee5-4571-85c2-a22428bc4df2)

![기본](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/26810db7-8ec7-44cc-b000-7b74b92b9db8)

> On 설정 시 모습

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/3d3bd524-6e3d-462f-ac12-c68ced3c7fd1)

![on](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/80803097-d55a-40e3-a6d8-f644eac89f8c)


> Off 설정 시 모습

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/52dff9ba-d9d8-4ba2-9be0-dea3fd0a1b2c)


![off](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/4d6c7d3f-61ff-4ef6-919f-e03a15f47b7a)



***

### web server를 활용한 DH11 온습도 표시


> 이번 실습의 준비물과 연결법을 먼저 알아보자

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/6cb0aec3-de36-4907-9c89-123067883fd3)

해당 사진에 나온듯이 보드에 DH11 센서를 연결하여 준비해주자.

실습 코드를 작성하기 전에 DHT sensor library를 설치해주자

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/d4f72621-eba6-4c79-b9c1-e8c6eac83e31)

설치가 완료되었으면 아두이노 IDE에서 아래 코드를 작성해보자.

***

### 아두이노 IDE만을 사용한 온습도 표시
> 웹서버를 이용한 온습도 실습 이전에 먼저 아두이노 IDE 자체만으로 실행해보자

코드는 아래와 같다.

``` C
#include <DHT.h>

#define DHTPIN 18          // DHT11 센서에 연결된 핀 번호
#define DHTTYPE DHT11     // DHT 센서 유형

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  dht.begin();
}

void loop() {
  delay(2000);  // 2초마다 센서 값을 읽습니다.

  // 온도 및 습도 값 읽기
  float temperature = dht.readTemperature();
  float humidity = dht.readHumidity();

  // 센서 값 출력
  Serial.print("온도: ");
  Serial.print(temperature);
  Serial.print(" °C, 습도: ");
  Serial.print(humidity);
  Serial.println(" %");
}
```
컴파일 이후 이런 화면이 출력된다면 성공이다.

온습도 센서에 입김을 불었을 때 표시값이 사진처럼 달라지는지 확인해보자

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/92dcef33-a3f2-4dae-92e3-a53c9b1ce240)



***

### web server를 활용한 DH11 온습도 표시

> 그럼 이제 아래 코드를 사용하여 웹서버를 이용한 온습도 예제를 시도해보자

``` C
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebSrv.h>
#include <Adafruit_Sensor.h>
#include <DHT.h>

const char* ssid = "전성재의 iPhone";          // WiFi 네트워크 이름
const char* password = "banted132564!";  // WiFi 비밀번호

#define DHTPIN 18     // DHT 센서에 연결된 디지털 핀
#define DHTTYPE DHT11    

// 온습도 센서 객체 생성
DHT dht(DHTPIN, DHTTYPE);

// 80번 포트에서 AsyncWebServer 객체 생성
AsyncWebServer server(80);

// DHT 온도 읽기 함수
String readDHTTemperature() {
  // 센서 읽기는 최대 2초가 소요될 수 있습니다. (센서가 매우 느립니다.)
  // 기본값으로 섭씨로 온도 읽기
  float t = dht.readTemperature();
  // 화씨로 온도 읽으려면 매개 변수를 true로 설정
  //float t = dht.readTemperature(true);
  // 읽기 실패 시 조기에 종료하고 다시 시도합니다.
  if (isnan(t)) {
    Serial.println("DHT 센서에서 읽기 실패!");
    return "--";
  }
  else {
    Serial.println(t);
    return String(t);
  }
}

// DHT 습도 읽기 함수
String readDHTHumidity() {
  // 센서 읽기는 최대 2초가 소요될 수 있습니다. (센서가 매우 느립니다.)
  float h = dht.readHumidity();
  if (isnan(h)) {
    Serial.println("DHT 센서에서 읽기 실패!");
    return "--";
  }
  else {
    Serial.println(h);
    return String(h);
  }
}

// 인덱스 HTML 페이지
const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE HTML>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" 
    href="https://use.fontawesome.com/releases/v5.7.2/css/all.css" 
    integrity=
    "sha384-fnmOCqbTlWIlj8LyTjo7mOUStjsKC4pOpQbqyi7RrhN7udi9RwhKkMHpvLbHG9Sr" 
    crossorigin="anonymous">
  <style>
    html {
      font-family: Arial;
      display: inline-block;
      margin: 0px auto;
      text-align: center;
    }
    h2 { font-size: 3.0rem; }
    p { font-size: 3.0rem; }
    .units { font-size: 1.2rem; }
    .dht-labels {
      font-size: 1.5rem;
      vertical-align: middle;
      padding-bottom: 15px;
    }
  </style>
</head>
<body>
  <h2>ESP32 DHT Server</h2>
  <p>
    <i class="fas fa-thermometer-half" style="color:#059e8a;"></i>
    <span class="dht-labels">온도</span>
    <span id="temperature">%TEMPERATURE%</span>
    <sup class="units">&deg;C</sup>
  </p>
  <p>
    <i class="fas fa-tint" style="color:#00add6;"></i>
    <span class="dht-labels">습도</span>
    <span id="humidity">%HUMIDITY%</span>
    <sup class="units">&percnt;</sup>
  </p>
</body>
<script>
setInterval(function() {
  // XMLHttpRequest 객체를 사용하여 "/temperature" 엔드포인트로 GET 요청을 전송
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      // 요청이 완료되고 성공적인 응답을 받았을 때, 온도 값을 업데이트합니다.
      document.getElementById("temperature").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/temperature", true);
  xhttp.send();
}, 2000); // 2초 간격으로 업데이트합니다.

setInterval(function() {
  // XMLHttpRequest 객체를 사용하여 "/humidity" 엔드포인트로 GET 요청을 전송
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      // 요청이 완료되고 성공적인 응답을 받았을 때, 습도 값을 업데이트합니다.
      document.getElementById("humidity").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/humidity", true);
  xhttp.send();
}, 2000); //2초 간격으로 업데이트합니다.
</script>
</html>
)rawliteral";

// 플레이스홀더를 DHT 값으로 대체하는 함수
String processor(const String& var){
  if(var == "TEMPERATURE"){
    return readDHTTemperature();
  }
  else if(var == "HUMIDITY"){
    return readDHTHumidity();
  }
    return String();
}

void setup(){
  // 디버깅용 시리얼 포트 설정
  Serial.begin(115200);

  dht.begin();

  // Wi-Fi 연결
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Wi-Fi에 연결 중...");
}

// ESP32 로컬 IP 주소 출력
Serial.println(WiFi.localIP());

// 루트(/) 웹 페이지 라우팅
server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/html", index_html, processor);
});

// "/temperature" 엔드포인트에 대한 GET 요청 처리
server.on("/temperature", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/plain", readDHTTemperature().c_str());
});

// "/humidity" 엔드포인트에 대한 GET 요청 처리
server.on("/humidity", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/plain", readDHTHumidity().c_str());
});

// 서버 시작
server.begin();
}

void loop(){

}
```

시리얼 모니터에서 아래와 같이 IP 주소가 나타난다면 연결 성공!

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/f5c59b87-e2ac-4709-8436-92e27622c8a9)

나타난 IP주소를 본인이 사용하는 브라우저 주소창에 입력하면 다음과 같은 창과 결과값이 나오게 된다

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/3620e41a-289f-479f-8632-ebad8124656c)

해당 값들은 본인의 DH11 센서가 넘겨주는 값을 이미지로 산출해준다.

최대 2초정도의 시간 사이클마다 값이 새로고침 되는 것을 확인 할 수 있었다.

이번에도 역시 입김을 불어 값이 변화하는지 확인해보고 다음과 같이 값이 변화한다면 이번 실습은 모두 성공적으로 마무리 할 수 있다.


![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/46a5faf2-2af6-407e-8075-e7476c9d8695)


***

### 외부 접속 web서버 'Ngrok'을 활용한 DH11 온습도 표시

> 이번엔 ’Ngrok‘을 이용하여 DH11 온습도를 표시해 볼 것이다


먼저 아래 사이트에 접속하여 로그인 및 설치를 진행해주자

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/bb561b22-b4d3-406a-b2e2-71765578a868)


[Ngrok 사이트](https://ngrok.com/)


외부 접속 웹 서버를 이용하기 위한 도구인 Ngrok은 로컬 개발 환경에서 인터넷을 통해 웹 애플리케이션에 안전하게 접근할 수 있도록 해주는 도구이다.

보안 연결을 통해 인터넷에서 서버를 실행할 수 있으며, 웹 애플리케이션을 외부에 노출시키지 않고도 테스트가 가능하다.

간편한 다운로드 및 설치, TLS/SSL 보안 연결을 사용한 안전한 연결, 개발 및 테스트 용이성이 Ngrok을 사용하게 된 이유이다.


## 후기

> 마치며...

이번 실습은 저번 차시와 매우 유사하여 실습예제를 하는것에 있어서 큰 어려움을 느끼진 않았다

처음 스마트 디바이스 실습을 수강했을땐 진짜 아무것도 모르는 햇병아리였는데 나도 성장해나가고 있다는걸 몸소 느끼고 있는 것 같다.

다만 이번 차시에서는 코드 작성하는것과 실습 예제는 매우 간단하였지만 ESP32 USB가 엄청난 횟수의 인식오류와 

각종 내부 오류들로 실습을 끝마치는데 보다 훨씬 많은 시간을 허비했다..

아두이노 IDE 같은 경우엔 이번차시에 완벽하게 재정비를 마쳤고

다음 차시엔 새로운 USB잭을 구매하여 인식 오류를 없애 소중한 시간을 절약해야겠다는 생각이 든 주차였다.