# 📌 fresh-place의 토큰 인증 방법
## ☑️ Brief
해당 프로젝트의 인증절차는 Spring Security와 Json Web Token으로 구성되어 있습니다. 토큰 탈취에 대한 보안 강화를 위해 AccessToken과 더불어 RefreshToken을 사용했습니다. 사용자가 로그인을 성공할 경우 두 개의 토큰이 생성되며 각 토큰의 만료시간이 지나게 되면 토큰은 삭제됩니다. RefreshToken저장소로 Redis를 사용했으며 프론트의 잦은 로그인 요청을 방지하기 위해 리프래시 토큰을 통해 사용자가 감지하지 못하도록 silence하게 재로그인이 진행됩니다. 
## ☑️ Back / Front Token Management
### 로그인
> 백엔드 

>> + Access토큰 생성
>> + Refresh토큰 생성
>> + Redis에 Refresh 토큰 저장 

> 프론트엔드
>> + 로컬스토리지에 Access 토큰 저장 
>> + Http Only Cookie에 Refresh 토큰 저장 

### 로그아웃
> 백엔드 
>> + Redis에 저장된 Refresh 토큰 정보 삭제
>> + Http Only Cookie에 Refresh 토큰 삭제

> 프론트엔드
>> + 로컬스토리지에 Access 토큰 삭제

## ☑️ Why? 
![228759684-e25d7dca-e9da-49ba-b610-0217de2bbda5](https://github.com/E-TF/Fresh-place/assets/80368511/d32ef047-66bb-494b-a77f-d4be8abcbd0b)
