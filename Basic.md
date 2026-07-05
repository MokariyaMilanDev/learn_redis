- Inmemory Store

- Redis State -> RAM -> Fast

`User` -- request --> `Backend` -- query --> `Redis`

**Basic Infrastructure**

```
Request
- to backend server

Backend
- find record from redis
- - send response
- else get record from database
- - store in redis
- - send response
```

**Cache Miss**

**Cache Hit**

**TTL**

- Time To Leave

**JSON**

- JSON store as `string`

**HASH**

- HASH store as `object`

**Queue**

- `BullMQ`

**Use Cases**

- User Session
- OTP
- Rate Limiting
- Job Queue

**Thank!**
Love from **Devs**
Learn from [Chai aur Code](https://chaicode.com/)
