Since 0.1.0.

権限レベル: GameDirectors

NPC から物品を購入するコマンド。

| Parameter     | Required | Type     | Description                            |
| ------------- | :------: | -------- | -------------------------------------- |
| item          |    ◯     | ItemType | 購入するアイテムの種類                 |
| amount        |    ◯     | Integer  | 購入するアイテムの数量                 |
| point         |    ◯     | Integer  | アイテムの購入金額                     |
| data          |          | Integer  | データタグ                           |
| pointless_msg |          | String   | ポイントが不足している場合のメッセージ |
| after_msg     |          | String   | アイテム購入後のメッセージ             |