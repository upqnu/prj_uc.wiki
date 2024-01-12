현재 이 프로젝트에서 Team과 관련된 API는  
  
1. 로그인한 사용자(로그인과 동시에 토큰을 발급, 요청헤더에 토큰이 담김)는 팀을 생성할 수 있다.
2. 팀을 생성한 사용자는 다른 사용자를 팀원으로 초대할 수 있다.
3. 초대받은 사용자는 초대를 수락 또는 거절할 수 있다.
4. 팀장(팀을 생성한 사용자), 팀원(초대를 수락한 사용자)만이 팀 정보를 조회할 수 있다.
  
이에 대한 <u>**Test Code**</u> 작성 시, 아래와 같이 하면 괜찮을 것 같다고 생각했다.  
  
- 위 2번 API 테스트를 위해서는 1번의 로직을 2번 내부에
- 위 3번 API 테스트를 위해서는 1,2번의 로직을 3번 내부에
- 위 4번 API를 팀장 및 팀원 모두를 대상으로 테스트하려면 1,2,3번의 로직을 4번 내부에
  
하지만 딱 봐도~ 코드가 복잡해질 것 같고, 개별 테스트 메서드의 길이는 분명 늘어날 것이다.그래도 위와 같이 구현하기 위해 구글링한 결과, 다음 2가지를 시도했다.  
  
---
  
## 1.@Order을 통해 테스트간 순서를 정해주기
  
<details>
<summary><u>2개의 테스트 메서드 간 순서를 정했음</u> (코드 확인하려면 클릭)</summary>
    
```java
// ...

void getAccessToken(Member member) throws Exception {
    System.out.println("[member] : " + String.valueOf(member));
    String tokenType = "access";
    String accessToken = tokenProvider.issueToken(member, tokenType);

    // 토큰이 정상적으로 생성되었는지 확인
    assertNotNull(accessToken);

    // 토큰이 요청 헤더에 정상적으로 로드되는지 확인
    headers = new HttpHeaders();
    headers.add("Authorization", "Bearer " + accessToken);
    headers.setContentType(MediaType.APPLICATION_JSON);
    headers.set("Authorization", "Bearer " + accessToken);  // Bearer는 토큰 타입이며, 필요에 따라 다르게 설정할 수 있다.
    System.out.println("[Headers] ; " + String.valueOf(headers));
}

@Order(1)
@DisplayName("팀 생성 - 성공")
@Test
public void createTeam_succeed() throws Exception {
    // given
    teamLeader = createMember("teamLeader");
    getAccessToken(teamLeader);

    TeamCreateRequestDto teamCreateRequestDto = new TeamCreateRequestDto("testTeam", "testKanban");
    System.out.println("<teamCreateRequestDto>" + String.valueOf(teamCreateRequestDto));

    // when
    mvc.perform(post("/api/teams/create")
            .headers(headers)
            .contentType(MediaType.APPLICATION_JSON)
            .content(objectMapper.writeValueAsString(teamCreateRequestDto))
            )
            // then
            .andDo(print())
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.status").exists())
            .andExpect(jsonPath("$.message").exists());
}

@Order(2)
@DisplayName("팀원 초대1 - 성공")
@Test
public void inviteMate1_succeed() throws Exception {
    // given
    teamMate = createMember("teamMate");
    String invitedMemberName = teamMate.getName();
    System.out.println("<이름> : " + invitedMemberName);

    Long teamId = 1L;
    Team team = teamRepository.findById(1L)
            .orElseThrow(() -> new EntityNotFoundException("팀이 읎다...")); // test에서 생성된 팀은 1개여서 teamId = 1L 이다. 실제 1L이라는 id를 가진 팀의 존재여부를 확인.
    System.out.println("<team> : " + String.valueOf(team));

    // when
    mvc.perform(post("/api/teams/" + teamId + "/invite")
            .headers(headers)
            .param("invitedMemberName", invitedMemberName)
            )
            // then
            .andDo(print())
            .andExpect(status().isOk());
}

// ...
```
</details>
  
TeamControllerTest 클래스에 일단 2개의 테스트 메서드를 작성 후, @Order로 테스트의 순서를 정했다. 테스트 실행 결과 @Order(1)은 성공, @Order(2)는 실패하였다.  
  
테스트가 실패한 부분은 @Order(2)에서 `.headers(headers)`로 지목되었는데 테스트 실패와 관련된 메시지는 아래와 같았다.  
  
