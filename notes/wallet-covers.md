# Getting a collection cover to show in UniSat

**Informative. This is not part of the standard, and no conformance table asks for it.** It records what Aries Labs saw UniSat's wallet do with its own collections, as read on 2027-01-01. UniSat does not document this behaviour, has not confirmed it, and can change it at any time. Nothing here is a guarantee.

## What was seen

UniSat shows a collection's image from a file on its own host, named after the collection's id: `https://static.unisat.io/alkanes/<block>_<tx>.svg`. When that file is missing, the collection has no cover in the wallet, even if its contract answers one.

| collection | bare `1000` answers a cover | first piece and the collection's own unit in one transaction | UniSat's file |
|---|---|---|---|
| HonorAries `2:106402` | yes, 68,809 B | yes, [`7e471ed4…`](https://mempool.space/tx/7e471ed495c376ab8d9f1f79a254c0a8a050354c5c4b7516d3ed9d2cfbcd371d), block 980,935 | saved 75 seconds after the block's timestamp; byte-identical to `1000` |
| Scorpio Orbitals `2:105041` | yes, 4,816 B, already in the block before its first piece | no: piece #0001 was minted without it, [`7fd14aac…`](https://mempool.space/tx/7fd14aaceb6c183ea558c00480ca76098edf038d30f3610ff67bcf010c93e34b), block 981,320 | none (404) |
| Aries Orbitals `2:98433` | no, its `1000` needs an index (STANDARD §9) | no | none (404) |

"The collection's own unit" is the unit of the collection's alkane that the deployer holds. In the HonorAries transaction it sat on one output together with the collection's authority token, so these rows cannot say which of the two mattered, or whether something else did.

**Our reading, not a proven cause:** UniSat saves the cover when it sees the collection's own unit move in a transaction that also mints a piece, and it saves whatever bare `1000` answers at that moment. The HonorAries file still carries the time of that first save, so do not count on a later cover replacing it.

## What to do

1. **Have the final cover on chain first.** `1000` with no argument answers the cover, and `1001` with no argument answers its content type ([STANDARD §12](../STANDARD.md#12--nesting)). Read both back from mainnet before going on.
2. **Keep the public mint closed.**
3. **Mint the first piece from the deployer's wallet, in one transaction that also spends the collection's own unit and returns it to you.**
4. **Check before you open.** Fetch the file above with your collection's id and compare its bytes with your `1000`. Then look at the collection in a UniSat wallet that holds the piece.
5. **If the file is not there, the collection is still sound.** The cover on chain is the cover of record, and any reader that follows §12 shows it. UniSat's file is a copy held on a server.

**Take care with step 3.** The unit and the authority token may be what controls the collection, and losing them cannot be undone. Rehearse the exact transaction on regtest. Choose every input by outpoint, so that no other asset is spent by accident. Carry the piece, the unit and the authority token under a protostone that names the output each one goes to (STANDARD §7, "Moving a piece").

## For wallets

A wallet that reads bare `1000` and `1001` from the collection, as §12 suggests, needs none of this.

## Add what you see

If you try this with your own collection, or know how another wallet picks its cover, open an issue or a pull request with the collection's id, the first piece's transaction and what the wallet showed. A case where it did not work is as useful as one where it did.

*Conditions: `bitcoin-mainnet` · `SUBFROST-gateway-anonymous` · heights 982,552–982,555, and bare `1000` also at 980,935 (HonorAries), 981,319 and 981,320 (Scorpio Orbitals) · UniSat's files read over HTTPS the same hour, timed by their `last-modified` header.*
