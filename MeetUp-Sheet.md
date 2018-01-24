# 1월 10일

## 슬라이드
[유문상](https://www.slideshare.net/secret/pI73q6eN2qd4e2)

[이근하](https://www.slideshare.net/secret/zStSnWlEYM9mYI)

## 이번 방학 목표
주제 정하고, 그 주제에 맞는 기술을 정해서 왜 이 기술을 썼는지 납득할 만 한 대답이 있어야 함. 여기에 구현 들어간 상태면 더 good.

## 그 외 조언
라이브러리 있으면 적극적으로 가져다 쓰기. 알고리즘 구현은 목적에 맞지 않음.

## 추천해 주신 서비스
1. 정보를 얻기 어려운 자잘한 행사 들, 블로그에서 크롤링해서 캘린더에 띄워주는 서비스.
2. 우리끼리 정 주제가 안 나오면, 패션 빅데이터로 할 수도... 이건 최후!

## 결론 
주제는 꾸준히 고민하면서 쓸 기술에 대해서도 같이 고민 해 보자.

## 해야할 일
aws의 서비스들에 대해서 조사해 보기.

* 컴퓨팅
  * EC2
  * Lambda  
  * Auto Scaling
* 스토리지
  * S3
* Database
  * Aurora
  * RDS
  * DynamoDB
  * ElastiCache
  * RedShift
* Messaging
  * SNS

***

# 1월 17일

[aws 조사자료](https://www.slideshare.net/secret/jXv4NnWWI7Jz0j)

**다음주까지 주제 하나씩 정하기!!**

1. 지금은 어디에 쓸 지 애매한 서비스들도 하나씩 써 보는 쪽으로 서비스를 구상할 예정.

***

# 1월 24일
[주제 발표 자료](https://docs.google.com/presentation/d/1GO2-TkMmZhRhroMPTt2k9e0V6rm5NcM3u95IdNKp3qE/edit?usp=sharing)

* 1번 주제 중 공모전 쪽으로 일단 선택
* beautifulsoup으로 긁어와서 파싱해서 공모전인지 아닌지 판단.
* 공모전일것 같은 정보만 긁어오면 더 편할텐데... 어떻게? -> tf*idf로 관련 정도 계산하기
* 공모전인지 판단해서 공모전만 s3에 저장
* 중요한 정보는 따로 rdb에...
* 일단 이번주에는 서버 받아서 서버에서 긁어와서 파싱하는 거 해 보자.