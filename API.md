# User認証

## signup
```
curl --request POST \
  --url http://localhost:8080/signup \
  --data '{"userid": "ivy", "password": "password"}'
```

```js
{
    "ID": 0,
    "CreatedAt": "0001-01-01T00:00:00Z",
    "UpdatedAt": "0001-01-01T00:00:00Z",
    "DeletedAt": null,
    "Userid": "ivy",
    "Password": "password",
    "Token": "a735c3e8bc21cbe0f03e501a1529e0b4"
}
```

## signin
```
curl --request POST \
  --url http://localhost:8080/signin \
  --data '{"userid": "ivy", "password": "password"}'
```

```json
{
    "ID": 0,
    "CreatedAt": "0001-01-01T00:00:00Z",
    "UpdatedAt": "0001-01-01T00:00:00Z",
    "DeletedAt": null,
    "Userid": "ivy",
    "Password": "password",
    "Token": "a735c3e8bc21cbe0f03e501a1529e0b4"
}
```

## User顔登録
```
curl --request POST \
  --url http://localhost:8080/uploadUserFace \
  --header 'Authorization: a735c3e8bc21cbe0f03e501a1529e0b4' \
  --data '{"source": "BASE64STRING"}'
```

```js
{
    "ID": 3,
    "CreatedAt": "2018-11-15T04:23:15.4177913Z",
    "UpdatedAt": "2018-11-15T04:23:15.4177913Z",
    "DeletedAt": null,
    "XID": "bfmf9crtqtp9bpmcn8j0",
    "Userid": "hiroto",
    "Url": "https:/s3-ap-northeast-1.amazonaws.com/ivy-west-winter/user-face-photos/bfmf9crtqtp9bpmcn8j0.jpg"
}
```

# 写真アップロード
```
curl --request POST \
  --url http://localhost:8080/uploads \
  --header 'Authorization: a735c3e8bc21cbe0f03e501a1529e0b4' \
  --data '{"source": "BASE64STRING"}'
```

```js
{
    "userid": "ivy",
    "url": "https://s3-ap-northeast-1.amazonaws.com/ivy-west-winter/upload-photos/bfudhurtqtp1rpmqpct0.jpg",
    "downloadUserIds": [
        "ivy",
        "sekine",
        "hiroto"
    ]
}
```

# 写真ダウンロード
```
curl --request GET \
  --url http://localhost:8080/downloads \
  --header 'Authorization: a735c3e8bc21cbe0f03e501a1529e0b4'
```

```js
[
    {
        "userid": "ivy",
        "url": "https://s3-ap-northeast-1.amazonaws.com/ivy-west-winter/upload-photos/bfudhurtqtp1rpmqpct0.jpg"
    }
]
```