## 220915 회의 내용 및 진행상황

### 회의 내용

1. 각자 아이디어를 하나씩 가져오기로 해서 아이디어 회의 후 가장 인기가 좋았던
아이디어인 "인공지능을 이용한 눈 깜빡임 횟수를 통해 집중도를 검출하는 프로젝트" 선정

2. 카메라로 사람의 눈 깜박임 횟수나 눈을 감고 있는 시간등을 측정하여
수업 or 강의의 집중도를 웹에 데이터로 표시하는 프로젝트

### 진행 상황

데이터 수집 -> 전처리 -> 라벨링 -> 학습 순서로 진행 예정

먼저 눈 깜빡임을 학습시키기 위해 눈을 뜬 사진과 눈을 감고있는 사진을 각각 학습시켜야 한다.

데이터 전처리를 위해 Open Cv를 이용하여 사진 or 영상에서 얼굴을 인식하여 얼굴 부분을 크롭해서 저장해야한다.

1주차에 사용한 코드에서는 haarcascade를 사용했는데 마스크를 쓰고 있으면 얼굴로 인식하지 않는 문제가 발생한다.


## 220928 회의 내용 및 진행상황

### 회의 내용
 이번 주는 페이지 레이아웃을 같이 디자인했다.
앞으로는 아직 미완성인 페이지 레이아웃을 다듬고 얼굴인식이 되어 나온 사진 파일들을 라벨링 하여 프로그램에 학습 시킬 계획이다.

### 진행 상황
 처음에는 로그인 기능을 학생들(회원)과 관리자(교수 or 선생)으로 구상하였으나 수업 집중도를 데이터로 보여주는데 굳이 로그인 시스템을 두 가지로 나눌 필요가 없다고 판단하여 로그인은 관리자만 가능하도록 변경하고 관리자는 수업을 등록하는 기능과 자신의 수업 들을 관리할 수 있는 기능으로 편성했다.

<img width="217" alt="스크린샷 2022-09-29 오전 9 09 02" src="https://user-images.githubusercontent.com/63188145/192909925-c87a6e31-4751-403f-9260-affb81dc4e6c.png">

 지난주에 마스크, 모자 등으로 얼굴이 가려지면 인식이 안되었던 문제를 해결하여 이제 마스크 모자등으로 얼굴이 가려져도 얼굴인식에 문제가 없다.


## 221005 회의 내용 및 진행상황

### 교수님의 피드백

### 회의 내용



### 진행 상황

- 백엔드 진행 상황
    1. 서버 구축(node.js 의 express)
    2. mysql db 연동 및 model 구조화 작업
        * user model
        * class model
- 프론트 진행 상황
    1. 메인페이지 html, css 작업
    2. 작업하며 레이아웃 수정

