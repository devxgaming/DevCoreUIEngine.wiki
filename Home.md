# DevCore UI Engine

Game UI for Unity, written in HTML and CSS, with C# for the logic.

![The welcome window: the setup list and where to start. The window itself is a page drawn by the engine](images/welcome-window.png)

![DevCore UI Engine](images/02-intro-name.png)

We built DevCore UI Engine so that game UI can be written the way the web is written, without paying for it in
frame time. You write components in `.dcue` files: markup, a C# script and scoped CSS in one file. They're
compiled to plain C# when you save, a page is drawn in one draw call, and nothing is allocated per frame.

## Not a browser

DevCore UI Engine isn't a web view, and there's no browser inside it. It's a UI engine of its own, written in C# for
games, that speaks the UI language most people already know: HTML and CSS.

- **No JavaScript.** The logic is C#, in your components and in your game's own scripts.
- **No web pages from the internet.** No `iframe`, no web requests from pages: it loads your game's own files,
  pictures and fonts.
- **Plain C# inside Unity.** No native plugin and no browser process: it runs wherever your game runs, in the
  editor and in builds.
- **CSS that means what it means in Chrome.** Flexbox, grid, gradients, transitions and the rest behave the way a web
  developer expects, so what you already know carries over.

**New here?** Start with [Getting started](01-Getting-Started): install, your first app, and the editor menu.

## The app you start with

**Tools → DevCore → Create App** gives you a working app to build on. This is it, running in Play mode:

