목차
* 블루투스 통신
   * 블루투스 통신이란 무엇인가?
   * Bluetooth 연결방법
* 실습
   * 블루투스 통신하여 문자 주고받기
   * RGB LED 불빛 내기
   * BLE를 통한 RGB 제어해보기
* 마치며...


# 블루투스 통신

## 블루투스 통신이란 무엇인가?

블루투스(Bluetooth)란, 1994년에 에릭슨이라는 스웨덴의 개발자가 최초로 개발한 디지털 통신 기기를 위한 개인 근거리 무선 통신 기술이다.

Bluetooth는 휴대폰, 노트북, 이어폰, 헤드폰 등의 휴대기기를 서로 연결해 정보를 교환하는 근거리 무선 기술 표준을 뜻하며 주로 10m 안팎의 초 단거리에서 저전력 무선 연결이 필요할 때 사용된다.

## Bluetooth 연결방법

블루투스 기기를 서로 연결하는 것을 페어링(Pairing)이라고 한다.

블루투스를 이용하기 위해선 블루투스 기능을 지원하는 마스터 기기와 슬레이브 기기를 준비해준다.

> 마스터(master)기기란 하나 이상의 다른 장치나 프로세스를 제어하는 장치나 프로세스를 말하며

> 슬레이브(slave)기기란 다른 장치나 프로세스에 의해 제어되는 장치나 프로세스를 말한다.

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/43099079-6663-40c9-b669-e3855868715f)


출처 : https://blog.naver.com/psi12_/223265956183


# 실습

## 블루투스 통신하여 문자 주고받기

먼저 블루투스 통신을 위한 코드를 아두이노 IDE를 이용하여 작성해준다
또는 아두이노 IDE를 실행하여 파일 -> 예제 -> BluetoothSerial -> SerialToSerialBT를 실행하여 코드를 받아준다.


````


#include "BluetoothSerial.h" // 블루투스 통신을 위한 헤더 include

const char *pin = "1234";

String device_name = "Ex-BT-Device-Slave"; // 블루투스 디바이스를 검색할 때 사용할 이름

#if !defined(CONFIG_BT_ENABLED) || !defined(CONFIG_BLUEDROID_ENABLED)
#error Bluetooth is not enabled! Please run `make menuconfig` to and enable it
#endif

#if !defined(CONFIG_BT_SPP_ENABLED)
#error Serial Bluetooth not available or not enabled. It is only available for the ESP32 chip.
#endif

BluetoothSerial SerialBT;

void setup() {
  Serial.begin(115200); 
  SerialBT.begin(device_name); //Bluetooth device name
  Serial.printf("The device with name \"%s\" is started.\nNow you can pair it with Bluetooth!\n", device_name.c_str());
  //Serial.printf("The device with name \"%s\" and MAC address %s is started.\nNow you can pair it with Bluetooth!\n", device_name.c_str(), SerialBT.getMacString()); // Use this after the MAC method is implemented
  #ifdef USE_PIN
    SerialBT.setPin(pin);
    Serial.println("Using PIN");
  #endif
}

void loop() {
  if (Serial.available()) {
    SerialBT.write(Serial.read());
  }
  if (SerialBT.available()) {
    Serial.write(SerialBT.read());
  }
  delay(20);
}

````

그 이후 디버깅을 해준 뒤 [Serial Bluetooth Terminal]이라는 어플을 구글 플레이 스토어에서 다운받아준다.

![KakaoTalk_20240402_232510327_01](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/93863122-29cd-4386-b163-475671a065a7)

그 이후 디버깅 된 기기를 갤럭시 기기를 사용하여 블루투스 연결을 해준다

(아이폰 기기는 블루투스 연결이 안됨.)

![KakaoTalk_20240402_232432567_02](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/c6913c04-56fd-4e0c-9247-0ade04403074)


그 뒤 Serial Bluetooth Terminal 어플에 들어가 Device에 들어가 휴대폰과 ESP-32-BT-Slave 연결해준다.

연결 이후 Terminal에 들어가면 성공적으로 연결이 될 것이다.

![KakaoTalk_20240402_232432567_03](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/3a6a963f-15d7-4d21-9aae-f4a96d37a8c3)

아두이노와 휴대폰에서 각각 메시지를 보내주고 제대로 작동하는지 확인하면 이번 예제는 끝이 난다.

![KakaoTalk_20240402_232432567_04](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/19d4c179-1167-4fe0-947c-369fd29142af)


## RGB LED 불빛 내기

![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/da404180-62d9-4ef1-a24e-2d70796925ae)

이 실습을 시작하기 이전 ESP 32에 확장 실드와 함께 해당 회로도의 방식으로 RGB LED를 연결해준다.

그 뒤 해당 코드를 아두이노 IDE에 입력하여 디버깅 해준다.



````
#define RED_PIN 4 // 빨간색 핀
#define GREEN_PIN 15 // 초록색 핀
#define BLUE_PIN 2 // 파란색 핀