![캡스톤1](https://user-images.githubusercontent.com/63177849/194087797-2b30c44d-7e1a-4382-87ef-ccb634925878.png)
![캡스톤2](https://user-images.githubusercontent.com/63177849/194087816-481fe86f-8a1b-45c0-bec5-cd89c1d01078.png)


## 221012 회의 내용 및 진행상황

### 진행 상황
* **프로젝트 수정**<br/> 
    눈 깜박임과 환경변수를 통한 집중도 테스트 -> **눈 깜박임과 지역변수를 통하여 강의 평가의 정확성 측정 할 
    수 있는 강의 평가 사이트 제작**
* **변경 이유**<br/>
    프로젝트를 진행함에 있어서 확실한 목적성이 없어 프로젝트가 유동적으로 변하고 그에 따라 UI가 계속적으로 
    변해, 확실한 목적성이 있는 프로젝트로 변경

### 프로젝트 UI
<초기 페이지><br/>
![로그인 페이지2](https://user-images.githubusercontent.com/96903384/195367662-6ecba8f4-d8af-475e-9ba1-84ed3927ec67.PNG)

<회원가입 페이지><br/>
 _교수 회원가입과 학생 회원가입 분류_<br/>
![화원가입2](https://user-images.githubusercontent.com/96903384/195367731-064a8ef3-41fe-4a04-878e-6b3ab54ad94a.PNG)

<학생 페이지><br/>
![기본페이지2](https://user-images.githubusercontent.com/96903384/195368202-1b6a14d1-0f1d-433f-9dd4-6da253e2c380.PNG)

![수업등록후 페이지](https://user-images.githubusercontent.com/96903384/195368447-6d8b2c82-f685-4d67-8524-2657d3b186e8.PNG)

![강의평가2](https://user-images.githubusercontent.com/96903384/195368868-72ce1a5c-57ef-4462-94d7-215cf1a717bc.PNG)

<교수 페이지><br/>

![2222](https://user-images.githubusercontent.com/96903384/195379412-65db6a95-940b-4c50-9333-af44e5180242.PNG)

![수업등록후 페이지](https://user-images.githubusercontent.com/96903384/195368447-6d8b2c82-f685-4d67-8524-2657d3b186e8.PNG)

![수업등록](https://user-images.githubusercontent.com/96903384/195369371-3a05ec26-3aeb-47ed-aa86-c3e5d1e4f0b6.PNG)

![그래프2](https://user-images.githubusercontent.com/96903384/195369401-9be03562-641c-4661-8105-f218d7975358.PNG)

- 백엔드 진행 상황
    1. 프로젝트 수정에 따른 user DB모델 수정
    2. Routers 생성 및 모듈화를 위해 Controllers에 콜백 함수 작성

![controllers](https://user-images.githubusercontent.com/96903384/195380765-cba0df9e-3cf0-4041-90b0-863e0b1c438d.PNG)

- 프론트 진행 상황
    1. 로그인 페이지 작업
    2. 작업하며 새로운 레이아웃 수정 진행중

![캡스톤 로그인 페이지](https://user-images.githubusercontent.com/63177849/195348891-c0d3d307-bc2b-4368-960e-88599ec9cdd6.jpg)


## 221012 회의 내용 및 진행상황

### 진행 상황

- 백엔드 진행 상황

- 프론트 진행 상황
    1. 로그인 페이지, 교수 수업 등록, 수업 목록 페이지 구현

- 프론트 UI
* 초기 로그인 페이지

<img src = "https://user-images.githubusercontent.com/63177849/195348891-c0d3d307-bc2b-4368-960e-88599ec9cdd6.jpg" width = "650" height = "350"/>

* 교수 수업 등록, 수업 목록 페이지

<img src = "https://user-images.githubusercontent.com/63177849/196685510-1c33f8bf-f669-414e-9a79-5d8e9704e842.jpg" width = "650" height = "350"/>

-> 플러스 버튼을 클릭하면

<img src = "https://user-images.githubusercontent.com/63177849/196685573-23650d67-261c-42d3-a26d-fcd2c1c0ee75.jpg" width ="650" height = "350"/>

-> 수업 등록 UI가 뜹니다.

<img src = "https://user-images.githubusercontent.com/63177849/196685595-2ccc252a-6bcc-4714-a630-53d7f76a977d.jpg" width = "650" height = "350"/>

-> 수업등록에 필요한 정보를 넣고 등록하기를 클릭하면 수업 목록이 뜹니다.

* 사이드 메뉴

<img src = "https://user-images.githubusercontent.com/63177849/196687612-3ee311b3-c24e-4eda-ab78-31a03185bed5.jpg" width = "350" height = "500"/>


- 프론트 로그인 페이지, 교수 수업 등록, 수업 목록 페이지 코드 리뷰

* 로그인 페이지 html, css

![login](https://user-images.githubusercontent.com/63177849/196683349-4f53e94d-dccc-46b4-af2b-1ed16b1b79b7.jpg)
![loginCss1](https://user-images.githubusercontent.com/63177849/196683353-33c5be1b-1d3f-4fd6-a88c-1ae162cef701.jpg)
![loginCss2](https://user-images.githubusercontent.com/63177849/196683359-e75361b3-039e-4b0b-9fbb-42873755a2da.jpg)
![loginCss3](https://user-images.githubusercontent.com/63177849/196683362-6982c412-5b4b-4b9e-a30e-967944f623f8.jpg)
![loginCss4](https://user-images.githubusercontent.com/63177849/196683364-ca1855ca-7c51-4ef0-aabf-58315d1f85ac.jpg)

* 교수 수업 등록, 수업 목록 페이지 html, css, js

![class](https://user-images.githubusercontent.com/63177849/196683500-2820c7a7-9fb8-457c-863b-78a514f889af.jpg)
![classCss1](https://user-images.githubusercontent.com/63177849/196683505-fe010890-72c8-4523-bcaa-44513ce54d74.jpg)
![classCss2](https://user-images.githubusercontent.com/63177849/196683507-6f9c9dbe-999d-44c4-a999-535a5bc0ebb3.jpg)
![classJs](https://user-images.githubusercontent.com/63177849/196683511-830705a9-b6ee-4f8f-b75b-d33d63bf3900.jpg)
