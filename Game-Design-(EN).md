# Game Design

![mockup](https://i.imgur.com/Vf23RKt.jpg)

## Main Scene
* Login Scene: Let user input username and max length is no more than 32 characters.
* Game Scene: The Game logic scene.

## Login Scene
* Username: input username and max length is no more than 32 characters.
* As the username is just shown locally but not sent to steemit, so no content limitation or special characters checking for the "username" here.

## Game Scene

### HUD
* 游戏右上方显示玩家目前拥有的STEEM币数量；其数量增长快慢和玩家发post的数量、以及followers的增长快慢有关系；前提条件是至少发布一个帖子的情况下，才从0开始增长 Top right of the 
* 游戏上方中央显示在“登录场景”中玩家输入的用户名，前面加一个“@”符号
* followers表示有多少个粉丝subscribe了自己；其数量的增长快慢和玩家点击“Type/Post”按钮的速度有关系；点击的快，增长的快；前提条件是至少发布一个帖子的情况下，才从0开始增长
* posts表示已经发布的帖子的数量；只有一篇帖子写完并且通过点击“Post”按钮正式发布了，才增长一篇
* following表示我subscribe多少个其他人；这个数量随机增长就好了，没什么依赖关系

### 游戏正式内容
* 由“标题”，“正文”和“点击按钮”三个部分组成

#### 帖子标题和内容设定 
* 帖子标题和内容由预定义的JSON文件组织好
* 初步确定帖子标题和内容为一些和STEEMIT相关/BITCOIN相关的冷笑话
* 帖子标题的长度不超过50个字符
* 帖子内容的长度不超过280个字符
* 玩家在帖子“撰写”状态情况下，点击“Type”按钮时自动显示JSON文件中的帖子标题和内容
* JSON格式初步约定如下格式

```json
[
  {
    "title": "first title",
    "story": "this is my first story"
  },
  {
    "title": "mini steemit game",
    "story": "this is a special demo game to show you how to use steemit to make money"
  }
]
```

#### 标题
* 用加粗的字体显示
* 输入速度和玩家点击“Type/Post”按钮的速度有关系
* 玩家每点击一次按钮，输入一个单词，而不是一个字母

#### 正文
* 用普通字体显示
* 上述“标题”输入完毕后，则自动开始输入“正文”
* 输入速度和玩家点击“Type/Post”按钮的速度有关系
* 玩家每点击一次按钮，输入一个单词，而不是一个字母

#### “点击按钮”
* “点击按钮”有两个状态，一个是“Type”，一个是“Post”
* 在一篇帖子未输入完毕的情况下，都是“Type”状态
* 在一篇帖子输入完毕的情况下，变成“Post”状态
* 在“Post”状态下，玩家如果继续点击一下，则表示帖子发出 - 这里有个帖子发出的小动画， 用一个小邮件的图标飞到“HUB显示内容”的posts地方，并数量增加1
* 帖子发出后，“点击按钮”状态则再恢复为“Type”状态进入下一次撰写帖子的状态
* 在发布了第一个帖子出去的条件下，后继再点击“点击按钮”，都会出现一个STEEM币的小图标并飞向“HUB显示内容”最右上角的STEEM币的地方；越到后面，出现的STEEM币的小图片数量越频繁和越多，给玩家一种赚钱很爽的感觉

### 游戏结束对话框
* 游戏时长3分钟
* 时间达到3分钟后，直接在游戏场景上弹出“得到奖励”的对话框
* 奖励为一个随机的游戏内置图标
* 同时显示玩家在发了多少篇帖子的情况下获得了多少个STEEM币