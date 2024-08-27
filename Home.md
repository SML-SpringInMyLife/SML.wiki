<div align="center">
<br/>
<h1>SML: 노인 지원 커뮤니티 서비스</h1>

![logo2](https://github.com/user-attachments/assets/ced9f4b5-cdf1-40de-b20b-a0582fe8e445)

</div>



<br/>

# 🍀 SML
### Spring in My Life
대한민국은 세계에서 가장 빠르게 고령사회로 진입하고 있습니다. <br/>
SML은 노인을 위한 커뮤니티로 노인들의 사회적 고립을 해결하고 사회와 연결될 수 있도록 돕습니다. <br/>
인생의 모든 순간이 봄처럼 따뜻하기를 바라는 마음으로 SML이 동행합니다. <br/>


<br />



# 주요 기능 설명
### [메인페이지]
![main1](https://github.com/user-attachments/assets/82450a17-54ad-424e-a0ab-c494fbe8bd3f)

- 우측 퀵메뉴 아이콘 클릭으로 간단한 편의 서비스를 이용할 수 있습니다.
- 홈페이지 글자 확대, 축소
- 채팅 상담
- 스크롤 위로 올리기 

### [회원가입과 로그인]



- 회원가입시 동일한 아이디가 있는지 유효성 검사를 진행합니다.
- 주소 API를 활용하여 주소를 검색할 수 있습니다.
- 이메일로 인증번호를 발송하여 유효한 이메일인지 확인합니다.
- 기본적인 로그인, 로그아웃 기능과 소셜미디어 로그인을 사용할 수 있습니다.
 
### [마이페이지]

<img src="https://github.com/user-attachments/assets/0ec3e497-b3d9-4815-bdeb-30562f5f3274" alt="member1" width="1000"/>

![member2](https://github.com/user-attachments/assets/57103425-43c5-4274-b486-38a0382acd37)
- 회원정보 수정, 수강신청 내역, 적립금 내역 확인, 출석체크를 할 수 있습니다.
- 포인트 적립 내용을 확인할 수 있습니다.
- 출석을 체크하고 관리합니다. 출석은 로그인 시 1회만 가능합니다.

### [공지사항]

<img src="https://github.com/user-attachments/assets/7fdc6e28-113e-4aa1-baef-12f47f5b3f98" alt="notice2" width="500"/>
<img src="https://github.com/user-attachments/assets/19e3b445-53e0-4b5e-9661-5d34e943ff10" alt="notice1" height="300" width="400"/>

- 관리자만 글을 작성 및 수정, 삭제 할 수 있으며 카테고리별로 글을 작성하고 검색할 수 있습니다.
- 회원은 공지사항을 확인하고 마음에 드는 글에 좋아요 버튼을 눌러 의견을 표현할 수 있습니다.
- 글을 클릭할 때마다 공지글의 조회수가 누적됩니다.

### [커뮤니티]
<img src="https://github.com/user-attachments/assets/8f8f66d3-aa8d-4381-9263-9c167955458c" alt="community5" height="600" width="800"/>

<img src="https://github.com/user-attachments/assets/94cc1f02-d132-4f54-9e37-5082920dc1b8" alt="community4" width="500"/>
<img src="https://github.com/user-attachments/assets/cd9da166-d8c3-4a6e-b49b-5221f779d01d" alt="community3" width="500"/>

- 회원이 직접 글을 작성하는 커뮤니티 페이지입니다.
- 로그인한 회원만 게시글을 등록, 수정, 삭제 할 수 있고 비밀글 체크 기능을 통해 비밀글로 등록할 수 있습니다.
- ckEditor API로 사진 추가 링크 첨부 및 글자 꾸미기 등 추가적인 기능을 활용할 수 있습니다.
- 상세 페이지에서 게시글 내용을 확인하고, 댓글을 달 수 있습니다.

### [수강신청]
<div style="display: flex;">
  <img src="https://github.com/user-attachments/assets/ef82700f-1932-4f55-8798-05b8bb8c35b6" alt="course1" height="400" width="500"/>
  <img src="https://github.com/user-attachments/assets/dc130c02-8099-45d8-923c-4b97b92407e3" alt="course2" height="400" width="500"/>
</div>


- 관리자는 수업을 추가, 수정, 삭제 할 수 있고 강사 정보를 관리할 수 있습니다.
- 회원은 원하는 수업을 신청할 수 있고, 수강 신청 완료 시 포인트가 차감됩니다.

### [관리자]
<img src="https://github.com/user-attachments/assets/f062aaf4-a51f-4e94-a977-aa3efedb86fd" alt="admin1" height="400" width="500"/>
<img src="https://github.com/user-attachments/assets/ae6d509e-a239-41b4-8b18-17dcf7dfd8f1" alt="admin2" height="400" width="500"/>
<img src="https://github.com/user-attachments/assets/d79ed054-e1fc-4cd4-acd4-a3ecdecb95e6" alt="admin3" height="500" />

- 관리자 페이지에서 년/월/연령대별 회원 통계와 가입현황 차트를 확인할 수 있습니다.
- 통계 그래프는 Chart.js를 통해 선형 그래프로 시각화하였습니다.
- 전체 회원 리스트를 조회하고, 회원상태 변경 및 권한 부여를 할 수 있습니다.
- 개설 강좌별 수강신청 리스트를 조회하고 신청상태를 변경할 수 있습니다.


### [실시간 채팅]
<img src="https://github.com/user-attachments/assets/e3ddaace-e000-44b1-89db-f0c9f7ad1ec9" alt="chat1" height="400" width="500"/>
<img src="https://github.com/user-attachments/assets/997ef069-a974-4621-b96c-5112fa2668c7" alt="chat2" height="400" width="500"/>

- WebSocket을 활용한 실시간 채팅 기능
- 퀵메뉴 채팅 아이콘 클릭시 채팅창이 활성화 됩니다.
- 관리자와 1대1로 실시간 채팅을 나눌 수 있습니다.
- 회원 입장시 멜컴메시지가 뜨고, 관리자는 회원 입장 안내 메시지를 확인할 수 있습니다.
- 관리자 페이지에서 채팅상담관리 메뉴를 통해 상담내역을 조회할 수 있습니다.

### [SMS]
<img src="https://github.com/user-attachments/assets/f5761e1d-dc02-4275-807c-dc2954c08818" alt="sms1" height="400" width="300"/>
<img src="https://github.com/user-attachments/assets/711cf1ed-3550-4c7f-8cbc-8c0ca8d8ce47" alt="sms2" height="400" width="700"/>
<img src="https://github.com/user-attachments/assets/2472abba-88e5-4043-be35-439eb950f6e4" alt="sms3" height="500" width="600"/>

- CoolSMS API를 연동하여 회원에게 문자 발송을 합니다.
- 관리자페이지-SMS 관리 메뉴에서 문자를 발송하고 발송한 문자 내용을 확인할 수 있습니다.

### [위치 검색]
<img src="https://github.com/user-attachments/assets/682026b2-a978-4f13-83a2-76d69b79ca58" alt="guide3" height="250" width="500"/>
<img src="https://github.com/user-attachments/assets/6800b8f3-0e15-4475-8f01-350688ec2f58" alt="guide4" height="250" width="500"/>

- KakaoMap API를 활용한 지도를 확인할 수 있습니다.
- Geolocation API를 이용하여 사용자 위치 중심의 검색 결과가 지도 위에 표시됩니다.
- 키워드 검색으로 원하는 장소를 검색하고 검색결과를 출력하며, 지도위 표시된 마커를 클릭하면 카카오맵 웹사이트 상세페이지로 이동합니다.
- 좌측 상단의 카테고리 버튼을 클릭하여 내 위치에서 가까운 병원, 공공기관, 약국, 지하철 정보를 확인할 수 있습니다.
- 검색 결과는 DB에 저장되어 관리되고 검색바를 누르면 이전 검색기록이 오름차순정렬로 표시됩니다.

### [후원 결제]
<img src="https://github.com/user-attachments/assets/a2b8e49f-8eed-417c-8fe9-213dd4f77e8c" alt="donation2" height="300" width="300"/>
<img src="https://github.com/user-attachments/assets/da0f7c0e-cf7f-40ea-9619-b45d39920293" alt="donation1"/>

- 후원하기 버튼을 클릭하면 kakopay 간편결제 창으로 이동합니다
- IamPort API를 사용한 간편 결제 페이지입니다.
- 관리자 계정으로 로그인시 결제내역에서 고유 결제 번호와 후원 회원 정보 조회가 가능합니다.

### [API]

<이미지 추가 예정>

- 프로젝트에서 사용한 API 요약
- 로그인: 주소찾기API
- 커뮤니티: ckEditor API
- SMS: CoolSMS API
- 지도: KakaoMap API
- 위치찾기: Geolocation API
- 결제: IamPort API