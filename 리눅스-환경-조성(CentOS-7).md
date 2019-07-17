
***
## 리눅스 환경 조성

[구글 클라우드 플랫폼 사용](https://console.cloud.google.com/?hl=ko)

탐색 메뉴
 * 컴퓨팅
   * Compute Engine
     * VM 인스턴스 -> 인스턴스 만들기

리전 : 가까운 장소 / 영역 : 딱히 상관없는듯
머신 유형 : 자신이 원하는 성능 (수업에선 n1-standard-2/vCPU 2개, 7.5GB 메모리 사용)
부팅 디스크 : CentOS 7(사용할 명령어와 오픈소스와의 호환)
 * 크기 : 원하는 크기(100GB 사용)
방화벽 : HTTP, HTTPS 허용

생성 후 연결 칸 SSH 옆 화살표 클릭, 브라우저 창에서 열기

