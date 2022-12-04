# 仕様

- AWS lambda(Go) + dynamoDB
- *ID + **title + kana + imagePath(配信サービスの画像パス)
- table: anime-master

*(first index), **(secondary index)

# リクエスト

- GET
  - list
    /v1/list

カナ昇順

```
{
  id: number,
  title: string,
  kana: string,
  imagePath: string,
}[]
```