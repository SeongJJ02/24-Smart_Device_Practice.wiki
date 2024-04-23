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
  * web server를 활용한 DH11 온습도 표시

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




***

## 후기

> 마치며...