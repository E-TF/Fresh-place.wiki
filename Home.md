## 01. 프로젝트 개요
 + 신선식품 전문 e 커머스 웹 구현  

## 02. 사용 기술 및 환경
### Java11, Spring Boot, MySQL, Redis, JPA, Jenkins, Docker, Ngrinder, React(Node v18.14.1), Post man(10v)
![사용기술및환경](https://github.com/E-TF/Fresh-place/assets/80368511/51057063-0eec-48e3-9dde-db351ed58307)
 + java 11
   + LTS 버전
 + Spring Boot 2.6.5
   + 최종 릴리즈 버전
   + 라이브러리 관리 자동화
   + 테스트 환경과 내장 Tomcat
 + MySQL 8.0.27
   + 오픈 소스 라이센스이므로 무료
   + 널리 알려진 표준 SQL 형식 사용
   + 유연한 테이블 구조
 + Redis 
   + NoSQL, 유연한 데이터 구조
   + 캐시 서버의 목적으로 분산환경에 유리함 
 + Spring Data JPA
   +  1차캐시, 쓰기지연, 변경감지, 지연로딩 등 성능상 이점
   +  컴파일 타임에 오류 확인
   +  DB에 종속적이지 않고 엔티티로 관리되므로 객체지향적인 설계 가능
 + Jenkins
   + 오픈소스이기 때문에 무료임.
   + 자동화 테스트 
 + Docker
   + 컨테이너 기반의 배포 환경
 + Postman use url
   + ![test url](https://github.com/E-TF/Fresh-place/assets/80368511/edec96e3-0029-4f05-9693-0c18f78818c4)

## 03. 주요기능
 + 토큰 기반 인증방식 
   + https://github.com/E-TF/Fresh-place/wiki/01.-Token-Authentication
 + 카테고리를 통한 식자재 분류 및 관리
 + 식자재 검색을 통한 빠른 상품찾기
 + 장바구니를 통한 편리한 장보기
 + 상품이미지 썸네일 생성
 + 등급 별 할인혜택
 + 결제 api 를 통한 주문
 + 구매 상품 내역 조회

## 04. 서버 구조
 + ![deploy@1 25x](https://github.com/E-TF/Fresh-place/assets/80368511/3e73da4d-7a99-4dbe-8738-84f641257135)