```
Cannot invoke "org.springframework.http.HttpHeaders.forEach(java.util.function.BiConsumer)" because "httpHeaders" is null
java.lang.NullPointerException: Cannot invoke "org.springframework.http.HttpHeaders.forEach(java.util.function.BiConsumer)" because "httpHeaders" is null
```
  
httpHeaders가 null이라고 해서 @Order가 작동하지 않는 것으로 생각했다. 하지만 팀 생성 테스트에서 팀이 1개만 생성되므로 이 팀의 id = 1L 이라고 생각해서 → 반대로 1L의 팀이 teamRepository에 존재하는지 확인하는 로그를 작성했고 `<team> : pp.rsmmm.domain.team.entity.Team@551bc2c6`로 콘솔에 출력되었음.  
  
따라서 생성된 Team은 존재하는 것으로 나온다. 따라서 httpHeaders를 가져오는 데 문제가 발생한 것으로 추정했는데... 시간이 흐른 후, 이 테스트를 통해 생성된 팀의 id는 5번인 것을 알게 되었다. 왜냐하면 스프링 서버 구동 직후, dummy data들이 생성되게 하였는데 이 때 4개의 Team이 생성되기 때문이다.  
  
테스트가 계속 실패하면서 다른 방법을 찾게 되는데...  
  
---
  
## 2.@BeforeEach
  
@BeforeEach를 사용하여 각 테스트 이전에 실행할 메서드를 지정하는 방법으로 테스트 코드를 만들려고 시도하게 되었다.  
  
<details>
<summary><u>팀 생성 & 팀원 초대 - 테스트 성공</u> (코드 확인하려면 클릭)</summary>
  
```java
class TeamControllerTest extends IntegrationTest {

    @Autowired
    PasswordEncoder passwordEncoder;

    @Autowired
    MemberRepository memberRepository;

    @Autowired
    TokenProvider tokenProvider;

    @Autowired
    TeamRepository teamRepository;

    private static HttpHeaders headers;

    private Member teamLeader;
    private Member teamMate;
    private Member notTeamMember;

    @BeforeEach
    void setUp() throws Exception {
        teamLeader = createMember("teamLeader");
        teamMate = createMember("teamMate");
        notTeamMember = createMember("notTeamMember");
        getAccessToken(teamLeader);
    }

    @DisplayName("팀 생성 - 성공")
    @Test
    public void createTeam_succeed() throws Exception {
        // given
        TeamCreateRequestDto teamCreateRequestDto = new TeamCreateRequestDto("testTeam", "testKanban");
        System.out.println("<teamCreateRequestDto>" + String.valueOf(teamCreateRequestDto));

        // when
        mvc.perform(post("/api/teams/create")
                .headers(headers)
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(teamCreateRequestDto))
                )
                // then
                .andDo(print())
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.status").exists())
                .andExpect(jsonPath("$.message").exists());
    }

    @DisplayName("팀원 초대1 - 성공")
    @Test
    public void inviteMate1_succeed() throws Exception {
        // given
        String invitedMemberName = teamMate.getName();
        System.out.println("<이름> : " + invitedMemberName);

        Long teamId = 1L;
        Team team = teamRepository.findById(1L)
                .orElseThrow(() -> new EntityNotFoundException("팀이 읎다...")); // test에서 생성된 팀은 1개여서 teamId = 1L 이다. 실제 1L이라는 id를 가진 팀의 존재여부를 확인.
        System.out.println("<team> : " + String.valueOf(team));

        // when
        mvc.perform(post("/api/teams/" + teamId + "/invite")
                .headers(headers)
                .param("invitedMemberName", invitedMemberName)
                )
                // then
                .andDo(print())
                .andExpect(status().isOk());
    }

    @DisplayName("팀원 초대2 - 성공")
    @Test
    public void inviteMate2_succeed() throws Exception {
        // given
        String invitedMemberName2 = notTeamMember.getName();
        Long teamId = 1L;

        // when
        mvc.perform(post("/api/teams/" + teamId + "/invite")
                        .headers(headers)
                        .param("invitedMemberName", invitedMemberName2)
                )
                // then
                .andDo(print())
                .andExpect(status().isOk());
    }

// ...
```
</details>
  
이 때까지도 테스트에 의해 생성될 teamId = 5번이라는 것을 인지하지 못해서, teamID = 1번으로 테스트를 시도한 나의 어리석음이라니...ㅠㅠ 하여튼 여기까지 테스트가 성공한 것에 고무되어 '팀원 초대에 수락'하는 기능의 테스트 코드를 아래와 같이 추가해보았다.  
  
