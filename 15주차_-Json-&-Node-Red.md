# 목차

* Json

  * Json 이란?
  * Json의 특징
  * Json의 주요 문법

* Node Red

  * Node Red 란?
  * Node Red의 사용 방식

* 실습

  * Jason 디코딩
  * Jason 인코딩
  * 카카오톡 서버에서 받은 Json을 디코딩하여 Expire 값을 확인하기

* 후기

## Json이란?

> JSON은 JavaScript Object Notation의 약자로, 데이터를 효율적으로 저장하고 교환하기 위한 경량의 데이터 형식이다.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/17fa0218-eced-4ea0-bcf7-4e44c543cc00)


## JSON의 특징

1. 간결함: 사람과 기계가 모두 이해하기 쉬운 텍스트 기반 형식이다.

2. 독립성: 다양한 프로그래밍 언어에서 지원하며, 플랫폼에 독립적이다.

3. 읽기 및 쓰기 용이: 파싱(Parsing)과 직렬화(Serialization) 과정이 간단하고 빠르다.

4. 확장 가능: 복잡한 데이터 구조도 지원하며, 배열과 객체를 중첩하여 사용할 수 있다.

## JSON의 주요 문법

* 객체(Object): 중괄호 {}로 둘러싸여 있으며, 이름-값 쌍을 포함합니다. 예를 들어, {"name": "John", "age": 30}와 같이 표현된다.

* 배열(Array): 대괄호 []로 둘러싸여 있으며, 값들의 리스트를 포함합니다. 예를 들어, ["apple", "banana", "orange"]와 같이 표현된다.

* 값(Value): 문자열, 숫자, 불리언, 배열, 객체, null 등 다양한 데이터 유형을 포함할 수 있다.

* 이름(속성명): 객체 내의 각 이름은 문자열이어야 하며, 이름과 값은 콜론(:)으로 구분된다.



JSON은 웹 개발에서 API 통신에서 데이터 교환 형식으로 주로 사용되며, 설정 파일이나 로그 데이터 등에서도 널리 사용된다.

## Node Red란?

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/5956404e-0a8b-4ee4-bf92-38356c445b57)

> Node Red는 하드웨어 장치들, API, 온라인 서비스를 사물 인터넷의 일부로 와이어링 (배선화)시키기 위해 본래 IBM이 개발한 시각 프로그래밍을 위한 플로 기반 개발 도구이다.

## Node Red의 사용 방식

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/00976746-02a6-4cfc-a92b-21b14d3c2c1a)

IoT 처럼 다양한 데이터 모델과 연결하여 웹으로 시각화 할 수 있게 보여지는 용도 라즈베리 파이의 센서등을 시각화 하는 용도로 사용한다. 그렇지만 일반적인 웹도 만들 수 있다.

# 실습

## Jason 디코딩

우선 아두이노 IDE에서 Arduinojson 이라는 라이브러리를 설치해준다.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/0d0cdbed-d869-4886-a670-b2d62edc731e)

1. 버퍼사이즈 계산: https://arduinojson.org/v6/assistant/#/step1 해당 사이트 접속해서 Processor, Mode, Input type을 설정해준다.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/8bc53196-3393-43d7-a1d0-06cd266c60ce)

2. 예제에 있는 Json 데이터를 입력해준다.

> 코드

```C 
{
  "token_type":"bearer",
    "access_token":"c281d73b097",
    "expires_in":43199,
    "refresh_token":"0a0c90af08f",
    "refresh_token_expires_in":5184000,
    "scope":"account_email profile"
}
```

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/8aad9437-02e3-4bea-8df1-42184d4f9ca2)

3. 권장 버퍼 크기를 확인해준다.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/bc0f60ed-06aa-45a9-9b9e-a50e8ba06c81)

다음으로, 예제코드를 보자.

>코드

