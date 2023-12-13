- 프로젝트에서는 다수의 멤버가 다수의 팀에서 팀원이 될 수 있어야 했다. Member와 Team은 N : M이다.  
  
- 그런데 프로젝트에서는 H2 - 즉, 관계형 데이터베이스를 사용하고 있다. N:M 관계 , 다대다 관계 - 관계형 데이터베이스에서는 정규화된 테이블 2개를 다대다 관계를 표현할 수 없다. 따라서 두 테이블 사이에 중간 테이블을 두어 관계를 풀고, JPA에서는 이를 위해 @ManyToMany 어노테이션을 제공한다.  
  
- 하지만 실무에서는 @ManyToMany를 안 쓰는 것이 좋다. 이 이야기는 조금 있다가 하기로 하고…  
  
- 따라서 연결 테이블을 추가해서 1:N, N:1 관계로 풀어내야 한다. **사실상 연결 테이블을 엔티티로 승격**시킨다.
    - 여기서 혼란스러운 것은 연결테이블이 1인지, N인지 정말 헛갈린다는 것. 연결 테이블은 N쪽이다.
  
    - 예를 들어 온라인 쇼핑몰에서 회원과 상품
        - 회원은 여러 종류의 상품을 주문할 수 있다 - 단일 상품은 다수의 회원에 의해 주문될 수 있다.
        - 회원 : 상품 = N : M 이어서 “주문”이라는 연결테이블 추가 ⇒ 회원 - ***주문*** - 상품
        - 회원 : 주문  = 1 : N - 회원 1명이 여러 개의 주문을 할 수 있다.
        - 주문 : 상품 = M : 1 - 상품 1품목이 여러 주문에 담겨 있을 수 있다.
  
    - 이 때 연결 테이블용 엔티티를 추가하기 위해 사용되는 @OneToMany, @ManyToOne 을 사용한다.
  
---
  
