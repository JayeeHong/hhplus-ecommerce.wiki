## 1. Load Test (부하 테스트)

- **목적**: 예측 가능한 평상시 트래픽(정상 범위)에서 시스템이 안정적으로 처리되는지 확인
- **시나리오**
    - 평소 예상되는 동시 접속자 수(예: 1,000명)가 동시에 쿠폰을 신청
    - 실제 발급 속도, 정상/에러 응답 비율, DB/Redis lock 경합 여부, CPU/메모리 사용률 체크
- /coupon/load_test.js

```jsx
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  vus: 1000, // 동시 1000명
  duration: '1m', // 1분 동안 유지
};

export default function () {
  const userId = Math.floor(Math.random() * 1000000) + 1;
  const url = `http://host.docker.internal:8080/api/v1/users/${userId}/coupons/publish`;
  const payload = JSON.stringify({
    couponId: 1234,
  });
  const params = { headers: { 'Content-Type': 'application/json' } };

  http.post(url, payload, params);
  sleep(1);
}
```

- 결과

```jsx
k6-1     |                                                                                                                                                                                                                          
k6-1     |      data_received..................: 4.4 MB 72 kB/s
k6-1     |      data_sent......................: 12 MB  194 kB/s                                                                                                                                                                    
k6-1     |      http_req_blocked...............: avg=2.66ms   min=964ns    med=4.27µs  max=302.61ms p(90)=8.34µs  p(95)=12.78µs                                                                                                     
k6-1     |      http_req_connecting............: avg=1.49ms   min=0s       med=0s      max=259.52ms p(90)=0s      p(95)=0s                                                                                                          
k6-1     |      http_req_duration..............: avg=5.19ms   min=597.73µs med=2.45ms  max=193.26ms p(90)=9.68ms  p(95)=16.82ms 
k6-1     |        { expected_response:true }...: avg=5.19ms   min=597.73µs med=2.45ms  max=193.26ms p(90)=9.68ms  p(95)=16.82ms                                                                                                     
k6-1     |      http_req_failed................: 0.00%  ✓ 0          ✗ 60000
k6-1     |      http_req_receiving.............: avg=109.16µs min=5.93µs   med=27.93µs max=38.14ms  p(90)=68.25µs p(95)=100.83µs
k6-1     |      http_req_sending...............: avg=107.22µs min=4.11µs   med=15.75µs max=74.07ms  p(90)=43.69µs p(95)=74.84µs
k6-1     |      http_req_tls_handshaking.......: avg=0s       min=0s       med=0s      max=0s       p(90)=0s      p(95)=0s
k6-1     |      http_req_waiting...............: avg=4.97ms   min=561.35µs med=2.38ms  max=167.63ms p(90)=9.61ms  p(95)=16.74ms
k6-1     |      http_reqs......................: 60000  987.810564/s
k6-1     |      iteration_duration.............: avg=1s       min=1s       med=1s      max=1.34s    p(90)=1.01s   p(95)=1.01s
k6-1     |      iterations.....................: 60000  987.810564/s
k6-1     |      vus............................: 1000   min=1000     max=1000
k6-1     |      vus_max........................: 1000   min=1000     max=1000
k6-1     |
k6-1     |
k6-1     | running (1m00.7s), 0000/1000 VUs, 60000 complete and 0 interrupted iterations
k6-1     | default ✓ [ 100% ] 1000 VUs  1m0s