```C
#include <ArduinoJson.h>
void setup() {
  // Initialize serial port
  Serial.begin(115200);
  while (!Serial) continue;
  delay(3000);
  // JSON 문서 할당
  //
  // 괄호 안의 200은 메모리 풀의 용량(바이트)입니다.
  // JSON 문서와 일치하도록 이 값을 변경하는 것을 잊지 마십시오.
  // https://arduinojson.org/v6/assistant 를 사용하여 용량을 계산합니다.
  StaticJsonDocument<256> doc;
  // StaticJsonDocument<N>은 스택에 메모리를 할당합니다.
  // 힙에 할당하는 DynamicJsonDocument로 대체할 수 있습니다.
  // DynamicJsonDocument doc(200);
  // JSON 입력 문자열.
  char json[] = R"rawliteral({
    "token_type":"bearer",
    "access_token":"c281d73b097",
    "expires_in":43199,
    "refresh_token":"0a0c90af08f",
    "refresh_token_expires_in":5184000,
    "scope":"account_email profile"
  })rawliteral";
  Serial.println(json);
  // Deserialize the JSON document
  DeserializationError error = deserializeJson(doc, json);
  // Test if parsing succeeds.
  if (error) {
    Serial.print(F("deserializeJson() failed: "));
    Serial.println(error.f_str());
    return;
  }
  // Fetch values.
  const char* access_token = doc["access_token"];
  const char* refresh_token = doc["refresh_token"];
  long expires_in = doc["expires_in"];
  // Print values.
  Serial.print("Access token : ");
  Serial.println(access_token);
  Serial.print("Refresh token : ");
  Serial.println(refresh_token);
  Serial.print("Expire time : ");
  Serial.println(expires_in);
}
void loop() {
  // not used in this example
}
```


입력 후 실행해보면, JSON문자열의 데이터가 파싱되어 각각의 값으로 출력되는 것을 확인할 수 있다.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/ef79cb9c-6517-4712-8659-da2f3176534e)


## Jason 인코딩

1.이번에는 Serialize를 선택하여 진행할 것이다. 방식은 이전과 같다.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/ed0cbd18-902a-4976-983b-5986c59fcd2f)

> 코드

```C
#include <ArduinoJson.h>

void setup() {
  // Initialize Serial port
  Serial.begin(115200);
  while (!Serial) continue;

  delay(3000);

   // JSON 문서 할당
   //
   // 괄호 안의 200은 이 문서에 할당된 RAM입니다.
   // 요구 사항에 맞게 이 값을 변경하는 것을 잊지 마십시오.
   // https://arduinojson.org/v6/assistant를 사용하여 용량을 계산합니다.
  StaticJsonDocument<256> doc;

   // StaticJsonObject는 스택에 메모리를 할당하고,
   // 힙에 할당하는 DynamicJsonDocument로 대체할 수 있습니다.
   //
   // DynamicJsonDocument doc(200);

   // 문서에 값 추가
  doc["object_type"] = "text";
  doc["text"] = "텍스트 영역입니다. 최대 " + String(200)+ "자 표시 가능합니다.";

  doc["link"]["web_url"]  = "https://developers.kakao.com";
  doc["link"]["mobile_web_url"] = "https://developers.kakao.com";

  doc["button_title"] = "바로 확인";

  String jsonString ;
  String jsonPretyString ;

  // 최소화된 JSON을 생성하여 직렬 포트로 보냅니다.
  //
  serializeJson(doc, jsonString);
  Serial.println(jsonString);
  // The above line prints:
  /*
   { "object_type": "text", "text": "텍스트 영역입니다. 최대 200자 표시 가능합니다.", "link": { "web_url": "https://developers.kakao.com", "mobile_web_url": "https://developers.kakao.com" }, "button_title": "바로 확인" }
  */

  // Start a new line
  Serial.println();

  // prettified JSON을 생성하고 직렬 포트로 보냅니다.
  //
  serializeJsonPretty(doc, jsonPretyString);
  Serial.println(jsonPretyString);
  /*
   {
        "object_type": "text",
        "text": "텍스트 영역입니다. 최대 200자 표시 가능합니다.",
        "link": {
            "web_url": "https://developers.kakao.com",
            "mobile_web_url": "https://developers.kakao.com"
        },
        "button_title": "바로 확인"
    }
  */
}

void loop() {
  // not used in this example
}
```

