## Service 별 코드 

Code | Service 
-----|--------
1000 | USER
1001 | BOARD
1002 | CHAT

```
    public static final int USER_SERVICE = 1000;
    public static final int BOARD_SERVICE = 1001;
    public static final int CHAT_SERVICE = 1002;
```
src/main/java/com/project/manlihyang/util/AppConst.java 에서 확인

## REQUEST 기본 FORMAT 

```java
@JsonInclude(JsonInclude.Include.NON_EMPTY)
public class RequestData {
    /**
     * SERVICE CODE - AppConst.[SERVICE_NAME]
     */
    @JsonProperty("service_code")
    @JsonInclude(JsonInclude.Include.NON_DEFAULT)
    private int serviceCode;
    /**
     * USER 식별자, randomly generated UUID
     */
    @JsonProperty("usn")
    private String usn;
    /**
     * EMAIL
     */
    @Email
    @JsonProperty("email")
    private String email;
    /**
     * NICKNAME
     */
    @JsonProperty("nickname")
    private String nickname;
}
```
src/main/java/com/project/manlihyang/common/RequesetData 에서 확인

- 특별한 Request를 제외하고, USER 정보가 포함되어야 하는 Request는 위 정보를 기본적으로 포함시킨다. 
- 위 RequestData를 기본으로 상속 혹은 컴포지션을 통해 새로운 Class를 만들어야한다.

### REQUEST EXAMPLE 
- 추가 예정 

## RESPONSE 기본 FORMAT

```java
@JsonInclude(JsonInclude.Include.NON_EMPTY)
public class ResponseData<T> {
    /**
     * TIMESTAMP
     */
    @JsonProperty("timestamp")
    private long timeStamp;
    /**
     * SERVICE CODE - AppConst.[SERVICE_NAME]
     */
    @JsonProperty("service_code")
    private int serviceCode;
    /**
     * MESSAGE
     */
    @JsonProperty("message")
    private String message;
    /**
     * RESPONSE DATA
     */
    @JsonProperty("data")
    private T data;
}
```

### RESPONSE EXAMPLE 
```
{
    "timestamp": 1577020382617,
    "service_code": 1000,
    "message": "유저 생성에 실패하였습니다."
}
```
 