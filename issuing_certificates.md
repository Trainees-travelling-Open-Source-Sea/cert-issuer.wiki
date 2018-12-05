# issuing certificates
### 1. docker(소프트웨어 가상화 프로그램) 실행  
    docker run -it bc/cert-issuer:1.0 bash  
![run](https://user-images.githubusercontent.com/44947647/49421249-6edd7480-f7d2-11e8-8317-18bc4d5a48f5.JPG)  
명령어를 수행하여 docker를 실행한 모습이다.

### 2. issuing address  
    issuer=`bitcoin-cli getnewaddress`  
    sed -i.bak "s/<issuing-address>/$issuer/g" /etc/cert-issuer/conf.ini  
    bitcoin-cli dumpprivkey $issuer > /etc/cert-issuer/pk_issuer.txt  
![01](https://user-images.githubusercontent.com/44947647/49421366-db587380-f7d2-11e8-9a07-92882f3879fb.JPG)

### 3. issuing certificates  
    cp /cert-issuer/examples/data-testnet/unsigned_certificates/3bc1a96a-3501-46ed-8f75-49612bbac257.json /etc/cert-issuer/data/unsigned_certificates/  
    cp <cert-issuer-home>/data/unsigned_certificates/<your-cert-guid>.json /etc/cert-issuer/data/unsigned_certificates/  
    # 위의 명령어는 unsigned certificate를 이용하여 비트코인을 생성할 수 있게 해준다.  
![image](https://user-images.githubusercontent.com/44947647/49421445-443feb80-f7d3-11e8-87d7-f672f04614fa.png)

### 4. generating bitcoin  
    bitcoin-cli generate 101  
![03](https://user-images.githubusercontent.com/44947647/49422410-19579680-f7d7-11e8-9c8e-9cf062a9ac99.JPG)

### 5. send the money to your issuing address
    bitcoin-cli sendtoaddress $issuer 5
![04](https://user-images.githubusercontent.com/44947647/49422673-245ef680-f7d8-11e8-9dc8-04db6dfa7c3a.JPG)


### 6. issue the certificates on the blockchain
    cert-issuer -c /etc/cert-issuer/conf.ini
![05](https://user-images.githubusercontent.com/44947647/49422688-30e34f00-f7d8-11e8-8ec3-2c2f7d925388.JPG)


### 7. /etc/cert-issuer/data/blockchain_certificates 에 위치하는 블록 체인 인증서를 cert_viewer 안에 있는 cert_data 폴더로 옮긴다음 아래의 명령어를 수행하면 docker containerId를 알 수 있다.  
    docker ps  // shows the docker containderId  
    docker cp <containerId>:/etc/cert-issuer/data/blockchain_certificates <localPath>/cert-viewer/cert_data  
![06](https://user-images.githubusercontent.com/44947647/49422738-54a69500-f7d8-11e8-8fe6-0b31b54ac951.JPG)