> 결과

출력 결과 주어진 data값을 JSON 문자열로 출력해주는 모습을 확인할 수 있다.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/f428510a-a2fe-4760-a9e5-e13cd23cf8c4)


## 카카오톡 서버에서 받은 Json을 디코딩하여 Expire 값을 확인하기

> 코드

```
#include <WiFi.h>
#include <HTTPClient.h>
#include <ArduinoJson.h>

const char* ssid = "Your_SSID";          // 사용하는 WiFi 네트워크 이름 (SSID)
const char* password = "Your_Password";  // 사용하는 WiFi 네트워크 비밀번호

const String rest_api_key = "REST API KEY";
String access_token = "ACCESS TOKEN";
String refresh_token = "REFRESH TOKEN";

#define MsgSendInterval 3600  // 60 * 60 초, 즉 한시간 간격으로 전송
long timeout = 3600;          //시간을 초로 나타냄
int sensorValue = 0;
int sensorPin = 34;

void setup() {
  Serial.begin(115200);

  WiFi.begin(ssid, password);
  Serial.println("Connecting");
  while (WiFi.status() != WL_CONNECTED) {
    Serial.print(".");
    delay(1000);
  }
  Serial.print("\nConnected to WiFi : ");
  Serial.println(WiFi.localIP());
}
void loop() {
  if (timeout++ > MsgSendInterval)  // 1시간(60 * 60)에 1번씩 전송
  {
    if (isAccessTokenExpired() == true) {
      if (update_access_token() == false) {
        Serial.println("Access token update failed");
      }
    }
    sensorValue = analogRead(sensorPin);
    send_message();
    timeout = 0;
  }

  delay(1000);
}


// str문자열에서 start_string와 end_string사이의 문자열을 추출하는 함수
/*
String extract_string(String str, String start_string, String end_string)
{
  int index1 = str.indexOf(start_string) + start_string.length();
  int index2 = str.indexOf(end_string, index1);
  String value = str.substring(index1, index2);
  return value;
}
*/

bool isAccessTokenExpired() {
  HTTPClient http;
  bool returnVal = true;

  StaticJsonDocument<100> doc;
  /*
curl -v -X GET "https://kapi.kakao.com/v1/user/access_token_info" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}"
*/
  if (!http.begin("https://kapi.kakao.com/v1/user/access_token_info")) {
    Serial.println("\nfailed to begin http\n");
  }
  http.addHeader("Authorization", "Bearer " + access_token);

  int httpCode = http.GET();

  // httpCode will be negative on error
  if (httpCode > 0) {
    // file found at server
    if (httpCode == HTTP_CODE_OK) {
      String payload = http.getString();
      Serial.println(payload);
      // Deserialize the JSON document
      DeserializationError error = deserializeJson(doc, payload);
      long expire_time = doc["expires_in"];
      Serial.println(expire_time);
      if (expire_time > 0) {
        returnVal = false;
      } else {
        returnVal = true;
      }
    }
  } else {
    Serial.printf("[HTTP] GET... failed, error: %s\n",
                  http.errorToString(httpCode).c_str());
  }
  http.end();
  return returnVal;
}

void send_message() {
  HTTPClient http;

  StaticJsonDocument<300> doc;

  String url = "https://kapi.kakao.com/v2/api/talk/memo/default/send";
  if (!http.begin(url)) {
    Serial.println("\nfailed to begin http\n");
  }

  http.addHeader("Authorization", "Bearer " + access_token);
  http.addHeader("Content-Type", "application/x-www-form-urlencoded");

  int http_code;
  /* 카카오톡 default 템플릿
   template_object={
        "object_type": "text",
        "text": "텍스트 영역입니다. 최대 200자 표시 가능합니다.",
        "link": {
            "web_url": "https://developers.kakao.com",
            "mobile_web_url": "https://developers.kakao.com"
        },
        "button_title": "바로 확인"
    }
    */
  doc["object_type"] = "text";
  doc["text"] = "토양 센서 값 :" + String(sensorValue);
  //doc["link"]["web_url"] = "https://www.naver.com";
  JsonObject obj = doc.createNestedObject();
  doc["link"] = obj;

  String data;
  // Generate the minified JSON and send it to the Serial port.
  //
  serializeJson(doc, data);
  Serial.println(data);

  http_code = http.POST("template_object=" + data);
  Serial.print("HTTP Response code: ");
  Serial.println(http_code);

  String response;
  if (http_code > 0) {
    response = http.getString();
    Serial.println(response);
  }

  http.end();
}

/*
curl -v -X POST "https://kauth.kakao.com/oauth/token" \
 -H "Content-Type: application/x-www-form-urlencoded" \
 -d "grant_type=refresh_token" \
 -d "client_id=${REST_API_KEY}" \
 -d "refresh_token=${USER_REFRESH_TOKEN}"
*/
bool update_access_token() {
  HTTPClient http;
  bool retVal = false;
  StaticJsonDocument<400> doc;

  String url = "https://kauth.kakao.com/oauth/token";
  String nrefresh_token = "";
  if (!http.begin(url)) {
    Serial.println("\nfailed to begin http\n");
  }
  http.addHeader("Content-Type", "application/x-www-form-urlencoded");
  int http_code;
  String data = "grant_type=refresh_token&client_id=" + rest_api_key + "&refresh_token=" + refresh_token;
  Serial.println(data);
  http_code = http.POST(data);
  Serial.print("HTTP Response code: ");
  Serial.println(http_code);

  String response;
  if (http_code > 0) {
    response = http.getString();
    Serial.println(response);

    // Deserialize the JSON document
    DeserializationError error = deserializeJson(doc, response);

    const char* atoken = doc["access_token"];
    const char* rtoken = doc["refresh_token"];

    Serial.print("Access token : ");
    Serial.println(atoken);
    Serial.print("New refresh token : ");
    Serial.println(rtoken);

    access_token = atoken;
    //만료 1개월전부터 갱신되므로 data가 없을 수도 있음
    if (rtoken != NULL) {
      refresh_token = rtoken;
    }

    retVal = true;
  } else {
    retVal = false;
  }
  http.end();
  return retVal;
}
```

