# 모여런 DataBase
## Redis

## MySQL(Prisma)
### User(user)
|id|name|email|height|weight|
|--|--|--|--|--|
|int|string|string|float|float|
|pk|유저이름|유저이메일|키|몸무게|

### MultiRun
|id|title|state|description|startedAt|limitTime|limitMember|
|--|--|--|--|--|--|--|
|int|string|enum(string)|string|date|date|number|
|pk|방이름|방상태|방 설명|시작시간|제한시간|최대인원|
- state: `Open` or `Close`

### MultiRunMember
|roomId|userId|runId|
|--|--|--|
|int|int|Types.ObjectId(string)|
|MultiRun 아이디(FK)|User 아이디(FK)|러닝Id(mongoose Run 아이디)|
- MultiRun과 유저의 N:M 테이블

### RunState
|roomId|userId|socketId|
|--|--|--|
|룸 아이디|유저의 아이디|소켓 아이디|
- 유저가 현재 어떤 룸에 접속해있는지, 소켓 연결이 끊겼는지 확인하기 위한 테이블
- `RunState`에 유저 아이디가 없으면 참여중인 방이 없음
- `socketId`가 비어있으면 네트워크 에러 혹은 앱을 재시작해서 socketId가 유실된 상태임.
- socket이 disconneted 되면 러닝 상태에 socketId를 비워줌

## MongoDB(Mongoose) 