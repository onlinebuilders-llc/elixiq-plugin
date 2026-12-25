# ElixIQ plugin

Watch and handbag trade prices in Claude, ChatGPT and other AI apps.

[ElixIQ.io](https://www.elixiq.io) reads offers for luxury watches and handbags from trade groups and makes them searchable. This plugin connects your AI app to it, so you can ask for prices and offers in plain language.

## What you can ask

- What is the median asking price of a Rolex 126610LN?
- Find offers for a Patek Philippe 5711/1A-010.
- Someone offers me a 126710BLRO for 21,500 dollars. How does that compare?
- Which watches in my inventory are priced above the market?

## What it does

| Without signing in | With your ElixIQ account |
|---|---|
| Search public watch offers | Search the latest messages from trade groups |
| Median asking price of a reference | Search your own linked groups |
| Marketplace listings | Price range and 12-month trend of a reference |
| | Read your inventory and see your remaining searches |

It also contains two skills: **price-check** judges the price of one watch, **inventory-check** compares your inventory with the market.

The plugin only reads. It cannot publish, change or buy anything.

## Install

**Claude Code**

```
/plugin marketplace add onlinebuilders-llc/elixiq-plugin
/plugin install elixiq@elixiq
```

Then run `/mcp`, choose ElixIQ and sign in if you want to use your account.

**Claude, ChatGPT, Cursor and other apps:** see [elixiq.io/connect](https://www.elixiq.io/connect).

The package for the ChatGPT directory is in the `openai` branch.

## Data and privacy

The plugin contains no code that runs on your computer. It declares one remote server, `https://www.elixiq.io/api/mcp`, and your AI app sends your search terms there. If you connect your account, you sign in on elixiq.io and allow access there; the plugin never sees your password. You can disconnect at any time in your ElixIQ profile.

Phone numbers, email addresses and links are removed from message texts, and the names of senders and groups are not passed on. A name that someone wrote into the text itself can remain. Details: [privacy policy](https://www.elixiq.io/privacy).

All prices are asking prices from trade offers, not sold prices and not an appraisal.

## Support

[elixiq.io/support](https://www.elixiq.io/support) or info@elixiq.io

## Licence

The files in this repository are under the MIT licence. The ElixIQ name and logo are not part of it, and using the service is subject to the [terms](https://www.elixiq.io/terms).
