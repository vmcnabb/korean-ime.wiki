# Goals
## Feature parity
I want the Hanja feature to eventually be on par with the standard Microsoft IME Hanja feature.
E.g.
* Smart multi-syllable selection. e.g. typing `한국` then pressing the Hanja key should immediately suggest `韓國`. Funnily enough, Microsoft suggested `寒國` for that one. Anyway, we should decide it on frequency.

## Points of difference
Most people who actively use Hanja are extremely likely to just be using a system IME. I'm not sure who it would be useful for, but I would certainly find it interesting if when typing `국` the user would see not just a list like
| | |
|---|---:|
| 國 | 나라 국 |
| 局 | 판 국 |

i.e. Hanja - Native Korean Reading - Sino-Korean reading

but something like
| | | | |
|---|---:|---|---|
| 國 | 나라 국 | 国 | guó |
| 局 | 판 국 |  | jú |

i.e. Hanja - Native Korean - Sino Korean - Simplified Hanzi if it's different - Pinyin.

## Get something working
This isn't going to become good overnight, so it should be feature flagged until it becomes slightly useful.

I envisage the development of the feature working like this, where 1 could be multiple PRs, 2 probably multiple commits in a PR, etc.

1. Just get something working i.e.:
    1. Just have one word in the dictionary: 한 -> 韓
    1. If the caret is positioned immediately after that syllable (한), pressing the Hanja key will give us a list of our one and only candidate
    1. If 한 is currently in composition - same behaviour - we get a list with our one and only candidate (韓)
    1. Pressing the key at any other time does nothing - because we only have one Hanja in our dictionary
1. Add a few more Hanja to the dictionary for testing
1. Add a full on dictionary so that all Hanja are possible
1. Implement selection of Hanja based on frequency
1. Implement smart selection

    E.g. when we type `중국이` and press Hanja, it highlights just `중국` and offers `중국` as the first selection
1. Reach some kind of parity with MS IME - not sure how to actually qualify this - if we could measure the quality of selections, we'd just have better selections.
