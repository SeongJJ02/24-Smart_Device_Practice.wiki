# 목차

* ESP32 - DEVKIT 구조
  * ESP32 - DEVKIT와 GPIO에 대하여
  * ESP32 확장실드
  * DAC, PWM

* 실습 전 장비 설명 및 실습
  * LED 모듈 예제 1
  * LED 모듈 예제 2 (PWM 방식 사용)
  * 버튼 모듈 예제
  * 가변저항 모듈 예제

* 마치며

# ESP32 - DEVKIT 구조

## ESP32 - DEVKIT
> ESP32 Devkit은 EN, VIN, 3V3, GND핀 및 입력 전용 핀 (34, 35, 36, 39) 제외한 모든 핀을 디지털 출력으로 사용 할 수 있습니다.

![그림1](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/15edac23-e80c-4183-a531-3a38b7a2e8e0)

## GPIO란?

> GPIO란 "general-purpose input/output"의 약자로 입력이나 출력을 포함한 동작이 사용자에 의해 제어 할 수 있는 디지털 신호 핀이다.
> > 쉽게 설명하면 GPIO핀을 이용해 각종 외부 장치들을 연결하여 사용자가 원하는 기능들을 추가하고 사용, 조작 할 수 있는 핀이다.


## ESP32 확장 실드
> ESP32는 ESP32 확장 실드에 장착하는 방식으로 연결 할 수 있으며
> > 양 쪽 GPIO 핀에 점퍼 케이블을 연결하여 다양한 모듈들과 장치를 이용해 다양한 기능을 사용해 볼 수 있다.


![141414](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/f0c962eb-2e64-43ef-b464-afc7b2a0cddd)

확장 실드는 이렇게 생겼다.

## DAC, PWM

![12121](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/bd81706a-0c5e-4f77-88e9-e4fca2b69640)

### DAC란?
DAC 는 digital to analog convert 의 약자로 
디지털 신호를 아날로그 값으로 변경하는 장치를 뜻한다.

즉 신호를 주면 그 신호에 해당하는 전압값으로 출력하는 방식의 장치이다.





### PWM이란?

PWM 는 pulse width modulation(펄스 폭 변조) 의 약어로

이름 그대로 보내주는 펄스의 폭을 변경하여 밝기를 조정하는 방법이다.


# 실습 전 장비 설명 및 실습

  ## LED 모듈 예제 1

> 준비물


![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/4a4048de-6ee8-4008-9f86-4d9065696bcf)


> 회로 연결법


![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/dca467e0-506c-4623-9b07-0c9ff58f609d)



> 1초마다 깜빡이기 코딩 (코딩 내에 설명 첨부하였음)


![111](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/36f02483-f1f6-410e-9a66-6f12dbfab3e1)


> 정상적으로 작동하는걸 확인 할 수 있음.


https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/3b299b16-b766-45c5-9826-37b9ea7cea19





  ## LED 모듈 예제 2 (PWM 방식 사용)

> 회로 연결법 | 예제 1과 준비물은 같음.


![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/9d7c4e9a-5f3b-438d-98e6-85f097a60c29)


> PWM 방식을 사용한 LED 예제 
> > analogWrite 함수를 사용하여 PWM 방식을 이용하였음. (코딩 내에 설명 첨부하였음)


![222](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/41e7d1bd-f304-4df0-bcc2-b4921515e292)


> 정상적으로 작동하는걸 확인 할 수 있음.

https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/571947dc-36cb-4caf-ae3e-e3dec7abb2ec






  ## 버튼 모듈 예제


> 준비물 | 예제 1에서 버튼 모듈이 추가됨.


![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/90b2873a-62e3-4a63-9a4b-0920afee1c55)


> 회로 연결법


![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/7f4f62c3-f22e-4e06-97e0-44ac51bc8a79)


> 버튼 모듈 예제 코딩 (코딩 내에 설명 첨부하였음)


![333](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/6e971184-2840-466c-97cb-57ea52ea6863)


> 버튼을 누를 때 정상적으로 LED 모듈에 불이 들어오는걸 확인 할 수 있음.

https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/9e1cfe88-45aa-4a19-8c01-710ea4962911




  ## 가변저항 모듈 예제


> 준비물 | 예제 1에서 가변저항 모듈이 추가되었음.


![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/616212cb-d7f6-4cbf-9098-9bc60b946ba4)


> 회로 연결법


![image](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/038ffff6-29a4-45e7-8cd8-5ec3a8ca9383)


> 가변저항 모듈 예제 코딩 (코딩 내에 설명 첨부하였음)


![4444](https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/b6c44c18-ed93-42b9-b124-1a7c9c26fba1)

> 가변저항 모듈을 조절함에 따라 LED등이 조작되는걸 확인 할 수 있음.

https://github.com/SeongJJ02/24-Smart_Device_Practice/assets/163997749/44699d96-4a1d-4efe-b1f5-663322e8d760


# 마치며..

 처음 수업을 들을 땐 아두이노를 사용하는건 처음이라 잘 해낼 수 있을까 고민하였으나

생각보다 예제가 훨씬 잘 다듬어져있어 배우는 재미가 추가되었다. 

ESP32 확장 실드를 사용하여 다양한 모듈들을 사용하니 수업을 듣는 재미도 있고

가변저항, 아두이노 코딩법, DAC, PWM 등 새롭게 알아가는것도 많아 도움이 정말 많이되는 수업인 것 같다.

앞으로 보완해나가야 할 점이 떠오르는데, 보고서를 너무 사진 위주로 작성하는 것 같아 가독성이 떨어지는 것 같다.

다음 수업부터는 좀 더 디테일하게 다루기 위해 노력해야겠다.

