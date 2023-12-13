일단 TeamSetting 엔티티가 왜 필요했고 어떻게 설정했는지 알기 위해서는 [https://github.com/upqnu/prj_uc/wiki/member,%20team%20%EC%9D%98%20%EB%8B%A4%EB%8C%80%EB%8B%A4%20%EA%B4%80%EA%B3%84%20(1)%20teamSetting%20%EC%97%B0%EA%B2%B0%ED%85%8C%EC%9D%B4%EB%B8%94%EB%A1%9C%20%ED%92%80%EC%96%B4%EB%B3%B4%EA%B8%B0](https://github.com/upqnu/prj_uc/wiki/member,%20team%20%EC%9D%98%20%EB%8B%A4%EB%8C%80%EB%8B%A4%20%EA%B4%80%EA%B3%84%20(1)%20teamSetting%20%EC%97%B0%EA%B2%B0%ED%85%8C%EC%9D%B4%EB%B8%94%EB%A1%9C%20%ED%92%80%EC%96%B4%EB%B3%B4%EA%B8%B0) 를 먼저 읽기를 추천한다.
  
---
  
- 프로젝트에서 구현해야 하는 상황은 프로젝트를 위해 팀을 생성한 사용자(팀장)가 다른 사용자를 팀원으로 초대하는 기능이다.
  
- 참여했던 프로젝트에서 ‘초대’ 기능을 구현한 경험이 없어서~ 구글링의 도움을 받아보았다. 여러 경우에 Invitation 테이블을 만들고 엔티티를 만들어 구현하였다. 그래서 검색 결과 중 하나를 따라하려고 했는데~ 머릿 속에 스친 생각이 있었다.
  
> **“초대장 자체는 별 쓸모가 없는데?”**
> 
  
- 초대를 하는 행위, 초대에 대한 승락 또는 거절 … 모두 1회성의 행위였다. 이를 위해 Invitation 테이블을 만든다는 것은 DB가 조금 아깝게 느껴졌다. (그렇다… 청첩장, 초대장에 공들여봤자 “정성을 들였네”라는 칭찬만을 얻을 뿐, 초대장들은 종이로 분리수거되는 운명인 것이다…)
  
---
  
- 하지만 여기까지만 생각이 들고, 생각에 진전이 없었다. 그래서 ERD 구조를 계속 바꿔보고, 엔티티에 대한 코드도 바꿔보다가 … 기적적으로 이런 생각이 들었다.
  
> ‘초대장’이 아닌 ‘**초대와 관련된 상태**’를 저장하는 것이 낫지 않을까?
> 
  
- (머리 속에 윗 문장과 동일하게 생각이 든 건… 사실 아니다. 뭔가 머리에 떠오른 것들을 코드로 구현하다가… 시간이 며칠 흐른 뒤에 위와 같은 말로 정리된 것이다)
  
---
  
구현하고 있는 프로젝트의 제한사항 중 하나는 
  
- 팀(team)을 생성한 사람만이 해당 팀의 팀장이 될 수 있고
- 팀장 만이 다른 사용자를 초대할 수 있다
  
는 것이었다. 이 내용을 어떻게 코드로 구현할 지도 사실 좀 막막했다.
  
그러다가 member : team = N : M 관계를 풀기 위해 생성하려고 한 연결 테이블(엔티티) - TeamSetting을 어떻게든 이용해 봐야겠다는 생각이 들었다. 그런데 어떻게 이용하지? 구글링에서도 해답을 찾지 못하고 고민의 몇 시간이 흘러가고 있었다…
  
---
  
간절하면 기적이 생긴다고 했던가? 이런 생각이 들기 시작했다.
  
- 팀장 = 해당 팀에서 유일하게 팀원을 초대할 수 있는 상태 (Inviting)
- 초대를 받은 사용자 = 초대장을 받았지만 아직 팀원은 아니다 (Received)
- 초대를 승락한 사용자 = 이제 팀원이 되었다 (Accepted)
- 초대를 거절한 사용자 = 어쨌든 팀원은 아니다 (Refused)
  
이 정도 생각이 드니까 위 4가지 상태를 enum 타입의 필드로 TeamSetting 엔티티에 설정한다는 것까지 생각은 뻗어났다. 그런데…
  
이 정도로 충분한가? ~ 에 대한 고민이 필요했다. 살짝 고민 후, 이렇게 설정하고 Invitation 테이블은 없어도 되겠다고 판단했다. 그 이유는
  
- 이 프로젝트는 REST API로 구현하기로 한 프로젝트인데
- teamSetting에 위와 같이 4개의 상태에 설정한 후, 팀으로의 초대와 관련된 비즈니스 로직을 구현하게 되면
- 클라이언트에서는 teamSetting에서의 4가지 상태에 따라 초대 관련 기능에 대한 권한 확인이 가능하기 때문이다.
  
---
  
예를 들어 설명해보겠다.
  
1. memberId = 6번 사용자가 team을 생성했다. 그 사람은 이제 teamId = 3번 팀의 팀장이 된다. 팀장이 되면서 teamSetting 객체도 생성된다 (teamSettingId = 3번이라고 가정하자). teamSetting 객체는 아래 정보를 포함한다.
    
    ```json
    {
    	teamSettingId : 3,
    	teamId : 3,
    	memberId : 6,
    	InviteStatus : INVITING
    }
    ```
    
2. memberId = 6번 사용자가 이 서비스에서 자기가 생성한 teamId = 3번 팀을 둘러볼 때, 클라이언트는 이 사용자가 팀장인 것을 알고는 “3번 팀에 팀원을 초대할까요?”라고 묻는다. 팀장은 다른 사용자를 검색해서 3명을 팀원으로 초대한다.
  
    - 다른 사용자 검색은 클라이언트(프런트엔드)에서 구현하고, 검색한 사용자를 초대할 때 해당 사용자의 memberId를 활용하여 초대를 한다. memberId가 7,8,9번인 사용자 세 명에게 초대했다고 가정.
  
    - 초대 기능이 구현된 순간, 위 1번에서 생성한 teamId =3번의 teamSetting 테이블에 3개의 객체가 추가된다. 아직 7,8,9번의 status는 Received (초대장을 받기만 한 상태)이다.
      
    ```json
    {
    	teamSettingId : 4,
    	teamId : 3,
    	memberId : 7, // id = 8,9번 사용자도 마찬가지
    	InviteStatus : RECEIVED
    }
    ```
    
3. memberId 7,8,9번인 사용자가 서비스에 로그인하니 teamId = 3번 팀으로부터 초대를 받았음을 확인했다. 7,8,9번은 각각 초대를 수락, 초대를 거절, 초대를 일단 무시했다.
  
    - 그 결과
        
        ```json
        {
            teamSettingId : 4,
            teamId : 3,
            memberId : 7,
            InviteStatus : ACCEPTED // 초대 수락 시, RECEIVED -> ACCEPTED로 변함
        }
        ```
          
        ```json
        {
            teamSettingId : 5,
            teamId : 3,
            memberId : 8,
            InviteStatus : REFUSED // 초대 거절 시, RECEIVED -> REFUSED로 변함
        }
        ```
          
        ```json
        {
            teamSettingId : 6,
            teamId : 3,
            memberId : 9,
            InviteStatus : RECEIVED // 초대에 대한 어떠한 행동도 하지 않아 RECEIVED 유지
        }
        ```
        
4. 팀장이 teamId = 3번팀에 대해 누가 팀원이 되었는지 살펴보았다. 그 결과 memberId = 7번 사용자만이 초대를 수락하여 팀원이 되었음을 알 수 있었다.
  
---
  
- 이와 같이 서비스를 구현하기 위해 만든 TeamSetting 엔티티는 아래와 같다.
    
    ```java
    @ToString(exclude = "member")
    @Getter
    @Entity
    @NoArgsConstructor
    public class TeamSetting extends BaseEntity {
    
        @Id
        @GeneratedValue(strategy = GenerationType.IDENTITY)
        @Column(name = "team_setting_id")
        private Long id;
    
        @JsonBackReference
        @ManyToOne(cascade = CascadeType.ALL)
        @JoinColumn(name = "team_id")
        private Team team;
    
        @JsonBackReference
        @ManyToOne(cascade = CascadeType.ALL)
        @JoinColumn(name = "member_id")
        private Member member;
    
        @Setter
        @Enumerated(EnumType.STRING)
        private InviteStatus inviteStatus;
    
        @Builder
        public TeamSetting(Team team, Member member, InviteStatus inviteStatus) {
            this.team = team;
            this.member = member;
            this.inviteStatus = inviteStatus;
        }
    
    }
    ```
      
    InviteStatus는 아래와 같다.
      
    ```java
    @Getter
    public enum InviteStatus {
    
        INVITING("Team_Leader"),
        RECEIVED("초대 수신"),
        ACCEPTED("Team_Mate"),
        REFUSED("초대 거절");
    
        private final String status;
    
        InviteStatus(String status) {
            this.status = status;
        }
    }
    ```
    
  
!