# Goals
## Feature parity
I want the Hanja feature to eventually be on par with the standard Microsoft IME Hanja feature.
E.g.
* Smart multi-syllable selection. e.g. typing `한국` then pressing the Hanja key should immediately suggest `韓國`. Funnily enough, Microsoft suggested `寒國` for that one. Anyway, we should decide it on frequency.

## Points of difference
Most people who actively use Hanja are extremely likely to just be using a system IME. I'm not sure who it would be useful for, but I would certainly find it interesting if when typing `한국` the user would see not just a list like

|a|b|
|-|-|
| table | test |
| one | two |

## Get something working
This isn't going to become good overnight, so it should be feature flagged until it becomes slightly useful.

I envisage the development of the feature working like this:

1. Just get something working:
    1. Just have one word in the dictionary: 한 -> 韓
    2. 
