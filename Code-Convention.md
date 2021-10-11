BC 는 하나의 모듈로 분리

Aggregate 는 하나의 패키지

BC 간의 통신은 API 등으로

Event 는 Spring 에서 제공하는 것으로 사용 (ApplicationEventPublisher)

kotlin + spring data jdbc


front 는 모듈을 하나 새로

테스트는 h2
로컬은 dev

환경은 local / test / real
db 는 h2(test) / real(local/real)

패키지 구조 - 기본틀은 yobi

인증은  
user 모듈에서 로그인하고 정보를 쿠키에 담고  
article 같은 모듈에서 쿠키에 있는걸 user 에 요청