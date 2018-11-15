# User認証

## signup
```
curl --request POST \
  --url http://localhost:8080/signup \
  --data '{"userid": "ivy", "password": "password"}'
```

## signin
```
curl --request POST \
  --url http://localhost:8080/signin \
  --data '{"userid": "ivy", "password": "password"}'
```

# User顔登録
```
curl --request POST \
  --url http://localhost:8080/uploadUserFace \
  --header 'Authorization: a735c3e8bc21cbe0f03e501a1529e0b4' \
```

# 写真アップロード
/upload

# 写真ダウンロード