<details>
<summary><u>팀원 초대 수락 - 테스트</u> (코드를 확인하려면 클릭)</summary>
  
```java
@DisplayName("팀원 초대에 수락 - 성공")
@Test
public void respondToInvitationTest() throws Exception {
    // given
    getAccessToken(teamMate);
    Long teamId = 1L;
    Team team = teamRepository.findById(1L)
            .orElseThrow(() -> new EntityNotFoundException("팀이 읎다...")); // test에서 생성된 팀은 1개여서 teamId = 1L 이다. 실제 1L이라는 id를 가진 팀의 존재여부를 확인.
    System.out.println("<team> : " + String.valueOf(team));

    Long inviteeId = teamMate.getId();
    Member member = memberRepository.findById(inviteeId)
            .orElseThrow(() -> new EntityNotFoundException("멤버가 없다"));
    System.out.println("<member> : " + String.valueOf(member));

    boolean accept = true;

    // when
    mvc.perform(post("/api/teams/" + teamId + "/invitation/" + inviteeId)
            .headers(headers)
            .param("accept", String.valueOf(accept))
            )
            // then
            .andDo(print())
            .andExpect(status().isOk());
}
```
</details>
  
하지만 이 테스트는 실패했다. 에러 메시지는 아래와 같았다.
  
```
jakarta.servlet.ServletException: Request processing failed: java.lang.NullPointerException: Cannot invoke "pp.rsmmm.domain.teamsetting.entity.TeamSetting.setInviteStatus(pp.rsmmm.domain.teamsetting.entity.InviteStatus)" because "theTeamSetting" is null
```
  
이 에러는 Team을 생성할 때, Team 객체 뿐만 아니라 TeamSetting 객체도 생성되는데 → 두 객체는 각각 TeamService 및 TeamSettingService 클래스에서 각각이 생성되므로 → 어떤 이유로 인해 테스트 진행 시 TeamSetting 객체는 생성되지 않는 것으로 추정하였다가… 시간이 흐른 후 이것은 착각이었음을 알았다. 테스트 메서드에 TeamSetting을 생성하는 부분을 내가 아예 작성하지도 않았음을 발견했다 ㅠㅠ
  
---
  
## 결국, 한땀한땀 유닛테스트를 우직하게 진행하기로 결정
  
### < `@Order`을 사용하기 어려운 이유>
  
테스트간 순서를 정한다고 해서 먼저 진행된 테스트의 객체가 다음 테스트에 남아있는 것은 아니기 때문이다. 이런 내용은 구글링으로 어렵지 않게 찾을 수 있지만, 역시 문장으로 깔끔하게 정리하는 것은 chatGPT인 것 같다.
  
> "<u>JUnit 테스트는 각각 독립적으로 실행됩니다. 각 테스트 메서드는 다른 테스트 메서드와 공유되는 상태를 가지지 않으며, 각 테스트 메서드 실행 전후로 테스트 환경은 초기화됩니다.</u>  
>  `@Order`이나 `@TestMethodOrder(OrderAnnotation.class)`는 테스트 메서드의 실행 순서를 지정하는 것이지, 테스트 간의 상태를 공유하게 하는 것은 아닙니다.  
>  따라서 한 테스트 메서드에서 생성된 객체는 그 다음 테스트 메서드로 전달되지 않습니다. 이는 테스트의 격리(isolation) 원칙을 따르는 것으로, 각 테스트가 독립적으로 실행되어야 함을 보장합니다.  
>  이 원칙 덕분에 테스트 결과는 다른 테스트에 의존하지 않으며, 테스트의 순서나 동시성 문제로 인한 부작용(side-effects)을 방지할 수 있습니다.  
>  따라서, 테스트 간에 상태를 공유해야 하는 경우라면, 테스트 메서드 내에서 필요한 상태를 설정하고 초기화하는 것이 좋습니다."  
  
### < `@BeforeEach` 등의 애너테이션을 사용하기 어려운 이유 >
  
각각의 테스트 메서드가 실행되기 전에 매번 실행되는 메서드를 지정하는 데 사용 `@BeforeEach` (& 실행시점만 다른 `@AfterEach`), 테스트 클래스의 모든 테스트 메서드가 실행되기 전에 딱 한 번만 실행되는 메서드를 지정하는 데 사용되는 `@BeforeAll` (& 실행시점만 다른 `@AfterAll`)를 사용하는 것은 무의미하다는 것을 곧 깨닫게 되었다. 왜냐하면
  
