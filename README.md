# lists

Community-managed lists consumed by Bitsocial clients (5chan, Seedit).

To add your community, vote for it with a [5chan Pass](https://5chan.app/#/pass) or [Seedit Gold](https://seedit.app/#/gold) on its directory page in the app. No approval is needed. You can also submit a pull request, which the developers review, or contact devs on Telegram [@bitsocialnet](https://t.me/bitsocialnet).

Votes decide which community each short link opens, such as `/g/` on 5chan or `s/news` on Seedit: the one with the most votes. A directory without votes uses the lists in this repository.

## Repository Layout

- `5chan-directories/5chan-<code>-directory.json`: candidate boards for each 5chan directory code. A directory with votes opens its most voted board; without votes, 5chan chooses the highest-ranked board in the file. Either way, it moves to the next board when the first one is offline or does not meet the directory's requirements.
- `5chan-directories/5chan-directories-defaults.json`: expected 5chan UX defaults and rules keyed by directory code, including directory title and feature defaults. These defaults apply to the directory, not to individual candidate boards.
- `5chan-directories/bitsocial-seeder-communities.json`: seeder-only compatibility list for public communities that existing `bitsocial-seeder` releases should seed even though they are not 5chan directories. It can temporarily mirror communities from another official directory while old seeders only poll `5chan-directories`; remove mirrored entries once those installations have migrated to releases that consume all official directory lists. The filename intentionally does not match `5chan-<code>-directory.json`, so 5chan directory consumers ignore it.
- `seedit-directories/seedit-<code>-directory.json`: versioned candidates, discovery tags, and baseline moderation rules for each contested Seedit short route. `/s/<code>` opens the most voted community or, without votes, the highest-rated finalized candidate, but subscriptions and post permalinks always use exact community addresses.
- `seedit-directories/seedit-directories-defaults.json`: display metadata for Seedit's short routes, keyed by directory code.
- `seedit-default-subscriptions.json`: the versioned list of exact communities Seedit subscribes new accounts to by default. `directoryCode` and `directoryRevision` record which finalized short-route snapshot selected an entry, when applicable; existing users review later winner or membership changes before their exact subscriptions change.
- `seedit-directory-criteria.jsonc`: the `@bitsocial/pubsub-voting` authoring manifest for the Seedit directory contests — one contest per directory code in `seedit-directories/seedit-directories-defaults.json` above. The votes order the communities on Seedit's directory pages and choose which one `/s/<code>` opens; subscriptions and default communities keep following the published `seedit-directories` lists. Seedit releases with directory voting fetch this file at runtime and fall back to the copy they ship, which must stay byte-identical to this one. `bitsocial-seeder` does **not** read it by default: add its raw URL to `VOTES_MANIFEST_SOURCES`, after the 5chan one. As with the 5chan manifest below, editing `defaults` or a contest entry silently **forks** the contests it applies to, so **set up the seeders first**, then merge a change here. The gate is the `erc5192-min-balance` rule over the `Seedit Gold` soulbound ERC-721 (ERC-5192, permanently locked) ([`0x87e63A5115cC95c8cd9b94819140c58F5469FF35`](https://etherscan.io/address/0x87e63A5115cC95c8cd9b94819140c58F5469FF35)) on **Ethereum mainnet**. Buckets are 300 mainnet blocks (about one hour at 12 seconds a block) and a vote expires after 720 buckets (about 30 days).
- `whitelist-challenge.json`: public keys exempted from posting challenges.
- `5chan-search-providers.json`: indexers competing to power 5chan's `/search/`. 5chan ranks them the same way it ranks directory boards and searches with the highest-ranked reachable one, rotating to the next when an indexer cannot answer; readers can also pin one from `/search/directory`. Listing requires serving the 5chan search API (`/api/search` and `/api/posts/<cid>`) over HTTPS with CORS open to 5chan clients, since the client renders posts from the signed payload it returns. The filename intentionally does not match `5chan-<code>-directory.json`, so 5chan directory consumers ignore it.
- `5chan-directory-criteria.jsonc`: the [`@bitsocial/pubsub-voting`](https://github.com/bitsocialnet/pubsub-voting) authoring manifest for the 5chan directory contests — one contest per directory code, deciding which candidate board wins that slot. `bitsocial-seeder` fetches this file by default and seeds every derived contest. **Generated, not hand-edited**: it is emitted by `scripts/generate-directory-manifest.ts` in the 5chan directory-voting site repo from `5chan-directories/5chan-directories-defaults.json` above, and this copy must stay byte-identical to the copy the voting client ships. Each contest's pubsub topic is `"bitsocial-votes/" + CID(dag-cbor(criteria))` where `criteria = { ...defaults, ...entry }`, so editing any value here silently **forks** that contest — voters and seeders land on different topics with no error on either side. Change it only by re-running the generator, and roll it out in this order: **upgrade and redeploy the seeders first**, then merge the regenerated file here together with the client redeploy. A seeder running an older `@bitsocial/pubsub-voting` than the manifest's rules recuses from the new criteria and leaves those contests unseeded; flipping this file first therefore strands every contest until the seeders catch up. The current gate is the `erc5192-min-balance` rule over the `5chan Pass` soulbound ERC-721 (ERC-5192, permanently locked) ([`0x4BA3284235410C21cb61132f60d3c1d617355eeF`](https://etherscan.io/address/0x4BA3284235410C21cb61132f60d3c1d617355eeF)) on **Ethereum mainnet** — the rule reads `balanceOf` *and* asserts `supportsInterface(0xb45a3c0e)` at the same pinned block, so a gate contract that does not declare its tokens locked admits nobody. Buckets are 300 mainnet blocks (about one hour at 12 seconds a block) and a vote expires after 720 buckets (about 30 days).

>### What is this?
These lists provide default discovery for Bitsocial clients. Seedit's short routes are mutable recommendations, while account subscriptions and permanent post links remain pinned to exact addresses. New Seedit accounts subscribe to exact default communities, and existing users review later changes unless they explicitly enabled automatic switching for a route. Any user can still connect directly to communities outside these lists.

## Requirements to have your community included

These apply to the lists in this repository.

- 99% uptime: your community must be online 24/7 to appear by default in our clients.
- non-random topic: communitys about specific topics are preferred, such as technology, movies, anime, business, etc.
- unique topic: please check if your community's topic is already taken in our list.
- no self-promotion, unless in partnership: please contact the @bitsocialnet org devs for partnership inquiries.

>### Isn't this list supposed to be decentralized? Why are there requirements to have my community included?
This list is not mandatory on Bitsocial itself, which is fully decentralized: nobody can stop a Bitsocial user from connecting P2P to your community, if they know its address.

However, the developer of each Bitsocial client effectively holds veto power over these lists and over whether votes count, since both have to be implemented in the code of the client. If you don't like how a Bitsocial client dev implements this list, you are always free to create your own Bitsocial client, even using your own list.

Our web and desktop clients (Seedit, 5chan) don't use blacklists. You can use our clients to connect to any specific community by using its address, whether it's included in this default list or not.

## License

GPL-3.0-or-later — see [LICENSE](LICENSE).
