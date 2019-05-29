# Performance

## 1. Metrics
* ### First Contentful Paint
  브라우저가 DOM의 첫번째 비트를 렌더링 할 때까지의 시간

* ### First Meaningful Paint
  브라우저가 "의미있는" 컨텐츠를 화면에 보여주기까지의 시간 (사용자가 페이지의 컨텐츠가 보인다고 느끼는 시간)

* ### First CPU Idle
  페이지가 사용자와 최소한의 상호작용이 가능한 시점까지를 측정

* ### Time to Interactive
  모든 구성요소가 모두 로드되고(레이아웃이 안정되고, 주요 글꼴이 보이고), 메인 스레드가 사용자 입력을 처리하기에 충분한 시점.

* ### Speed Index
  페이지의 콘텐츠가 얼마나 빠르게 시각적으로 채워지는지(스크롤을 내리지 않고) 보여주는 페이지 로드 성능 지표

* ### Estimated Input Latency
  사용자의 입력에 반응하는 하는 시간

## 2. Opportunities
### Eliminate render-blocking resources
### Defer offscreen images
### Serve images in next-gen formats
### Properly size images
### Remove unused CSS
### Efficiently encode images
### Minify JavaScript
### Preconnect to required origins
### Minify CSS
