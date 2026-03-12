## 1. 데이터 처리


### 문제 1: 리스트와 ndarray의 연산 매커니즘 차이
- list 형태인 a와 b를 더했을 때는 0.375s가 걸림 + 합연산이 아닌 연결이 됨
  - list의 합연산은 두 리스트를 연결
- numpy array 형태인 a와 b를 더했을 때는 0.096s가 걸림 + 합연산을 함
  - ndarray는 요소별 합연산을 함


### 문제 2: 대용량 데이터 연산 속도 비교 (Vectorization)
- for 루프 연산: 끝나지 않음
- NumPy 벡터화 연산: 135ms

:NumPy는 내부적으로 C로 구현되어 있고, 연속된 메모리 공간을 사용
-> 일반 리스트 루프보다 수십 배 이상 빠름(벡터화 연산)


### 문제 3: 다차원 배열의 형상(Shape) 제어
- np.reshape()을 사용하여 배열의 형태를 변경


### 문제 4: 가상 데이터 생성과 브로드캐스팅(Broadcastiing)
- np.ones()는 모든 원소를 1로 채운 NumPy 배열을 만듦
- NumPy는 차원이 다른 두 배열을 연산할때 부족한 차원을 외쪽에 1을 붙임 (ex: (3,) = (1, 3))


### 문제 5: 슬라이싱과 인덱싱 심화(이미지 데이터 예시)
- 슬라이싱 인덱스 1:-1은 두 번째 요소부터 마지막 요소 직접까지
- 이미지 데이터 패딩 제어 등에 자주 쓰임


### 문제 6: 불리언 인덱싱 활용한 데이터 필터링
- np.random.randint()의 내부는 (시작할 정수, 끝날 정수+1, 필요한 정수)로 구성 됨
  - ex: 1부터 20사이의 랜덤 정수 10개 -> np.random.randint(1, 20, 10)
- 조건식을 대괄호 안에 넣으면 해당 조건이 Trues인 인덱스의 데이터만 추출됨
  - ex: filtered = data[data < 10] -> [0,1,2,3,4,5,6,7,8,9,]


### 문제 7: 행렬 곱(Dot Product) 연산
- 행렬의 곱을 할 때는 @ 기호를 사용
- 인공지능의 가중치 연산은 대부분 행렬 곱으로 이루어짐
- 앞 행렬의 열과 뒤 행렬의 행 개수가 일치해야함


### 문제 8: Pandas와 NumPy의 상호 변환
- Pandas 데이터프레임 생성: pd.DataFrame({'match': [1, 2, 3], 'ai': [0, 1, 0]})
- df.values
  - DataFrame에서 내부 값만 꺼냄
  - 데이터 타입이 섞이면 object 배열이 될 수 있음
- df.to_numpy()
  - DataFrame을 NumPy 배열로 변환하는 공식 메서드
  - 옵션 줄 수 있음
- df.value나 df.to_numpy()를 통해 Pandas 데이터를 NumPy로 변환하여 고속 수치 연산을 수행할 수 있음


### 문제 9: 결측치(NAN) 처리와 합계 연산
- np.sum은 nan이 포함되면 결과도 nan이 됨
- np.nansum은 이를 예외처리함


### 문제 10: 축(Axix) 개념 이해
- axis=0은 행(Row) 연산
- axis=1은 열(Column) 연산


### 문제 11: 데이터 정렬(Sorting) 심화
- argsort는 값 자체를 정렬한 결과가 아니라, 정렬되었을 때의 원래 위치(인덱스)를 알려주는 함수
- np.argsort(배열)
- argsort의 기본값은 오름차순 정렬


### 문제 12: 복합 조건 처리를 위한 np.select(다중 분기 벡터화)
- np.where는 단일 조건 처리에만 적합
- np.select는 다중 조건문을 벡터화하여 처리
  - if-elif-else 루프보다 압도적으로 빠름

  
### 문제 13: 그룹별 통계량 기반 데이터 변환(groupby + transform)
- DataFrame이란? 판다스에서 사용하는 표 형태의 데이터 구조
- df.grooupby()란? 괄호 안의 열을 기준으로 데이터를 나눠 묶는 것 
- transform('mean')이란? 그룹별로 계산한 값을 원래 데이터의 행 개수에 맞게 변환해서 반환하는 함수
  - df.groupby(기준열)[계산할열].transform(연산)


### 문제 14: 벡터 기반 유클리드 거리 계산(Broadcasting ML 기초)
- diff = X - P가 왜 가능할까?
  - X의 shape -> (3,2), P의 shape -> (2,) = 브로드캐스팅됨
- np.linalg.norm(diff)는 2차원 배열의 길이를 구함
- axis는 행 하나씩 계산


### 문제 15: 시계열 데이터 처리(Rolling Window와 이동 평균)
- Series는 판다스의 1차원 데이터 구조
- rolleing(window = 3)은? 크기가 3인 창을 데이터 위에서 한칸씩 이동시켠서 계산
- mear()이란? 각 구간에 대해 평균을 구함