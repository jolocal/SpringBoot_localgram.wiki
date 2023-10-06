# :pushpin: OAuth2
- 다양한 플랫폼으로부터 사용자 정보를 표준화된 방식으로 추출하기 위해 인터페이스를 사용합니다.
- OAuth2 공급자에 따라 다른 사용자 정보를 가져와 애플리케이션에 통합하며, 최초 로그인 시에는 사용자 정보를 저장합니다.
- 일반 로그인과 OAuth2 로그인을 통합하여 세션을 관리합니다.


### :computer: CODE
---
#### :heavy_check_mark: config


<details>
<summary>SecurityConfig.java</summary>

```
@RequiredArgsConstructor
@Configuration // Ioc
@EnableWebSecurity // 해당 파일로 시큐리티
public class SecurityConfig {

    private final OAuth2DetailsService oAuth2DetailsService;

    // 비밀번호 암호화
    @Bean
    BCryptPasswordEncoder encoder () {
        return new BCryptPasswordEncoder();
    }

    @Bean
    protected SecurityFilterChain configure(HttpSecurity http) throws Exception{
        http.csrf().disable();
        http.authorizeRequests()
                    .antMatchers("/","/user/**","/image/**","/subscribe/**","/comment/**","/api/**").authenticated()
                    .anyRequest().permitAll()
                .and()
                    .formLogin()
                    .loginPage("/auth/signin") // GET
                    .loginProcessingUrl("/auth/signin") // POST -> 스프링시큐리티가 로그인 프로세스 진행
                    .defaultSuccessUrl("/")
                .and()
                    .oauth2Login() // OAuth2 를 통한 로그인 사용
                    .userInfoEndpoint() // 사용자가 로그인에 성공하였을 경우,
                    .userService(oAuth2DetailsService); // 해당 서비스 로직을 타도록 설정
        return http.build();
    }

}
```

</details>


<details>
<summary>application.yml</summary>

```
    oauth2:
      client:
        registration:
          facebook:
            client-id: 
            client-secret: 
            scope:
              - public_profile
              - email

          google:
            client-id: 
            client-secret: 
            scope:
              - profile
              - email

          naver:
            client-id: 
            client-secret: 
            scope:
              - name
              - email
            client-name: Naver
            authorization-grant-type: authorization_code
            redirect-uri: http://localhost:8080/login/oauth2/code/naver

          kakao:
            client-id: 
            client-secret: 
            scope:
              - profile_nickname
              - account_email
            client-name: Kakao
            authorization-grant-type: authorization_code
            redirect-uri: http://localhost:8080/login/oauth2/code/kakao
            client-authentication-method: post


        # oauth2는 naver 지원x provicer 작성 필요
        provider:
          # 아래의 링크들은 네이버 로그인 개발 가이드에 있다.
          naver:
            authorization-uri: https://nid.naver.com/oauth2.0/authorize
            token-uri: https://nid.naver.com/oauth2.0/token
            user-info-uri: https://openapi.naver.com/v1/nid/me
            user-name-attribute: response # 회원정보를 json 타입의 response 키 값으로 리턴받음

          kakao:
            authorization-uri: https://kauth.kakao.com/oauth/authorize
            token-uri: https://kauth.kakao.com/oauth/token
            user-info-uri: https://kapi.kakao.com/v2/user/me
            user-name-attribute: id # 받을 데이터의 최상위 키 값
```

</details>


#### :heavy_check_mark: model

<details>
<summary>OAuth2UserInfo.java</summary>

```
public interface OAuth2UserInfo {
    String getProvider();
    String getUsername();
    String getPassword();
    String getEmail();
    String getName();
}
```

</details>


<details>
<summary>FacebookUserInfo.java</summary>

```
@AllArgsConstructor
public class FacebookUserInfo implements OAuth2UserInfo {
    private Map<String,Object> attributes;

    @Override
    public String getProvider() {
        return "facebook_";
    }

    @Override
    public String getUsername() {
        return (String)attributes.get("id");
    }

    @Override
    public String getPassword() {
        return null;
    }

    @Override
    public String getEmail() {
        return (String)attributes.get("email");
    }

    @Override
    public String getName() {
        return (String)attributes.get("name");
    }
}

```

</details>


<details>
<summary>GoogleUserInfo.java</summary>

```
@AllArgsConstructor
public class GoogleUserInfo implements OAuth2UserInfo{

    private Map<String,Object> attributes;

    @Override
    public String getProvider() {
        return "google_";
    }

    @Override
    public String getUsername() {
        return (String) attributes.get("sub");
    }

    @Override
    public String getPassword() {
        return null;
    }

    @Override
    public String getEmail() {
        return (String) attributes.get("email");
    }

    @Override
    public String getName() {
        return (String) attributes.get("name");
    }
}

}
```

</details>


<details>
<summary>KakaoUserInfo.java</summary>