> 실습결과

지난 토양 실습 센서 실습과 같이 카카오톡으로 센서의 측정값들이 카카오톡으로 전송되는 것을 확인 할 수 있다. 실습 결과는 지난 주차와 동일하게 출력된다.

다만 지난 주차의 코드와 달라진 점이 있다면 기존에는 data를 파싱해줄 때 String에 문자열을 +로 더해 JSON 값을 만들었지만, 이번에는 JSON 라이브러리를 이용해서 doc함수를 통해 JSON으로 data를 인코딩하여 넘겨준 것을 확인할 수 있었다. 

## 후기

String 변수를 사용하여 +로 문자열을 더해주는 방식보다는 라이브러리 기능들을 이용하는 방식이 더 편리하다는걸 느꼈다.

정말 스마트 디바이스 수업을 들으면서 다양한 경험들을 한 것 같다.

나 자신도 이번 스마트 디바이스 실습 수업을 통해서 참 많이 성장했던 것 같다.

이번 학기에 입원을 2번이나 하는 사고가 있었지만 그럼에도 불구하고 강의자료를 교수님이 잘 준비해주셔서 잘 마무리 할 수 있었던 감사한 수업이었다.

지금까지 다양한 실습을 할 수 있게 수업을 준비해주신 류대현 교수님께 감사하다는 말씀 올립니다. 그동안 정말 고생하셨습니다.