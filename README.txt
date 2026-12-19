STOCK ALERT TRACKER
===================

A single-page web app to track stock and index prices and get alerts when a
trigger price is crossed. It works on phone and PC, covers Indian (NSE/BSE),
US and major world indices, syncs across your devices, and can send Telegram
alerts even when the page is closed.

Everything runs on free services:

(Piece | What it does | Cost)
  * index.html on GitHub Pages: The tracker page - Free
  * Yahoo Finance (via a proxy): Live price data (may be delayed up to 15 min)
    - Free
  * Firebase Realtime Database: Syncs your watchlist and triggers between
    devices - Free
  * Cloudflare Worker: Price proxy + checks alerts every minute - Free
  * Telegram bot: Sends the phone notifications - Free

----------------------------------------------------------------------

1. WHAT THE PAGE DOES
---------------------

- Add a stock by typing a symbol or tapping a preset chip.
- Set a trigger for it: Rises to/above or Falls to/below a price.
- Every trigger appears as a row in one table: stock, live price and day
  change, condition, trigger price (and how far away it is), status (Waiting /
  Triggered), and actions.
- Filter the table by All / Waiting / Triggered.
- Delete a trigger or a stock with the trash-can button, and re-arm a
  triggered alert with the re-arm button.
- Browser alerts (banner, beep, vibration, notification) fire while the page
  is open.
- Telegram alerts fire from the Cloudflare Worker even when the page is
  closed.

Symbol formats
~~~~~~~~~~~~~~

(Market | Format | Examples)
  * US stocks: Plain ticker - AAPL, TSLA, NVDA
  * India NSE: .NS suffix - RELIANCE.NS, TCS.NS
  * India BSE: .BO suffix - RELIANCE.BO
  * Indices: ^ prefix - ^NSEI (Nifty 50), ^BSESN (Sensex), ^NSEBANK (Bank
    Nifty), ^GSPC (S&P 500), ^DJI (Dow), ^IXIC (Nasdaq), ^FTSE, ^N225
    (Nikkei), ^HSI (Hang Seng), ^GDAXI (DAX)
  * Always-live (good for testing): BTC-USD, ETH-USD

Prices come from Yahoo Finance and can be delayed by up to 15 minutes. Indian
and US markets are closed at weekends, so those prices only move during
trading hours.

----------------------------------------------------------------------

2. HOST IT ON GITHUB PAGES
--------------------------

1. Sign in at github.com and click + -> New repository. Name it stock-tracker,
   set it to Public (free GitHub Pages needs a public repo), and click Create
   repository.
2. Make sure the file is named index.html.
3. In the repo click Add file -> Upload files, drag index.html in, and Commit
   changes.
4. Go to Settings -> Pages. Under Build and deployment choose Deploy from a
   branch, branch main, folder / (root), then Save.
5. After 1–2 minutes your site is live at
   https://YOUR-USERNAME.github.io/stock-tracker/.
6. On your phone, open the link and use Add to Home Screen.

To update the page later, upload a new index.html (Add file -> Upload files)
and hard-refresh.

NOTE: Always use the same link. Your data is stored per web address, so a
different link will look empty until you link it with your sync code.

----------------------------------------------------------------------

3. SET UP THE CLOUDFLARE WORKER (PRICE PROXY)
---------------------------------------------

Public price proxies are unreliable and some block sites hosted on github.io.
A free Cloudflare Worker is the dependable fix, and the same Worker later
sends your Telegram alerts.

1. Sign up at dash.cloudflare.com (free).
2. Go to Workers & Pages -> Create -> Start with Hello World! -> Deploy.
3. Click Edit code, delete everything, and paste the full code from Section 6.
   Click Deploy.
4. Copy your worker address, e.g. https://stock-proxy.yourname.workers.dev.
5. In the tracker tap the Proxy button (gear icon), paste the address (no
   trailing /) and press OK. Repeat on each device.

Quick check: open this in a browser (use your own address) and you should see
JSON containing a price:

    https://YOUR-WORKER.workers.dev/?url=https://query1.finance.yahoo.com/v8/finance/chart/AAPL

----------------------------------------------------------------------

4. SET UP SYNC ACROSS DEVICES (FIREBASE)
----------------------------------------

1. Go to console.firebase.google.com, sign in, and click Create a project
   (Analytics can be off).
2. Open Build -> Realtime Database -> Create Database. Pick any location and
   choose Start in locked mode.
3. Open the Rules tab, replace everything with the rules below, and click
   Publish:

       {"rules":{"sync":{"$code":{".read":true,".write":true}}}}

   Only someone who knows your long random sync code can read or write your
   data, and nobody can list other codes.
4. On the Data tab, copy the database URL, e.g.
   https://yourproject-default-rtdb.firebaseio.com.