```
@AllArgsConstructor
public class KakaoUserInfo implements OAuth2UserInfo{

    private Map<String,Object> attributes;
    @Override
    public String getProvider() {
        return "kakao_";
    }

    @Override
    public String getUsername() {
        return String.valueOf(attributes.get("id"));
    }

    @Override
    public String getPassword() {
        return null;
    }

    @Override
    public String getEmail() {
        return String.valueOf(attributes.get("email"));
    }

    @Override
    public String getName() {
        return String.valueOf(attributes.get("name"));
    }
}
```

</details>


<details>
<summary>NaverUserInfo.java</summary>

```
@AllArgsConstructor
public class NaverUserInfo implements OAuth2UserInfo{

    private Map<String,Object> attributes;

    @Override
    public String getProvider() {
        return "naver_";
    }

    @Override
    public String getUsername() {
        return (String) attributes.get("id");
    }

    @Override
    public String getPassword() {
        return null;
    }

    @Override
    public String getEmail() {
        return (String) attributes.get("email");
    }

    @Override
    public String getName() {
        return (String) attributes.get("name");
    }
}

```

</details>


#### :heavy_check_mark: service

<details>
<summary>OAuth2DetailsService.java</summary>

```
@RequiredArgsConstructor
@Service
@Slf4j
public class OAuth2DetailsService extends DefaultOAuth2UserService {

    private final UserRepository userRepository;

    @Override
    public OAuth2User loadUser(OAuth2UserRequest userRequest) throws OAuth2AuthenticationException {

        OAuth2User oAuth2User = super.loadUser(userRequest);

        // 사용자 정보 불러오기
        Map<String,Object> userInfo = oAuth2User.getAttributes();

        OAuth2UserInfo oAuth2UserInfo = null;
        if (userRequest.getClientRegistration().getRegistrationId().equals("facebook")){
            log.info("페이스북 로그인 요청");
            oAuth2UserInfo = new FacebookUserInfo(oAuth2User.getAttributes());
        }
        if (userRequest.getClientRegistration().getRegistrationId().equals("google")){
            log.info("구글 로그인 요청");
            log.info("userInfo:{}",userInfo);
            oAuth2UserInfo = new GoogleUserInfo(oAuth2User.getAttributes());
        }
        if (userRequest.getClientRegistration().getRegistrationId().equals("naver")){
            log.info("네이버 로그인 요청");
            log.info("userInfo:{}",userInfo);
            oAuth2UserInfo = new NaverUserInfo((Map<String, Object>) oAuth2User.getAttributes().get("response"));
        }
        if (userRequest.getClientRegistration().getRegistrationId().equals("kakao")){
            log.info("카카오 로그인 요청");
            log.info("userInfo:{}",userInfo);
            oAuth2UserInfo = new KakaoUserInfo(oAuth2User.getAttributes());
        }

        String username = oAuth2UserInfo.getProvider() + oAuth2UserInfo.getUsername();
        String password = new BCryptPasswordEncoder().encode(UUID.randomUUID().toString());
        String email = oAuth2UserInfo.getEmail();
        String name = oAuth2UserInfo.getName();


        User userEntity = userRepository.findByUsername(username);

        // 최초 로그인
        if (userEntity == null){

            User user = User.builder()
                    .username(username)
                    .password(password)
                    .email(email)
                    .name(name)
                    .role("ROLE_USER")
                    .build();

            return new PrincipalDetails(userRepository.save(user), oAuth2User.getAttributes());

        } else {
            return new PrincipalDetails(userEntity, oAuth2User.getAttributes());
        }
    }
}
```
</details>


#### :heavy_check_mark: auth


<details>
<summary>PrincipalDetails.java</summary>

```
@Data
public class PrincipalDetails implements UserDetails, OAuth2User {
    private static final long serialVersionUID = 1L;

    private User user;
    private Map<String,Object> attribute;

    public PrincipalDetails(User user) {
        this.user = user;
    }

    // OAuth2 유저 구분을 위한 오버로딩
    public PrincipalDetails(User user,Map<String,Object> attribute){
        this.user = user;
    }


    // 권한 : 한개가 아닐 수 있음. (3개 이상의 권한)
    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        Collection<GrantedAuthority> collector = new ArrayList<>();
        collector.add(() -> {
            return user.getRole();
        });
        return collector;
    }

    @Override
    public String getPassword() {
        return user.getPassword();
    }

    @Override
    public String getUsername() {
        return user.getUsername();
    }

    @Override
    public boolean isAccountNonExpired() {
        return true;
    }

    @Override
    public boolean isAccountNonLocked() {
        return true;
    }

    @Override
    public boolean isCredentialsNonExpired() {
        return true;
    }

    @Override
    public boolean isEnabled() {
        return true;
    }

    // OAuth2User 타입을 implement
    @Override
    public Map<String, Object> getAttributes() {
        return attribute;
    }
    @Override
    public String getName() {
        return (String) attribute.get("name");
    }
}

```
</details>