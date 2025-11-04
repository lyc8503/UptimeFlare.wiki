## Custom Webhook [Recommended]

Most notification channels support sending messages via their own HTTPS API. You have [these options](https://github.com/lyc8503/UptimeFlare/blob/f541a9939b2b1244137721eb5da2480a1ab3de9a/uptime.config.ts#L91-L114), and you need to refer to the documentation for the notification channel of your choice to fill in them. Optionally, you can setup multiple webhooks by providing an array.

Below are configuration references for some common notification channels:

### Example: Telegram

First, you need to refer to [this document](https://github.com/caronc/apprise/wiki/Notify_telegram) to obtain your own `bot_token` and `chat_id`. Assuming your `bot_token` is `123456:ABCDEF` and your `chat_id` is `5678`, you should configure the webhook as follows.

```typescript
webhook: {
  url: 'https://api.telegram.org/bot123456:ABCDEF/sendMessage',
  payloadType: 'param',
  payload: {
    chat_id: 5678,
    text: '$MSG'
  },
},
```

### Example: Wecom Bot (Wechat)

Get your own Webhook URL following [this doc](https://github.com/caronc/apprise/wiki/Notify_wecombot), assuming it's `https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=abcd`.

```typescript
webhook: {
  url: 'https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=abcd',
  payloadType: 'json',
  payload: {
    msgtype: 'text',
    text: {
      content: '$MSG'
    }
  }
},
```

### Example: Pushover

```typescript
webhook: {
  url: 'https://api.pushover.net/1/messages.json',
  payloadType: 'x-www-form-urlencoded',
  payload: {
    token: 'YOUR_TOKEN_HERE',  
    user: 'YOUR_USER_KEY',
    message: '$MSG',
  },
}
```


## Apprise [Alternative Method]

UptimeFlare used to use [Apprise](https://github.com/caronc/apprise) to send notifications. However, this requires introducing external dependencies and is not the most elegant solution.

If you **a)** <ins>don't know how to configure the webhook mentioned above</ins>, or **b)** <ins>your chosen notification channel doesn't support the HTTPS API</ins>, you can still use the Apprise method described here.  
(For existing users who deployed before **2025/10/15**, you don't need to redeploy Apprise, but you must update your configuration file.)

To setup:

1. Click the button below to deploy apprise on your Vercel account.  
   [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Flyc8503%2Fapprise_vercel)

2. After deploying, you will get a link like `https://testapprise-lyc8503s-projects.vercel.app/`, appending `/notify` to it, and you get the link to the Apprise API server: https://testapprise-lyc8503s-projects.vercel.app/notify

3. Write the URL for sending notifications according to the [Apprise wiki](https://github.com/caronc/apprise/wiki), which has detailed documentation and instructions on how to set up each notification channel.
   e.g. For matrix, your URL is `matrix://{user}:{password}@{matrixhost}/#{room_alias}`.

   If you have multiple recipents, you can use a comma `,` to seperate them.

4. Fill in the `webhook` configuration as follows:
```typescript
webhook: {
  url: 'https://testapprise-lyc8503s-projects.vercel.app/notify',
  payloadType: 'json',
  payload: {
    urls: 'matrix://{user}:{password}@{matrixhost}/#{room_alias}',
    body: '$MSG'
  },
},
```

## Custom callback [Only for javascript developers, advanced]

If you know the javascript language, you can use the `fetch` API in `workerConfig.callbacks` to request the webhook you need and achieve fully customizable request and notification content. Logs printed in the callback using `console.log` can be viewed in the Cloudflare Dashboard.

<mark>WARNING</mark>: Prolonged blocking or excessive CPU time usage in callbacks can cause the entire monitoring to become abnormal. If you don't know how to debug this situation, don't modify the callbacks, use the methods above.