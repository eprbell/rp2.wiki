# Adding Per-Wallet Application to RP2

*This is a WIP: please check back later*

## Introduction
This design document deals with the addition of per-wallet application semantics to the RP2 tax engine (RP2 currently only supports universal application). 

For a definition of per-wallet vs universal application check [this article](https://www.forbes.com/sites/shehanchandrasekera/2020/09/17/what-crypto-taxpayers-need-to-know-about-fifo-lifo-hifo-specific-id/). The issue is discussed in the context of RP2 at [#135](https://github.com/eprbell/rp2/issues/135).

## Requirements
The following features are needed:
* the tax engine should support both universal and per-wallet application;
* different countries can support one or both application types: this should be described in the country plugin;
* some countries (like the US) change their type of application over time. E.g. the US supported both universal and per-wallet application up to 2024, but only per-wallet application after that. The country plugin should contain information on which application type is supported in any given year.

## High-Level Design
At a high level the new per-wallet semantics works as follows:
* after parsing the ODS input, do transfer analysis to understand which wallet each lot ends up at after transfers;
* run the tax engine wallet by wallet, rather than globally (as we do now);
* normalize/unify the (per-wallet) outputs of the tax engine before feeding them to the report generators.

This way the input parser, the tax engine and the report generators don't have to change, because we're just adding an extra layer between input parser and tax engine, and then another layer between tax engine and report generators.

Note that:
* transfer analysis isn't simply about tracking lots and where they go: transferring can split a lot into parts. E.g. if I buy 1 BTC on CB and then send 0.5 BTC to a HW, I start out with one lot and, after transferring, I end up with two lots.
* which method to use for transfers (FIFO, LIFO, etc.)? Some options:
  * FIFO;
  * Same as the accounting method;
  * Let user select a method that may be different than the accounting method.

## Detailed Design

WIP, check back later.