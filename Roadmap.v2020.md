## Static Websites: Single HTML page
- [x] HTML + Metro + Vue. ([THML file](https://github.com/taurenshaman/payhub/blob/master/src/SinglePages/Vue%2BMetro.html)) #20201202

## Common
- [ ] Creator mode: for owner/creator of the website
   - [x] Show a list of currencies stored in client JavaScript file.
   - [ ] Add currency with address: the address will contains all money including consumed and locked (users will consume in the future).
      - consumed money: already blonged to the website owner/creator
      - locked: users' balance
- [x] User mode: for normal users
   - [x] add address of some currency, set tooltip name [#20201217](https://github.com/taurenshaman/payhub/commit/28a97a966336a6e17f43227dee4091272b94883b)
- [ ] ~~ETH support: web3.js~~ `suspended, because of high transaction fee`
   - [ ] parse trasaction to restore the recharge action if the balance in PayHub didn't update.
- [ ] ~~Bitcoin support~~ `suspended, because of high transaction fee`
   - [ ] parse trasaction to restore the recharge action if the balance in PayHub didn't update.

## P2P mode #fees
~~- [ ] Creator mode: for owner/creator of the website~~
- [ ] User mode: for normal users
   - [ ] transfer directly: flow on the chain
- [ ] ~~ETH support: web3.js~~ `suspended, until low transaction fee (layer2?)`
   - [ ] copy address (Open your own wallet **manually**)
   - [ ] call/open wallet extension of the browser
   - [ ] transfer to another address
- [ ] ~~Bitcoin support~~ `suspended, because of high transaction fee`
   - [ ] copy address (Open your own wallet **manually**)
   - [ ] call/open wallet extension of the browser
   - [ ] transfer to another address


## Platform center mode #no-fees
Money flows in the platform. So there is no fees while transfer to other users until you withdraw to your address.
- [ ] Creator mode: for owner/creator of the website
   - [ ] withdraw deposit( transfer the consumed money to other addresses): platform -> the chain
- [ ] User mode: for normal users
   - [ ] recharge: the chain -> platform
   - [ ] withdraw deposit( transfer to this address from payhub): platform -> the chain
   - [ ] transfer: flows in platform
- [ ] ~~ETH support~~ web3.js: `paused, until low transaction fee (layer2?)`
   - [ ] recharge
   - [ ] withdraw deposit
- [ ] ~~Bitcoin support~~ `paused, because of high transaction fee`
   - [ ] recharge
   - [ ] withdraw deposit

## Maintenance
- [ ] Create a DAO: molochdao || aragon