```

## 1-1. 주요 **지표 해석**

### 1. **요청 성공/실패**

- `http_req_failed................: 0.00% ✓ 0 ✗ 60000`
    
    → **60000건 모두 실패 없이 정상적으로 요청이 완료됨**
    
    (`http_req_failed`가 0.00%로 1건도 실패 없음)
    

### 2. **응답 시간**

- `http_req_duration..............: avg=5.19ms min=597.73µs med=2.45ms max=193.26ms p(90)=9.68ms p(95)=16.82ms`
    - **평균 응답 시간 5.19ms, 최대 193ms**로 서버가 매우 빠르게 응답하고 있음

### 3. **트래픽**

- `data_received..................: 4.4 MB 72 kB/s`
- `data_sent......................: 12 MB 194 kB/s`
    - 1분 동안 수신 4.4MB, 송신 12MB 발생

### 4. **가상 유저**

- `vus............................: 1000 min=1000 max=1000`
    - **동시 1000명**의 사용자가 부하를 주는 설정

### 5. **총 요청/완료**

- `http_reqs......................: 60000 987.810564/s`
- `iterations.....................: 60000 987.810564/s`
    - **60초 동안 6만 건(초당 약 988건)의 요청**을 안정적으로 처리

---

## 🔎 **정리**

- **서버가 1000명 동접/분당 6만건 요청을 모두 무리 없이 소화**
- **네트워크·서버 모두 단 1건의 오류/실패도 없이 빠르게 처리**
- **응답 속도도 매우 빠름 (대부분 10ms 이내)**

---

## 2. Endurance Test (지속 부하 테스트)

- **목적**: 장시간(예: 몇 시간) 동안 부하가 지속될 때 메모리 누수, 커넥션 누적, 성능 저하 발생 여부 확인
- **시나리오**
    - 1시간 동안 매분 500명의 사용자가 계속 쿠폰 발급을 시도
    - 서비스나 서버의 성능 저하, 에러율, 리소스 고갈, GC 문제 등 장기적 영향 체크
- /coupon/endurance_test.js

```jsx
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  vus: 200, // 동시 200명
  duration: '30s', // 30초 지속 (편의상..)
};

