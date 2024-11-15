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

### Transfer Analysis
This procedure:
* Receives 1 set of in, out and intra-transactions (reflecting what the user entered in the ODS file).
* Outputs 1 or more sets of in, out and intra-transactions (one per wallet). Each of these sets contains the in, out and intra transactions that originate from that wallet.

Algorithm:
* Iterate over all input transactions chronologically.
* If the current transaction is an in-transaction:
  * Create a new output set for the in-transaction's exchange (if not already created).
  * Place current transaction in the in-transactions of the output set for its exchange.
* If the current transaction is an out-transaction:
  * Place the current transaction in the out-transactions of the output set for its exchange (it must have been already created when processing a previous in-transaction).
* If the current transaction is an intra-transaction:
  * Place the current transaction in the intra-transactions of the output set for the from_exchange (it must have been already created when processing a previous in-transaction): let's call it the from-output-set.
  * In the from-output-set, find the from in-transaction: this is the lot that is picked for the transfer among the from-output-set in-transactions (this could be done with FIFO or other methods).
  * Replace the from in-transaction with a new one in which:
    * crypto_in -= current transaction's crypto_sent;
    * other fields remain unchanged.
  * Create a new output set for the to_exchange (if not already created): let's call it the to-output-set.
  * Create a new in-transaction in the in-transactions of the to-output-set. This new transaction has:
    * timestamp = current transaction's timestamp;
    * exchange = current transaction's to_exchange;
    * asset = current transaction's asset;
    * holder = current transaction's to_holder;
    * transaction_type = in-transaction's transaction type
    * crypto_in = current transaction's crypto_received;
    * spot price = from in-transaction's spot price (this is important to preserve cost basis);
    * crypto_fee = 0 (we leave the full fee in the from in-transaction)
    * row = 



WIP, check back later.