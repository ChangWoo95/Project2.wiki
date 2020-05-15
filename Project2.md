***
# Contents
* [**Introduction**](#Introduction) 
* [**Updates**](#Updates)
* [**Result**](#Result)
* [**References**](#References)
***

# Introduction
Ubuntu18.04 버전으로 진행하였으며, 팀원별로 각각 구현할 기능에 대해 milestone 및 issue를 작성하였습니다. 또한 pull request 및 comments를 이용하여 git을 이용한 공동작업을 통해 두 개의 파일을 비교하는 프로그램을 작성했습니다. 작성한 프로그램은 두 파일의 사이즈, 블락 수, 수정 날짜 및 수정시간을 비교해 줍니다. 


# Updates
* 2020-05-12 기능별 milestone 및 issue 작성  
  + 구조체 및 함수 조사   
  + 구현할 기능 및 조사한 내용을 milestone에 기록
  + issue를 통해 팀원들과 소통  
   
* 2020-05-13 기능별 구현, README 작성   
  + 팀원별 분담한 code 작성
  + code와 Testing결과를 milestone에 기록
  + issue를 통해 팀원들과 소통   
   
* 2020-05-15 코드 취합, 실험결과 추가   
  + Pull request 실행 
  + 충돌 발생 시 issue를 통해 팀원들과 소통을 진행함으로써 해결 
  + wiki page 작성  

# Result
>### **Test Case 1** 
>>- size: text1 > text2,   
>>- block: text1 = text2,   
>>- date: text1 = text2,   
>>- time: text1 = text2   

>**Case1 결과 화면**   
><img width="400" alt="1" src="https://user-images.githubusercontent.com/63152915/82042692-4ce56280-96e5-11ea-8cfa-f3cc08e6febf.png">  
#
   

>### **Test Case 2**
- size: text1  > text2,
- block: text1 > text2, 
- date: text1 = text2, 
- time: text1 = text2

>**Case2 결과 화면**   
><img width="400" alt="KakaoTalk_20200515_192335121" src="https://user-images.githubusercontent.com/63152915/82043094-f3316800-96e5-11ea-9b92-f0f29c737920.png">  
#   


>### **Test Case 3**
- size: text1 > text2,
- block: text1 > text2,
- date: text1 = text2,
- time: text1(early) < text2

>**Case3 결과 화면**   
><img width="400" alt="3" src="https://user-images.githubusercontent.com/63152915/82043228-32f84f80-96e6-11ea-8ee8-3310b9084677.png">  
#


>### **Test Case 4**
- size: text1 <  text2,
- block: text1 < text2,
- date: text1 = text2,
- time: text1 = text2

>**Case4 결과 화면**   
><img width="400" alt="4" src="https://user-images.githubusercontent.com/63152915/82043384-75219100-96e6-11ea-8833-5d6d85faaf2c.png">  
#


>### **Test Case 5**
- size: text1 = text2,
- block: text1 = text2,
- date: text1 = text2,
- time: text1 > text2(early)

>**Case5 결과 화면**   
><img width="400" alt="55555" src="https://user-images.githubusercontent.com/63152915/82043600-d6496480-96e6-11ea-99ee-7fa3fdbe0e87.png">  
#


>### **Test Case 6**   
- size: text2 > text1
- block: text2 > text1
- date: text1(early) < text2
- time: text1(early) < text2

>**Case6 결과 화면**   
><img width="400" alt="666" src=https://user-images.githubusercontent.com/63152915/82043701-05f86c80-96e7-11ea-9f35-e88d05ed13fe.png>  
#


 
# References
* [PULL request에서 발생하는 충돌 해결](https://planbs.tistory.com/entry/Git-Pull-request%EC%97%90%EC%84%9C-%EB%B0%9C%EC%83%9D%ED%95%98%EB%8A%94-%EC%B6%A9%EB%8F%8C-%ED%95%B4%EA%B2%B0%ED%95%98%EA%B8%B0)   
* [stat 구조체](https://bodamnury.tistory.com/38)   
* [tm 구조체](http://blog.naver.com/PostView.nhn?blogId=ahalinux&logNo=220795061729)
* [localtime_r() 함수](https://www.it-note.kr/136)
* [fatal: I don't handle protocol 'http'](https://stackoverflow.com/questions/30474447/git-fatal-i-dont-handle-protocol-http)
* [마크다운 사용법1](https://theorydb.github.io/envops/2019/05/22/envops-blog-how-to-use-md/)
* [마크다운 사용법2](https://gist.github.com/ihoneymon/652be052a0727ad59601)