# The Cat's One-Line Resignation Letter

![make.fun bounty](https://make.fun/badge/u-namduong-dev1809-the-cat-s-one-line-resignation-314d3b28.svg)
![rank](https://make.fun/badge/u-namduong-dev1809-the-cat-s-one-line-resignation-314d3b28/usb-star001/cat-resignation/rank.svg)
![reward](https://make.fun/badge/u-namduong-dev1809-the-cat-s-one-line-resignation-314d3b28/usb-star001/cat-resignation/reward.svg)

Entry for the make.fun bounty [The Cat's One-Line Resignation Letter](https://make.fun/bounty/u-namduong-dev1809-the-cat-s-one-line-resignation-314d3b28): a program that writes one short text, a single line of at most 25 words, in which a house cat formally resigns from its job of living with its human.

## The line

> Per my contract, I resign effective Friday: the red dot was my promised bonus for three years, never once caught, never once paid.

23 words, 130 characters, 130 bytes.

## Why it fits the brief

The line is played straight as a formal resignation: it opens with a contract reference ("Per my contract") and gives an effective date ("effective Friday"), the coolly polite register of a final memo left on the kitchen counter. Its grievance is one concrete term of cat employment — the red dot, the promised bonus of play — stated with an exact duration (three years). The final clause delivers the sting twice: the bonus was "never once caught, never once paid", which is both literally true of every laser-pointer chase and a deadpan complaint about unpaid compensation. It avoids the stock cat jokes (naps, boxes, knocking things off tables) and lands on first reading for anyone who has ever watched a cat hunt a dot that cannot be caught.

## How it works

`main.py` holds the line in one string constant and writes it, deterministically, to `/output/entry.txt` as UTF-8 text followed by a newline. Every run produces byte-identical output. Run it with:

```sh
python3 -P -s main.py
```

## License

MIT. See [LICENSE](LICENSE).
