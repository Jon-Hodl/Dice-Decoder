# Dice Decoder

A simple, interactive tool to learn how randomness changes a Bitcoin seed phrase after each and every roll of the dice.

## What it does

Each dice roll (1-6) adds ~2.585 bits of entropy. The hash shown for each roll is the **SHA256 of all rolls up to that point**. Change any roll and watch the cascade effect ripple through every subsequent hash, the seed phrase, and the derived address.

## How to use

1. Open the live demo below.
2. Choose a 12-word or 24-word seed target.
3. Click the dice buttons to add rolls, or edit any roll directly.
4. Watch the cumulative hashes update in real time.
5. Once enough entropy is collected, the BIP39 seed phrase and a derived Bitcoin address appear.

## Live demo

Hosted on GitHub Pages: <https://jon-hodl.github.io/Dice-Decoder/>

## More Bitcoin Education

This project is part of [WhatIsBitcoin.com](https://www.whatisbitcoin.com), a Bitcoin-only education site.

## License

[MIT](LICENSE)