![The starter app: a score card, and the engine's own numbers live in the corner](images/03-game-screen.png)

The live panel in the corner is the engine measuring itself: the whole screen in **0.04 ms** and **one draw call**.
Edit `App.dcue`, save, and the screen changes while the game runs.

![Settings: sliders, choices, switches and the language](images/04-settings.png)

Every language works, with the right fonts and line breaking. Here the same settings in Japanese:

![The settings in Japanese](images/05-japanese-settings.png)

A gamepad works the UI with no code from you. The focus ring shows where you are, and the footer shows the
buttons of the pad in your hands:

![A gamepad in use: the focus ring on +10, and the pad's buttons in the footer](images/06-gamepad-focus.png)

![The settings opened with Start, the d-pad on the window mode](images/07-gamepad-settings.png)

## Made with DevCore UI Engine

**[Market Master Simulator](https://store.steampowered.com/app/3088790/)** by 3B Bros, on Steam. The game's HUD,
panels and in-game screens are made with DevCore UI Engine, like the factory's production screen below.

![Market Master Simulator: the factory's production screen, a DevCore UI page in the game](images/made-market-master.png)

## Contents

### Start here

- [Getting started](01-Getting-Started)
- [Apps and views](02-Apps-and-Views)
- [Engine Settings](03-Engine-Settings)

### Building a UI

- [Components](04-Components)
- [Conditions and lists](05-Conditions-and-Lists)
- [Reactivity](06-Reactivity)
- [Game code](07-Game-Code)

### Looks

- [Styling](08-Styling)
- [Styling controls](09-Styling-Controls)
- [Control examples](10-Control-Examples)

### Players and languages

- [Input](11-Input)
- [Text and languages](12-Text-and-Languages)
- [Locales](13-Locales)

### Content

- [Icons and SVG](14-Icons-and-SVG)
- [World UI and Unity content](15-World-UI-and-Unity-Content)
- [Audio](16-Audio)

### Keeping it fast

- [Performance](17-Performance)
- [Recipes](18-Recipes)

### Working with it

- [Editor tools](19-Editor-Tools)
- [Platforms and builds](20-Platforms)
- [API reference](21-API-Reference)
- [Benchmarks](22-Benchmarks)
- [Questions and answers](23-FAQ)

## Licence

DevCore UI Engine is licensed under the
[Unity Asset Store End User License Agreement](https://unity.com/legal/as-terms).
Copyright (c) 2026 DevCore Interactive. All rights reserved.

It contains third-party material, licensed under its own terms. Their licences ask that these notices come with
every copy of the engine; the same text ships in the package as `Licenses/third_party_licence.txt`.

<details>
<summary><b>Third-party notices</b>: HarfBuzz, Unicode and ICU, WHATWG, Chromium</summary>

```text
DevCore UI Engine: third-party notices
======================================

This product contains DevCore UI Engine, which contains the third-party material listed below. Their licences ask
that these notices come with every copy of the product.

  1. HarfBuzz
  2. Unicode Character Database and ICU (International Components for Unicode)
  3. HTML named character references (WHATWG)
  4. Chromium


-----------------------------------------------------------------------------------------------------------------------
1. HarfBuzz
-----------------------------------------------------------------------------------------------------------------------

The text shaping of DevCore UI Engine is a C# implementation modeled on HarfBuzz (version 14.5.0): its buffer,
normalization, shape plans, lookup application and script shapers follow HarfBuzz's design and algorithms.
https://github.com/harfbuzz/harfbuzz

    Copyright © 2010-2022  Google, Inc.
    Copyright © 2015-2020  Ebrahim Byagowi
    Copyright © 2019,2020  Facebook, Inc.
    Copyright © 2012,2015  Mozilla Foundation
    Copyright © 2011  Codethink Limited
    Copyright © 2008,2010  Nokia Corporation and/or its subsidiary(-ies)
    Copyright © 2009  Keith Stribley
    Copyright © 2011  Martin Hosken and SIL International
    Copyright © 2007  Chris Wilson
    Copyright © 2005,2006,2020,2021,2022,2023  Behdad Esfahbod
    Copyright © 2004,2007,2008,2009,2010,2013,2021,2022,2023  Red Hat, Inc.
    Copyright © 1998-2005  David Turner and Werner Lemberg
    Copyright © 2016  Igalia S.L.
    Copyright © 2022  Matthias Clasen
    Copyright © 2018,2021  Khaled Hosny
    Copyright © 2018,2019,2020  Adobe, Inc
    Copyright © 2013-2015  Alexei Podtelezhnikov

    Permission is hereby granted, without written agreement and without
    license or royalty fees, to use, copy, modify, and distribute this
    software and its documentation for any purpose, provided that the
    above copyright notice and the following two paragraphs appear in
    all copies of this software.

    IN NO EVENT SHALL THE COPYRIGHT HOLDER BE LIABLE TO ANY PARTY FOR
    DIRECT, INDIRECT, SPECIAL, INCIDENTAL, OR CONSEQUENTIAL DAMAGES
    ARISING OUT OF THE USE OF THIS SOFTWARE AND ITS DOCUMENTATION, EVEN
    IF THE COPYRIGHT HOLDER HAS BEEN ADVISED OF THE POSSIBILITY OF SUCH
    DAMAGE.

    THE COPYRIGHT HOLDER SPECIFICALLY DISCLAIMS ANY WARRANTIES, INCLUDING,
    BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND
    FITNESS FOR A PARTICULAR PURPOSE.  THE SOFTWARE PROVIDED HEREUNDER IS
    ON AN "AS IS" BASIS, AND THE COPYRIGHT HOLDER HAS NO OBLIGATION TO
    PROVIDE MAINTENANCE, SUPPORT, UPDATES, ENHANCEMENTS, OR MODIFICATIONS.


-----------------------------------------------------------------------------------------------------------------------
2. Unicode Character Database and ICU (International Components for Unicode)
-----------------------------------------------------------------------------------------------------------------------

The character tables of DevCore UI Engine are generated from the Unicode Character Database 17.0 and its emoji data
(https://www.unicode.org/Public/17.0.0/). Its line breaking for Thai, Lao, Khmer and Burmese uses the word lists of
ICU release 78.1 (https://github.com/unicode-org/icu), in a compact form, and follows the algorithm of ICU's
dictionary break engines. Both are licensed under the Unicode License v3:

    UNICODE LICENSE V3

    COPYRIGHT AND PERMISSION NOTICE

    Copyright © 1991-2025 Unicode, Inc.

    NOTICE TO USER: Carefully read the following legal agreement. BY
    DOWNLOADING, INSTALLING, COPYING OR OTHERWISE USING DATA FILES, AND/OR
    SOFTWARE, YOU UNEQUIVOCALLY ACCEPT, AND AGREE TO BE BOUND BY, ALL OF THE
    TERMS AND CONDITIONS OF THIS AGREEMENT. IF YOU DO NOT AGREE, DO NOT
    DOWNLOAD, INSTALL, COPY, DISTRIBUTE OR USE THE DATA FILES OR SOFTWARE.

    Permission is hereby granted, free of charge, to any person obtaining a
    copy of data files and any associated documentation (the "Data Files") or
    software and any associated documentation (the "Software") to deal in the
    Data Files or Software without restriction, including without limitation
    the rights to use, copy, modify, merge, publish, distribute, and/or sell
    copies of the Data Files or Software, and to permit persons to whom the
    Data Files or Software are furnished to do so, provided that either (a)
    this copyright and permission notice appear with all copies of the Data
    Files or Software, or (b) this copyright and permission notice appear in
    associated Documentation.

    THE DATA FILES AND SOFTWARE ARE PROVIDED "AS IS", WITHOUT WARRANTY OF ANY
    KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT OF
    THIRD PARTY RIGHTS.

    IN NO EVENT SHALL THE COPYRIGHT HOLDER OR HOLDERS INCLUDED IN THIS NOTICE
    BE LIABLE FOR ANY CLAIM, OR ANY SPECIAL INDIRECT OR CONSEQUENTIAL DAMAGES,
    OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS,
    WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION,
    ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THE DATA
    FILES OR SOFTWARE.

    Except as contained in this notice, the name of a copyright holder shall
    not be used in advertising or otherwise to promote the sale, use or other
    dealings in these Data Files or Software without prior written
    authorization of the copyright holder.

    SPDX-License-Identifier: Unicode-3.0

The Thai and Khmer word lists date from earlier ICU releases and also carry ICU's earlier license:

    ICU License - ICU 1.8.1 to ICU 57.1

    COPYRIGHT AND PERMISSION NOTICE

    Copyright (c) 1995-2016 International Business Machines Corporation and others
    All rights reserved.

    Permission is hereby granted, free of charge, to any person obtaining
    a copy of this software and associated documentation files (the
    "Software"), to deal in the Software without restriction, including
    without limitation the rights to use, copy, modify, merge, publish,
    distribute, and/or sell copies of the Software, and to permit persons
    to whom the Software is furnished to do so, provided that the above
    copyright notice(s) and this permission notice appear in all copies of
    the Software and that both the above copyright notice(s) and this
    permission notice appear in supporting documentation.

    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
    EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
    MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
    OF THIRD PARTY RIGHTS. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR
    HOLDERS INCLUDED IN THIS NOTICE BE LIABLE FOR ANY CLAIM, OR ANY
    SPECIAL INDIRECT OR CONSEQUENTIAL DAMAGES, OR ANY DAMAGES WHATSOEVER
    RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF
    CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF OR IN
    CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.

    Except as contained in this notice, the name of a copyright holder
    shall not be used in advertising or otherwise to promote the sale, use
    or other dealings in this Software without prior written authorization
    of the copyright holder.

    All trademarks and registered trademarks mentioned herein are the
    property of their respective owners.

The Lao and Burmese word lists carry their own notices (from ICU's LICENSE file):

    Lao Word Break Dictionary Data (laodict.txt)

    Copyright (C) 2016 and later: Unicode, Inc. and others.
    License & terms of use: http://www.unicode.org/copyright.html
    Copyright (c) 2015 International Business Machines Corporation
    and others. All Rights Reserved.

    Project: https://github.com/rober42539/lao-dictionary
    Dictionary: https://github.com/rober42539/lao-dictionary/laodict.txt
    License: https://github.com/rober42539/lao-dictionary/LICENSE.txt
             (copied below)

    This file is derived from the above dictionary version of Nov 22, 2020
    ----------------------------------------------------------------------
    Copyright (C) 2013 Brian Eugene Wilson, Robert Martin Campbell.
    All rights reserved.

    Redistribution and use in source and binary forms, with or without
    modification, are permitted provided that the following conditions are met:

    Redistributions of source code must retain the above copyright notice, this
    list of conditions and the following disclaimer. Redistributions in binary
    form must reproduce the above copyright notice, this list of conditions and
    the following disclaimer in the documentation and/or other materials
    provided with the distribution.

    THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
    "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
    LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS
    FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE
    COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT,
    INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
    (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
    SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
    HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT,
    STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
    ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED
    OF THE POSSIBILITY OF SUCH DAMAGE.
    --------------------------------------------------------------------------

    Burmese Word Break Dictionary Data (burmesedict.txt)

    Copyright (c) 2014 International Business Machines Corporation
    and others. All Rights Reserved.

    This list is part of a project hosted at:
      github.com/kanyawtech/myanmar-karen-word-lists

    --------------------------------------------------------------------------
    Copyright (c) 2013, LeRoy Benjamin Sharon
    All rights reserved.

    Redistribution and use in source and binary forms, with or without
    modification, are permitted provided that the following conditions
    are met: Redistributions of source code must retain the above
    copyright notice, this list of conditions and the following
    disclaimer.  Redistributions in binary form must reproduce the
    above copyright notice, this list of conditions and the following
    disclaimer in the documentation and/or other materials provided
    with the distribution.

      Neither the name Myanmar Karen Word Lists, nor the names of its
      contributors may be used to endorse or promote products derived
      from this software without specific prior written permission.

    THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND
    CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES,
    INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF
    MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
    DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS
    BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL,
    EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED
    TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
    DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON
    ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR
    TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF
    THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF
    SUCH DAMAGE.
    --------------------------------------------------------------------------


-----------------------------------------------------------------------------------------------------------------------
3. HTML named character references (WHATWG)
-----------------------------------------------------------------------------------------------------------------------

The table of named character references of DevCore UI Engine (&amp;, &copy; ...) is converted from the table in the
HTML Living Standard: https://html.spec.whatwg.org/multipage/named-characters.html

The WHATWG licenses the portions of its Living Standards that are incorporated into source code under the BSD 3-Clause
License (WHATWG IPR Policy, 7.1.1: https://whatwg.org/ipr-policy). Changed: converted into a C# table.

    Copyright © WHATWG (Apple, Google, Mozilla, Microsoft).

    Redistribution and use in source and binary forms, with or without
    modification, are permitted provided that the following conditions are
    met:

    1. Redistributions of source code must retain the above copyright
    notice, this list of conditions and the following disclaimer.

    2. Redistributions in binary form must reproduce the above copyright
    notice, this list of conditions and the following disclaimer in the
    documentation and/or other materials provided with the distribution.

    3. Neither the name of the copyright holder nor the names of its
    contributors may be used to endorse or promote products derived from
    this software without specific prior written permission.

    THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
    "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
    LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
    A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
    HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
    SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
    LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
    DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
    THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
    (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
    OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.


-----------------------------------------------------------------------------------------------------------------------
4. Chromium
-----------------------------------------------------------------------------------------------------------------------

DevCore UI Engine reproduces how Chromium lays out and draws text (font fallback order, CJK punctuation spacing,
justification, line breaking tables), with Chromium's documentation and source as a reference.
https://chromium.googlesource.com/chromium/src

    Copyright 2015 The Chromium Authors

    Redistribution and use in source and binary forms, with or without
    modification, are permitted provided that the following conditions are
    met:

       * Redistributions of source code must retain the above copyright
    notice, this list of conditions and the following disclaimer.
       * Redistributions in binary form must reproduce the above
    copyright notice, this list of conditions and the following disclaimer
    in the documentation and/or other materials provided with the
    distribution.
       * Neither the name of Google LLC nor the names of its
    contributors may be used to endorse or promote products derived from
    this software without specific prior written permission.

    THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
    "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
    LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
    A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
    OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
    SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
    LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
    DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
    THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
    (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
    OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

</details>
