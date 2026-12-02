## Your accounts

| Service | Where | Username | Password | What you can do |
| --- | --- | --- | --- | --- |
| Gitea | `gitea` machine, web port | `alice` | `alice` | Write to `Wonderland/twiddledee` (push commits and tags); read the public `Wonderland/twiddledum` |

`alice` is a Gitea account only: it doesn't exist in Jenkins (the `jenkins` machine). The
machines' addresses are on the lab page once the lab is running.

Clone the dependency with your Gitea account:

```
git clone http://alice:alice@<gitea address>/Wonderland/twiddledee.git
```
