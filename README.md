<a className="gh-badge" href="https://datahub.io/core/emojis"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

There are 208 emojis of couples kissing or in love, more than all the animals and plants (161). Unicode lists almost 4,000 emojis in all, and more than half are skin-tone versions of people and hands. Every emoji with its code point, name, group and the Unicode version that added it, from the Unicode Consortium's official emoji list. More information is in the [Unicode® Technical Standard #51](https://unicode.org/reports/tr51/).

The data is updated annually, when Unicode publishes a new emoji version (the job checks weekly). The current data is Unicode Emoji 18.0 (emoji-test.txt dated 2026-04-30).

# Data

The data comes from [this directory at Unicode.org](https://unicode.org/Public/emoji/latest/) as a set of plain text files.

One row per emoji and spelling variant (`Status` says whether it is the full form). `Section` is the emoji version that added it, for example E0.6 or E13.0. Names are exactly as Unicode writes them; until December 2026 accents and punctuation were missing ("piata" for "piñata").


# Sources

- The Unicode Consortium: https://unicode.org/Public/emoji/latest/

# Preparation

Python 3.6+ is required. First, install dependencies with the following command:

    pip install -r scripts/requirements.txt


Then, run the script from this directory in the following way:

    python scripts/process.py


# License

This Data Package is licensed by its maintainers under the Public Domain Dedication and License (PDDL).

> Copyright © 1991-2017 Unicode, Inc. All rights reserved.
> Distributed under the Terms of Use in http://www.unicode.org/copyright.html.
> 
> Permission is hereby granted, free of charge, to any person obtaining a copy of the Unicode data files and any associated documentation (the "Data Files") or Unicode software and any associated documentation (the "Software") to deal in the Data Files or Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, and/or sell copies of the Data Files or Software, and to permit persons to whom the Data Files or Software are furnished to do so, provided that either (a) this copyright and permission notice appear with all copies of the Data Files or Software, or (b) this copyright and permission notice appear in associated Documentation.
