%{
  title: "Atproto identity resolution and search accuracy",
  author: "Johanna Larsson",
  tags: ~w(atproto tern rust nightjar),
  description: "Nightly accuracy measurement scenarios helped me find bugs in typeahead.cove.town and improve the service."
}
---

I’ve been running my atproto account typeahead and identity resolution service at [https://typeahead.cove.town](https://typeahead.cove.town) for more than a month now. I’ve previously [written about building it](https://jola.dev/posts/tern-atproto-typeahead), and the code that powers it is [open source](https://tangled.org/jola.dev/tern). It’s fully hosted in the EU on Hetzner and [bunny.net](https://bunny.net?ref=f0l8865b7g).

This blog post introduces a typeahead and identity resolution accuracy measurement service, [nightjar.cove.town](http://nightjar.cove.town), which runs nightly and takes a random set of input accounts and runs scenarios against [typeahead.cove.town](http://typeahead.cove.town) and other services. I’ve been using this to find bugs and improve the behavior of my service.

## Staying up to date

A service like this relies heavily on the relay and jetstream to stay up to date and prevent stale results. When you change your account handle that triggers an identity event, an [typeahead.cove.town](http://typeahead.cove.town) can refresh your account and represent the new handle, often within a second. Equally when you change your Bluesky profile display name, migrate your account, and much more, each one can be tracked as an event and every service that tracks that information can subscribe to it and update.

Some information, like follower count, is not available through relay/jetstream events. Additionally relay/jetstream events are a lossy mechanism for tracking changes. There is no guarantee that every single event shows up, or in the right order. The relay and the jetstream are optimizations that make it easier to build on atproto, but the source of truth is always going to be the PDSs that make the actual record updates, or the PLC that tracks identities.

So we need a second mechanism to stay up to date, which is polling. [typeahead.cove.town](http://typeahead.cove.town) does a weekly stale scan of every active account that it’s aware of, all ~43M of them. This translates to something like a constant 170 RPS, week over week. To retrieve up to date account information I use a combination of [@bad-example.com](https://bsky.app/profile/bad-example.com)’s Slingshot (with my own tweaks) for mini docs and profile records, Bluesky’s AppView for `getProfile`, and a relay for confirming whether accounts are still active.

It’s a whole lot of requests. To illustrate just how many, originally I used Cloudflare’s 1.1.1.1 for DNS lookups but they eventually started throttling me, slowing down each lookup until it took several seconds. Resolving atproto account handles takes *a lot* of DNS lookups. 

## But does it work?

So I’ve got a custom Slingshot, pointed at the Eurosky PLC because it’s closer, and I’m hammering Bluesky’s (public cached) AppView, and occasionally checking the relay for inactive accounts. Everything has been tweaked, with timeout overrides and customizations, until it runs incredibly smoothly. I can hit peaks of 280 RPS on my Slingshot instance, without any impact on memory used.

But does it work?

The first public endpoint I supported was account typeahead search, also known as `app.bsky.actor.searchActorsTypeahead`. To prove to myself and others that it works I set up a test input on [typeahead.cove.town](http://typeahead.cove.town), feel free to go there and try it out! It should be snappy. Out of curiosity, I also [set up a comparison demo](https://drop.jola.dev/typeahead-comparison/), which simultaneously searches three different services, which showcases both performance and accuracy. I also ran lots of one-off comparisons and I tried to cover lots of different scenarios, such as display names with non-latin letters. I was pretty happy with the results, but I had no way to prove anything. Part of the problem of course is that it’s subjective whether `@oyster.cafe` or `@oysterboy-redux.bsky.social` should show up first when searching for `oyster`. Both are prefix matches, both are active accounts. There’s no obvious solution.

*Side-note, one of the most annoying things with Bluesky’s typeahead search is that if you type in the first part of your handle and add a dot, like `jola.`, it fails to show handles that begin with that prefix. The dot makes it freak out.*

Later I added support for `com.atproto.identity.resolveHandle` which converts handles into DIDs, and `blue.microcosm.identity.resolveMiniDoc`, which takes either a handle or a DID and returns the PDS host, signing key, handle, and DID for that account.

Now the correctness of these endpoints is not subjective. There is a correct response for each request. That’s where things get interesting!

## nightjar

[Nightjar](https://nightjar.cove.town/) is designed to stress test the accuracy of services that offer typeahead search, handle resolution, and mini doc resolution. It does this by grabbing a random set of accounts and checking them against the different scenarios that I’ve defined, such as “account shows up in actor search”, “resolves the correct did”, and “handle is updated within an hour of change”. As of writing this, there are 9 active scenarios.

**It is very important for me to note that this is not a scoreboard. nightjar does not measure which service is better and every service has its own tradeoffs. The measurements should be taken only for what they are, confirmation of behavior or opportunities to improve behavior.**

The accounts are fetched by taking randomly generated starting points across the spectrum of DIDs and grabbing some number of contiguous DIDs, currently in batches of twenty. To avoid spoiling the results by warming the caches of each service, nightjar currently grabs 8,000 different active accounts this way, meaning accounts don't get re-used across scenarios.

Additionally, it uses the PLC log to fetch recently changed accounts and inactive accounts for the corresponding scenarios. With all the inputs collected it executes all the of required requests, retrying on rate limits (this is mainly waow.tech, no other service seems to be rate limited). The full nightly run takes a bit under an hour.

You can click into each scenario and drill into the data, filtering on PDSs, hosts, and successful versus failed requests. You can also inspect each individual request and response, with response bodies and status codes, as well as latencies. Finally, you can download all the raw data and run your own analysis own it, using the download button on the top right.

## What I’ve learned

Nightjar helped me catch several tricky bugs in the tern codebase. The first one was account handle changes. I’m listening to the jetstream and when I get an identity event I resolve that identity with Slingshot to see the updated handle. Except, Slingshot would only occasionally be up to date itself at that point. Slingshot also listens to the same events, but it can get backed up and those events can get stuck in a queue behind other work, not to mention that Slingshot continues to serve the stale result until it has had the time of actually resolving the handle, which can take many seconds.

So in practice I kept fetching the stale handle from Slingshot on identity events. The solution was a patch in Slingshot that adds a `?force_resolve=true` query param where Slingshot invalidates the cache and re-resolves the identity while the caller is waiting. This massively cut down on incorrect handles after identity events, although there are still timing issues here where sometimes Bluesky will not resolve a handle immediately after the account is created or changed. I’m planning on adding a second 5 minute later check to mitigate this.

The second fascinating bug I found was that while [typeahead.cove.town](http://typeahead.cove.town) tracks active and inactive accounts, and if an account becomes inactive it reflects that, if there’s an account that it has never seen before, and the first time it sees it is a jetstream event, then it would incorrectly record it as an active account. So when Bluesky started the KEM key rollout and updated millions of inactive accounts, I incorrectly recorded *some* of them as active. And the worst part was that I had no way to detect an account as inactive after the fact, there was no self-healing step. The solution was to check previously unseen accounts in the Bluesky AppView, and if it didn’t have them, follow up by checking the relay for the account status.

I could of course go straight to the PDS for this information, but many PDSs are self-hosted and I want to be respectful of that, and not put unnecessary load on them. The relay works great, at least for the small subset of accounts not returned by the Bluesky AppView.

## Closing notes

I’m really happy with how [typeahead.cove.town](http://typeahead.cove.town) is performing. It’s so fast and light that I’ve deferred rate limiting it, although to be clear that’s not an invitation for abuse and can change over time. It sits behind [bunny.net](https://bunny.net?ref=f0l8865b7g)’s CDN services and is surprisingly fast across the world thanks to its backbone and acceleration features. [Nightjar](https://nightjar.cove.town/) does include latency measurements at the bottom, but it runs from the same part of the world that the typeahead service does, so please check latencies from your location and the location of your users before you decide what is faster!

But the biggest takeaway from me is how well it resolves handles and mini docs. I went into it building this with the hunch that you could store all the accounts on the atmosphere in a single service and keep them all up to date mostly relying on the jetstream, with eventual self-healing through the stale scan, and it actually worked. Unlike Slingshot, which is fast when it has an account cached, but a lot of the time needs to go out and fetch the data, [typeahead.cove.town](http://typeahead.cove.town) can consistently respond in milliseconds on every request, with minimal effort. 

As an upcoming feature I’m looking at setting up live data replication to potentially run multiple instances of tern behind [typeahead.cove.town](http://typeahead.cove.town), giving you even faster responses wherever you are.
