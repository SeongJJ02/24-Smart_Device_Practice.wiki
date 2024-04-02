목차
* 블루투스 통신
   * 블루투스 통신이란 무엇인가?
   * Bluetooth 연결방법
* 실습
   * 블루투스 통신하여 문자 주고받기
   * RGB LED 불빛 내기
   * BLE를 통한 RGB 제어해보기
* 마치며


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


점등하기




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


BLE 이용 헤더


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