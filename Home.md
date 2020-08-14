
# 사람 찾습니다.

## 참석자

- 1주 : 박동현 박상신 이수경 박솔민 박세진 이수민 박소현 이소연 박기호 이연정 이승표 이소정

- 2주 : 권현준 이호진 윤진성 최준식 권오민 김태은 백지영 서광근 임기봉 최진혁 김하균 윤현우
    - (2주차 관련 설명은 readme_week2.md 참고하시길 바랍니다.)

- 3주 : 김원호 박상신 위정훈 이민환 최영진 황선영 강근우 김대선 류찬규 유지원 전우민 정상우

- 4주 :

## 서비스 대상

-   밀레니얼 세대
    

## 핵심 기능 및 기술 스택

### A기능 : 게시글 분석 및 검색 기능
1.  게시글 입력 시 성별, 연령대(나이), 날짜 및 시간, 소속이나 장소를 선택적으로 입력 받는다. 추가적으로 구체적인 상황을 입력받을 수 있다.
    
2.  사용자가 입력한 게시글을 자연어 처리로 키워드를 추출한다.
    
3.  사용자가 키워드로 검색이 가능하도록 각 게시글 DB에는 키워드 정보가 저장된다.
    
4.  사용자가 키워드를 검색하면 관련 키워드 정보를 가진 게시글의 리스트를 보여준다.
    
5.  자신이 찾는 사용자와 비슷하면 <그 사람인 것 같습니다>, 다르다면 <그 사람이 아닌 것 같습니다>를 누르고 DB에 저장된다.
    
6.  <그 사람인 것 같습니다> 버튼을 누르면 게시글 작성자의 이메일을 알려준다.
    

#### 사용할 기술
-   사용자 입력 데이터 - user : JSON
    

```{ user_id: “14”, location: “부캠", date: “20200731””, content: [ ] … }```

-   사용자가 찜한 데이터 - data : JSON search 요소로 찾는 사람인지 예측
    

ex)데이터 예시

