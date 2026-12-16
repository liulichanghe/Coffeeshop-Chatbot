# Coffeeshop Chatbot

Workspace for the coffee shop business agent.

## Layout

| Folder | Purpose |
|---|---|
| `Data/` | Cost, revenue and sales spreadsheets the agent reads |
| `Reports/` | Plans, projections and analyses the agent writes |

The agent runs in its own terminal container (`bcp-coffee-terminal`) and is
attached to the `Coffee Shop Agent` preset in Open WebUI. It is visible to the
admin only and is not shared with the BCP team.

## Syncing

Edit on the PC, commit, push. On the VM:

```
docker exec bcp-coffee-terminal ...
```

or simply pull in `~/Coffeeshop-Chatbot`.