- [예시] 테스트 메서드 a,b,c가 있다고 가정하자. 또한 이 테스트 클래스에는 3개의 테스트 메서드 외에 1,2,3이라는 일반 메서드도 존재한다. 테스트 a를 진행하기 위해서는 일반 메서드1이 먼저 실행되어야 하고, b는 1과 2가, c는 1과 2와 3이 먼저 실행되어야 한다.  
- [스스로에게 질문] 이렇게 테스트를 구현하기 위해 `@BeforeEach` 등의 annotation을 사용하는 것은 효과적, 효율적인가?  
- [내 답변 + 구글링 결과 + chatGPT 답변] 불가능하다. 너무 복잡해진다.  
  
### [ 결론 : 각 테스트 메서드 내에서 필요한 일반 메서드를 명시적으로 호출하는 것! ]
  
코드를 줄여보려고 했던 나의 얄팍함에 철퇴를 가하고 나서... 테스트 메서드 내에 일반 메서드를 필요한만큼 호출하기로 하였다. 
  
<details>
<summary><u>테스트 메서드의 given 부분을 일반 메서드 호출로 구현</u> (코드를 확인하려면 클릭)</summary>
  
```java
@DisplayName("팀원이 팀 조회 - 성공")
    @Test
    public void getTeamByTeamMate_succeed() throws Exception {
        // given
        membersSetUp(); // (1)

        getAccessToken(teamLeader); // (2)

	// (3)
        ArrayList<Long> ids = createTeam(teamLeader);
        Long teamId = ids.get(0);
        Long teamSettingId = ids.get(1);

        TeamSetting teamSetting1 = teamSettingRepository.findById(teamSettingId)
                .orElseThrow(() -> new EntityNotFoundException("팀 구성이 존재하지 않음"));
        log.info("[ teamSetting Id : {} / teamLeader의 상태 : {} ]", teamSettingId, teamSetting1.getInviteStatus());

        TeamSetting teamSetting2 = sendInvitation(teamId, teamSettingId, teamMate.getName()); // (4)

        log.info("[ teamSetting Id : {} / teamMate의 상태 : {} ]", teamSetting2.getId(), teamSetting2.getInviteStatus());

        getAccessToken(teamMate); // (5)

	// (6)
        boolean accept = true;
        TeamSetting teamSetting3 = respondToInvitation(teamId, teamMate.getId(), accept, teamSetting2.getId());

        log.info("[ teamSetting Id : {} / teamMate의 상태 : {} ]", teamSetting3.getId(), teamSetting3.getInviteStatus());

        // when
        mvc.perform(get("/api/teams/" + teamId)
                        .headers(headers)
                )
                // then
                .andDo(print())
                .andExpect(status().isOk());
    }
```
</details>
  
위 코드는 TeamController에 작성된 API 중 test 로직이 가장 복잡한 테스트 메서드이다. 이 안에서 일반 메서드가 호출된 부분은 6곳으로 설명하면 다음과 같다 :  
  
> (1) 사용자 생성 ; `membersSetUp();`  
>  
> (2) 팀을 생성할 사용자 로그인(토큰 발급) ; `getAccessToken(teamLeader);`  
>  
> (3) 팀 생성 (동시에 teamSetting도 생성되며, 생성된 team 및 teamSetting의 Id를 반환) ;  
> 
>   `ArrayList<Long> ids = createTeam(teamLeader);`  
>   `Long teamId = ids.get(0);`  
>   `Long teamSettingId = ids.get(1);`  
>  
> (4) 팀원으로 초대 (초대하면 초대된 사용자의 InviteStatus를 RECEIVED로 설정한 teamSetting을 반환)  
>
>   `TeamSetting teamSetting2 = sendInvitation(teamId, teamSettingId, teamMate.getName());`
>  
> (5) 초대받은 사용자 로그인(토큰 발급) ; `getAccessToken(teamMate);`  
>  
> (6) 초대 수락 (accept = true여야 초대에 수락 / 수락하면 사용자의 InviteStatus를 ACCEPTED로 설정한 teamSetting을 반환)  
>
>   `boolean accept = true;`  
>   `TeamSetting teamSetting3 = respondToInvitation(teamId, teamMate.getId(), accept, teamSetting2.getId());`  
  
단위 테스트를 작성하고 있는 상황에서 "단위테스트 그 이상"을 꿈꿀 수는 있지만, 난이도가 높은 Spring 테스트 코드는 단위테스트라는 기본기를 잘 다듬는 것이 가장 먼저 해야할 일이라는 큰 깨달음을 남겼다!  
  