5. In the tracker click Enable sync and paste the database URL. A sync code
   appears.
6. On your other devices open the tracker, paste the code into the box and
   click Link device.

Keep the sync code private: anyone who has it can see your watchlist.

----------------------------------------------------------------------

5. SET UP TELEGRAM ALERTS (WORKS WITH THE PAGE CLOSED)
------------------------------------------------------

5.1 Create a bot
~~~~~~~~~~~~~~~~

1. In Telegram, search for @BotFather and send /newbot. Choose a name and a
   username ending in bot.
2. BotFather replies with a token like 123456789:AAH.... Keep it private.
3. Open your new bot, press Start, and send it any message, e.g. "hi".
4. In a browser open https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates,
   replacing <YOUR_TOKEN>. Copy the number after "chat":{"id":. That is your
   chat ID.

5.2 Add variables to the Worker
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In the Worker go to Settings -> Variables and Secrets -> Add and create:

(Name | Value)
  * TG_TOKEN: The bot token from BotFather
  * TG_CHAT: Your chat ID (for several people, separate IDs with commas, e.g.
    111111111,222222222)
  * SYNC_KEY: Your sync code from the tracker's "Sync is on" box, without
    https://. It looks like
    yourproject-default-rtdb.firebaseio.com/sync/abc123...

Deploy again if asked.

5.3 Add the schedule
~~~~~~~~~~~~~~~~~~~~

Go to Settings -> Triggers -> Cron Triggers -> Add and enter:

    * * * * *

This runs the check every minute. Use the line below for every 5 minutes:

    */5 * * * *

5.4 Test it
~~~~~~~~~~~

- https://YOUR-WORKER.workers.dev/?test=1 should reply telegram status=200 and
  a Telegram message arrives.
- https://YOUR-WORKER.workers.dev/?run=1 checks your alerts right now and
  replies something like checked 3 symbols, alerts sent: 0.

5.5 Send alerts to another phone or account
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Either:

- Add their chat ID: they open your bot and press Start, then message
  @userinfobot (or send the bot a message and read getUpdates) to get their
  ID. Add it to TG_CHAT, comma-separated.
- Use a Telegram group: create a group, add the bot, send a message in it,
  read the group's chat ID (a negative number like -100...) from getUpdates,
  and put that in TG_CHAT.

Everyone listed receives every alert, because they all share one alert list.

----------------------------------------------------------------------

6. FULL WORKER CODE
-------------------

Paste this into Edit code in your Cloudflare Worker (replacing everything) and
click Deploy.

    export default {
      async fetch(req, env) {
        const p = new URL(req.url).searchParams;
    
        if (p.get("test")) {
          const r = await push(env, "Test", "Alerts are working on this device.");
          return new Response("telegram status=" + r.status + " " + (await r.text()).slice(0, 200));
        }
        if (p.get("run")) {
          return new Response(await run(env));
        }
    
        // Price proxy for the web page
        const u = p.get("url");
        if (!u || !/^https:\/\/query[12]\.finance\.yahoo\.com\//.test(u))
          return new Response("bad request", { status: 400 });
        const r = await fetch(u, { headers: { "User-Agent": "Mozilla/5.0" } });
        return new Response(r.body, {
          status: r.status,
          headers: { "Access-Control-Allow-Origin": "*", "Content-Type": "application/json" }
        });
      },
    
      async scheduled(event, env, ctx) {
        ctx.waitUntil(run(env));
      }
    };
    
    async function push(env, title, body) {
      const ids = String(env.TG_CHAT || "").split(",").map(s => s.trim()).filter(Boolean);
      let last = new Response("TG_CHAT is not set", { status: 400 });
      for (const id of ids) {
        last = await fetch(`https://api.telegram.org/bot${env.TG_TOKEN}/sendMessage`, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ chat_id: id, text: "🚨 " + title + "\n" + body })
        });
      }
      return last;
    }
    
    async function price(sym) {
      for (const h of ["query1", "query2"]) {
        try {
          const r = await fetch(
            `https://${h}.finance.yahoo.com/v8/finance/chart/${encodeURIComponent(sym)}?interval=1d&range=1d`,
            { headers: { "User-Agent": "Mozilla/5.0" } }
          );
          const j = await r.json();
          const v = j.chart.result[0].meta.regularMarketPrice;
          if (v != null) return v;
        } catch (e) {}
      }
      return null;
    }
    
    async function run(env) {
      try {
        if (!env.SYNC_KEY) return "SYNC_KEY variable is missing";
        const key = env.SYNC_KEY.trim().replace(/^https?:\/\//, "").replace(/\.json$/, "");
        const url = "https://" + key + ".json";
        const res = await fetch(url);
        const txt = await res.text();
        if (!res.ok) return "firebase error " + res.status + ": " + txt.slice(0, 150);
        const d = JSON.parse(txt);
        if (!d || !Array.isArray(d.items))
          return "no data at this key (is sync enabled and does the key end with /sync/<code>?)";
    
        const updates = {};
        const cache = {};
        let sent = 0;
        for (let i = 0; i < d.items.length; i++) {
          const it = d.items[i];
          const alerts = it && it.alerts ? it.alerts : [];
          if (!alerts.some(a => a && !a.fired)) continue;
          if (!(it.sym in cache)) cache[it.sym] = await price(it.sym);
          const q = cache[it.sym];
          if (q == null) continue;
          for (let j = 0; j < alerts.length; j++) {
            const a = alerts[j];
            if (!a || a.fired) continue;
            if ((a.dir === "above" && q >= a.target) || (a.dir === "below" && q <= a.target)) {
              await push(env, "Price alert: " + it.sym,
                `${it.sym} is ${a.dir === "above" ? "above" : "below"} ${a.target} - now ${q}`);
              updates[`items/${i}/alerts/${j}/fired`] = true;
              sent++;
            }
          }
        }
        if (sent) {
          updates.ts = Date.now();
          await fetch(url, { method: "PATCH", body: JSON.stringify(updates) });
        }
        return "checked " + d.items.length + " symbols, alerts sent: " + sent;
      } catch (e) {
        return "error: " + e.message;
      }
    }

----------------------------------------------------------------------

7. BROWSER ALERTS VS TELEGRAM ALERTS
------------------------------------

Both read the same alert list and share one "triggered" flag, so whichever
checks first fires the alert and marks it triggered.

- Tick "Server sends alerts" in the Sync is on box on a device if you want
  Telegram to always be the one that fires. The page on that device then shows
  alerts but doesn't fire them, so you won't miss a Telegram message because a
  tab was open. The setting is per device.
- Leave it unticked if you want banners, beeps and notifications in the
  browser. Telegram then only gets alerts the page didn't catch first.
- Server checks run every minute, so Telegram alerts can arrive up to a minute
  late.
- Press the re-arm button on a triggered alert to watch it again. The server
  will watch it again.
- If you set a trigger that is already true, it fires immediately in the
  browser (or on the next server check when "Server sends alerts" is ticked).

----------------------------------------------------------------------

8. TROUBLESHOOTING
------------------

(Problem | What to check)
  * "Couldn't get a price for 'XYZ'": The symbol may be wrong, or the free
    public proxies are blocked. Try AAPL. If it also fails, set up the
    Cloudflare Worker (Section 3) and add it under the Proxy setting.
  * Prices don't move: The market may be closed (weekend or after hours).
    BTC-USD trades 24/7 and is good for testing.
  * "Sync setup failed" / HTTP 401, "Permission denied": Firebase rules are
    not published. Paste the rules from Section 4 and click Publish.
  * HTTP 404 on Enable sync: The database URL is wrong. Copy it from the
    Realtime Database Data tab.
  * Network error / blocked: An ad-blocker may block firebaseio.com. Try a
    private window with extensions off.
  * ?test=1 shows telegram status=401: TG_TOKEN is wrong. Copy it again from
    BotFather.
  * ?test=1 shows 400 "chat not found": You haven't pressed Start on the bot,
    or TG_CHAT has a typo.
  * ?run=1 says SYNC_KEY variable is missing: Add SYNC_KEY under Worker
    Settings -> Variables and Secrets and deploy.
  * ?run=1 says no data at this key: SYNC_KEY does not match your tracker's
    sync code. Copy it again, without https://.
  * ?run=1 says alerts sent: 0 but you expected one: The alert may already be
    marked Triggered (re-arm it with the re-arm button), or the price hasn't crossed
    the target.
  * Worker error 1101: Use the code in Section 6, which returns a readable
    error instead of crashing.
  * No Telegram message but the page fired: The page fired first. Tick Server
    sends alerts (Section 7).
  * New features don't appear: Hard-refresh the page, or close and reopen the
    tab. Mobile browsers cache aggressively.

----------------------------------------------------------------------

9. NOTES AND LIMITS
-------------------

- Privacy: Anyone with your sync code can read your watchlist, so keep it
  private. Your Telegram bot token must also stay private, because anyone who
  has it can control your bot.
- Data accuracy: Prices are from Yahoo Finance and may be delayed. Use the
  tracker as a convenience, not as your only source for trading decisions.
- Worker limits: The Cloudflare free plan allows 100,000 requests a day and
  about 50 outgoing requests per run, which is enough for roughly 40 symbols
  with active alerts checked every minute.
- Per-device settings: The proxy address and the "Server sends alerts"
  checkbox are stored per browser, so set them on each device.
- Not financial advice: This is a personal tool. It does not give investment
  recommendations.