그런데 연관관계의 주인에 대한 개념이 혼란스러웠다. 처음 배웠을 때도 혼란스러웠고, 프로젝트에서 연결 테이블을 설정할 때도 혼란스러웠다. 그래서 구글링, AI를 돌려보고 의심을 품었던 부분을 정리해서 인프런 - 김영한님 강의에 질문을 올렸는데 김영한님이 답을 주셨다. ([[https://www.inflearn.com/questions/1069448/연관관계의-주인-답변을-부탁드립니다](https://www.inflearn.com/questions/1069448/%EC%97%B0%EA%B4%80%EA%B4%80%EA%B3%84%EC%9D%98-%EC%A3%BC%EC%9D%B8-%EB%8B%B5%EB%B3%80%EC%9D%84-%EB%B6%80%ED%83%81%EB%93%9C%EB%A6%BD%EB%8B%88%EB%8B%A4)](https://www.inflearn.com/questions/1069448/%EC%97%B0%EA%B4%80%EA%B4%80%EA%B3%84%EC%9D%98-%EC%A3%BC%EC%9D%B8-%EB%8B%B5%EB%B3%80%EC%9D%84-%EB%B6%80%ED%83%81%EB%93%9C%EB%A6%BD%EB%8B%88%EB%8B%A4))
  
답변이 아주 명쾌했기에 그대로 옮겨보겠다.
  
1. 연관관계의 주인이 N:1에서 N쪽이라면 @ManyToOne에 mappedBy를 설정하든, 설정하지 않든 상관 없이 N쪽이 주인이다.  
  - **> @ManyToOne에는 mappedBy 옵션 자체가 없습니다.**  
  
2. 반대로 연관관계의 주인이 1쪽이라면 @OneToMany에 반드시 mappedBy를 설정해야 한다.  
  - **> mappedBy를 설정하는 순간 연관관계의 주인이 아니게 됩니다. 연관관계의 주인은 mappedBy를 설정하지 않습니다.**  
  
3. 스프링은 개발자가 어떠한 시나리오를 개발자가 가지고 있는지는 알 수 없기 때문에 @ManyToOne, @OneToMany, 및 mappedBy를 어떻게 사용하느냐에 따라 연관관계의 주인이 결정된다.  
  - **> mappedBy는 연관관계의 주인이 아닌 반대쪽(읽기만 하는 쪽)에 설정하는 옵션입니다.**  
  
---
  
이 답변을 기준으로 다시 김영한님 인강에서 관련 부분, 구글링을 통한 블로그 포스트 등을 확인하였고 연결테이블 추가할 때 발생하는 연관관계의 주인에 대한 내용을 아래와 같이 나름 최대한 간단히 ~ 정리해보았다.
  
- 스프링 JPA에서의 N:1 관계에서 연관관계의 주인은
    - 실제 데이터베이스 테이블에서 외래 키(Foreign Key)를 관리
    - JPA에서 변경 사항을 추적하고 관리
    - 연관 관계의 주인은 연관 관계를 갖는 두 객체 사이에서 조회, 저장, 수정, 삭제를 할 수 있지만 / 연관 관계의 주인이 아니면 조회만 가능
  
- 아니 그러면… N이 주인이야? 1이 주인이야?
    - N이 주인이다!
    - 위에서 예로 든 온라인 쇼핑몰에서 회원과 상품에서 중간에 둔 연결 테이블인 [주문]이 “회원”과의 관계에서도, “상품”과의 관계에서도 N에 해당하여 연관관계의 주인이 된다.
    1. 쇼핑몰에서는 주문된 상품에 대해서 '누가' 주문했는지를 알아야 한다.
    2. 주문한 사람을 알아야 상품이 준비되었을 때 주문한 사람에게 상품이 준비되었음을 알릴 수 있다.
    3. 즉, [주문] 테이블이 [고객]의 '고객 ID'에 대한 column을 가지고 있으면 위 1,2번이 가능해진다.
  
- 그렇다면 연관관계의 주인이 @ManyToOne, 주인이 아니면 @OneToMany만 붙이면 되는가? `mappedBy` 속성으로 명확히 구분해 준다.
    - 주인이 아니면 `mappedBy 속성`을 사용해서 속성의 값으로 연관관계의 주인을 지정
    - 주인은 `mappedBy 속성`을 사용하지 않는다. 연관관계의 주인은 테이블에 외래 키가 있는 곳으로 정해야 한다.
  
---
  
- 실제 프로젝트의 Team, TeamSetting 엔티티의 코드를 살펴보면 (코드에서 설명에 불필요한 부분은 생략)
    - Team과의 연관관계 & Member와 연관관계의 주인이 되는 TeamSetting은 테이블에 외래키 가지고 있다 - Team, Member의 primary key인 team_id, member_id의 column을 join하였다.
        
        ```java
        // ...
        @Getter
        @Entity
        @NoArgsConstructor
        public class TeamSetting extends BaseEntity {
        
        // ...
        
            @ManyToOne(cascade = CascadeType.ALL)
            @JoinColumn(name = "team_id")
            private Team team;
        
            @ManyToOne(cascade = CascadeType.ALL)
            @JoinColumn(name = "member_id")
            private Member member;
        
        // ...
        
        }
        ```
        
    
    - 이제 연관관계의 주인이 아닌 Member, Team 엔티티를 살펴보자
        
        ```java
        //...
        @Getter
        @Entity
        @NoArgsConstructor
        public class Member extends BaseEntity {
        
        // ...
        
            @OneToMany(mappedBy = "member")
            private List<TeamSetting> teamSettingList;
        }
        ```
        
        ```java
        // ...
        @Getter
        @Entity
        @NoArgsConstructor
        public class Team extends BaseEntity {
        
        // ...
        
            @OneToMany(mappedBy = "team")
            private List<TeamSetting> teamSettingList;
        
        }
        ```
        
        - 연관관계의 주인이 teamSetting인데 mappedBy에 설정된 값은 각각 member, team인 것이 … 나는 처음에는 이해되지 않았다.
        - 그런데 mappedBy의 뜻을 “나는 내 연관관계의 주인의 [~~~] 필드에 해당해!”로 해석한다면 이해가 어렵지 않다. “나 member, team은 연관관계의 주인인 teamSetting의 member 필드, team 필드에 해당돼!”라고 이해해야 한다.
        - 즉, mappedBy 속성에 들어올 이름은, **연관관계 주인의 해당 속성의 필드명과 일치**해야 한다!
    
  
---
  
JPA는 다대다 관계를 위한 @ManyToMany 어노테이션을 제공한다. 하지만 이는 안 쓰는 것이 좋고 실무에서도 거의 사용되지 않는다고 한다. 그 이유는
  
- 중간 테이블을 생성해주긴 하지만 명시적으로 드러나지 않아서 자기도 모르는 복잡한 조인 쿼리가 발생하는 경우가 생길 수 있다.
- 개연결 테이블이 단순히 연결만 하고 끝나지 않는다. 조인 테이블 자체에 추가 데이터가 많이 들어갈 수 있다. 하지만 매핑 정보만 넣을 수 있고 추가 정보는 삽입 자체가 불가능하다.
  