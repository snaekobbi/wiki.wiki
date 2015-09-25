For chatting we use the #snaekobbi channel on [freenode.net](http://freenode.net). The channel is also accessible through [web chat](https://webchat.freenode.net/?url=irc://irc.freenode.net/snaekobbi). Public logs are available at [https://botbot.me/freenode/snaekobbi]().

## Github notifications

To enable notification of a certain Github project to the IRC channel, follow these steps:

1. On the settings page "Webhooks & Services", add a new service of type "IRC" with the following settings:
   - server: `chat.freenode.net`
   - port: `6667`
   - room: `#snaekobbi`
   - long url: :ballot_box_with_check:
2. Enable notifications for all of the events `push`, `pull_request`, `issues`, `issue_comment`, `commit_comment` and `pull_request_review_comment`:

   ```sh
   user=yourname
   password=yourpass
   repo=snaekobbi/foo
   events='["push", "pull_request", "issues", "issue_comment", "commit_comment", "pull_request_review_comment"]'
   url=$( curl -u "$user:$password" \
               -H "Accept: application/json" \
               https://api.github.com/repos/${repo}/hooks \
          | jq -r '.[] | select(.name=="irc").url' )
   curl -u "$user:$password" \
        -H "Accept: application/json" -H "Content-type: application/json" \
        -X PATCH \
        $url \
        -d "{\"events\":$events}"
   ```