void setup() {
  pinMode(RED_PIN, OUTPUT);
  pinMode(GREEN_PIN, OUTPUT);
  pinMode(BLUE_PIN, OUTPUT);

  //모든 핀을 HIGH로 설정해서 LED를 꺼진 상태로 초기화
  digitalWrite(RED_PIN, HIGH);
  digitalWrite(GREEN_PIN, HIGH);
  digitalWrite(BLUE_PIN, HIGH);
}


void loop() {
  // 빨간 빛 내기
  analogWrite(RED_PIN, 0);
  analogWrite(GREEN_PIN, 255);
  analogWrite(BLUE_PIN, 255);
  delay(1000);
}


````

이런 코드 방식을 사용하여 LED 등을 점등할 수 있는데
마지막 코딩에서

````
void loop() {

  analogWrite(RED_PIN, 255);
  analogWrite(GREEN_PIN, 0);
  analogWrite(BLUE_PIN, 255);
  delay(1000);
}

void loop() {

  analogWrite(RED_PIN, 0);
  analogWrite(GREEN_PIN, 255);
  analogWrite(BLUE_PIN, 255);
  delay(1000);
}

void loop() {

  analogWrite(RED_PIN, 255);
  analogWrite(GREEN_PIN, 255);
  analogWrite(BLUE_PIN, 0);
  delay(1000);
}

void loop() {

  analogWrite(RED_PIN, 255);
  analogWrite(GREEN_PIN, 255);
  analogWrite(BLUE_PIN, 255);
  delay(1000);
}

````

이런 방식으로 확장하여 코드를 작성해주면 다음 영상과 같이

시간이 딜레이 된 후 다음 색들을 차례대로 보여줄 수 있다.

https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/fcb1be3b-a4ad-4941-b3c8-f6a3d41b9026




## BLE를 통한 RGB 제어해보기

마지막으로 BLE 통신을 통해 RGB 제어 실습을 해볼것이다.
ESP 32 회로 연결법은 이전 RGB LED 불빛 내기 방식과 같다.

먼저 이번 실습의 코딩을 보여주겠다. 


````

//라이브러리를 가져옵니다.
#include <BLEDevice.h>
#include <BLEServer.h>
#include <BLEUtils.h>
#include <BLE2902.h>
//서비스와 특성에 대한 UUID를 정의합니다.
#define SERVICE_UUID        "3dbddde6-097f-4efd-8608-3ec53da927b8"
#define RGB_CHARACTERISTIC_UUID "f1409e3f-08a1-40a5-a7e7-b314f977debe"
#define NOTYFY_CHARACTERISTIC_UUID "df935766-ce24-45c9-a16b-0563ad69517c"
//RGB LED에 사용될 핀 번호를 정의합니다
#define RED_PIN   4
#define GREEN_PIN 15
#define BLUE_PIN  2
//BLE 관련 객체를 선언합니다.
BLEServer *pServer; //BLE 서버 객체
BLEService *pService; // BLE 서비스 객체
BLECharacteristic *pRGBCharacteristic = NULL; //BLE 특성 객체
BLECharacteristic* pCharacteristic = NULL; //BLE 특성 객체
//RGB 값을 저장할 변수들을 초기화합니
int redValue = 0;
int greenValue = 0;
int blueValue = 0;
//BLE 특성에 대한 콜백 클래스를 정의합니다.
class MyCallbacks : public BLECharacteristicCallbacks {
  //특성의 값을 읽어와 RGB 값을 파싱하고 LED를 제어합니다.
  void onWrite(BLECharacteristic *pCharacteristic) {
    String value = pCharacteristic->getValue().c_str(); //특성의 값을 문자열로 읽어옵니다.

    // 값이 유효한 경우에만 처리
    if (value.length() > 0) {
      // RGB 값을 파싱하여 각각의 변수에 저장
      int delimiterPos1 = value.indexOf(',');
      int delimiterPos2 = value.lastIndexOf(',');

      if (delimiterPos1 != -1 && delimiterPos2 != -1 \
             && delimiterPos2 < value.length() - 1) {
        redValue = value.substring(0, delimiterPos1).toInt();
        greenValue = value.substring(delimiterPos1 + 1, delimiterPos2).toInt();
        blueValue = value.substring(delimiterPos2 + 1).toInt();

        // RGB 값을 LED의 밝기로 변환하여 제어합니다.
        analogWrite(RED_PIN, 255 - redValue);
        analogWrite(GREEN_PIN, 255 - greenValue);
        analogWrite(BLUE_PIN, 255 - blueValue);
      }
    }
  }
};

