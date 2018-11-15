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
    "ID": 5,
    "CreatedAt": "2018-11-15T04:13:15.2062504Z",
    "UpdatedAt": "2018-11-15T04:13:15.2062504Z",
    "DeletedAt": null,
    "XID": "bfmf4mrtqtp9boqmv4p0",
    "Userid": "ivy",
    "Url": "https:/s3-ap-northeast-1.amazonaws.com/ivy-west-winter/upload-photos/bfmf4mrtqtp9boqmv4p0.jpg"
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
        "ID": 1,
        "CreatedAt": "2018-11-15T03:34:12.055053Z",
        "UpdatedAt": "2018-11-15T03:34:12.055053Z",
        "DeletedAt": null,
        "XID": "bfmeicjtqtp9adcqsqfg",
        "Userid": "ivy",
        "Url": "https:/s3-ap-northeast-1.amazonaws.com/ivy-west-winter/upload-photos/bfmeicjtqtp9adcqsqfg.jpg"
    },
    {
        "ID": 2,
        "CreatedAt": "2018-11-15T04:11:47.377473Z",
        "UpdatedAt": "2018-11-15T04:11:47.377473Z",
        "DeletedAt": null,
        "XID": "bfmf40jtqtp9boqmv4n0",
        "Userid": "ivy",
        "Url": "https:/s3-ap-northeast-1.amazonaws.com/ivy-west-winter/upload-photos/bfmf40jtqtp9boqmv4n0.jpg"
    },
    {
        "ID": 3,
        "CreatedAt": "2018-11-15T04:11:49.152195Z",
        "UpdatedAt": "2018-11-15T04:11:49.152195Z",
        "DeletedAt": null,
        "XID": "bfmf41btqtp9boqmv4ng",
        "Userid": "ivy",
        "Url": "https:/s3-ap-northeast-1.amazonaws.com/ivy-west-winter/upload-photos/bfmf41btqtp9boqmv4ng.jpg"
    },
    {
        "ID": 4,
        "CreatedAt": "2018-11-15T04:11:51.615349Z",
        "UpdatedAt": "2018-11-15T04:11:51.615349Z",
        "DeletedAt": null,
        "XID": "bfm
```