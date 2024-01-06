이 TIL 내용 중 계속 반복되는 TeamSetting 엔티티는 사실 N:M 양방향 참조관계인 Member, Team 엔티티(테이블)의 연결테이블이다. 더 자세한 내용이 궁금하면 [아래를 클릭](https://github.com/upqnu/prj_uc/wiki/member,%20team%20%EC%9D%98%20%EB%8B%A4%EB%8C%80%EB%8B%A4%20%EA%B4%80%EA%B3%84%20(1)%20teamSetting%20%EC%97%B0%EA%B2%B0%ED%85%8C%EC%9D%B4%EB%B8%94%EB%A1%9C%20%ED%92%80%EC%96%B4%EB%B3%B4%EA%B8%B0)

---

팀 정보를 조회하는 비즈니스 로직을 구현한 아래 getTeam 메서드를 실행하면 순환 참조 오류가 발생한다.  
  
<details>
<summary>getTeam 메서드</summary>

```java
@Transactional
public TeamSetting getTeam(Long teamId) {

    // 해당 team이 존재하는지 확인
    TeamSetting existsTeam = teamSettingRepository.findById(teamId)
            .orElseThrow(() -> new EntityNotFoundException("팀을 찾을 수 없습니다."));

    System.out.println("흐어! " + String.valueOf(existsTeam));

    // 해당 team의 팀장 또는 팀원만 팀구성(teamSetting) 확인이 가능
    String memberName = tokenProvider.getMemberNameFromToken();
    Member teamMember = memberRepository.findByName(memberName)
            .orElseThrow(() -> new EntityNotFoundException(memberName + "님의 정보가 존재하지 않습니다."));

    List<TeamSetting> teamSettingsOfMember = null;
    try {
        teamSettingsOfMember = teamSettingRepository.findByMember(teamMember);
    } catch (EntityNotFoundException e) {
        System.out.println("팀 구성 정보를 찾을 수 없습니다.");
    }

    System.out.println("으아! " + Arrays.toString(new List[]{teamSettingsOfMember}));

    for (TeamSetting teamSetting : teamSettingsOfMember) {
        if (!teamSetting.equals(existsTeam)) {
            continue;
        }

        if (teamSetting.getInviteStatus() == InviteStatus.RECEIVED
                || teamSetting.getInviteStatus() == InviteStatus.REFUSED ) {
            throw new EntityNotFoundException("팀을 조회할 권한이 없습니다.");
        }

        return teamSetting;
    }

    return null;
}
```

</details>
<br>
  
에러 메시지는 아래와 같다.

```plain
2023-11-20T14:05:27.081+09:00  WARN 16042 --- [nio-8080-exec-3] .w.s.m.s.DefaultHandlerExceptionResolver : Failure while trying to resolve exception [org.springframework.http.converter.HttpMessageNotWritableException]

java.lang.IllegalStateException: Cannot call sendError() after the response has been committed

2023-11-20T14:05:27.085+09:00 ERROR 16042 --- [nio-8080-exec-3] o.a.c.c.C.[.[.[/].[dispatcherServlet]    : Servlet.service() for servlet [dispatcherServlet] in context with path [] threw exception [Request processing failed: org.springframework.http.converter.HttpMessageNotWritableException: Could not write JSON: Infinite recursion (StackOverflowError)] with root cause

java.lang.StackOverflowError: null
```
  
위 메서드에는 2군데 로그가 있고. 2곳의 로그는 모두 출력이 된다. 차례대로 다음과 같다:  
  
```plain
`흐어! pp.rsmmm.domain.teamsetting.entity.TeamSetting@4281f470`

`으아! [[pp.rsmmm.domain.teamsetting.entity.TeamSetting@4281f470, pp.rsmmm.domain.teamsetting.entity.TeamSetting@3c89eaf2]]`
```
  
따라서 2개의 로그 아래에 위차한 for문의 내부에서 에러를 내는 것으로 추정할 수 있다. 사싷 getTeam 메서드의 목적은 여러 개일 수 있는 teamSettingsOfMember 중에서 existsTeam가 포함되어 있으면 for문 내부를 수행하는 것이다.
  
---
  
### 시도 1. 지연로딩 : 'fetch = FetchType.LAZY' 추가? 실패!
  
TeamSetting 엔티티에 Member member 필드에 선언된 @ManyToOne에 'fetch = FetchType.LAZY' 속성을 추가해보았다.
  
<details>
<summary>지연로딩 선언</summary>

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

    @ManyToOne(cascade = CascadeType.PERSIST)
    @JoinColumn(name = "team_id")
    private Team team;

    @ManyToOne(cascade = CascadeType.PERSIST, fetch = FetchType.LAZY)
    @JoinColumn(name = "member_id")
    private Member member;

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

</details>  
  
하지만 순환 참조 오류가 동일하게 발행하였다. 지연 로딩은 연관된 엔티티를 즉시 로딩하지 않고, 해당 엔티티가 실제로 사용될 때 로딩하는 방식이다. 지연로딩 또는 즉시로딩 여부는 서로가 서로를 끊임 없이, 집착 쩔게 참조하는 순환 참조와 별 상관이 없었던 것이다. 왜 나는 아무런 뇌의 작용을 거치지 않고 지연로딩을 추가한거지? 어쨌든 이 방식은 실패.
  
<br>
  
---
  
### 시도 2. cascade = cascadeType.ALL로 입력? 실패!
  
<details>
<summary>cascadeType.ALL 하위 엔티티에 적용</summary>

```java
@Getter
@Entity
@NoArgsConstructor
public class TeamSetting extends BaseEntity {

//...

    @ManyToOne(cascade = CascadeType.ALL)
    @JoinColumn(name = "member_id")
    private Member member;

//...
```
</details>
  
<br>
<details>
<summary>cascadeType.ALL 상위 엔티티에 적용</summary>
  
```java
@Getter
@Entity
@NoArgsConstructor
public class Member extends BaseEntity {

//...

    @OneToMany(mappedBy = "member", cascade = CascadeType.ALL)
    private List<TeamSetting> teamSettingList;

}
```
</details>
  
역시 동일한 순환 참조 오류가 나타난다. 사실 Member:TeamSetting = N:1 의 양방향 관계이므로 부모 엔티티인 Member의 모든 변경사항이 자식 엔티티인 TeamSetting에 적용되도록 하면 된다는 생각이었다. 이 역시 뇌를 거치지 않은 나의 잡생각이었던 것이다.
  
일단 getTeam 메서드는 저장, 삭제, 수정 로직이 아니라 조회 로직이라서 CascadeType과 순환 참조 에러가 연관이 없을 가능성이 높다고 쉽게 생각할 수 있었는데...
  
이렇게 된 거 CascadeType이나 정리해보자. CascadeType은 JPA에서 엔티티 간의 연관 관계에서 한 엔티티의 상태 변화가 다른 엔티티에게 전파되는 방식을 정의한다. cascade = CascadeType.~ 에서 ~부분은 아래와 같이 6가지로 입력할 수 있다.
  
- ALL : 부모 엔티티를 저장하거나, 삭제하는 경우에 자식 엔티티에도 같은 연산을 적용
- PERSIST : 부모 엔티티를 저장할 때 연관된 자식 엔티티도 함께 저장
- REMOVE : 부모 엔티티를 삭제할 때 연관된 자식 엔티티도 함께 삭제
- REFRESH : 부모 엔티티를 수정할 때 연관된 자식 엔티티도 함께 수정
- MERGE : 부모 엔티티를 병합할 때 연관된 자식 엔티티도 함께 병합
- DETACH : 부모 엔티티를 영속성 컨텍스트에서 분리할 때 연관된 자식 엔티티도 함께 분리
  
<br>
  
---
    
### 시도 3. @JsonIgnoreProperties, @JsonIgnore 사용? 실패! (적어도 내 코드에서는 순환 참조를 막는 방법은 아니었다)
  
<details>
<summary>@JsonIgnoreProperties</summary>

```java
@Getter
@Entity
@NoArgsConstructor
public class Member extends BaseEntity {

//...

    @JsonIgnoreProperties({"teamSettingList"})
    @OneToMany(mappedBy = "member", cascade = CascadeType.ALL)
    private List<TeamSetting> teamSettingList;

}
```
  
</details>
  
구글링 결과 @JsonIgnoreProperties는 클래스 레벨에서 적용되어 클래스의 여러 프로퍼티를 한 번에 무시, @JsonIgnore는 필드나 메서드 레벨에서 적용되어 특정 프로퍼티를 무시하는데 사용된다. 이 2개의 어노테이션을 적절히 사용하여 순환 참조 에러가 발생되지 않는 많은 예가 구글링으로 검색되었지만, 내 코드에서는 계속 에러가 발생했다.
  
사실 이 2개의 어노테이션을 순환참조 에러 해결에 가급적 사용하지 말라는 내용의 블로그 글도 몇 개 볼 수 있었다. 그 이유는 (구글링으로 찾은 블로그 글들에서의 설명이 이해가 어려워서 그 내용을 그대로 chatGPT에서 이해하기 쉽게 풀어서 설명하라고 했더니 아래와 같이 대답)
  
- 이 어노테이션들은 단순히 JSON 직렬화 과정에서 특정 프로퍼티를 무시하기만 함. 이로 인해 데이터 일부가 손실될 수 있어서 완전한 데이터를 얻지 못하는 문제가 발생할 수 있다.
- 순환참조 문제의 본질 - 객체간의 관계 설정에 대한 문제를 해결하지는 못한다. 객체간의 참조 구조가 복잡할 때 순환참조 문제가 발생한다면 객체 설계를 재고할 수도 있다.
  
<br>
  
---
  
### 시도 4. @JsonManagedReference, @JsonBackReference 사용! 성공!
  
@JsonManagedReference, @JsonBackReference 을 사용하여 다음과 같이 코드를 수정했더니 에러가 발생하지 않았다! 알고 보니 예전에 아주 간단한 스프링 부트 프로젝트를 구현할 때 이미 사용하였고, 심지어 노션에 기록까지 해두었었었...었다. 복습, 복기가 이래서 중요하구나...
  
```java
@Getter
@Entity
@NoArgsConstructor
public class TeamSetting extends BaseEntity {

// ...

    @JsonBackReference
    @ManyToOne(cascade = CascadeType.ALL)
    @JoinColumn(name = "team_id")
    private Team team;

    @JsonBackReference
    @ManyToOne(cascade = CascadeType.ALL)
    @JoinColumn(name = "member_id")
    private Member member;
// ...
```
  
```java
@Getter
@Entity
@NoArgsConstructor
public class Member extends BaseEntity {

// ...

    @JsonManagedReference
    @OneToMany(mappedBy = "member")
    private List<TeamSetting> teamSettingList;
}
```
  
```java
@Getter
@Entity
@NoArgsConstructor
public class Team extends BaseEntity {

// ...

    @JsonManagedReference
    @OneToMany(mappedBy = "team")
    private List<TeamSetting> teamSettingList;
}
```
  
N:1 관계에서 
  
- N에 해당하는, 부모 엔티티이면서 연관관계의 주인인 TeamSetting 엔티티에서 member, team 필드에 '@JsonBackReference'를 선언
- 1에 해당하는, 자식 엔티티에 해당하는 Member, Team 엔티티에서 List<TeamSetting> teamSettingList 필드에 '@JsonManagedReference'를 선언
  
그런데 노션에 적어놓은 부분은 여기까지였다. 그렇다면 [ @JsonManagedReference, @JsonBackReference이 순환참조 문제의 본질 - 객체간의 관계 설정에 대한 문제를 해결하는 방향의 어노테이션인가? ]라는 질문의 답을 구글링으로 찾아봐야겠다.
  
---
  
### [ 순환 참조의 정의와 @JsonManagedReference, @JsonBackReference 의 역할 ]
  
- 순환 참조(Circular reference) ; 참조하는 대상끼리 서로 서로 물려 있어서 무한히 참조를 반복하다가 결국 참조할 수 없게 되는 현상
  
Spring boot에서 @ResponseBody를 선언하면 Object를 json상태로 변환하기 위해 Jackson라이브러리를 이용한다. Jackson은 직렬화를 이용해서 json 형태로 객체를 변환시킨다.  
문제는 아래와 같은 현상이 반복되면서 객체 간 무한 참조를 하게 된다는 것이다.
  
- Member의 필드인 List<TeamSetting> teamSettingList의 직렬화
- TeamSettomg의 필드인 Member 객체를 직렬화
- Member의 필드인 List<TeamSetting> teamSettingList의 직렬화
- ...  
  
이 끝없는 직렬화의 덫...을 빠져나가기 위해서 @JsonManagedReference, @JsonBackReference 을 자주 사용된다.
  
- @JsonManagedReference와 @JsonBackReference는 쌍으로 사용된다. 부모-자식 관계가 있는 두 엔티티 사이의 양방향 연관관계를 처리하는 데 사용.  
- @JsonManagedReference는 일반적으로 직렬화를 관리하는 부모(Member, Team 내의 teamSettingList 필드)에 위치  
  - 이 애너테이션이 지정된 엔티티는 JSON으로 직렬화될 때 참조된 엔티티까지 포함하여 직렬화  
- @JsonBackReference는 일반적으로 직렬화가 제외되는 자식(TeamSetting 내의 Team team, Member member)에 위치  
  - 이 애너테이션이 지정된 엔티티는 JSON으로 직렬화되지 않는다
  
<br>  
  
이렇게 하면 순환 참조가 발생하지 않도록 관리가 가능하다. 직렬화를 관리하는 게 부모, 제외되는 게 자식인 이유는 구글링에서 찾지 못해 chatGPT에게 답을 구했다.
  
- 직렬화를 관리하는 쪽이 일반적으로 부모 엔티티인 이유는 데이터의 관계와 흐름을 자연스럽게 표현하기 위함
  
- 부모 엔티티에서 자식 엔티티로의 참조는 일반적으로 주요한 정보 흐름을 나타내며, 이는 JSON 형식으로 변환될 때 자연스럽게 보존.
  - 내 코드에서 어떤 Member가 내가 속해있는 팀의 구성이 궁금하여 TeamSetting을 살펴보기, Team의 구성원이 누구인지 확인하기 위해 TeamSetting을 살펴보는 것이 자연스럽다
  
- 반대로, 자식 엔티티에서 부모 엔티티로의 참조는 종종 역참조로 간주되며 JSON 형식으로 변환될 때 부자연스럽다.
  - 반대로, 여러 개의 TeamSetting에서 특정 Member, Team을 찾는 것은 부자연스럽다 (애당초 TeamSetting은 Member, Team 사이의 연결테이블이기도 하다)
  
<br>

<details>  
<summary>"JSON 형식으로 변환될 때 자연스러움? 부자연스러움?" (아래 설명은 chatGPT에게 예시를 보여달라고 하여 얻어낸 답변이다)</summary>
  
```json
{
  "name": "A",
  "children": [
    {
      "name": "B1"
    },
    {
      "name": "B2"
    }
  ]
}
```
A는 부모 엔티티로, 자식 엔티티 B1과 B2를 가지고 있다. 이 형태는 JSON의 트리 구조와 잘 맞으며, 부모 엔티티에서 자식 엔티티로의 참조가 자연스럽게 표현된다.
  
  
```json
[
  {
    "name": "B1",
    "parent": {
      "name": "A"
    }
  },
  {
    "name": "B2",
    "parent": {
      "name": "A"
    }
  }
]
```
B1과 B2에서 A를 참조하면 A가 2번 중복되어 나타나며, 이는 JSON 형식과 잘 맞지 않는 방식. 또한 예를 들어 B1과 B2 객체를 생성했는데 얘네들이 참조하려는 부모 객체 A의 모든 필드가 아직 설정되지 않았다면, B1과 B2는 완전한 정보를 가지지 않은 A를 참조하게 되므로 비효율적이며 자연스럽지 않을 수도 있다.
</details>
  
<br>
    
### [ 순환 참조를 방지하는 또 하나의 애너테이션, @JsonIdentityInfo ]
  
@JsonIdentityInfo는 동일한 객체가 여러 위치에서 참조될 때 그 참조를 유지하면서 순환 참조를 방지하는 데 사용된다. 이 어노테이션은 객체를 고유한 식별자로 표현하므로, 동일한 객체를 여러 번 직렬화하는 대신 식별자를 사용하여 참조를 유지한다. 따라서 객체 간의 관계를 유지하면서도 데이터의 중복을 방지하고 순환 참조 문제를 해결할 수 있다. (이 애너테이션은 추후 기회가 될 때 사용할 예정이다)
  