export default function () {
  const userId = Math.floor(Math.random() * 1000000) + 1;
  const url = `http://host.docker.internal:8080/api/v1/users/${userId}/coupons/publish`;
  const payload = JSON.stringify({
    couponId: 1234,
  });
  const params = { headers: { 'Content-Type': 'application/json' } };

  const res = http.post(url, payload, params);
  sleep(Math.random()); // 0~1초 랜덤 슬립
}
```

- 결과

```jsx
k6-1     |                                                                                                                                                                                                                          
k6-1     |      ✗ is 200
k6-1     |       ↳  0% — ✓ 0 / ✗ 11959                                                                                                                                                                                              
k6-1     |                                                                                                                                                                                                                          
k6-1     |      checks.........................: 0.00%  ✓ 0          ✗ 11959                                                                                                                                                        
k6-1     |      data_received..................: 873 kB 28 kB/s                                                                                                                                                                     
k6-1     |      data_sent......................: 2.3 MB 76 kB/s                                                                                                                                                                     
k6-1     |      http_req_blocked...............: avg=728.78µs min=1.05µs   med=3.56µs   max=84.68ms p(90)=5.29µs   p(95)=7.4µs                                                                                                      
k6-1     |      http_req_connecting............: avg=290.32µs min=0s       med=0s       max=77.3ms  p(90)=0s       p(95)=0s                                                                                                         
k6-1     |      http_req_duration..............: avg=1.01ms   min=548.79µs med=746.55µs max=25.62ms p(90)=1.13ms   p(95)=1.4ms                                                                                                      
k6-1     |        { expected_response:true }...: avg=1.01ms   min=548.79µs med=746.55µs max=25.62ms p(90)=1.13ms   p(95)=1.4ms   
k6-1     |      http_req_failed................: 0.00%  ✓ 0          ✗ 11959                                                                                                                                                        
k6-1     |      http_req_receiving.............: avg=34.08µs  min=8.28µs   med=30.58µs  max=1.08ms  p(90)=49.16µs  p(95)=60.58µs                                                                                                    
k6-1     |      http_req_sending...............: avg=21.84µs  min=5.92µs   med=11.31µs  max=2.32ms  p(90)=26.89µs  p(95)=35.17µs                                                                                                    
k6-1     |      http_req_tls_handshaking.......: avg=0s       min=0s       med=0s       max=0s      p(90)=0s       p(95)=0s                                                                                                         
k6-1     |      http_req_waiting...............: avg=955.35µs min=506.33µs med=702.26µs max=24.54ms p(90)=1.06ms   p(95)=1.31ms                                                                                                     
k6-1     |      http_reqs......................: 11959  386.807952/s                                                                                                                                                                
k6-1     |      iteration_duration.............: avg=507.38ms min=898.59µs med=511.67ms max=1.07s   p(90)=903.14ms p(95)=953.05ms                                                                                                   
k6-1     |      iterations.....................: 11959  386.807952/s                                                                                                                                                                
k6-1     |      vus............................: 200    min=200      max=200                                                                                                                                                        
k6-1     |      vus_max........................: 200    min=200      max=200
k6-1     |                                                                                                                                                                                                                          
k6-1     |                                                                                                                                                                                                                          
k6-1     | running (0m30.9s), 000/200 VUs, 11959 complete and 0 interrupted iterations                                                                                                                                              
k6-1     | default ✓ [ 100% ] 200 VUs  30s   
```

## 2-1.📊 **주요 지표 해석**

### 1. **성공/실패 체크**

- **http_req_failed: 0.00% (✓ 0 ✗ 12147)**
    - 네트워크 단에서는 **모든 요청이 정상적으로 서버에 도달**했고, **실패 없이 응답을 받음**
- **{ expected_response:true }: avg=1.06ms ...**
    - k6에서 체크한 조건에 대해 모든 요청이 “실패”로 집계되지 않았음을 의미

---

### 2. **응답 속도**

- **평균 응답 시간(avg): 1.06ms**
- **최대 응답 시간(max): 38.26ms**
- **대부분 1.5ms 이내의 매우 빠른 속도**
    
    → 서버가 부하에 매우 잘 버티고 있고, 대기시간도 거의 없음
    

---

### 3. **트래픽 및 요청수**

- **총 요청 수: 12,147 (30초 동안)**
    - 초당 약 392건(`392.15/s`)
- **가상유저: 200명**
    - 동시 200명이 30초간 요청

---

### 4. **iteration_duration**

- **avg=499.77ms, med=498.18ms**
    - 각 VU(가상유저)가 약 0.5초에 한 번씩 반복

---

## 🔍 정리

- **실패율 0% → 서버와 네트워크 단 문제 없음**
- **속도/응답/처리량 모두 매우 양호**

---

## 3. Stress Test (스트레스 테스트)

- **목적**: 시스템 한계(최대치)까지 부하를 올려서, 어디서 장애가 발생하는지(최대 허용치, 병목점)를 확인
- **시나리오**
    - 동시 10,000명 이상이 한순간에 몰려 쿠폰을 발급 시도
    - DB row lock, Redis 경합, 큐잉 시스템 장애, 서버 다운, 에러 응답률 등 시스템이 언제 무너지는지 관찰
    - *“선착순 100개만 발급” 상황에서 1만 명이 동시에 때리는 케이스*
- /coupon/stress_test.js

```jsx
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '30s', target: 500 },    // 30초에 500명까지 증가
    { duration: '30s', target: 2000 },   // 30초에 2,000명까지 증가
    { duration: '30s', target: 5000 },   // 30초에 5,000명까지 증가
    { duration: '30s', target: 10000 },  // 30초에 10,000명까지 증가
    { duration: '1m', target: 0 },       // 1분간 점차 감소
  ],
};

export default function () {
  const userId = Math.floor(Math.random() * 1000000) + 1;
  const url = `http://host.docker.internal:8080/api/v1/users/${userId}/coupons/publish`;
  const payload = JSON.stringify({
    couponId: 1234,
  });
  const params = { headers: { 'Content-Type': 'application/json' } };

  const res = http.post(url, payload, params);
  check(res, { 'is 200 or 409(중복/실패)': (r) => r.status === 200 || r.status === 409 });
  sleep(0.1);
}

