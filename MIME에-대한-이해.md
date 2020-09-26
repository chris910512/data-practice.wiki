# MIME에 대한 이해

### MDN 문서 : https://developer.mozilla.org/ko/docs/Web/HTTP/Basics_of_HTTP/MIME_Types

### 서킷 스위칭 vs 패킷 스위칭

    서킷 스위칭 : 데이터를 보내기 전 구성된 서킷이 있으면 그것을 사용, 없으면 신규 서킷을 구성한 뒤 데이터를 보낸다.
    패킷 스위칭 : 서버까지의 경로에 같은 통로로 데이터를 보낸다.

### http 에서는 패킷 스위칭 방식으로 데이터를 교환

    http header : body 부분에 담긴 데이터에 대한 설명
    http body : 실제 데이터

    패킷 스위칭 방식에서는 패킷이 섞일 가능성이 있기 때문에, 
    http header 부분에 출발지와 sequence 정보를 담아 데이터를 전달한다.

    body 에 담긴 정보를 header 에 세팅하기 위한 것이 MIME 타입이다.

### MIME 구조 : type/subtype 으로 구성 됨

    정의된 MIME 타입을 사용해서 전달해야 함