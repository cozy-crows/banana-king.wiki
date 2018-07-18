## 指標文件
* Page: https://developers.facebook.com/docs/graph-api/reference/page/
* Page Insight: https://developers.facebook.com/docs/graph-api/reference/v3.0/insights
* Post: https://developers.facebook.com/docs/graph-api/reference/v3.0/page/feed
* Post Insight: https://developers.facebook.com/docs/graph-api/reference/insights#post_impressions


## 範例
## 評價王 
```
curl -XGET https://graph.facebook.com/v3.0/540088262692058/ratings
```

```
{
  "data": [
    {
      "created_time": "2017-07-24T17:21:11+0000",
      "reviewer": {
        "name": "殷鮪妤",
        "id": "2245245582182288"
      },
      "rating": 1
    },
    {
      "created_time": "2017-04-10T06:08:49+0000",
      "reviewer": {
        "name": "Evan Ye",
        "id": "1828944630499933"
      },
      "rating": 5
    },
    {
      "created_time": "2017-04-04T06:30:07+0000",
      "reviewer": {
        "name": "林炫宇",
        "id": "1560217910774680"
      },
      "rating": 1,
      "review_text": "史上最糟之一太誇張了"
    },
    {
      "created_time": "2017-02-09T08:50:01+0000",
      "reviewer": {
        "name": "林芝羽",
        "id": "2063961476949643"
      },
      "rating": 5,
      "review_text": "商品品項很多很豐富、寄件也很迅速！！
打去客服時服務態度很好！
會回購，也會推薦給其他人～"
    },
    {
      "created_time": "2017-01-21T23:53:29+0000",
      "reviewer": {
        "name": "HuiCharm Lin",
        "id": "421263521693197"
      },
      "rating": 4
    },
    {
      "created_time": "2017-01-19T15:54:30+0000",
      "reviewer": {
        "name": "王羽婷",
        "id": "2248547968493875"
      },
      "rating": 2,
      "review_text": "本來收到貨很開心，看到joreden's的系列一口氣訂了兩種口味，一包要給孩子當早餐⋯結果一開封泡牛奶吃了，覺得很難嚼⋯吃到很累，更別說孩子，吃幾口就說很硬不吃了，吃起來還有粉粉的口感，不是很喜歡，覺得浪費了錢。
再來看大家評論，回去注意保存期限，上面寫九個月，但是我有一盒到六月中就過期了，等於只有五個月，雖然是足夠也覺得有點奇怪。"
    },
    {
      "created_time": "2017-01-18T16:21:14+0000",
      "reviewer": {
        "name": "Christine Pan",
        "id": "2065695046775341"
      },
      "rating": 5
    },
    {
      "created_time": "2017-01-17T07:20:53+0000",
      "reviewer": {
        "name": "Wan-chi Bau",
        "id": "2188614567821254"
      },
      "rating": 1,
      "review_text": "碗真的漏水到一個不行"
    },
    {
      "created_time": "2017-01-14T06:50:16+0000",
      "reviewer": {
        "name": "Hana Zoo",
        "id": "855643287963602"
      },
      "rating": 3,
      "review_text": "買了兩盒蔓越莓黑巧克力燕麥脆榖片，沒有想像中好吃，看介紹以為吃起來會脆脆的，但是實際吃 口感潤潤的，有點失望�"
    },
    {
      "created_time": "2017-01-13T15:38:40+0000",
      "reviewer": {
        "name": "Asuma Chang",
        "id": "2189672767714450"
      },
      "rating": 1,
      "review_text": "第一次買3包，寄來就少一包，整個很像被騙一樣，也不知道現有的兩包能不能開下去食用，這樣的情況是不是要報警處理啊！"
    },
    {
      "created_time": "2017-01-11T05:59:46+0000",
      "reviewer": {
        "name": "林雯琪",
        "id": "1379681158830268"
      },
      "rating": 4
    },
    {
      "created_time": "2017-01-10T04:19:41+0000",
      "reviewer": {
        "name": "Jerry  Wei",
        "id": "1035795119908700"
      },
      "rating": 5
    },
    {
      "created_time": "2017-01-07T06:34:09+0000",
      "reviewer": {
        "name": "黃孟軒",
        "id": "2246527325363247"
      },
      "rating": 5,
      "review_text": "配送快速  好吃健康"
    },
    {
      "created_time": "2017-01-06T06:36:21+0000",
      "reviewer": {
        "name": "Ruan Han",
        "id": "1091239177694965"
      },
      "rating": 1,
      "review_text": "之前買保冰碗一直漏,牛奶都灑出來了,很不方便,還賣很貴249,跟現在這個價錢差很多,而且又一直漏水品質很差"
    },
    {
      "created_time": "2017-01-05T16:05:40+0000",
      "reviewer": {
        "name": "洪慶芸",
        "id": "1936642979731376"
      },
      "rating": 5
    },
    {
      "created_time": "2017-01-05T14:04:54+0000",
      "reviewer": {
        "name": "恣曼洪",
        "id": "2186133518070322"
      },
      "rating": 4
    },
    {
      "created_time": "2017-01-04T16:52:20+0000",
      "reviewer": {
        "name": "Claire Huang",
        "id": "10156572013714588"
      },
      "rating": 5,
      "review_text": "幫助腸道好消化，早餐一定要吃的好~吃的巧！在這裡找到對我好棒的麥片~啾甘心！"
    },
    {
      "created_time": "2017-01-04T01:39:41+0000",
      "reviewer": {
        "name": "郭珍妃",
        "id": "1904676709571605"
      },
      "rating": 5,
      "review_text": "我買了米森的核桃蔓越莓跟carman's蜂蜜堅果燕麥
麥片包裝都很完整 有效日期也到年底 蠻久的
兩樣都很好吃只是個人偏向軟麥片所以對我來說蜂蜜堅果有點硬就是了�"
    },
    {
      "created_time": "2016-12-31T05:02:57+0000",
      "reviewer": {
        "name": "Ting Wen Shen",
        "id": "2057200087697327"
      },
      "rating": 3,
      "review_text": "上週第一次訂購你們的麥片，我以一顆非常期待的心收到東西，但讓我有點小失望的是，背後的中文成份標示貼紙上的字印的很不清楚，因為我比較在意成份，所以感覺不太好。<馬其頓巧克力燕麥片>  雖然有點小抱怨，但你們的東西真的不錯吃，期待你們再推出更多口味的麥片。"
    },
    {
      "created_time": "2016-12-30T14:04:26+0000",
      "reviewer": {
        "name": "Hsinying Lin",
        "id": "10209544469167178"
      },
      "rating": 3,
      "review_text": "...寄來盒子就被打開了，看到有人寫評論也有說到，多加強管理"
    },
    {
      "created_time": "2016-12-30T10:34:21+0000",
      "reviewer": {
        "name": "Rose Ni",
        "id": "1602425863219039"
      },
      "rating": 5
    },
    {
      "created_time": "2016-12-30T10:23:14+0000",
      "reviewer": {
        "name": "鄭毓萱",
        "id": "1765635926855651"
      },
      "rating": 5,
      "review_text": "瑞士全家的麥片單吃也超好吃的���"
    },
    {
      "created_time": "2016-12-29T16:17:52+0000",
      "reviewer": {
        "name": "劉士琦",
        "id": "2167046873323943"
      },
      "rating": 5
    },
    {
      "created_time": "2016-12-28T13:28:43+0000",
      "reviewer": {
        "name": "Chen You Bai",
        "id": "1975868305768018"
      },
      "rating": 5
    },
    {
      "created_time": "2016-12-28T05:20:31+0000",
      "reviewer": {
        "name": "伍凱珍",
        "id": "2037711536249172"
      },
      "rating": 5
    }
  ]
}
```

