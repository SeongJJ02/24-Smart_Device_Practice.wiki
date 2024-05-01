# 목차
* 강의내용 정리
  * 유동 IP란?
  * DDNS란?
  * OSI 7계층이란?

* 실습 예제
  * 외부 접속 web서버 'Ngrok'을 활용한 DH11 온습도 표시

* 후기

## 강의내용 정리
> 먼저 DH11 이전 예제들은 7주차에서 진행하였음을 알려드립니다.

> [이전 예제](https://github.com/SeongJJ02/24-Smart_Device_Practice/wiki/7%EC%A3%BC%EC%B0%A8-%E2%80%90-Web%EC%84%9C%EB%B2%84%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EB%82%B4%EB%B6%80-LED-%EC%A0%90%EB%93%B1) 이곳에서 이전 예제의 라이브러리를 다운로드 해주시길 바랍니다.

### 유동 IP란?

유동IP는 장치가 인터넷에 연결될 때마다 ISP로부터 동적으로 할당받아 변경되는 주소입니다.

여기서 ISP란, 인터넷에 접속할 수 있도록 하는 연결 서비스와 이메일, 웹 호스팅, 도메인 등의 부가 서비스를 제공하는 기업(SK브로드밴드,LG U+, KT 등)을 의미합니다.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/0ece38e4-f9b3-4d70-b3d9-f87e0171cfff)


### DDNS란?
> DNS에 대해선 전 주차에 설명해두었습니다.

DDNS 또는 Dynamic DNS(동적 DNS)라고 쓰이며 실시간으로 DNS를 갱신하는 방식을 말한ㄷ,

주로 도메인의 IP가 유동적인 경우에 사용되는데 이를 사용하는 이유는

IP가 바뀌어도 DDNS로 설정한 도메인값은 변하지 않기 때문에 용이한 접속이 가능해져 사용한다.


## 실습 예제

### 외부 접속 web서버 'Ngrok'을 활용한 DH11 온습도 표시


> 이번엔 ’Ngrok‘을 이용하여 DH11 온습도를 표시해 볼 것이다

이번 주차의 준비물을 확인해보자. 참고로 지난주차와 준비물은 같다.
![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/95f16fe8-cf91-4b91-b80e-6305afaa5d61)

> 코드

``` C
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebSrv.h>
#include <Adafruit_Sensor.h>
#include <DHT.h>

// 실습 환경의 WIFI아이디와 비밀번호로 수정하세요.
const char* ssid = "본인의 WIFI 아이디";
const char* password = "본인의 WIFI 비밀번호";

#define DHTPIN 18     // DHT 센서에 연결된 디지털 핀

// 사용 중인 센서 유형으로 변경하세요. DHT11, DHT22, DHT21
#define DHTTYPE    DHT11     // 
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

***

설정이 다 끝났다면 아래 사이트에 접속하여 로그인 및 설치를 진행해주자

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/bb561b22-b4d3-406a-b2e2-71765578a868)


[Ngrok 사이트](https://ngrok.com/)

> Ngrok을 사용한 이유

외부 접속 웹 서버를 이용하기 위한 도구인 Ngrok은 로컬 개발 환경에서 인터넷을 통해 웹 애플리케이션에 안전하게 접근할 수 있도록 해주는 도구이다.

보안 연결을 통해 인터넷에서 서버를 실행할 수 있으며, 웹 애플리케이션을 외부에 노출시키지 않고도 테스트가 가능하다.

간편한 다운로드 및 설치, TLS/SSL 보안 연결을 사용한 안전한 연결, 개발 및 테스트 용이성이 Ngrok을 사용하게 된 이유이다.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/9d1aa69c-b82c-4cbb-a913-7674db663907)


로그인을 하게되면 이 창이 나오게 될텐데 본인의 사양에 맞는 파일을 선택해 다운로드 해주자.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/d459f35e-4608-436a-8385-8b6433d20dca)

그 이후 파일의 압축을 푼 뒤 실행을 하게되면 CMD 창이 하나 열리게 될텐데

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/ae292ba9-c11a-46a7-be0b-3d81120d844e)

처음 킨 곳에

```
ngrok config add-authtoken (자신의 Your Authtoken 값)
```

자신의 Your Authtoken 값을 입력해 토큰 값을 먼저 지정해준다. 그 이후

```
ngrok tcp (서버IP:포트)
```
이 코드를 이용해 나의 IP 포트를 입력해준다
그러면 다음과 같은 화면이 나올것이다.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/f5d80e6c-82d1-4384-9f29-63cb2513b6d6)

tcp://를 제외한 주소를 본인의 브라우저 입력창에 입력해주면 다음과 같이 구동이 가능할것이다. 이런 화면이 나온다면 성공!

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/9d5c098c-3b21-467a-9f8f-5f327e59b09a)


## 후기
이번 차시에서는 IP ngrok에 IP 주소와 포트를 입력하였으나 주소창에 띄웠을 때 실행이 안되어 엄청 애먹었다.

후에 이유를 알게 되었는데 보안 프로그램에서 자동 차단을 하여 주소창 자체에 들어가는 것이 안되는 것이었다..

앞으로는 과제를 시작하기 전에 컴퓨터 환경도 체크한 뒤 시작해야겠다는 생각이 들었다.


