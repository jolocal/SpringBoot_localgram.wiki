# :pushpin: OAuth2
- 
- 클라이언트에게 응답할때는 script를 리턴하고, Ajax 통신을 할땐 공통응답DTO를 리턴합니다.


#### :computer: CODE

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