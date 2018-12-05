# BLOCKCERTS - The Authentication System of Certificate of University
우리는 대학 시스템을 통해 이루어지는 학위 인증이 끊임없는 학위 위조 문제를 낳는다는 점에 주목하여 이 프로젝트를 시작하게 되었다. 그리고 그에 대한 대비책으로 나온것이 블록 체인 인증서이다.

우리의 프로젝트는 MIT's Media Lab과 Learning Machine이 공동으로 개발하고 있는 'Blockcerts'에 대한 오픈소스 중
 cert-issuer<sup>1</sup> 에 대한 프로젝트이다

![p2](https://user-images.githubusercontent.com/45032618/49503652-51380a00-f8bb-11e8-8ed6-b451978dd3b0.png)  
참고 : https://www.blockcerts.org/

https://medium.com/mit-media-lab/what-we-learned-from-designing-an-academic-certificates-system-on-the-blockchain-34ba5874f196

# cert-issuer
cert-issuer는 발급기관에서 인증서 자체의 해시가 포함된 트랜잭션을 만들어 블록 체인 인증서를 발급하는 프로젝트이다.

***
## 코드 실행 흐름
* `cert-issuer -c /etc/cert-issuer/conf.ini` 명령어를 실행하면, cert_issuer/__main__.py의 cert_issuer_main()이 실행된다. (config.py에 정의되어 있음)
* Cert_issuer_main()의 내용  
    * __main__.py:  
        * Cert_issuer_main():  
            = Config.get_config() : 설정을 불러온다  
            = Issuer_certificates.main(config) : 실행 


* Issue_certificates.main(config)의 내용
    * Issue_certificates.py:  
        * main(app_config) : 블록체인 설정 후 issue()실행 및 tx_id 반환  
            = Issue() : 트랜잭션 발행하고 tx_id(트랜잭션 아이디) 반환  
            = Pre_batch_actions(config)  
            = Ensure_balance()  
            = Issuer 클래스 생성  
            = Issuer.issue()실행 : issuer.py의 issue() 함수를 실행하고 실제로 issue하는 역할이다. 이 과정에서 Merkle tree의 생성도 같이 한다.  
            = Post_batch_actions(config)  
***
## Docker<sup>2</sup>를 이용한 간단한 학위 인증 과정
#### 아래 링크를 통해서 Docker를 설치할 수 있다. [Docker 설치](install_Docker)
#### Docker는 컨테이너 기반의 가상화 도구이다. 이것을 이용해서 학위 인증 과정을 알아볼 수 있다.
1. Docker를 이용해서 가상의 비트코인 서버에 연결한다.
2. 비트코인 서버에서 인증서를 받기위해 필요한 비트코인을 받는다.
3. 학교 고유의 공용키를 받는다.
4. 학교에 비트코인을 지불하여 인증서를 받는다.


#### 인증서를 발급하는 과정은 아래에서 확인할 수 있다. [인증서 발급 과정 알아보기](issuing_certificates)  
#### 인증서의 진위 여부를 알 수 있는 홈페이지가 있다. [인증서 진위여부 확인](verify_certificate)

***
## 현재(2018.12.03 기준) 세종대학교 학위 인증 및 인증서 발급 시스템
학생: 자동 발급기를 통해 증명서를 신청

↓

학교: 학위 인증서 발급에 필요한 정보들을 학교 DB Server에서 가져와 이를 증명서 발급에 맞춰 가공을 하여 이미지 파일로 발급

#### 학교 내 중앙 집중화된 서버(*DB server)에서 학생의 발급 요청에 따라 인증 및 발급 절차 진행

***

## 인증서에서 사용자의 정보를 담고 있는 .json파일
#### 1. json파일 분석하기
* 발급된 인증서는 json파일로 저장이 된다. 이 파일안에 있는 내용을 분석해보자. [json file 분석](json_analysis)
#### 2. 인증서 안의 내용 변경하기
* 분석한 결과를 바탕으로 인증서 내용을 임의로 변경해본다. [인증서 내용 변경](change_json_file)
#### 3. 변경된 인증서의 진위 여부 확인하기
* [진위 여부 확인](verify_changed_certificate)



***




<sup>1</sup>: BLOCKCERTS 계정의 cert-issuer repository에 인증에 필요한 cert-viewer repository를 포함시킨 구조를 취하였습니다.


<sup>2</sup>: application을 신속하게 구축, 테스트 및 배포할 수 있는 software platform입니다. Docker는 소프트웨어를 컨테이너(container)라는 표준화된 unit으로 패키징(packaging)하며, 이 컨테이너에는 라이브러리, 시스템 도구, 코드, 런타임 등 소프트웨어를 실행하는 데 필요한 모든 것이 포함되어 있습니다. Docker를 사용하면 환경에 구애받지 않고 애플리케이션을 신속하게 배포 및 확장(이를 통한 마이크로 서비스 구현이 가능하다)할 수 있으며 코드가 문제없이 실행될 것임을 확신할 수 있습니다.

참고: https://aws.amazon.com/ko/docker/

https://www.youtube.com/watch?v=gQG_FX9hlMg