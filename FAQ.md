## Q 가상환경 (venv)는 항상 활성화 해야하나요? 

네. 항상 활성화된 상태로 코드를 실행 시켜야합니다. 
파이썬의 가상환경이라는 것은 해당 프로젝트의 의존성 패키지가 모두 설치되어 있는 환경이라는 뜻이고, 
가상환경을 활성화 하지 않으면, 코드 실행에 필요한 패키지가 빠진 상태가 되거나, 다른곳에 설치하게 될 수 있기 때문입니다. 

코드 실행시 꼭 가상환경을 활성화 해주세요. 

콘솔에서는 

```
# 윈도우
.\.venv\Scripts\activate 

# 맥 
source .venv/bin/activate 
```

## Q 429에러가 납니다. 

<img width="2930" height="482" alt="image" src="https://github.com/user-attachments/assets/9dfce783-cb05-45f9-b2e4-6a9d1eef803c" />

`Error 429: insufficient_quota` 이 에러는 OpenAI API 사용량 한도 초과 문제입니다. 

HTTP 상태 코드 429는 "Too Many Requests"를 의미하고 insufficient_quota는 할당된 API 사용량을 초과했다는 뜻입니다

발생 원인은 다음의 3가지로 정리해볼 수 있습니다. 
1. 무료 크레딧 소진

OpenAI 신규 가입 시 제공되는 무료 크레딧($5-18)을 모두 사용한 경우
무료 크레딧은 가입 후 3개월 후에 만료됩니다

2. 월간 사용 한도 초과

설정된 월간 사용 한도(monthly limit)를 초과한 경우
유료 계정이어도 설정한 한도에 도달하면 발생합니다

3. 결제 문제

등록된 결제 수단에 문제가 있는 경우
카드 유효기간 만료, 잔액 부족 등

### 해결 방법
[OpenAI Platform](https://platform.openai.com/)에 로그인 후 다음의 내용을 확인해주세요. 
Usage 페이지에서 현재 사용량 확인
Billing 페이지에서 결제 정보 및 크레딧 잔액 확인

### 해결 단계
1. 결제 수단 등록/업데이트

Settings → Billing → Payment methods에서 유효한 카드 등록

2. 사용 한도 조정
Settings → Limits에서 monthly budget 증액


3. 크레딧 충전
필요시 추가 크레딧 구매
