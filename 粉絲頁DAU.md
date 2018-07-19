## 粉絲頁的DAU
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


