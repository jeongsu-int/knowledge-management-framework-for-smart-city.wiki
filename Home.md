
# ****knowledge-management-framework-for-smart-city****

---

본 프로젝트는 스마트 도시를 위한 지식프레임워크의 구축 아래 스마트캠퍼스 데이터모델을 완성하는데 목표함. 제안하는 모델은 스마트 캠퍼스 구축(초중고 대학)을 위한 데이터 모델을 제시하고자 함.

## **지식 관리 프레임워크(KMF: Knowledge Management Framework)란?**

KMF는 존재하는 개체와 데이터, 그들간의 관계를 지식 수준으로 모델링 및 표현하는 것임. 기존의 ER(개체-관계) 데이터 모델링은 Context 정보가 부재하고 의미적인 정보가 결어되어있음. 반면, 그래프 기반 모델링은 의미적인 정보를 반영하여 다른 도메인간 상호운용하도록 지원할 수 있음. 구체적인 데이터 표현방법은 W3C 표준인 RDF/S, OWL과 현재 산업계 표준진행중인 LPG가 존재함.

## **KMF 내 스마트캠퍼스 모델의 필요성**

현재 스마트캠퍼스 구축을 위한 모델은 거의 연구되지 않았음. 다양한 산업분야 디지털 트윈([https://www.fiware.org/smart-data-models/)의](https://www.fiware.org/smart-data-models/)%EC%9D%98) 데이터 모델이 존재하나, 스마트캠퍼스 모델은 거의 논의되지 않았음. 스마트 교육이나 이러닝 등에 대한 온라인 강의 측면의 교과과정에 대한 데이터 모델은 다수 존재하지만, 이또한 통일되거나 표준화 모델은 아직 초기단계이다. 개발하려는 모델은 온오프라인 캠퍼스내 일어나는 온오프라인 교과/비교과과정을 포함하는 개념 및 인스턴스, 그들간의 관계를 포함한다.

## **스마트캠퍼스 모델의 구성**

스마트캠퍼스에 대한 시나리오와 관련된 데이터 모델을 개발한다.

1. 시나리오는 현재 대학생의 Edumap기반으로 이에 참여하는 개념, 인스턴스, 그들간의 관계를 재표현한다.
2. 표현된 시나리오 내 요소들을 정의하고 그들간의 관계를 표기한다.

---

## **스마트캠퍼스 데이터 모델**

### **동아대 승학캠퍼스 모델 구성**

> 동아대 학과 수강신청 가능한 강의 - [수강신청 조회](http://sugang.donga.ac.kr/SUGANGLECTIME.aspx)
> 
> 
> 사하 10 공공 데이터 - [버스 API](https://www.data.go.kr/data/15092750/openapi.do)
> 
> 대학 식당 정보 - [Campus Cafeteria](https://www.donga.ac.kr/gzSub_007005005.aspx)
> 
> 공지사항 & 학사공지 & 장학공지 - [공지사항](http://www.donga.ac.kr/gzSub_007001.aspx)
> 
> 동아대 웹사이트 - [동아대](https://www.donga.ac.kr/Default.aspx) [학사안내](http://intra.donga.ac.kr/) [LMS](https://eclass.donga.ac.kr/) [한림생활관](http://hanlim.donga.ac.kr/)
> 
> 추가 수정 예정 (학생정보 서비스, 학사 일정, 도서관 열람실, 교내 지도, 동아리, 전화번호, 졸업사정 등)
> 

---

### 동아대 학과 강의

![수강신청 조회](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/aa77efcd-da17-4606-be5c-c3747b9ade4e/Untitled.png)

[관계]

학생 ← learn - 교과명

교수 - study → 교과명

[Node(Label)] 

교과명

[속성] 

수강학과, 이수구분, 학년, 학점, 담당교수, 강의시간, 강의실, 수업계획서url, 학년도-학기, 과목번호, 분반, 교과과정 정보, nodeID

[Node(Label)]

학생

[속성]

학번, 대학, 학부(과), 학적상태, 학년, 생년월일, 수업구분, 주소, 휴대폰, 메일, nodeID

[Node(Label)]

교수

[속성]

대학, 학부(과), ... 

[+] 한 학기 마다 데이터 파싱을 통해 업데이트 필요

[+] [수업계획서url 파싱](https://student.donga.ac.kr/Univ/SUE/SSUE0070.aspx?m=2)

[+] [교과과정조회](https://student.donga.ac.kr/Univ/SUE/SSUE0010.aspx?m=2)

---

### 부산 버스 API - 사하 10 ([url](http://apis.data.go.kr/6260000/BusanBIMS/busInfoByRouteId?lineid=5291010000&serviceKey=3BkJ5XH7nvj1BsbJOiTm5bpntxuDiaEejcTvIxpqvDuF%2BibUVumXCClzCyL15F%2BmZT8cBc5Tryw6slexyzYrVQ%3D%3D))

[OpenAPI활용가이드_부산버스정보시스템_v2.0 (2).docx](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/129fdea4-eda8-4065-8155-9cede97f3b8b/OpenAPI활용가이드_부산버스정보시스템_v2.0_(2).docx)

![사하 10 버스 데이터](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3613a494-46ce-43b3-82f5-fd47586ce0bc/Untitled.png)

[관계]

버스 정류장 - get on → 버스

버스 정류장 ← get off - 버스 

[Node(Label)]

버스 (carno)

[속성]

현재 버스 위치(정류장), 다음 정류장까지 걸리는 시간, 배차 시간, 노선 번호, 빈 좌석 수,nodeID

[Node(Label)]

버스 정류장

[속성]

도착 버스 시간 정보, nodeID

[+] 벡터를 이용해 버스 인원 체크