```
{
	“{user_id}” : [
	{ user_id: “23”, location: “신촌역", date: “20200731””, content: [ ] , search: true } ,
	{ user_id: “36”, location: “부캠", date: “20200731””, content: [ ], search: false } ,
	]
}
```
-   KoalaNLP 형태소 분석기
[https://koalanlp.github.io/nodejs-support/](https://koalanlp.github.io/nodejs-support/)

-   구글 클라우드 자연어 처리(NLP) API 
[https://cloud.google.com/natural-language/docs/reference/rest](https://cloud.google.com/natural-language/docs/reference/rest)
    
-   두 문자열 간 유사도 측정 (Levenshtein Distance)  [https://m.blog.naver.com/PostView.nhn?blogId=rnjsrldnd123&logNo=221529438296&categoryNo=35&proxyReferer=&proxyReferer=https%3A%2F%2Fwww.google.com%2F](https://m.blog.naver.com/PostView.nhn?blogId=rnjsrldnd123&logNo=221529438296&categoryNo=35&proxyReferer=&proxyReferer=https%3A%2F%2Fwww.google.com%2F)
    
-   네이버 클라우드 한국 인명 로마자 표기 API
[https://www.ncloud.com/product/aiService/papagoRomanizer](https://www.ncloud.com/product/aiService/papagoRomanizer)

---
###  B기능 : 사진 업로드와 웹캠 촬영을 통한 본인 인증 기능
1.  프로필로 사용할 자신의 사진을 업로드한다.
    
2.  웹페이지의 웹캠 촬영 버튼을 눌러서 현재 자신의 모습을 촬영한다.
    
3.  API를 이용하여, 1과 2의 사진을 비교하여 유사도를 측정함으로써 본인을 확인한다(도용 방지를 위함). 이때, 유사도가 지정해둔 기준을 넘어야 업로드한 해당 사진이 프로필로 등록된다.
    
4.  사진을 추가적으로 등록할 때에도, i, ii, iii과 같은 과정을 거친다.
    

#### 사용할 기술
-   웹캠을 이용한 사진 촬영
	>노트북, 데스크탑의 카메라를 이용하는 것으로 구현할 수도 있고, 휴대폰 카메라를 이용하는 것으로도 구현할 수 있다. 무엇에 초점을 맞추냐에 따라 다양한 API를 사용할 수 있다. 하지만 현재는 Web상에서 처리되는 것을 우선적으로 권고한다. 사용할 수 있는 API의 예시는 아래와 같다. 그 외에도 사용가능한 다양한 API들이 존재한다. 구현 방식에 적합한 API를 사용하길 바란다.
	
	> 만약 안드로이드 기기를 사용한다면, WebAPI의 Camera API를 사용하여 기기의 카메라를 동작시킴으로써 찍은 사진을 업로드 및 사용하는 것이 가능하다. 이 경우, 브라우저는 Firefox 혹은 Chrome을 권장한다.

([http://hacks.mozilla.or.kr/2012/06/카메라-api를-사용하여-사진-촬영하기-webapi/](http://hacks.mozilla.or.kr/2012/06/%EC%B9%B4%EB%A9%94%EB%9D%BC-api%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%98%EC%97%AC-%EC%82%AC%EC%A7%84-%EC%B4%AC%EC%98%81%ED%95%98%EA%B8%B0-webapi/))
([https://developers.google.com/web/fundamentals/media/capturing-images?hl=ko](https://developers.google.com/web/fundamentals/media/capturing-images?hl=ko))

-   사진 유사도 측정
	> 1.  Microsoft Azure Face API 얼굴 확인 기능: 인자로 받은 두 사진에 대한 두 얼굴이 같은 사람의 것일 가능성을 확인하고 신뢰도 점수를 반환한다.
([https://azure.microsoft.com/ko-kr/services/cognitive-services/face/](https://azure.microsoft.com/ko-kr/services/cognitive-services/face/))
	> 2.  Open CV Library 활용: Open CV의 library 기능을 활용하여, 이미지에 있는 사람의 유사도를 비교할 수 있다. 하지만 이를 위한 알고리즘은 직접 구현하여야 한다.([https://opencv.org/](https://opencv.org/))

  
---
### C기능 : 키워드 연관성 기반 머신러닝 모델 학습 및 추천
1.  사용자 A의 글에 사용자 B가 “연관이 있습니다” 버튼을 누르면 각 사용자의 키워드 리스트를 가지고 학습이 이루어진다.
    
2.  두 사람의 키워드의 연관성을 입력된 데이터를 기반으로 추천 모델을 학습시킨다.
	>	-	사용자 A가 쓴 게시글에 사용자 B가 들어와 게시글을 읽는다.
	>	-	본인과 연관이 있다고 생각하면 좋아요를 누른다.
    >	-	좋아요를 누르면 사용자 A가 가지고 있는 키워드 리스트와 사용자 B가 가지고 있는 키워드 리스트가 연관이 있는 데이터로 보고 모델을 학습시킨다.
    >	-	싫어요를 누르면 사용자 A와 B는 연관이 없다고 학습시킨다.
    >	-	학습 데이터가 쌓일 수록 더 정확하게 사용자 추천을 할 수 있다.
3.  학습된 모델 기반으로 사용자와 연관이 있는 다른 사용자를 추천해준다.
    >	-	사용자 A의 글에 “연관이 있습니다.” 버튼을 누른 사용자 B를 불러온다.
	>	-	사용자 A의 키워드 리스트와 사용자 B의 키워드 리스트 중에 비슷한 키워드들을 뽑아서 새로운 키워드 리스트를 만든다.
	>	-	사용자들 목록을 불러와 새로운 키워드와 유사도를 비교하고, 비교한 점수를 바탕으로 사용자들의 유사도 점수를 구한다.
	>	-	계산된 점수를 바탕으로 내림차순으로 정렬하여 높은 유사도 점수를 가진 사용자 n명을 추천한다.
    
#### 사용할 기술

-   머신러닝 라이브러리 (Tensorflow, NodeML)

-   학습 : A, B 두 사용자의 키워드 리스트가 연관이 있는지 없는지에 대한 버튼 결과에 따라 쌓인 데이터를 학습시킨다.
-   사용 : 키워드 리스트 기반으로 유사한 사람을 추천해준다.
-   ([https://www.tensorflow.org/](https://www.tensorflow.org/))
-   ([https://www.npmjs.com/package/nodeml](https://www.npmjs.com/package/nodeml))
- _예시 이미지)_![](https://lh4.googleusercontent.com/pshTq6U9jlFBv0JI0_TtlUm-dnuk7lkXMkRbqqhOb6pTQrJd8e4DX_S2a0SgmCaiJ0jY3WIpR9G982X0NbDpzv2gP-K2sCfljvCwh_ceTw36Wjz_jnu1dcnxSS5Bmzwu0tBGY_we)

## 시나리오

### 추억에 잠긴 크롱

-   취업한 크롱은 Github를 보던 중 문득 예전 부스트캠프에서 만난 팀원들이 그리워졌다.
    
-   너무 보고싶었지만 가지고 있는 정보는 추억뿐..★
    
-   이 추억만 가지고 사람을 찾을 수 없을까?
    
-   크롱을 위해 크롱이 부스트캠퍼들을 찾을 수 있도록 도와주자.
    
-   조건
    

-   영문과 외래어 표기가 달라도 같은 키워드를 검색한 결과가 나오도록 구현하자.
    
-   도용된 사진이 프로필에 등록되는 것을 막기 위한 기능을 추가하자.
    
-   추천되는 친구를 보여줄 때 정확성을 위해 80% 이상의 유사도를 보이도록 하자.
    
----------

### 예상 구현 결과

-   크롱은 프로필 사진으로 뽀로로 사진을 등록하려다 퇴짜를 맞는다. 곧, 크롱 본인의 사진으로 대체하여 등록에 성공한다.
    
-   크롱은 흐릿하게 떠오르는 추억을 최대한 열심히 게시글로 작성했다.
    
-   사이트를 뒤적거리던 중 친구 추천에 잊고 지냈던 에띠가 나왔다. 좋아요를 누르고 이메일로 연락을 했다. 반가웠다.
    
-   오랜만에 만나게 된 에띠와 크롱, 둘은 서로를 만나게 해준 ‘사람찾습니다’를 극찬하며 추억을 되새김 한다.
    
-   집에 돌아온 크롱, 추억은 추억일뿐.. 크롱은 살며시 에띠의 전화번호를 지운다.
    

## 화면 시안

![](https://lh6.googleusercontent.com/W0jmm5IN6IRlQNANj1HEOabRc3D3FAE6GCe8ZgwKzrFupwtHGT0BkY874Vt-U7FbD9AERGpUCp6ETa8ErgVV9pLEQ5DtIesdLqCjJoLBZuxdVfDGfFgrcORRkNlx15DwGveWe7We)![](https://lh5.googleusercontent.com/Uwfrhk3SV4CluqwvCnz-FVXmSEcxyIu3Z-rkrce1RnpLPGvFccW-DKbuc1t63e6yaV6c3fYgwzhffvSFbpDyyLseRWBp63ijH1M6ubcnihiDvpsNnC9e2LPxLXiKN2AcZkx1poUo)

![](https://lh5.googleusercontent.com/kwDYjdlDPDgM4iEsjLUS0yT2pRw-gUHbYj7mGdRwfKyHxg4dLPBS9uyqdF1TLcDXMNMbNQQKVnxgo_s1r-FNV4fMc_sHAy3jeE5NIMlgQfSmf7vvB5uCEKW3piL56dAc0uZ_q5rW)

![](https://lh5.googleusercontent.com/da6OpdGtrfjk2NocmIW9CQaPXiXLrLu5CuAf73Z2fm95Yt3D-1r1Gx3mWpBg6LBrAmTK5VmvnuQpL6t72BB--gPOGokdKSPKHDkbJEuMm3A1ODy7mQnCbsaID6zO3YpanoBqFt-b)

![](https://lh5.googleusercontent.com/uRkG-IAjaEIVLnx5VmvupTUQs4CuNk8vEnklqxcFd6EU56eTIb5a2vPILVI9JhubrLrHViKXh3hKny2nb8UcS6aW4sB1Txg6AKooNqxy8L3Kakvzdfr0nnrfOFfd5EXJZ2a6_mGx)

![](https://lh5.googleusercontent.com/NPM5duPAJm1oe3PPU87oCs3vJf1T0Bs3-s4s8Nq1ZQ8sSkyp5xldJ_c2ESVobdAXrEdcsGoMdUMUfKoEbMLZ0icraDii6R6U3eAWSypUpFG-nbha_XiOpOke66m5WQz1RgthwlLG)

---
개발 환경 / 스택 (추천)

1.  node.js