void setup() {
  // BLE 초기화하고 이름을 "RGB LED Control"로 설정합니다
  BLEDevice::init("RGB LED Control");
  pServer = BLEDevice::createServer();
  pService = pServer->createService(SERVICE_UUID);
  
  // RGB 특성 생성 및 설정
  pRGBCharacteristic = pService->createCharacteristic(
    RGB_CHARACTERISTIC_UUID,
    BLECharacteristic::PROPERTY_WRITE
  );  
  pRGBCharacteristic->setCallbacks(new MyCallbacks());

  // Notify/Indicate 특성 생성 및 설정
  pCharacteristic = pService->createCharacteristic(
                      NOTYFY_CHARACTERISTIC_UUID,
                      BLECharacteristic::PROPERTY_NOTIFY |
                      BLECharacteristic::PROPERTY_INDICATE
                    );
    // Create a BLE Descriptor
  pCharacteristic->addDescriptor(new BLE2902());

  // 서비스를 서버에 추가
  pService->start();

  // BLE 광고 시작
  BLEAdvertising *pAdvertising = pServer->getAdvertising();
  pAdvertising->start();

    // 모든 핀을 HIGH로 설정하여 LED를 꺼진 상태로 초기화합니다.
  digitalWrite(RED_PIN, HIGH);
  digitalWrite(GREEN_PIN, HIGH);
  digitalWrite(BLUE_PIN, HIGH);
}

void loop() {
  // RGB 값을 16진수 형태로 변환하여 Notify
  char hexValue[8]; 
  sprintf(hexValue, "#%02X%02X%02X", redValue, greenValue, blueValue);
  //Notify 특성의 값을 hexValue로 설정합니다.
  pCharacteristic->setValue(hexValue); 
  pCharacteristic->notify(); //Notify를 통해 값을 전달합니다.

  delay(100);  // 알림 간격을 조절할 수 있습니다.
}

````

````
#define SERVICE_UUID        
#define RGB_CHARACTERISTIC_UUID 
#define NOTYFY_CHARACTERISTIC_UUID 
//RGB LED에 사용될 핀 번호를 정의합니다

````

원래 해당 코드에 적혀있는 코드들은 랜덤으로 적힌 코드인데 그 코드들은

https://www.uuidgenerator.net/version4

해당 사이트에서 부여받을 수 있다.

하지만 이번 실습에선 nRF Connect for Mobile 이란 앱을 사용해서 블루투스 통신을 통한 LED 점등을 해볼 것이다.

우선 nRF Connect for Mobile 어플을 구글 플레이 스토어에서 다운로드 받아주자

(이 또한 아이폰에선 불가하며 갤럭시에서만 할 수 있는 실습임.)

![KakaoTalk_20240402_232510327](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/d38de096-3556-4f08-9802-a9ad19d82f94)

다운로드 하여 들어가면 다음과 같이 RGB LED Control 이란 모델이 스캔이 될 것인데 연결 해주자

![KakaoTalk_20240402_233550595](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/386df1d7-0cf1-4e84-8c5c-59c30242d84b)

그럼 다음과 같은 화면이 나올 것이다.

![KakaoTalk_20240402_233550595_01](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/48328a0a-570d-43f0-b649-7c33e9eff889)

해당 화면에서 Unknown Service를 터치해준다.

![KakaoTalk_20240402_233550595_02](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/eade116b-bafd-4513-94e2-877592be3c43)

그럼 다음과 같이 화면이 뜨게 될 것인데. Unknown Characteristic에 있는 화살표를 눌러준다.

![KakaoTalk_20240402_233550595_03](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/fd1e77e9-a29f-40e7-b0b0-ab71373823fd)

그럼 타이핑 타입을 TEXT로 바꾸어 255.0.0을 입력해주면 다음과 같이 빨간 LED 등이 점멸되고

![KakaoTalk_20240402_233550595_04](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/136ba246-14d5-4e6d-b3d5-ee05047cbda5)

순차적으로 0,255,0을 입력하면

![KakaoTalk_20240402_233550595_05](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/14eb7da6-e7dc-493f-963b-a482ad7b6a9c)


다음과 같이 초록색 등이 점멸되고

![KakaoTalk_20240402_233550595_06](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/82a1f56f-d842-4aa5-b497-c74ca3b97cf9)

0,0,255를 타이핑하면 

![KakaoTalk_20240402_233550595_07](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/ab767946-b1cc-48d1-ab0f-5d1acaed98f5)

파란색이 점등되며

![KakaoTalk_20240402_233550595_08](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/53fc8d76-0a6f-4e1b-8f97-cada46ffd521)

마지막으로 255,255,255를 입력하면

![KakaoTalk_20240402_233550595_10](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/855e87ab-1101-4525-8dee-b7b90b907ad0)

세가지 색이 모두 점등된 보랏빛이 보이게 된다.

# 마치며...

## 후기

ESP32라는 작은 부품을 이용하여 블루투스 통신과 메시지 전달 LED 점등 등 다양한 활동이 된다니 이번 목차는 정말 나에게 큰 충격이었다

다만 이번 실습에 크나큰 문제점이 있다면 갤럭시 기종을 사용해야지만 ESP32가 연결이 된다는 것..

앞으로 남은 수업들에는 어떤 수업들이 남아있을지 너무나도 궁금하고 더욱더 심화되고 광범위한 수업을 듣고싶다는 생각이 들었다.