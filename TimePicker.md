Python library [`urwid`](http://urwid.org/index.html) does not include a time picker (state of 2021). Therefore I wrote a (rudimentary) one.

![Demonstration of TimePicker](https://i.imgur.com/ngppRFF.png)


***


### Contents

1. [Implementation](#implementation)
   1. [Constructor](#constructor)
      1. [Optional parameters](#optional-parameters)
   2. [Enumerations](#enumerations)
      1. [TimePicker.PICKER](#timepickerpicker)
      2. [TimePicker.RANGE](#timepickerrange)
   3. [Methods](#methods)
      1. [Internal methods](#internal-methods)
   4. [Variables](#variables)
      1. [Internal variables](#internal-variables)
2. [Controls](#controls)
3. [Examples](#examples)
   1. [Template](#template)
   2. [Minimal](#minimal)
   3. [Not Today](#not-today)
   4. [Only Future](#only-future)
   5. [No modifier key](#no-modifier-key)
   6. [Modifier key: 'shift'](#modifier-key-shift)
   7. [Numerical months](#numerical-months)
   8. [Two digit day](#two-digit-day)
   9. [Different picker arrangement](#different-picker-arrangement)
   10. [ISO-8601](#iso-8601)
   11. [Stylish](#stylish)
   12. [Compact](#compact)
   13. [Other ratio](#other-ratio)
   14. [ISO-8601 + Styled + Compact](#iso-8601--styled--compact)
   15. [Labeled Pickers](#labeled-pickers)
   16. [Rest of 2018](#rest-of-2018)
4. [Design Decisions](#design-decisions)


***


# Implementation

## Constructor

### Optional parameters

* **_`initial_time`_**`= datetime.datetime.time.today()`: _[datetime.datetime.time](https://docs.python.org/3/library/datetime.html#datetime.datetime.time)_ / _[datetime.datetime](https://docs.python.org/3/library/datetime.html#datetime.datetime)_  
The time that is selected after the initialization.  
This is the start/end of the time pool if a limitation is specified via the parameter `time_range`.

* **_`time_range`_**`= TimePicker.RANGE.ALL`: _[TimePicker.RANGE](#timepickerrange)_  
Limits the time pool. The initial time is always within this pool.

* **_`columns`_**`= (TimePicker.PICKER.SECOND, TimePicker.PICKER.MINUTE, TimePicker.PICKER.HOUR)`: _iterable_  
The passed `iterable` is cloned and all [`TimePicker.PICKER`](#timepickerpicker) values are replaced with references to the corresponding pickers.  
The updated `iterable` is then passed to the constructor of [`urwid.Columns`](http://urwid.org/reference/widget.html#columns).
 
* **_`modifier_key`_**`= MODIFIER_KEY.CTRL`: _[MODIFIER_KEY](./MODIFIER_KEY)_  
Specifies a modifier that must be additionally pressed, so that the widget responds to input. For example, **up** becomes **ctrl up**.  
That way the widget can be used in containers, even though those do use the same commands for navigation.

* **_`return_unused_navigation_input`_**`= False`: _bool_  
If the minimum value of a picker has been reached and an attempt is made to select an even smaller value, the input is not swallowed by the widget, but passed on so that other widgets can interpret it. This may result in transferring the focus.

* **_`hour_jump_len`_**`= 2`: _int_  
The hour picker is changed by this value when **page up/down** or **mouse wheel up/down** (+ modifier) is inputted.

* **_`space_between`_**`= 2`: _int_  
The space between each picker.

* **_`min_width_each_picker`_**`= 9`: _int_  
Minimum width for each picker.

* **_`hour_align`_**`= "center"`: _str_  
Text alignment mode – typically `"left"`, `"center"` or `"right"`.

* **_`minute_align`_**`= "center"`: _str_  
See parameter `hour_align`.

* **_`second_align`_**`= "center"`: _str_  
See parameter `hour_align`.

* **_`topBar_align`_**`= "center"`: _str_  
See parameter `hour_align`.

* **_`topBar_endCovered_prop`_**`= ("▲", None, None)`: _indexable_  
Defines the appearance of the bar at the top when the first item is **not** visible. There are two color schemes, depending on whether the widget has the focus or not.  
Expects an `indexable` like `("text", "palette_entry_when_focus", "palette_entry_when_offFocus")`.
  * `"text"` embraces characters such as `"▼▲"`, `"ᐁᐃ"`, `"↓↑"`, `"⇩⇧"` or `"⬇⬆"`.  
  * `"palette_item_when_*"` can be `None` or a `str` that corresponds to a palette entry.

* **_`topBar_endExposed_prop`_**`= ("───", None, None)`: _indexable_  
See parameter `topBar_endCovered_prop` with the difference that the first list item **is** visible.

* **_`bottomBar_align`_**`= "center"`: _str_  
See parameter `hour_align`.

* **_`bottomBar_endCovered_prop`_**`= ("▼", None, None)`: _indexable_  
See parameter `topBar_endCovered_prop`.

* **_`bottomBar_endExposed_prop`_**`= ("───", None, None)`: _indexable_  
See parameter `topBar_endExposed_prop`.

* **_`highlight_prop`_**`= (None, None)`: _indexable_  
Defines the color scheme of the display part depending on whether the corresponding picker has the focus or not.  
Expects an `indexable` like `("palette_item_when_focus", "palette_item_when_offFocus")`.
  * `"palette_item_when_*"` can be `None` or a `str` that corresponds to a palette entry.


## Enumerations

### TimePicker.PICKER

These values are passed to the constructor parameter `columns` to define the arrangement of the pickers.  

###### Enum values: 

* **_`HOUR`_**`= 1`  
Is replaced with a reference to the actual hour picker.

* **_`MINUTE`_**`= 2`  
See enum value `HOUR`.

* **_`SECOND`_**`= 3`  
See enum value `HOUR`.

### TimePicker.RANGE

These values are passed to the constructor parameter `time_range` to limit the time pool.

###### Enum values:

* **_`ALL`_**`= 1`  
From `00:00:00` to `23:59:59`.

* **_`ONLY_PAST`_**`= 2`  
From `00:00:00` to initial time.

* **_`ONLY_FUTURE`_**`= 3`  
From initial time to `23:59:59`.


## Methods

* **`get_time()`** -> _[datetime.datetime.time](https://docs.python.org/3/library/datetime.html#datetime.datetime.time)_  
Returns a `datetime.datetime.time` object.

* **`set_time(time)`** -> _None_  
Changes the displayed time to the specified one.
  * **`time`**: _[datetime.datetime.time](https://docs.python.org/3/library/datetime.html#datetime.datetime.time)_ / _[datetime.datetime](https://docs.python.org/3/library/datetime.html#datetime.datetime)_

### Internal methods

* **`_generate_item(cols, *, align="center")`** -> _[urwid.AttrMap](http://urwid.org/reference/widget.html#attrmap)_  
Returns a list item, which is used in the second picker and minute picker.
  * **`cols`**: _list_like_object_
  * **`align`**: _str_ 

* **`_generate_minutes(start=0, end=59)`** -> _list_  
Returns a list of minute items.
  * **`start`**: _int_
  * **`end`**: _int_

* **`_generate_second(hour, minute)`** -> _list_   
Returns a list of second items.
  * **`hour`**: _int_
  * **`minute`**: _int_

## Variables

### Internal variables

* **_`_initial_hour`_**: _int_  
The hour part of the constructor parameter `initial_time`.

* **_`_initial_minute`_**: _int_  
See variable `_initial_hour`.

* **_`_initial_second`_**: _int_  
See variable `_initial_hour`.

* **_`_time_range`_**: _[TimePicker.RANGE](#timepickerrange)_  
See constructor parameter `time_range`.

* **_`_minute_align`_**: _str_  
See constructor parameter `minute_align`.

* **_`_second_align`_**: _str_  
See constructor parameter `second_align`.

* **_`_item_attr`_**: _dict_  
The default style of a list entry.

* **_`_minute_list`_**: _list_  
A full list of minutes.

* **_`_shortened_minute_list`_**: _list_  
A shortened list of minutes that is used when the time pool is limited via the constructor parameter `time_range`.

* **_`_hour_picker`_**: _[IntegerPicker](./IntegerPicker)_  
The hour picker widget.

* **_`_minute_picker`_**: _[IndicativeListBox](./IndicativeListBox)_  
The minute picker widget.

* **_`_second_picker`_**: _[IndicativeListBox](./IndicativeListBox)_  
The second picker widget.


***


# Controls

* By default, in addition to the navigation commands listed below, **`ctrl`** must be pressed so that the pickers respond.  
This can be changed via the constructor parameter `modifier_key`.

* **up** (**↑**) or **down** (**↓**) to change the value by one.

* **page up/down** or **mousewheel up/down** to jump a certain amount.  
This does only make a difference for the hour picker.

* **home** or **end** to jump to the corresponding end.


***


# Examples

The modules [`examples`](https://github.com/AFoeee/additional_urwid_widgets/tree/master/examples) and [`stand_alone_examples`](https://github.com/AFoeee/additional_urwid_widgets/tree/master/stand_alone_examples) include an example application.  
In the event that this code is a bit too complex, here are also some simpler examples.

## Template

The following examples focus on the creation of the `TimePicker`. They are actually executed in the context of the code below and can be inserted at `# insert example here` to make them executable.

    #! /usr/bin/env python3
    # -*- coding: utf-8 -*-

    import calendar
    import datetime
    from additional_urwid_widgets import TimePicker, MODIFIER_KEY      # installed via pip
    import urwid                                                       # installed via pip

    # Color schemes that specify the appearance off focus and on focus.
    PALETTE = [("reveal_focus",             "black",            "white"),
               ("tp_barActive_focus",       "light gray",       ""),
               ("tp_barActive_offFocus",    "black",            ""),
               ("tp_barInactive_focus",     "dark gray",        ""),
               ("tp_barInactive_offFocus",  "black",            ""),
               ("tp_highlight_focus",       "black",            "brown",   "standout"),
               ("tp_highlight_offFocus",    "white",            "black")]


    # insert example here

    pile = urwid.Pile([urwid.Text("press additionally the key modifier (default is 'ctrl')."),
                       urwid.Divider(" "),
                       tp])
            
    loop = urwid.MainLoop(urwid.Filler(pile, "top"),
                          PALETTE)
    loop.run()

To quit the test program, press **ctrl + c**.

## Minimal
    
    tp = TimePicker(highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!
![Demonstration of example 'Minimal'](https://i.imgur.com/ngppRFF.png)

## Not Today
    not_today = datetime.datetime.time(2018, 2, 20, 1, 2, 3)

    tp = TimePicker(initial_time=not_today,
                    highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!

![Demonstration of example 'Not today'](https://i.imgur.com/ypx4mYX.png)

## Only Future
    
    tp = TimePicker(time_range=TimePicker.RANGE.ONLY_FUTURE,      # Limits the time pool to future times
                    highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!

![Demonstration of example 'Only Future'](https://i.imgur.com/91lDpuR.png)

## No modifier key

    tp = TimePicker(modifier_key=MODIFIER_KEY.NONE,
                    highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!

## Modifier key: 'shift'
    tp = TimePicker(modifier_key=MODIFIER_KEY.SHIFT,
                    highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!

## Different picker arrangement

    tp = TimePicker(columns=(TimePicker.PICKER.SECOND, TimePicker.PICKER.MINUTE, TimePicker.PICKER.HOUR),
                    highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!

![Demonstration of example 'Different picker arrangement'](https://i.imgur.com/vjFWfAF.png)

## ISO-8601

    tp = TimePicker(columns=(TimePicker.PICKER.HOUR, TimePicker.PICKER.MINUTE, TimePicker.PICKER.SECOND),
                    highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!

![Demonstration of example 'ISO-8601'](https://i.imgur.com/xdRZFIL.png)

## Stylish

    tp = TimePicker(topBar_endCovered_prop=("ᐃ", "tp_barActive_focus", "tp_barActive_offFocus"),
                    topBar_endExposed_prop=("───", "tp_barInactive_focus", "tp_barInactive_offFocus"),
                    bottomBar_endCovered_prop=("ᐁ", "tp_barActive_focus", "tp_barActive_offFocus"),
                    bottomBar_endExposed_prop=("───", "tp_barInactive_focus", "tp_barInactive_offFocus"),
                    highlight_prop=("tp_highlight_focus", "tp_highlight_offFocus"))

![Demonstration of example "stylish"](https://i.imgur.com/nafB32m.png)

## Compact

    tp = TimePicker(columns=((4, TimePicker.PICKER.SECOND), (4, TimePicker.PICKER.MINUTE),
                             (4, TimePicker.PICKER.HOUR)),
                    min_width_each_picker=4,
                    space_between=1,
                    highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!

![Demonstration of example 'Compact'](https://i.imgur.com/w26PwTJ.png)

## Other ratio

    tp = TimePicker(columns=(("weight", 1, TimePicker.PICKER.SECOND),
                             ("weight", 2, TimePicker.PICKER.MINUTE),
                             ("weight", 2, TimePicker.PICKER.HOUR)),
                    min_width_each_picker=4,
                    highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!

![Demonstration of example 'Other ratio'](https://i.imgur.com/geZj6UL.png)

## ISO-8601 + Styled + Compact

    tp = TimePicker(columns=((4, TimePicker.PICKER.HOUR),
                             (4, TimePicker.PICKER.MINUTE),
                             (4, TimePicker.PICKER.SECOND)),
                    min_width_each_picker=4,
                    space_between=1,
                    topBar_endCovered_prop=("ᐃ", "tp_barActive_focus", "tp_barActive_offFocus"),
                    topBar_endExposed_prop=("───", "tp_barInactive_focus", "tp_barInactive_offFocus"),
                    bottomBar_endCovered_prop=("ᐁ", "tp_barActive_focus", "tp_barActive_offFocus"),
                    bottomBar_endExposed_prop=("───", "tp_barInactive_focus", "tp_barInactive_offFocus"),
                    highlight_prop=("tp_highlight_focus", "tp_highlight_offFocus"))

![Demonstration of example 'ISO-8601 + Styled + compact'](https://i.imgur.com/nVyj0Lp.png)

## Labeled Pickers

    second_label = urwid.Filler(urwid.Text("second:", "right"))
    boxed_second_label = urwid.BoxAdapter(second_label, 3)

    minute_label = urwid.Filler(urwid.Text("minute:", "right"))
    boxed_minute_label = urwid.BoxAdapter(minute_label, 3)

    hour_label = urwid.Filler(urwid.Text("hour:", "right"))
    boxed_hour_label = urwid.BoxAdapter(hour_label, 3)

    columns = (boxed_second_label, TimePicker.PICKER.SECOND,
               boxed_minute_label, TimePicker.PICKER.MINUTE,
               boxed_hour_label, TimePicker.PICKER.HOUR)

    tp = TimePicker(columns=columns,
                    highlight_prop=("reveal_focus", None))        # By default, the focused picker is not highlighted!

![Demonstraion of example 'Labeled pickers'](https://i.imgur.com/8PUK1Bh.png)


***


# Design decisions

* To allow the selection of values even when the surrounding widget uses the same navigation keys, a [`MODIFIER_KEY`](./MODIFIER_KEY) can be passed. If so the widget will only  respond to the key stroke if the appropriate modifier is additionally pressed (**up** -> **ctrl up**).

* Because each hour has the same number of minutes, there is a list of minute values, which is more or less always used.  
The exception is when the time range is limited, because then the first or last hour may have a shortened minute list. This shortened list is generated at the beginning and used in the appropriate cases.

* Since only a relatively small section of the hour range (0 - 59) is likely to be used, the hour picker is implemented as an [`IntegerPicker`](./IntegerPicker) and generates the values only when they are needed.

* Second picker and minute picker are actually [`IndicativeListBox`](./IndicativeListBox) widgets. To mimic a selection widget, they are wrapped in a [`urwid.BoxAdapter`](http://urwid.org/reference/widget.html#boxadapter) with size 3. Since two rows are used for the bars, this size makes exactly one list item visible.