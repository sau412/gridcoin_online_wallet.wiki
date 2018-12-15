Welcome to the Gridcoin online wallet wiki!

# Web interface
## User interface

## Administrative interface

# Sending
You can send with web interface or API interface.

# Receiving

# API interface
## Methods
* get_balance - returns your balance
* get_price_in_btc - returns current price in BTC (from coingecko)
* get_price_in_usd - returns current price in USD (from coingecko)
* get_prices_all - returns prices in each known currency: BTC and USD currently. (also from coingecko)
* get_all_receiving_addresses - get your all receiving addresses and received funds for each address.
* get_receiving_address_by_uid - get specific receiving address and received funds.
* new_receiving_address - create new receiving address.
* get_all_transactions - get all transactions.
* get_transaction_by_uid - get specific transactions.
* send - send specific amount to specific address.

## Errors
### Common errors
* API disabled
* API key is not set
* Unknown API key
* Method is not set
* Unknown method
### Method 'get_receiving_address_by_uid'
* Wrong address uid
### Method 'get_transaction_by_uid'
* Wrong transaction uid
### Method 'send'
* Wrong amount
* Wrong address
* Sending error