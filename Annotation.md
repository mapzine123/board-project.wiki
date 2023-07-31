# Domain
- @Getter : lombok, Getter 설정
- @Setter : lombok, Setter 설정
- @Table {
    indexes = {
        @Index(columnList = "properties")} : index 설정
- @Entity : 이 클래스는 Entity 입니다.
- @Id : 이 속성은 pk값 입니다.
- @GeneratedValue(strategy = GenerationType.IDENTITY) : autoIncrement, mysql은 INDENTITY 방식으로 autuIncrement해서 명시해줘야 함
- @Column(nullable = false) : Null값 가능 여부
- @OrderBy("id") : 정렬 기준 ( id로 정렬하겠다 )
- OneToMany(mappedBy = "tableName", cascade = CascadeType.ALL) : 양방향 바인딩, cascade 옵션 설정

- @CreatedDate : 자동으로 생성일시 넣어줌
- @CreatedBy : 자동으로 생성자 넣어줌
- @LastModifiedDate : 자동으로 수정일시 넣어줌
- @LastModifiedBy : 자동으로 수정자 넣어줌

# JpaConfig
- @EnableJpaAuditing : Jpa Auditing 기능 활성화
- @Configuration : 이 클래스는 각종 설정을 잡는 bean입니다
- @Bean : 메서드에 붙으면 보통 싱글톤 패턴이라 여러번 호출해도 하나의 객체만 리턴되는 것이 보장됨

# Repository
- @RepositoryRestResource : Jpa기반의 repository를 쉽게 RESTful 엔드 포인트로 노출하게 해줌. repository의 CRUD에 필요한 기능들을 REST API형태로 자동생성해줌
- QuerydslPredicateExecutor<Domain> : Domain안의 모든 filed에 대한 기본 검색 기능 추가
- QuerydslBinderCustomizer<QArticle> : 이 인터페이스 안의 customize 메서드를 override해 모든 필드가 아닌 특정 필드만 어떤 조건에 따라 검색 가능하게 할지 설정가능

# Test
- @Disabled : 테스트에서 제외시키겠음
- @DisplayName("text") : 테스트 이름 설정
- @AutoConfigureMockMvc : Test 대상이 아니라도 @Service, @Repository 어노테이션을 가진 모든 bean을 메모리에 올리고 테스트함 (테스트가 무거워짐)
- @SpringBootTest : Integration Test(통합테스트), api를 실행한 결과가 repository까지 모두 실행해 DB에 영향이 갈 수 있음
- @Transactional : Integration Test에서 DB에 영향이 가는걸 방지하고자 DB를 rollback 시킴
- @WebMvcTest(Controller.class) : 컨트롤러에 대한 테스트, 모든 컨트롤러에 대한 테스트가 아니라, 특정 controller에 대해서만 테스트 실행