Logging is done via the Myriade Dev gmail account on logdna.com.

## Miner API
This API is very rudimentary and will be changed
```js
miner: {
  name: accountData.name,
  email: accountData.email,
  myriade_credits_balance: mc, // The current balance
  myriade_credits: minerData.myriade_credits, // An time series that stores the balance at set timestamps
  monero_balance: minerData.monero_balance, // The user's Monero balance
  hashrates: minerData.hashrates, // A time series that stores the hashrate of the user at set timestamps
  average_hashrate: 0, // The average of the hashrates in a rolling window
  shares: [], // Lottery tickets
}
```