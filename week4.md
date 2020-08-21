## 팀원

J19 → J001강경수 J024김다인 J064류남광 J123위정훈 J182전은채

J20 → J048김우성 J074박동현 J121우승진 J135이도경 J202차효준 J219황병현

## 기존기획

### **C기능 : 키워드 연관성 기반 머신러닝 모델 학습 및 추천**

1. 사용자 A의 글에 사용자 B가 “연관이 있습니다” 버튼을 누르면 각 사용자의 키워드 리스트를 가지고 학습이 이루어진다.
2. 두 사람의 키워드의 연관성을 입력된 데이터를 기반으로 추천 모델을 학습시킨다.

    사용자 A가 쓴 게시글에 사용자 B가 들어와 게시글을 읽는다.본인과 연관이 있다고 생각하면 좋아요를 누른다.좋아요를 누르면 사용자 A가 가지고 있는 키워드 리스트와 사용자 B가 가지고 있는 키워드 리스트가 연관이 있는 데이터로 보고 모델을 학습시킨다.싫어요를 누르면 사용자 A와 B는 연관이 없다고 학습시킨다.학습 데이터가 쌓일 수록 더 정확하게 사용자 추천을 할 수 있다.

3. 학습된 모델 기반으로 사용자와 연관이 있는 다른 사용자를 추천해준다.

    사용자 A의 글에 “연관이 있습니다.” 버튼을 누른 사용자 B를 불러온다.사용자 A의 키워드 리스트와 사용자 B의 키워드 리스트 중에 비슷한 키워드들을 뽑아서 새로운 키워드 리스트를 만든다.사용자들 목록을 불러와 새로운 키워드와 유사도를 비교하고, 비교한 점수를 바탕으로 사용자들의 유사도 점수를 구한다.계산된 점수를 바탕으로 내림차순으로 정렬하여 높은 유사도 점수를 가진 사용자 n명을 추천한다.

### **사용할 기술**

- 머신러닝 라이브러리 (Tensorflow, NodeML)
- 학습 : A, B 두 사용자의 키워드 리스트가 연관이 있는지 없는지에 대한 버튼 결과에 따라 쌓인 데이터를 학습시킨다.
- 사용 : 키워드 리스트 기반으로 유사한 사람을 추천해준다.
- ([https://www.tensorflow.org/](https://www.tensorflow.org/))
- ([https://www.npmjs.com/package/nodeml](https://www.npmjs.com/package/nodeml))
- *예시 이미지)*

    [https://camo.githubusercontent.com/4c5d0a6e3781ca2dca0724060a5d2b46e8b9f2ef/68747470733a2f2f6c68342e676f6f676c6575736572636f6e74656e742e636f6d2f70736854713655396a6c464276304a49305f54746c556d2d646e756b376c6b584d6b52627171684f6236705451724a6438653444585f5332613053676d4361694a306a593357497052394739383258304e6244707a763267502d4b327343666c6a764377685f636554773336576a7a5f6a6e753164636e78535335426d7a777530744247595f7765](https://camo.githubusercontent.com/4c5d0a6e3781ca2dca0724060a5d2b46e8b9f2ef/68747470733a2f2f6c68342e676f6f676c6575736572636f6e74656e742e636f6d2f70736854713655396a6c464276304a49305f54746c556d2d646e756b376c6b584d6b52627171684f6236705451724a6438653444585f5332613053676d4361694a306a593357497052394739383258304e6244707a763267502d4b327343666c6a764377685f636554773336576a7a5f6a6e753164636e78535335426d7a777530744247595f7765)

##### 기존의 기획은 시간내에 무리라고 생각되어 변경하기로 하였습니다.

##### → 부스트캠퍼들의 취향 기반 천생연분 찾아주기 😀

### 부스트 캠퍼들의 취향 조사

[릴레이10_week4](https://docs.google.com/spreadsheets/d/19Uyfk035wgrya59thZOzby3PHI60gAUQ07AI5SN5XXM/edit#gid=0)

### 질문목록 😆

1. 프론트 vs 백엔드 
2. 노트북 vs 데스크탑
3. 스페이스 vs 탭
4. 엔터 괄호 vs 붙여서 괄호
5. 부먹도 있나 vs 찍먹
6. 물렁한 복숭아 vs 딱딱한 복숭아 🍑
7. 체크인 vs 체크아웃
8. 네이버 vs 카카오 
9. 우테 vs 부캠
10. JK vs Honux

## 알고리즘

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/46dc29e6-96ed-4460-aa14-357fb0eff1f2/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/46dc29e6-96ed-4460-aa14-357fb0eff1f2/Untitled.png)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/76142687-9d9e-449f-bd1c-f523870ac46e/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/76142687-9d9e-449f-bd1c-f523870ac46e/Untitled.png)

- ngram을 통해서 문자열을 num씩 쪼갤 수 있다.
- diff_ngram을 이용해서 두가지 문자열을 num씩 쪼개 유사도를 검증한다

## 결과

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/11c7bbf1-7134-4dc1-8e62-967ab0702faa/_2020-08-21__5.20.15.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/11c7bbf1-7134-4dc1-8e62-967ab0702faa/_2020-08-21__5.20.15.png)

id 입력후 자신과 유사한 사용자를 추천!!

### 팀원들이 씨익 웃게 되었다! 😆😆🐶

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d072e938-2300-40c9-a9e6-e1e31a6dd60c/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d072e938-2300-40c9-a9e6-e1e31a6dd60c/Untitled.png)