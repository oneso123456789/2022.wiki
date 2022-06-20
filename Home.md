# 스프링의 3대 요소 
IOC/DI를 묶어서도 많이 정리하지만 따로 했음

## 스프링 ioc(inversion of control):
간단히 말해서 객체의 제어권(빈의 생성과 관계설정, 사용, 제거등의 작업)이 개발자(코드)에서
스프링 컨테이너(IoC 컨테이너)로 넘어간것을 말함

장점은 개발자의 부담이 줄어서 핵심 로직에 집중할수있다는점임

## 스프링 DI(Dependency Injection):
의존적인 객체를 직접 생성하거나 제어하는게 아니라, 필요한 객체를 외부에서 밀어 넣는방식

사용시 모듈 간의 결합도가 낮아지고 유연성이 높아져서 유연한 구조를 가질수있음

## 스프링 PSA (Portable Service Abstraction):
일관성 있는 서비스 추상화
대표적으로 JDBC가 존재함 
어떠한 DB를 사용하더라도 공통된 방식으로 코드 작성


## Spring AOP (Aspect - Oriented Programming):

(스프링에선 특별한 경우를 제외하면 MVC 웹기준 
Web 레이어, Business 레이어, Data 레이어)
 
AOP를 사용하여 로깅,트랜잭션 관리, 시큐리티 에서의 적용 등 AspectJ와 같이 완벽하게 구현된
AOP와 통합하여 사용 가능함


## 출처
코드로 배우는 스프링 웹 프로젝트
https://steady-coding.tistory.com/600#
https://guy-who-writes-sourcecode.tistory.com/40





요즘 느끼는 건대 알고리즘 능력을 키우는게 책에서 웹 로직 공부보다 더 중요한거 같음   
코딩 테스트 문제 연습 백준 or 코드업   
협업 프로그램 노션 or 슬랙 숙지   

github를 이용해서 최대한 코드 리뷰를 해주려고 노력하고 받으려고 노력하자  

문제를 해결할때 상황마다 적합한 방법은 있지만 틀린 방법은 없다   

