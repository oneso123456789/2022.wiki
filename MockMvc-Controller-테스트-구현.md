
## MockMvc 이용 기본 구성 코드
```
    @Setter(onMethod_ = { @Autowired })
    private WebApplicationContext ctx;

    private MockMvc mockMvc;

    @Before
    public void setup() {
        this.mockMvc = MockMvcBuilders.webAppContextSetup(ctx).build();
    }
```
확실히 WAS(톰캣등)을 사용하지 않아서 손에만 익는다면 빠르게 코드를 테스트 가능한거 같음   
하지만 Controller 테스트에 거부감이 들수도 있음 시간이 빠듯한 단기 프로젝트에서 구현해볼만하다고봄