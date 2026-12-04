# Albion Refine

An Android app for Albion Online that shows which refining, flipping and Black Market deals make the most silver. It reads live prices from the [Albion Online Data Project](https://www.albion-online-data.com/) for the East, West or Europe server.

## Features

- **Refine tab:** ranks ore, wood, hide and fiber refining from T3 to T8, including enchants .1 to .3, with or without focus, and your own tax and station fee.
- **Silver to spend:** shows how many refines you can afford and your total profit. It can also limit each deal to what normally sells within a number of days.
- **Flips tab:** finds resources that are cheap in one city and pricier in another.
- **Black Market tab:** compares city gear prices (T4 to T7 weapons and armor) with the Black Market top bid.
- **Price checks:** shows how old each price is with a live timer, ignores prices older than a limit you choose, and can refresh by itself.
- **Sales info:** shows items sold per day and a daily price bar chart over 7, 14 or 30 days.
- **Travel:** shows teleport distances between cities and lets you mark trips that cross a red zone, so you can hide those deals.
- **Filters:** tier range, buy city, resource, and sort by total profit, profit each or return on cost.

## Install

1. Open the **Releases** page of this repository.
2. Download the latest `AlbionRefine-v1.N.apk` from Assets.
3. Open the file on your Android phone and allow installing from that source when asked.

New versions install over the old one.

## How it is built

`albion-refining.html` is the whole app. A GitHub Actions workflow (`.github/workflows/build.yaml`) wraps it in a small Android WebView app, signs it with the key stored in `release.keystore`, and publishes the APK as a release. Pushing a change to the HTML file starts a new build.

To change the app, edit `albion-refining.html` and commit.

## Good to know

- Prices come from players who upload market data, so rarely traded items can be out of date. Check the in-game market before you buy.
- Flips and Black Market deals do not show how many items are for sale.
- The Black Market list covers only a sample of common gear at normal quality.
- Enchanted recipes follow the usual pattern. Confirm one in game before a big buy.
- Stone blocks are not included.

## Credits and disclaimer

Price data comes from the Albion Online Data Project and its contributors. This is a fan-made tool and is not affiliated with Sandbox Interactive or Albion Online.
