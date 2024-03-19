# 목차

* Arduino IDE 설치
  * cp210 드라이브 설치
  * Arduino IDE 설정 방법

* ESP32 내장 LED 제어
  * Blink 예제
# Arduino IDE 설치
## Arduino IDE 설치
> 아래의 링크를 클릭하여 Arduino IDE를 설치한다.
> > https://www.arduino.cc/en/software 

![ss](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/d2ec58b3-a39a-4b6a-bb93-8f984762de2c)

윈도우 사용 유저는 사진에 표시한 Windows Win 10 and newer, 64 bits를 통해 설치한다.

## cp210 드라이브 설치
> 아래의 링크를 클릭하여 cp210 드라이브를 설치한다.
> > https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads 

![ddd](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/66b38917-c217-4d27-bec9-5c0e9058fef9)

사진에 표시한 CP210x Universal Windows Driver 를 설치한다.

## Arduino IDE 설정 방법
Arduino IDE를 실행 후 왼쪽 상단에 파일 -> 기본 설정에 들어가 추가 보드 관리자 URL에 해당 주소를 복사, 붙여넣기 해준다.

>  https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json

![fff](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/019250cc-294f-46be-bf3f-4d9f59b81e32)

아래 동그라미를 클릭 한 후 보드 매니저 창에 esp32 를 검색 후 해당 네모 박스 항목을 다운로드 한다.
![ggg](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/a4cf83e2-b4ee-46c7-ab02-aea0f1fe83c1)

그 뒤 윈도우 키 -> 검색 -> "장치 관리자" 타이핑 -> 기타 장치 -> 드라이버 업데이트 순으로 진행해준다.

![hhh](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/40e3db66-8c28-406a-ab3f-61b84765e80a)

그러면 해당 창이 나오는데 네모 박스 " 내 컴퓨터에서 드라이버 찾아보기" 를 클릭해준 뒤

![222](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/871b9d9e-eba4-47e0-83c3-a4007bd04c3b)

아까 다운로드 한 cp210 드라이브를 설치한 곳을 찾아 폴더 선택을 한 후 확인을 눌러 드라이버를 설치한다.

![333](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/0a8024e6-89bd-49c9-96aa-05ec141d32ae)

드라이버가 설치 되었으면 다시 Arduino IDE에 들어가 보드 및 포트 선택에서 해당 박스대로 따라해준다.

BOARDS에 "doit" 을 검색 후 "DOIT ESP32 DEVKIT V1"을 클릭 후

"PORTS" 에서 본인이 연결한 esp32 포트를 선택해 준 뒤 확인을 눌러준다.

![aa](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/d25caf1b-395d-4d70-879e-66a9251c08b8)

> **그러면 이것으로 ESP 32 사용을 위한 설정은 끝이 난다.**

> **이제 다음 ESP32 내장 LED 제어 단계로 넘어가보자.**

# ESP32 내장 LED 제어

## Blink 예제

사진에 표시한 것을 토대로 파일 -> 예제 -> 01 Basics -> Blink 순서대로 진행해준다.

![ss](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/c28a0c1a-ad10-489b-9271-a7374a1c0c53)

네모로 표시한 것처럼 설정이 잘 되어있는지 확인하고 잘 되어있을 시 동그라미로 표시한 화살표를 눌러 Blink 예제를 컴파일 해준다.

![dd](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/d5af94c6-7c4c-4043-ba9a-7eccf748727e)

위의 방식대로 따라가면 아래 사진과 같이 정상적으로 작동하는 것을 볼 수 있다.
![123123](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/1def24f7-9dec-49d6-8026-437d377bc65e)
