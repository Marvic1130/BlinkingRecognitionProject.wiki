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

## 221026 회의 내용 및 진행상황


- 프론트 진행 사항
    1. 학생 수업 등록 페이지 작업 완료 (교수와 학생 수업 등록 페이지 구분)

![학생 수업 등록 페이지](https://user-images.githubusercontent.com/63177849/198056587-0d45180a-5423-4d0f-93bf-52fe4cc56025.jpg)

![학생 수업 등록 페이지2](https://user-images.githubusercontent.com/63177849/198056604-a085b3c0-aa02-4ac7-96b3-aa7aeb20a713.jpg)

![수업 등록 페이지3](https://user-images.githubusercontent.com/63177849/198056624-ca9732e9-9d49-4ebd-ba96-3ba2744c0f40.jpg)

* 프론드 핵심 코드 리뷰

![학생 수업 등록 페이지3](https://user-images.githubusercontent.com/63177849/198056914-bac9bf14-5896-4170-9a74-4877f36c0db5.jpg)

-> 평소에는 숨겨져 있는 수업 등록 UI를 +버튼을 클릭하면 나타나고 수업을 선택하고 등록 완료 버튼을 클리하면 수업 목록에 새로운 엘리먼트로 버튼이 추가되는 구조입니다.

## 201101 회의 내용 및 진행상황

- 백엔드 진행상황
    1. class 등록 api 생성
    2. 검색 기능 구현 완료
    3. token의 유효성을 검사하는 middleware 생성


1.class 등록
```javascript
const { className, professor, department, classTime, place, people } = req.body;
  
    try {
      await Class.create({
        className,
        professor,
        department,
        classTime,
        place,
        people,
        userId : req.user.userId
      });
      return res.json({userId , className, professor, department, classTime, place, people}).redirect("/")
    } catch (err) {
      console.log(err);};
```

2. 검색 기능
```javascript
const { keyword } = req.params
    const item = Class.findAll({
        where :{
            [Op.or]: [
                {
                    className :{
                        [Op.like] : `%${keyword}%`
                    }
                },
                {
                    professor : {
                        [Op.like] : `%${keyword}%`
                }
            }
            ]
        }
    })
    if(item.length === 0){
        return res.status(401).json({ message : "일치하는 수업이 없습니다!"})
    }
```
3.token의 유효성을 검사하는 middleware
```javascript
if(req.headers.authorization){
        //Request의 header의 Authorization에서 토큰을 추출
        let header = req.headers["authorization"]
        
        //Authorization에서 'Bearer'가 포함되어 있으므로 split 사용!!
        let token = header && header.split("")[1]
        
        //유효성검사
        jwt.verify(token, process.env.ACCESS_SECRET, (err,user)=>{
            if(err) {
                res.status(404).json(err)
            }else{
                req.user = user;
                next();
            }
    })
    }else{
        res.status(401).json({error: "Auth Error"})
    }
```
```javascript
   //class를 등록할때 token의 유효성을 검사할수 있도록 middleware 설정하기
   classRouter.route("/register").all(authToken).post(classes.register)

```

