# Performance

## Metrics
### First Contentful Paint
* 브라우저가 DOM의 첫번째 비트를 렌더링 할 때까지의 시간
###### 어떻게 줄일 것인가
리소스 다운로드 시간을 줄이거나, 브라우저에서 DOM 콘텐츠 렌더링을 차단하는 작업을 줄인다.
* Minimize the number of render-blocking external CSS & Script
* Use HTTP Caching
* Minify and compress text-based assets to speed up their download time.
* Optimize Javascript bootup and reduce JS payloads

### Speed Index
### Time to Interactive
### First Meaningful Paint
### First CPU Idle
### Estimated Input Latency

## Opportunities
### Eliminate render-blocking resources
### Defer offscreen images
### Serve images in next-gen formats
### Properly size images
### Remove unused CSS
### Efficiently encode images
### Minify JavaScript
### Preconnect to required origins
### Minify CSS
