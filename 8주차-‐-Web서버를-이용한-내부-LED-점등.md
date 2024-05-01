# 목차
 *강의내용 정리

  * 유동 IP란?
  * DDNS란?
  * OSI 7계층이란?
 * 실습 예제
  * 외부 접속 web서버 'Ngrok'을 활용한 DH11 온습도 표시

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


먼저 아래 사이트에 접속하여 로그인 및 설치를 진행해주자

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
