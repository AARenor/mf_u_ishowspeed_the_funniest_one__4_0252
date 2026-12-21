# Cat excuse entry

[![make.fun · u-ishowspeed-the-funniest-one-line-excuse-your-cat-352aa412](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-cat-352aa412.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-cat-352aa412)
[![rank](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-cat-352aa412/AARenor/mf_u_ishowspeed_the_funniest_one__4_0252/rank.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-cat-352aa412/leaderboard)
[![reward](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-cat-352aa412/AARenor/mf_u_ishowspeed_the_funniest_one__4_0252/reward.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-cat-352aa412)

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The command creates `out/entry.txt` and prints the character count to standard error. Set `MAKEFUN_OUTPUT_DIR` to choose another directory. When it is unset, `OUTPUT_DIR` is used; when both are unset, the destination is `/output/entry.txt`.

The output file is the complete entry encoded as UTF-8, with no trailing newline. The program creates missing parent directories, uses only the Python 3.13 standard library, and asserts that the text length is from 1 through 280 characters.