## 按讚王
有點麻煩, 可能要一篇一篇拿, 可以縮小資料範圍 (7days 的貼文)
```
curl -XGET https://graph.facebook.com/v3.0/540088262692058/posts?fields=id,message,child_attachments,reactions
```
```
{
  "data": [
    {
      "id": "540088262692058_2049334615100741",
      "message": "【古娃娃的麥片挑戰😲】
小編好喜歡看古娃娃吃東西 超療癒的😋
這次她挑戰連續六天吃麥片+運動🏃‍♂
好吃麥片在這裡👉http://bit.ly/2mptCIP
古娃娃的最愛現正特價中 快趁399免運帶回家
是哪款呢? 嘿嘿嘿看完影片就知道~",
      "reactions": {
        "data": [
          {
            "id": "272024870236805",
            "name": "Bazinga Bazanga",
            "type": "WOW"
          },
          {
            "id": "2422741967739538",
            "name": "莊條條",
            "type": "LIKE"
          },
          {
            "id": "858702977657768",
            "name": "Song Lin",
            "type": "LIKE"
          },
          {
            "id": "1169335996441876",
            "name": "Ying Yi Chen",
            "type": "LIKE"
          },
          {
            "id": "2246650672018366",
            "name": "林妤臨",
            "type": "LIKE"
          },
          {
            "id": "2126551570921400",
            "name": "廖美婷",
            "type": "LIKE"
          },
          {
            "id": "1725193177588979",
            "name": "張婷媗",
            "type": "LOVE"
          },
          {
            "id": "1007062946124266",
            "name": "郭玉樺",
            "type": "LIKE"
          },
          {
            "id": "1894888790531370",
            "name": "劉怡牛",
            "type": "LIKE"
          },
          {
            "id": "1741116059328684",
            "name": "Pei-hsuan  Shen",
            "type": "LIKE"
          },
          {
            "id": "1890159377701547",
            "name": "Jamin Lu",
            "type": "LIKE"
          },
          {
            "id": "911426525734917",
            "name": "黃玥玥",
            "type": "LIKE"
          },
          {
            "id": "2161706607442046",
            "name": "林昱潔",
            "type": "LIKE"
          },
          {
            "id": "1835361493210836",
            "name": "유헤자",
            "type": "LIKE"
          },
          {
            "id": "1969811026365389",
            "name": "Irene Hsieh",
            "type": "LIKE"
          },
          {
            "id": "2039044362781851",
            "name": "Ping Hsu",
            "type": "LIKE"
          },
          {
            "id": "540088262692058",
            "name": "早餐吃麥片 MorningShop",
            "type": "LIKE"
          },
          {
            "id": "2257280614286540",
            "name": "許茵茵",
            "type": "LIKE"
          },
          {
            "id": "1726624514102302",
            "name": "葉子寧",
            "type": "LIKE"
          },
          {
            "id": "1980570685294626",
            "name": "楊慧心",
            "type": "LIKE"
          },
          {
            "id": "2172179869463889",
            "name": "Imi Cheng",
            "type": "LIKE"
          },
          {
            "id": "1744682872246373",
            "name": "丁琳丁琳",
            "type": "LIKE"
          },
          {
            "id": "2482371185110129",
            "name": "Ting-Yun Wang",
            "type": "LIKE"
          },
          {
            "id": "1258770617592885",
            "name": "Paggie Lu",
            "type": "LIKE"
          },
          {
            "id": "1041258156033977",
            "name": "楊鏡可",
            "type": "LIKE"
          }
        ]
      }
    },
```


## 觀看來粉絲頁的頻率
```
curl -XGET https://graph.facebook.com/v3.0/540088262692058/insights/page_posts_impressions_frequency_distribution?period=day
```

看下列資料, 可以知道有人一天上這個粉絲頁 20 次, crazy...
```
{
  "data": [
    {
      "name": "page_posts_impressions_frequency_distribution",
      "period": "day",
      "values": [
        {
          "value": {
            "1": 98464,
            "2": 20329,
            "3": 7654,
            "4": 3919,
            "5": 2104,
            "11-20": 366,
            "21+": 95,
            "6-10": 2682
          },
          "end_time": "2018-07-15T07:00:00+0000"
        },
        {
          "value": {
            "1": 101073,
            "2": 20033,
            "3": 7847,
            "4": 4549,
            "5": 2814,
            "11-20": 665,
            "21+": 170,
            "6-10": 4194
          },
          "end_time": "2018-07-16T07:00:00+0000"
        }
      ],
      "title": "Daily Page Posts Frequency Distribution",
      "description": "Daily: The number of people who saw your Page posts, broken down by how many times people saw your posts. (Unique Users)",
      "id": "540088262692058/insights/page_posts_impressions_frequency_distribution/day"
    }
  ]
}
```