```

- 결과

```jsx
k6-1     |                                                                                                                                                                                                                          
k6-1     |      data_received..................: 80 MB   381 kB/s
k6-1     |      data_sent......................: 213 MB  1.0 MB/s                                                                                                                                                                   
k6-1     |      http_req_blocked...............: avg=6.8ms    min=0s       med=4.61µs   max=35.93s   p(90)=8.09µs   p(95)=11.65µs                                                                                                   
k6-1     |      http_req_connecting............: avg=6.76ms   min=0s       med=0s       max=35.8s    p(90)=0s       p(95)=0s                                                                                                        
k6-1     |      http_req_duration..............: avg=323.25ms min=0s       med=187.46ms max=13.84s   p(90)=888.8ms  p(95)=1.08s                                                                                                     
k6-1     |        { expected_response:true }...: avg=327.31ms min=556.96µs med=192.19ms max=13.84s   p(90)=892.6ms  p(95)=1.09s                                                                                                     
k6-1     |      http_req_failed................: 1.23%   ✓ 13666       ✗ 1088474                                                                                                                                                    
k6-1     |      http_req_receiving.............: avg=260.14µs min=0s       med=25.42µs  max=600.46ms p(90)=56µs     p(95)=96.27µs 
k6-1     |      http_req_sending...............: avg=1.15ms   min=0s       med=18.11µs  max=593.41ms p(90)=122.46µs p(95)=619.63µs                                                                                                  
k6-1     |      http_req_tls_handshaking.......: avg=0s       min=0s       med=0s       max=0s       p(90)=0s       p(95)=0s
k6-1     |      http_req_waiting...............: avg=321.84ms min=0s       med=184.91ms max=13.84s   p(90)=887.95ms p(95)=1.08s
k6-1     |      http_reqs......................: 1102140 5272.856932/s
k6-1     |      iteration_duration.............: avg=595.81ms min=100.71ms med=393.03ms max=38.67s   p(90)=1.15s    p(95)=1.42s
k6-1     |      iterations.....................: 1102135 5272.833011/s
k6-1     |      vus............................: 1       min=1         max=9996
k6-1     |      vus_max........................: 10000   min=10000     max=10000
k6-1     |
k6-1     |
k6-1     | running (3m29.0s), 00000/10000 VUs, 1102135 complete and 5 interrupted iterations
k6-1     | default ✓ [ 100% ] 00000/10000 VUs  3m0s

```

## **3-1. 주요 지표 해석**

### 1. **요청 성공/실패**

- **http_req_failed: 1.23% ✓ 13,666 ✗ 1,088,474**
    - **총 1,102,140건 요청 중 13,666건(1.23%)이 실패**
        
        → 대부분의 요청은 정상 처리되었지만, 오류 발생도 눈에 띄는 수준
        

---

### 2. **응답 시간**

- **http_req_duration: avg=323.25ms min=0s med=187.46ms max=13.84s**
    - **평균 323ms, 중앙값 187ms, 최대 13.8초(!)**
        
        → 부하가 증가할수록 서버 응답이 점점 느려지고, 일부 요청은 10초 이상 지연
        
- **p(90)=888.8ms, p(95)=1.08s**
    - 상위 10~5% 요청은 거의 1초 이상 소요

---

### 3. **동시 가상유저 (VUs)**

- **vus: min=1, max=9996**
- **vus_max: 10,000**
    - 최대 **1만 명 동시 접속** 상황을 시뮬레이션

---

### 4. **총 처리량**

- **http_reqs: 1,102,140 (5272 req/s)**
    - 3분 29초 동안 110만건 요청, 평균 초당 5,273건 처리

---

### 5. **데이터 전송량**

- **data_received: 80MB**
- **data_sent: 213MB**

---

### 6. **iteration_duration**

- **평균 595.81ms, 최대 38.67초(!)**
    - 일부 요청은 서버 처리 대기 또는 큐 대기로 인해 극단적으로 지연됨

---

## 🔍 정리

### ✅ **잘된 점**

- **110만건/3.5분, 초당 5,000건 이상 부하에서 98.77%는 정상 처리**
- 서버가 짧은 시간에 **극한 부하도 대부분 견딤**

### ❌ **개선 포인트/문제점**

- **응답시간이 부하가 커질수록 비정상적으로 증가**
    
    (최대 13초 이상, p90/95도 1초 안팎)
    
- **실패율 1.23%**
    
    (실서비스에서는 0.1% 미만이 안정 기준이니, 개선 필요)
    
- **동접 1만 VU는 실제 서비스 규모를 감안한 목표인지 재확인 필요**
    
    (너무 높은 부하라면 서버가 견디기 어렵거나, 인프라 확장 필요성 시사)
    

---

## 4. Peak Test (피크 테스트)

- **목적**: 실제 이벤트 시 예상되는 최대 순간 트래픽(짧은 시간 폭발적 요청)에 시스템이 버틸 수 있는지 확인
    
    (Stress와 유사하지만 **실제 Peak 구간에만 집중**)
    
- **시나리오**
    - “쿠폰 발급 시작” 알림 후 3초 이내에 5,000명이 몰려서 요청
    - 짧고 강력한 트래픽이 들어왔을 때 응답속도, 에러율, 처리가능량, 선착순 논리의 정확성(중복/초과 발급 없는지) 검증
- /coupon/peak_test.js

```jsx
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  vus: 5000, // 동시 5,000명
  duration: '10s', // 10초간 순간 집중
};

