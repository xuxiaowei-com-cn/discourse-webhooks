# Discourse WebHooks：Discourse 论坛 WebHooks

## 开发命令

### get

```shell
go env -w GOPROXY=https://goproxy.cn,direct
# go env -w GOPROXY=https://mirrors.aliyun.com/goproxy,direct
# go env -w GOPROXY=https://goproxy.io,direct
go get -u github.com/urfave/cli/v3
```

```shell
go get -u all
```

### mod

```shell
go mod download
```

```shell
go mod tidy
```

### test

```shell
go test ./... -v
```

## build

```shell
# 简化
go build main.go
```

```shell
# 完整
make release
```

## 参数

| 参数                     | 说明                                                         | 默认值  |
|--------------------------|--------------------------------------------------------------|---------|
| `--port` / `-p`          | HTTP 端口                                                    | `8080`  |
| `--secret` / `-s`        | HMAC-SHA256 签名密钥，为空代表不验证签名                     | 空      |
| `--skip-private-message` | 跳过 private_message（私信）类型的话题/帖子相关 Webhook 通知 | `false` |

## 实现

| 事件类型       | 事件                                 | 进度 | 说明                 |
|----------------|--------------------------------------|------|----------------------|
| ping           | ping                                 | ✅   | 测试联通性           |
| assign         | assigned                             | ✅   | 话题指派             |
| assign         | unassigned                           | ✅   | 话题取消指派         |
| solved         | accepted_solution                    | ✅   | 接受解决方案         |
| calendar_event | calendar_event_created               | ✅   | 日历事件创建         |
| calendar_event | calendar_event_updated               | ✅   | 日历事件更新         |
| category       | category_created                     | ✅   | 分类创建             |
| category       | category_destroyed                   | ✅   | 分类删除             |
| category       | category_updated                     | ✅   | 分类更新             |
| chat_message   | chat_message_created                 | ✅   | 聊天消息创建         |
| chat_message   | chat_message_trashed                 | ✅   | 聊天消息删除         |
| group          | group_created                        | ✅   | 群组创建             |
| group          | group_destroyed                      | ✅   | 群组删除             |
| group          | group_updated                        | ✅   | 群组更新             |
| notification   | notification_created1                | ✅   | 通知创建             |
| notification   | notification_created2                | ✅   | 通知创建             |
| notification   | notification_created3                | ✅   | 通知创建             |
| notification   | notification_created4                | ✅   | 通知创建             |
| notification   | notification_created5                | ✅   | 通知创建             |
| notification   | notification_created6                | ✅   | 通知创建             |
| notification   | notification_created7                | ✅   | 通知创建             |
| notification   | notification_created8                | ✅   | 通知创建             |
| notification   | notification_created9                | ✅   | 通知创建             |
| notification   | notification_created11               | ✅   | 通知创建             |
| notification   | notification_created12               | ✅   | 通知创建             |
| notification   | notification_created14               | ✅   | 通知创建             |
| notification   | notification_created16               | ✅   | 通知创建             |
| notification   | notification_created20               | ✅   | 通知创建             |
| notification   | notification_created25               | ✅   | 通知创建             |
| notification   | notification_created27               | ✅   | 通知创建             |
| notification   | notification_created28               | ✅   | 通知创建             |
| notification   | notification_created29               | ✅   | 通知创建             |
| notification   | notification_created34               | ✅   | 通知创建             |
| notification   | notification_created37               | ✅   | 通知创建             |
| notification   | notification_created38               | ✅   | 通知创建             |
| notification   | notification_created41               | ✅   | 通知创建             |
| notification   | notification_created42               | ✅   | 通知创建             |
| post           | post_created                         | ✅   | 帖子内容创建         |
| post           | post_destroyed                       | ✅   | 帖子删除             |
| post           | post_edited                          | ✅   | 帖子编辑             |
| like           | post_liked                           | ✅   | 帖子点赞             |
| post           | post_recovered                       | ✅   | 帖子恢复             |
| reviewable     | reviewable_created                   | ✅   | 审核创建             |
| reviewable     | reviewable_score_updated             | ✅   | 审核分数更新         |
| reviewable     | reviewable_transitioned_to           | ✅   | 审核状态转换         |
| tag            | tag_created                          | ✅   | 标签创建             |
| tag            | tag_destroyed                        | ✅   | 标签删除             |
| tag            | tag_updated                          | ✅   | 标签更新             |
| topic          | topic_closed_status_updated          | ✅   | 话题关闭状态更新     |
| topic          | topic_created                        | ✅   | 话题创建             |
| topic          | topic_destroyed                      | ✅   | 话题删除             |
| topic          | topic_edited                         | ✅   | 话题编辑             |
| topic          | topic_pinned_globally_status_updated | ✅   | 话题全局置顶状态更新 |
| topic          | topic_pinned_status_updated          | ✅   | 话题置顶状态更新     |
| topic          | topic_recovered                      | ✅   | 话题恢复             |
| topic          | topic_visible_status_updated         | ✅   | 话题可见状态更新     |
| topic_voting   | topic_upvote                         | ✅   | 话题投票             |
| topic_voting   | topic_unvote                         | ✅   | 话题取消投票         |
| group_user     | user_added_to_group                  | ✅   | 用户加入群组         |
| group_user     | user_removed_from_group              | ✅   | 用户移出群组         |
| user_badge     | user_badge_granted                   | ✅   | 用户徽章授予         |
| user_badge     | user_badge_revoked                   | ✅   | 用户徽章撤销         |
| user           | user_approved                        | ✅   | 用户审核通过         |
| user           | user_confirmed_email                 | ✅   | 用户确认邮箱         |
| user           | user_created                         | ✅   | 用户创建             |
| user           | user_destroyed                       | ✅   | 用户删除             |
| user           | user_logged_in                       | ✅   | 用户登录             |
| user           | user_logged_out                      | ✅   | 用户退出             |
| user           | user_suspended                       | ✅   | 用户禁言             |
| user           | user_unsuspended                     | ✅   | 用户解除禁言         |
| user           | user_updated                         | ✅   | 用户更新             |
| user_promoted  | user_promoted                        | ✅   | 用户晋升             |

## 联系我

![wechat-work.jpg](static/wechat-work.jpg)
