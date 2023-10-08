# :pushpin: 로그인
- 로그인 요청시 스프링 시큐리티가 이를 가로채서 로그인 프로세스를 진행합니다.
- DB에 해당 사용자가 있는지 체크 후 없으면 INSERT하고 해당 사용자의 세션을 저장합니다.

### :computer: CODE
---
#### :heavy_check_mark: controller


<details>
<summary>ImageController .java</summary>

```
@Controller
@RequiredArgsConstructor
@Slf4j
public class ImageController {

    private final ImageService imageService;

    @GetMapping({"/","/image/story"})
    public String story(){
        return "image/story";
    }

    @GetMapping("/image/popular")
    public String popular(Model model){
        List<Image> images = imageService.인기사진();
        model.addAttribute("images",images);
        return "image/popular";
    }


    @GetMapping("/image/upload")
    public String upload(){
        return "image/upload";
    }

    // 이미지등록
    @PostMapping("/image")
    public String imageUpload(
            ImageUploadDto imageUploadDto,
            @AuthenticationPrincipal PrincipalDetails principalDetails
    ){
        if (imageUploadDto.getFile().isEmpty()){
            log.info("이미지가 첨부되지 않았습니다.");
            throw new CustomValidationException("이미지가 첨부되지 않았습니다.",null);
        } else {
            imageService.사진업로드(imageUploadDto,principalDetails);
        }
        return "redirect:/user/" + principalDetails.getUser().getId();
    }
}


```

</details>


#### :heavy_check_mark: SpringSecurity

<details>
<summary>ImageService.java</summary>

```
@Service
@RequiredArgsConstructor
@Slf4j
public class ImageService {

    private final ImageRepository imageRepository;

    // 5. yml 파일에 지정한 경로 호출
    @Value("${file.path}")
    private String uploadFolder;

    @Transactional
    public void 사진업로드(ImageUploadDto imageUploadDto,PrincipalDetails principalDetails){

        // 2. UUID 객체 생성
        UUID uuid = UUID.randomUUID();

        // 1. 업로드 되는 원본 파일명을 imageFileName이라고 지정
        // 3. UUID를 더한값으로 지정
        String imageFileName = uuid + "_" + imageUploadDto.getFile().getOriginalFilename();
        log.info("이미지파일이름: {}",imageFileName);

        // 4. image 저장 경로 지정
        Path imageFilePath = Paths.get(uploadFolder + imageFileName);

        // 6. 파일 업로드하기
        // 통신,I/O -> 예외가 발생할 수 있다.
        try{
            Files.write(imageFilePath, imageUploadDto.getFile().getBytes());
        }catch (Exception e){
            e.printStackTrace();
        }

        // Image 테이블에 저장
        Image image = imageUploadDto.toEntity(imageFileName, principalDetails.getUser()); // UUID+OriginalFilename
        imageRepository.save(image);
    }

    @Transactional(readOnly = true) // 영속성 컨텍스트 변경 감지를 해서 더티체킹 flush(반영) X
    public Page<Image> 이미지스토리(int principalId, Pageable pageable){
        Page<Image> images = imageRepository.mStory(principalId,pageable);

        // 2(cos) 로그인
        // images에 좋아요 상태 담기
        images.forEach((image)->{

            image.setLikeCount(image.getLikes().size());

            image.getLikes().forEach((likes) -> {
                // 해당 이미지에 좋아요한 사람들을 찾아서 현재 로그인한 사람이 좋아요 한것인지 비교
                if (likes.getUser().getId() == principalId) {
                    image.setLikeStatus(true);
                }
            });

        });

        return images;
    }

    // 인기사진
    @Transactional(readOnly = true)
    public List<Image> 인기사진() {
        return imageRepository.mPopular();
    }
}

```
</details>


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


<details>
<summary>PrincipalDetailsService.java</summary>

```
@Service //IoC
@RequiredArgsConstructor
public class PrincipalDetailsService implements UserDetailsService {

    private final UserRepository userRepository;

    /*
    1. 패스워드는 알아서 체킹하니까 신경쓸 필요 없다.
    2. 리턴이 잘되면 자동으로 UserDetails 타입을 세션을 만든다.
    */
    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        User userEntity = userRepository.findByUsername(username);
        if(userEntity == null){
            return null;
        } else {
            return new PrincipalDetails(userEntity);
        }
    }
}

```

</details>


#### :heavy_check_mark: model

<details>
<summary>User.java</summary>

```
// JPA - Java Persistence API (자바로 데이터를 영구적으로 저장(DB)할 수 있는 API를 제공)
@Builder
@NoArgsConstructor
@AllArgsConstructor
@Data
@Entity // DB에 테이블 생성
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY) // 번호 증가 전략이 데이터베이스를 따라간다.
    private int id;

    @Column(unique = true, length = 100) // OAuth2 로그인을 위해 칼럼 늘리기
    private String username;
    @Column(nullable = false)
    private String password;

    @Column(nullable = false)
    private String name;
    private String website;
    private String bio; // 자기소개
    private String email;
    private String phone;
    private String gender;

    private String profileImageUrl; // 프로필이미지
    private String role;

    // 나는 연관관계의 주인이 아님. 그러므로 테이블에 컬럼을 만들지마
    // User를 SELECT 할때 해당 user id로 등록된 image들을 다 가져와
    // Lazy = User를 select 할때 해당 User id로 등록된 image들을 가져오지마 - 대신 getImages()함수의 image들이 호출될 때 가져와
    // Eager = User를 select 할때 해당 User id로 등록된 image들을 전부 Join해서 가져와
    @OneToMany(mappedBy = "user", fetch = FetchType.LAZY)
    @JsonIgnoreProperties({"user"})
    private List<Image> images; // 양방향 매핑

    private LocalDateTime createDate;

    @PrePersist // DB에 INSERT 되기 직전에 실행
    public void createDate(){
        this.createDate = LocalDateTime.now();
    }
}

```
</details>


<details>
<summary>UserRepository.java</summary>

```
// 어노테이션이 없어도 JpaRepository를 상속하면 IoC 등록이 자동으로 된다.
public interface UserRepository extends JpaRepository<User, Integer> {
    // JPA query method
    User findByUsername(String username);
}

```
</details>


#### :heavy_check_mark: view


<details>
<summary>popular.jsp</summary>

```
<%@ page language="java" contentType="text/html; charset=UTF-8"
         pageEncoding="UTF-8"%>
<%@ include file="../layout/header.jsp"%>

<!--인기 게시글-->
<main class="popular">
    <div class="exploreContainer">

        <!--인기게시글 갤러리(GRID배치)-->
        <div class="popular-gallery">
            <c:forEach var="image" items="${images}">
            <div class="p-img-box">
                <a href="/user/${image.user.id}"> <img src="/upload/${image.postImageUrl}" />
                </a>
            </div>
            </c:forEach>

        </div>

    </div>
</main>

<%@ include file="../layout/footer.jsp"%>
```
</details>