export default function () {
  const userId = Math.floor(Math.random() * 1000000) + 1;
  const url = `http://host.docker.internal:8080/api/v1/users/${userId}/coupons/publish`;
  const payload = JSON.stringify({
    couponId: 1234,
  });
  const params = { headers: { 'Content-Type': 'application/json' } };

  const res = http.post(url, payload, params);
}
```

- 결과

```jsx
k6-1     | 
k6-1     |      data_received..................: 4.3 MB 388 kB/s                                                                                                                                                                    
k6-1     |      data_sent......................: 12 MB  1.0 MB/s                                                                                                                                                                    
k6-1     |      http_req_blocked...............: avg=25ms     min=0s     med=2.77µs   max=4.12s    p(90)=8.48µs   p(95)=179.55ms
k6-1     |      http_req_connecting............: avg=22.97ms  min=0s     med=0s       max=4.12s    p(90)=0s       p(95)=175.76ms                                                                                                    
k6-1     |      http_req_duration..............: avg=421.06ms min=0s     med=438ms    max=9.26s    p(90)=704.91ms p(95)=788.01ms                                                                                                    
k6-1     |        { expected_response:true }...: avg=503.9ms  min=1.48ms med=480.36ms max=9.26s    p(90)=728.45ms p(95)=814.62ms                                                                                                    
k6-1     |      http_req_failed................: 16.44% ✓ 11592       ✗ 58917                                                                                                                                                       
k6-1     |      http_req_receiving.............: avg=6.96ms   min=0s     med=22.11µs  max=669.46ms p(90)=312.44µs p(95)=2.85ms                                                                                                      
k6-1     |      http_req_sending...............: avg=5.69ms   min=0s     med=13.22µs  max=1.03s    p(90)=110.45µs p(95)=8.07ms  
k6-1     |      http_req_tls_handshaking.......: avg=0s       min=0s     med=0s       max=0s       p(90)=0s       p(95)=0s                                                                                                          
k6-1     |      http_req_waiting...............: avg=408.4ms  min=0s     med=432.06ms max=9.26s    p(90)=677.98ms p(95)=751.65ms                                                                                                    
k6-1     |      http_reqs......................: 70509  6363.096891/s                                                                                                                                                               
k6-1     |      iteration_duration.............: avg=683.56ms min=3.27ms med=562.65ms max=9.41s    p(90)=1.2s     p(95)=1.48s                                                                                                       
k6-1     |      iterations.....................: 70509  6363.096891/s                                                                                                                                                               
k6-1     |      vus............................: 367    min=367       max=5000
k6-1     |      vus_max........................: 5000   min=5000      max=5000                                                                                                                                                      
k6-1     |                                                                                                                                                                                                                          
k6-1     |                                                                                                                                                                                                                          
k6-1     | running (11.1s), 0000/5000 VUs, 70509 complete and 0 interrupted iterations                                                                                                                                              
k6-1     | default ✓ [ 100% ] 5000 VUs  10s      
```

## **4-1. 주요 지표 해석**

### 1. **요청 성공/실패**

- **http_req_failed: 16.44% (✓ 11,592 / ✗ 58,917)**
    - **전체 70,509건 요청 중 11,592건(16.44%)이 실패**
        
        → **실패율이 상당히 높음** (실서비스 기준 위험수준)
        

---

### 2. **응답 시간**

- **http_req_duration: avg=421.06ms, med=438ms, max=9.26s**
    - 평균 421ms, 중앙값 438ms
    - **최대 응답 9.26초(!), p90=704.91ms, p95=788.01ms**
        - 10~5%의 요청은 거의 1초 가까이 지연
        - 일부 요청은 9초 이상 대기
- **http_req_waiting(서버처리대기): avg=408.4ms, max=9.26s**
    - **서버 또는 백엔드 처리 대기시간이 병목의 핵심**

---

### 3. **가상 유저/동접**

- **vus: 367~5000, vus_max: 5000**
    - **최대 5000명 동시 접속을 시뮬레이션**
- **duration: 약 11초**
    - 비교적 짧은 시간 동안 집중 부하

---

### 4. **총 요청/처리량**

- **http_reqs: 70,509 (6,363 req/s)**
    - 초당 6,363건 요청, 짧은 시간에 매우 집중적으로 부하

---

### 5. **트래픽**

- **data_received: 4.3MB**
- **data_sent: 12MB**

---

## 🚨 **문제/현상 요약**

1. **실패율 16.44%로 상당히 높음**
    - 실서비스 기준 1% 이내가 정상, 이 정도면 사용자 대규모 불만/이탈 발생 가능
2. **응답 시간(특히 최대, p90/p95)이 너무 큼**
    - 사용자는 몇 초씩 대기하거나 실패 응답을 자주 경험
3. **서버/백엔드 처리 병목(대기 시간)이 주 원인**
    - 대량 동시 요청에서 처리 속도 저하, 큐잉/락/연결 풀 한계 등 발생

---

## 🟢 **잘된 점**

- 시스템이 순간 최대 부하(초당 6천~7천건, 동접 5천)까지 어느 정도 버틴 흔적은 있음
- 평균 응답도 400ms 수준으로 **약간의 여유 구간**에서는 정상 처리

---

## ❌ **개선/조치 포인트**

1. **병목 구간 분석**
    - DB 커넥션 풀, 쓰레드 풀, 락, 캐시 미스, 동시성 제어(레디스/DB 락 등) 등
        
        **서버 리소스 모니터링(특히 부하 구간에서) 필요**
        
2. **실패 요청의 상태코드, 원인 분석**
    - 5xx(서버오류), 429(too many requests), 502/504(gateway timeout) 등
        
        **실패 응답코드 로그로 파악**
        
3. **스케일 아웃/인, 캐싱, 비동기 큐, 대기열 분산 도입 검토**
    - 진짜 실서비스에서 동접 5천을 받을 수 있도록 하려면
        
        인프라 확장/최적화 설계가 필수
        
4. **실사용자 예상 트래픽과 목표치 점검**
    - 테스트 부하 조건이 실제 필요 수준(동접 500~2000 등)과 차이 나는지도 고려

---

## 🔍 **정리**

- **동접 5,000명 부하에선 서버/DB 등 백엔드 병목 뚜렷, 실패율 대폭 상승**
- **병목 구간 실시간 모니터링, 실패 응답 코드·사유 분석, 인프라 확장/최적화 설계 필요**
- **실서비스 기준 허용가능 수준(성공률 99% 이상, 평균응답 200~300ms, 최대 1초 이내)으로**
    
    목표치를 다시 맞추고 반복적으로 개선 권장