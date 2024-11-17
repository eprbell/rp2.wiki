# Adding Per-Wallet Application to RP2

*This is a WIP: please check back later*

## Introduction
This design document focuses on how to add per-wallet application semantics to the RP2 tax engine (RP2 currently only supports universal application). 

For a definition of per-wallet vs universal application check [this article](https://www.forbes.com/sites/shehanchandrasekera/2020/09/17/what-crypto-taxpayers-need-to-know-about-fifo-lifo-hifo-specific-id/). The issue is discussed in the context of RP2 at [#135](https://github.com/eprbell/rp2/issues/135).

## Requirements
The following features are needed:
* the tax engine should support both universal and per-wallet application;
* different countries can support one or both application types. The country plugin should express this;
* some countries (like the US) change their type of application over time. E.g. the US supported both universal and per-wallet application up to 2024, but only per-wallet application after that. The country plugin should express this as well.

## High-Level Design
At a high level the new per-wallet semantics works as follows:
* after parsing ODS input, perform transfer analysis to understand which wallet each lot ends up at after transfers;
* run the tax engine wallet by wallet, rather than globally (as we do now);
* normalize/unify the (per-wallet) outputs of the tax engine before feeding them to the report generators.

This approach strives not to change the tax engine and the report generators (which have been thoroughly tested). It just adds an extra layer between input parser and tax engine (for transfer analysis), and then another layer between tax engine and report generators (for result unification).

Note that:
* transfer analysis isn't simply about tracking lots and where they go: transferring can split a lot into fractions. E.g. if I buy 1 BTC on CB and then send 0.5 BTC to a HW, I start out with one lot and, after transferring, I end up with two lots.
* which method to use for transfers (FIFO, LIFO, etc.)? Some options:
  * FIFO;
  * Same as the accounting method;
  * Let user select a method that may be different than the accounting method.

## Detailed Design
*This is a WIP: please check back later*

### Transfer Analysis
This procedure:
* Receives 1 set of in, out and intra-transactions (reflecting what the user entered in the ODS file).
* Outputs 1 or more sets of in, out and intra-transactions (one per wallet). Each of these sets contains the in, out and intra transactions that originate from that wallet.

Algorithm pseudocode:
```python
@dataclass(frozen=True, eq=True)
class PerWalletTransactions:
  # The accounting method is to decide which lot to pick when transferring funds.
  def __init__(configuration: Configuration, asset: str, accounting_method: AbstractAccountingMethod):
    self.__accounting_method = accounting_method
    self.__in_transactions: AbstractAcquiredLotCandidates = accounting_method.create_lot_candidates([], {})
    self.__out_transactions: List[OutTransactions] = []
    self.__intra_transactions: List[IntraTransactions] = []

# Transfer analysis@dataclass(frozen=True, eq=True)
class PerWalletTransactions:
  # The accounting method is to decide which lot to pick when transferring funds.
  def __init__(configuration: Configuration, asset: str, accounting_method: AbstractAccountingMethod):
    self.__accounting_method = accounting_method
    self.__in_transactions: AbstractAcquiredLotCandidates = accounting_method.create_lot_candidates([], {})
    self.__out_transactions: List[OutTransactions] = []
    self.__intra_transactions: List[IntraTransactions] = []

# Transfer analysis
lot_selection_method = FIFO() # Or LIFO, HIFO, etc.
all_transactions: List[AbstractTransaction] = input_data.input_transactions + input_data.out_transactions + input_data.intra_transaction
all_transactions = sorted(all_transactions, key=lambda t: t.timestamp) # sort chronologically
wallet_2_per_wallet_transactions: Dict[str, PerWalletTransactions] = {}
for transaction in all_transactions:
  if isinstance(transaction, InTransaction):
    per_wallet_transactions = wallet_2_per_wallet_transactions.set_default(transaction.exchange, PerWalletTransactions(configuration, input_data.asset, lot_selection_method))
    per_wallet_transactions.in_transactions.add_acquired_lot(transaction)
  elif isinstance(transaction, OutTransaction):
    per_wallet_transactions = wallet_2_per_wallet_transactions[transaction.exchange] # The wallet transactions object must have been already created when processing a previous InTransaction.
    per_wallet_transactions.out_transactions.append(transaction)
  elif isinstance(transaction, IntraTransaction):
    # IntraTransactions are sent to the "from" per_wallet_transactions and add an artificial InTransaction in the "to" per_wallet_transactions
    from_per_wallet_transactions = wallet_2_per_wallet_transactions[transaction.from_exchange] # The wallet transactions object must have been already created when processing a previous InTransaction.
    from_in_transaction = lot_selection_method.seek_non_exhausted_acquired_lot(from_per_wallet_transactions.in_transactions, transaction.crypto_sent)
    from_per_wallet_transactions.intra_transactions.append(transaction)
    to_per_wallet_transactions = wallet_2_per_wallet_transactions.set_default(transaction.to_exchange, PerWalletTransactions(configuration, input_data.asset, lot_selection_method))
    to_in_transaction = InTransaction(
      timestamp=transaction.timestamp,
      exchange=transaction.to_exchange,
      asset=transaction.asset,
      holder=transaction.to_holder,
      transaction_type=from_in_transaction.transaction_type,
      crypto_in=transaction.crypto_received,
      spot_price=new_from_in_transaction.spot_price,
      crypto_fee= 0 # we leave the full fee in from_in_transaction, unless the full amount was transferred here.
      # same thing for fiat fields...
      row=get_artificial_id_from_row(from_in_transaction.row),
      unique_id=transaction.unique_id, # this is an artificial InTransaction, so we can use the unique id of the IntraTransaction to avoid risk of clash.
      notes="Artificial transaction modeling the reception of <amount> <asset> from <from_exchange> to <to_exchange>",
    )
    to_per_wallet_transactions.in_transactions.add_acquired_lot(to_in_transaction)
  else:
    raise RP2ValueError(f"Internal error: invalid transaction class: {transaction}")

### Convert per-wallet transactions to input_data and call the tax engine.
for wallet, per_wallet_transactions in wallet_2_per_wallet_transactions:
  per_wallet_input_data = convert_per_wallet_transactions_to_input_data(wallet, per_wallet_transactions)
```
### Invoking the tax engine per-wallet
The next step is to call the tax engine on each per_wallet_input_data.

### Unifying the output of the tax engine
The tax engine outputs a `TransactionSet` and a `GainLossSet` for each wallet. These objects are easy to join so that they can be passed to generators.

### Switching application method from one year to the next
WIP, check back later.