# :pushpin: OAuth2
- 
- 클라이언트에게 응답할때는 script를 리턴하고, Ajax 통신을 할땐 공통응답DTO를 리턴합니다.


#### :computer: CODE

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

<details>
<summary>Script.java</summary>

```
public class Script {

    public static String back(String msg){
        StringBuffer sb = new StringBuffer();
        sb.append("<script>");
        sb.append("alert('"+msg+"');");
        sb.append("history.back();");
        sb.append("</script>");
        return sb.toString();
    }
}
```
</details>